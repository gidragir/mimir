# Спецификация: скорость и устойчивость синхронизации с Google Drive

**Дата:** 2026-11-15
**Статус:** Решения §9 приняты пользователем 2026-11-15; готова к плану
**Область:** `:libs:core`, `:libs:drive`, `:libs:runtime`, `:apps:daemon`, `:apps:android`, `:apps:obsidian-plugin`, `:apps:browser-extension`, `:libs:ui` (тексты и прогресс)
**Связанные документы:**
- аудит — `docs/superpowers/reports/2026-11-15-sync-performance-deep-review.md`;
- исследование — `docs/superpowers/research/2026-11-15-sync-performance-research.md` (далее «ресерч»);
- независимое ревью — `docs/superpowers/research/2026-11-15-sync-performance-research-review.md` (далее «ревью»);
- базовая спека — `docs/superpowers/specs/2026-10-23-mimir-design.md`.

Ссылки вида `A1`, `N-3`, `E-1` ведут на пункты ресерча и ревью. При расхождении ресерча и ревью спека следует ревью: оно проверяло ресерч по коду и первоисточникам.

---

## 1. Замысел и доказательная база

### 1.1. Инцидент

Первичная заливка vault из 5 331 файла при `parallelism = 4` идёт со скоростью 241 файл за 181 с: 1.33 файла/с, ~67 мин на весь vault.

### 1.2. Что установлено

1. **Потолок задаёт лимит записи Google Drive, а не CPU, HTTP/1.1 или индекс.**
   - Google требует не превышать ~3 устойчивых write/insert-запроса в секунду на аккаунт и этот лимит не повышает ([Workspace: large migration best practices](https://knowledge.workspace.google.com/admin/getting-started/google-drive-large-migration-best-practices?hl=en)). Источник официальный, но косвенный: в справке API этой цифры нет (ревью п. 18).
   - rclone на практике выходит на ~2 файла/с.
   - Первичная заливка — это `N + F` записей: файлы и папки. Batch число записей не уменьшает.
   - Отсюда нижний предел для 5 331 файла и 300–500 папок: **~31–32 мин при 3 write/с, ~47–49 мин при 2 write/с**.
2. **Сейчас прогон ограничен задержкой, а не квотой.** Фактически идёт ~1.5 write/с при лимите 3 write/с. Подтверждённые по коду причины (ресерч §2, ревью §2):
   - **A1.** Перед каждым созданием нового файла идёт лишний `GET files?q=` (`DriveUploader.kt:60-61` → `DrivePathResolver.kt:113-121`). Это 100 квотных единиц против 50 у самого `create` и плюс один последовательный RTT на файл.
   - **A2.** `folderCreationMutex` берётся до проверки кэша (`DrivePathResolver.kt:132-133`). Пока одна папка создаётся двумя запросами, стоят все воркеры. Порядок действий — отсортированный DFS, поэтому 4 воркера одновременно упираются в одну новую папку.
   - **A11, N-3, N-4.** Повторы короткие (`RetryPolicy`: 5 попыток). Сетевые `IOException` не повторяются вовсе (`DriveHttpClient.kt:88-94`). `RemoteUnavailableException` переводит **весь** прогон в `Offline`, после чего через 30 с снова идёт `listAll`.
3. **Подтверждено, но на JVM на время почти не влияет.** Всё вместе даёт меньше 1 с из 67 мин:
   - O(N²) в `SyncIndex.withRecord` — 110 мс;
   - `index.json` — 7 мс на кодирование, но ~145 МБ записи за заливку;
   - шифрование и SHA-256 — 53 мкс на заметку.

   Значимо для GC, батареи и флеш-памяти на Android. В JS (Obsidian, расширение) вывод не переносится: `Long` в `Poly1305` эмулируется, всё идёт в главном потоке (ревью §5).
4. **Найдены дефекты сохранности и свежести данных.** Их нужно закрыть **до** ускорения, потому что ускорение расширяет окна гонок:
   - **S-0 / N-1. Дубликаты одноимённых папок прячут файлы.** `GoogleDriveStorage.listAll` оставляет одну папку из одноимённых — с максимальным `modifiedTime`, то есть недетерминированно (`GoogleDriveStorage.kt:142-147`). Проиндексированные файлы из «проигравшей» папки получают `DeleteLocal`. Проверка `stat` смотрит в ту же победившую папку, а `SyncAbortedException` ловит только полностью пустое облако. Локальное удаление безвозвратно (`FileSystemLocalVault.kt:103-107`). Дубликат появляется, когда два устройства одновременно создают папку, или при повторе `POST createFolder` после 5xx.
   - **E-1. Ленту изменений читают два потребителя через общий кэш путей.** `SyncScheduler.tick` и `DefaultSyncEngine` вызывают `getChanges` на одном `EncryptedRemoteStorage` (`EngineAssembler.kt:49-64`). Первый вызов при удалении стирает пару id→путь (`GoogleDriveStorage.kt:78-82`, `DrivePathCache.removeById/removeTree`). У второго вызова получается `RemotePath(fileId)` → `CryptException` → изменение молча отбрасывается. В итоге удаление на другом устройстве не применяется до ближайшего полного `listAll`. В Obsidian-плагине то же самое: таймер вызывает `feed.getChanges`, затем `engine.syncNow`. Расширение после перезагрузки тоже работает с холодным кэшем. Проверено по коду в основной сессии.
   - **N-2. Повтор `create` не идемпотентен.** Повтор после неоднозначного сбоя может создать дубликат файла или папки.
   - **N-7.** Изменение файла вне корня vault превращается в `RemotePath(file.name)` в корне vault (`GoogleDriveStorage.kt:84`).
   - **Ревью п. 26.** Лента не применяет переименования и перемещения файлов: для известного id `resolveNodePath` возвращает старый путь из кэша.
5. **Опровергнуто** (ресерч §6.2, ревью E-8):
   - оценки аудита «3–8 мин»;
   - HTTP/2 и `parallelism` 8–16 как способ ускорить запись;
   - «порядок вперемешку из `Set`»;
   - Scrypt и `resolveRootFolderId` на каждую сборку движка.

---

## 2. Цели, не-цели и анти-цели

**Цели.**

1. **Первичная заливка** 5 331 файла: **≤ 50 мин** без единого обрыва в `Offline` из-за временного 429/403 или разрыва соединения. Целевой коридор **35–50 мин** уточняется по метрикам фазы 0 (§4, Ф0). Пока замеров нет, это гипотеза, а не обязательство.
2. **Нет потери и «воскрешения» данных** из-за дубликатов папок, двойного чтения ленты, неидемпотентных повторов и массового удаления.
3. **Стоимость прогона растёт от K изменений, а не от N:**
   - холостой прогон после рестарта — 1 запрос `changes` и 0 перезаписей индекса (после Ф6);
   - в той же сессии — `changes` 1 + K записей.
4. **Второе устройство** (облако полное, локально пусто): скачивание не ограничено лимитом записи и не выбивает квоту чтения.
5. **Честный UX:**
   - ETA по файлам и фактической скорости записи;
   - состояние «Drive ограничил скорость» вместо `Offline`;
   - реальный счётчик в Obsidian;
   - текст об ожидаемом времени для больших vault.
6. **JS-клиенты:** никакой непрерывной работы в главном потоке дольше 100 мс.

**Не-цели.**

- Обход лимита 3 write/с на аккаунт. Его нельзя ни повысить, ни обойти batch-ем.
- Смена HTTP-движка (OkHttp/HTTP/2) в этой спеке. Возврат к ней — только если метрики Ф0 покажут, что упираемся в соединения.
- Смена формата шифрования.
- Поддержка нескольких облаков.

**Анти-цели.**

- Упаковка мелких файлов в контейнеры: ломает раскладку rclone crypt (ревью §4.10).
- `parallelism` записи выше 6 по умолчанию. Это даёт только 403/429.
- Доверие снимку `listAll` в проверке перед удалением (`stat`, ревью E-3).
- Повтор `create` без заранее сгенерированного id.
- Тихие `catch (_: Throwable)` без проброса `CancellationException`.

---

## 3. Внешние ограничения Google Drive (вход для решений)

| Ограничение | Значение | Следствие |
|---|---|---|
| Устойчивая запись | ~3 write/с на аккаунт, общий для всех устройств и приложений аккаунта | Пейсер записи, `parallelism` записи 4 |
| Квота пользователя | 325 000 единиц/мин | Чтение `get alt=media` (200 ед.) ≤ ~27 файлов/с |
| Квота проекта | 1 000 000 единиц/мин, **общая для всех установок** со встроенным client ID | Консервативный дефолт чтения; различать `rateLimitExceeded` (проект) и `userRateLimitExceeded` (пользователь) |
| Стоимость | `create`/`update`/`delete` — 50; `files.list`/`changes.list` — 100; `get` — 5, с `alt=media` — 200; `generateIds` — 5 | Лишний поиск дороже создания |
| Batch | ≤ 100 вызовов, медиа не поддерживается, n вызовов = n по квоте | Применим только к папкам и `trash`; экономит RTT, а не записи |
| `generateIds` + повтор `create` | Повтор с тем же id → `409`, дубликат не создаётся ([create-file](https://developers.google.com/workspace/drive/api/guides/create-file)) | Идемпотентное создание |
| Backoff | Усечённый экспоненциальный, потолок 32–64 с | Длинный общий backoff вместо 5 попыток |
| Дневная загрузка | 750 ГБ, при превышении `403 uploadLimitExceeded` | Отдельное состояние «дневной лимит» |
| Scope `drive.file` | Видны только файлы приложения, включая старые корни | `listAll` ограничивается корнем vault; файлы вне корня отбрасываются |

---

## 4. Решение: фазы

Порядок фаз обязателен (ревью §6): каждая следующая фаза расширяет окна гонок, которые закрывает предыдущая. Внутри фазы работа идёт по TDD: сначала падающий бюджет-тест (§7).

### Ф0. Инструментирование

Задача фазы — измерить H1–H5 (ресерч §5.2) до фиксации целей.

- **Порт** `SyncMetrics` в `:libs:core` (`dev.mimir.core.api`), по умолчанию no-op. Его методы:
  - `onRequest(op, durationMs, status, reason, attempt, waitedMs, bytesUp, bytesDown)`;
  - `onLockWait(name, ms)`;
  - `onRunFinished(summary)`.
- **Классы операций:** `list-q`, `list-all-page`, `changes-page`, `start-token`, `folder-create`, `upload-multipart`, `upload-init`, `upload-chunk`, `get-media`, `get-meta`, `trash`, `generate-ids`.
- **Декоратор** внутри `DriveHttpClient` (`executeWithRetry` / `executeStreaming`). Классификацию передаёт вызывающий код адаптера, а не разбор URL.
- **Итог прогона** — одна строка в лог демона и поле `SyncProgress.runStats`. В строку входят:
  - write/s и requests/s;
  - p50/p95 по классам операций;
  - число 403 (с `reason`), 429, 5xx и `IOException`;
  - суммарная пауза в повторах;
  - причина завершения.
- **Включение:**
  - `MIMIR_SYNC_TRACE=1` (демон, Docker) или настройка разработчика (Android, Obsidian);
  - JSONL-трейс `{t, op, ms, status, attempt, inflight, parent}` — опционально, в `configDir/trace/`.
- **Ручная процедура замера.** Её результат записывается в `.superpowers/sdd/<план>/progress.md` (`Ruling:`):
  - первичная заливка тестового vault (≥ 2 000 файлов) на тестовом аккаунте;
  - до и после каждой фазы;
  - на desktop и Android.

### Ф1. Сохранность данных

1. **S-0. Канонизация одноимённых узлов** — в `GoogleDriveStorage.listAll/list` и `DrivePathResolver.walkFolders/queryFolderInFolder`.
   - Каноническая папка выбирается **детерминированно**: минимальный `createdTime`, при равенстве — минимальный `id`. Поле `createdTime` добавляется в `fields=`.
   - Дети всех одноимённых папок объединяются (union) под каноническим путём. Новые файлы пишутся в каноническую папку.
   - Одноимённые **файлы** в одном родителе (в том числе после объединения детей дубликатов папок):
     - **Ф1:** под путём остаётся файл с максимальным `modifiedTime`, при равенстве — с минимальным `id` (детерминированно). Остальные не удаляются ни локально, ни в облаке; о каждом сообщает `RemoteAnomaly`;
     - **Ф2 (после `generateIds`):** «проигравшие» файлы материализуются как конфликт-копии через `ConflictCopyNaming`. Для этого адаптер переименовывает их в Drive (`files.update` с зашифрованным именем копии). В Ф1 это невозможно: синтетический путь копии не соответствует ни одному файлу Drive, а `stat`/`read` по нему не разрешаются. Решение принято при планировании 2026-11-15.
   - Резолвер путей учитывает дубликаты папок: поиск файла по пути идёт во всех одноимённых папках родителя (алиасы канонической). Иначе `stat` перед `DeleteLocal` не видит файл в неканонической копии.
   - О дубликате папки или файла сообщает событие `RemoteAnomaly(path, kind)` в `SyncProgress`. UI показывает предупреждение с путём.
   - Существующие дубликаты в Drive физически **не переносятся** (решение §9-2; по умолчанию — объединение только при чтении).
2. **E-1. Один владелец мутаций кэша путей.**
   - **Ruling:** кэш `DrivePathCache` мутируют только `listAll` и действия движка (`write`, `delete`, `getChanges`, вызванный движком).
   - Планировщик (`SyncScheduler.tick`) и таймеры JS-клиентов используют новый неразрушающий метод порта `ChangeFeedStorage.peekChanges(sinceToken): ChangePeek(hasChanges: Boolean, nextToken: String)`. В `GoogleDriveStorage` это `changes.list` с `fields=nextPageToken,newStartPageToken,changes(fileId,removed,file(md5Checksum,trashed))`, без разрешения путей и без инвалидации.
   - `peekChanges` отбрасывает эхо собственных записей: изменение, чья `md5Checksum` совпадает с последней записанной этим клиентом для этого id, не считается (N-12).
   - Реализация по умолчанию в порте вызывает `getChanges`. Обратная совместимость с фейками сохраняется.
3. **Неразрешимые изменения ленты** (N-5, N-7, ревью п. 26):
   - удаление с неизвестным id не подставляется как `RemotePath(fileId)`. Результат помечается `RemoteChangesResult.unresolved = true`, и движок делает полный `listAll` (fallback);
   - файл вне корня vault отбрасывается;
   - изменение известного id с новым `name`/`parents` даёт удаление старого пути и появление нового: путь пересчитывается по метаданным изменения, а не по кэшу;
   - изменение **папки** (переименование, перемещение, удаление) → `unresolved = true` → `listAll`.
4. **N-6.** Obsidian-плагин берёт токен ленты **до** `syncNow()`.
5. **Защита от массового локального удаления** (решение §9-3; значения по умолчанию):
   - `DeleteLocal` переносит файл в локальную корзину `<vault>/.mimir/trash/<дата>/<путь>`. Каталог исключён `SyncRules`. Корзина очищается через 30 дней. В Obsidian используется `vault.trash(file, false)` — `.trash` хранилища;
   - если в одном прогоне `DeleteLocal` больше `max(50, 10% записей индекса)`, план не исполняется. Возникает `MassDeletionException` → `SyncStatus.NeedsConfirmation(count)`;
   - UI показывает «Удалить N файлов, удалённых в облаке?» с действиями «Удалить» / «Пропустить». Демон без UI получает это через HTTP API (`POST /sync/confirm-deletions`).

### Ф2. Устойчивые повторы и идемпотентность (R-1 + G-1, единым блоком)

1. **`RetryPolicy`** (`:libs:drive`):
   - вместо лимита в 5 попыток — бюджет времени на один запрос: по умолчанию 10 мин;
   - усечённый экспоненциальный backoff `min(2^n с + джиттер, 64 с)`;
   - `Retry-After` соблюдается, но не дольше 120 с на одну паузу;
   - `RemoteUnavailableException` бросается только по исчерпании бюджета или при явном отсутствии сети (`NetworkState`).
2. **Общий барьер** `DriveRateGate` в `DriveHttpClient`:
   - 429 или 403 `rateLimitExceeded`/`userRateLimitExceeded` от любого запроса выставляет `nextAllowedAt`;
   - все запросы этого клиента ждут барьер до отправки.
3. **Повтор при `IOException` и таймауте** — только для идемпотентных операций. Признак идемпотентности передаёт вызывающий код адаптера:
   - `GET` (метаданные, `alt=media`, `list`, `changes`);
   - `PATCH` метаданных;
   - resumable `PUT` — через существующий `queryResumableStatus`;
   - `create` с заранее сгенерированным id.

   Multipart `PATCH` содержимого повторяется: перезапись тем же содержимым идемпотентна.
4. **`generateIds` (G-1):**
   - пул id в `GoogleDriveStorage`, пополняется пачками по 100 (`space=drive`, `type=files`, 5 единиц);
   - каждый `create` файла (multipart и resumable init) и папки передаёт `id` в метаданных;
   - `409` после неоднозначной первой попытки → `files.get(id, fields=id,name,parents,md5Checksum)`. Если имя и родитель совпадают, это успех; иначе — `DriveHttpException`;
   - неиспользованные id не возвращаются: они бесплатны и не исчерпываются.
5. **`403 uploadLimitExceeded`** → `DailyUploadLimitException` → состояние `SyncStatus.Paused(reason = DailyLimit)` с повтором через 1 ч. Это не `Error`.
6. **Ошибка одного файла не роняет прогон** (инвариант AGENTS.md). Исчерпание бюджета повторов на одном файле — проблема этого файла. `Offline` наступает только при `NetworkState.offline` или если подряд K = 3 файла получили `RemoteUnavailableException` по сетевой причине.

### Ф3. Латентность записи (QW-1, QW-2, DS-2)

1. **QW-1: проверка существования только внутри uploader.**
   - После успешного `listAll` в текущем прогоне `DrivePathCache` получает флаг `authoritativeSnapshot = true`. Он сбрасывается в `resetPaths`/`clearAll` и в начале следующего прогона.
   - При флаге `DriveUploader.upload` берёт `existingFile` только из кэша:
     - есть в кэше → `PATCH` по id;
     - нет в кэше → `create` с id из пула.
   - **`resolvePath` и `stat` флаг не используют** и при промахе всегда идут в сеть (E-3). Это закрепляется отрицательным тестом.
   - Гонка двух устройств, которые одновременно создают **один и тот же новый** файл, даёт два одноимённых файла. Их обрабатывает S-0 как конфликт, без потери данных.
2. **QW-2: быстрый путь `walkFolders`.**
   - При полном попадании в кэш мьютекс не берётся.
   - При первом промахе — `folderCreationMutex.withLock` с повторной проверкой кэша (double-checked).
   - Поиск `queryFolderInFolder` перед `createFolder` пропускается **только** для подпапок папки, созданной в этом же прогоне (N-14 в узкой формулировке, ревью E-2). После снимка `listAll` поиск сохраняется.
3. **DS-2: предсоздание папок.**
   - Новый опциональный метод порта `RemoteStorage.ensureDirectories(paths: Collection<RemotePath>)`. По умолчанию — последовательное создание через существующие методы.
   - `EncryptedRemoteStorage` шифрует сегменты. `GoogleDriveStorage` создаёт недостающие папки уровнями BFS, параллельно в пределах уровня, через пейсер записи (Ф4) и с id из пула.
   - Batch — только при `F_new > 20`: ≤ 100 `create` папок в одном HTTP-запросе.
   - Движок вызывает `ensureDirectories` один раз перед фазой переносов с родителями всех `Upload`.

### Ф4. Пейсер записи, лимит чтения и UX

1. **Пейсер записи** `WritePacer` (`:libs:drive`, компонент `DriveHttpClient`):
   - токен-ведро на операции `create`/`update`/`delete`/`folder-create`/`upload-init`. Учёт `upload-chunk` включается флагом по данным Ф0 (E-6);
   - старт — 2.5 write/с, burst 5;
   - AIMD: ×0.5 по 403/429 rate limit; +0.1 write/с за каждые 30 с без ограничений; потолок 3.0 write/с.

   Значения настраиваются `MIMIR_SYNC_WRITE_RATE` (демон) и скрытой настройкой в клиентах.
2. **Раздельные лимиты** в `DefaultSyncEngine` (стратегия, параметры конструктора):
   - `writeParallelism` — по умолчанию 4, `MIMIR_SYNC_PARALLELISM` сохраняет смысл (1..16);
   - `readParallelism` — по умолчанию 8 на desktop/Docker, 4 на Android, 2 в Obsidian, `MIMIR_SYNC_READ_PARALLELISM`;
   - `Download` и `Reconcile` идут через `readParallelism`, остальные действия — через `writeParallelism`.
3. **Квотный лимитёр чтения** `ReadQuotaLimiter`: ведро квотных единиц, по умолчанию 150 000/мин на клиента (≈ 12 скачиваний/с). Опрос ленты учитывается там же.
4. **ETA и прогресс** (`SyncProgress`, `:libs:ui`):
   - ETA = `max(оставшиеся записи / фактические write/с, оставшиеся байты / фактическая пропускная способность)`, сглаживание EMA за 60 с;
   - в Obsidian `done` берётся из счётчика движка, а не из `completed.size`: снимается зажим на 200 (ревью п. 25).
5. **Тексты** (`SyncTexts`, локализация ru/en):
   - при rate limit: «Google Drive ограничил скорость — продолжаем, это нормально для большой загрузки»;
   - при `total > 1000` на первой заливке: «Первая загрузка N файлов займёт около M мин»;
   - для `Paused(DailyLimit)`: «Достигнут дневной лимит загрузки Google Drive (750 ГБ). Продолжим через час».

### Ф5. Трафик, записи, платформы

1. **N-8. Сравнение при `Reconcile` без полного скачивания.**
   - Опциональный метод порта `RemoteStorage.contentDigest(path): ContentDigest?` и флаг `StorageCapabilities.contentDigest`.
   - `EncryptedRemoteStorage` реализует сравнение в духе `rclone cryptcheck`:
     1. читает первые 32 байта через `read(path, range = 0..31)` — это новый опциональный диапазонный `read` с дефолтом «полное чтение и обрезка»;
     2. шифрует локальный файл тем же nonce;
     3. сравнивает MD5 шифротекста с `md5Checksum` Drive.
   - Допущение «`revision` = MD5» в core запрещено. MD5 — через `expect/actual` (JDK `MessageDigest` / чистый Kotlin для JS).
   - При несовпадении или отсутствии возможности — прежний путь.
2. **Move: переименование без перезаливки** (решение §9-7; по умолчанию — включить).
   - `SyncPlanBuilder` объединяет пару «пропал путь A с hash h» + «появился путь B с hash h и тем же size» в `SyncAction.Move(from, to)`.
   - Опциональный `RemoteStorage.move(from, to)` с флагом `StorageCapabilities.move`. В Drive это `files.update` с новым зашифрованным именем и `addParents`/`removeParents`: 1 запись вместо `Upload` + `DeleteRemote`. Совместимо с rclone crypt: сегменты шифруются независимо, nonce лежит в содержимом.
   - Обратное направление (Move в облаке) приходит через ленту после исправления п. 26.
3. **M-3. Загрузка.**
   - Потоковый multipart без `head.readByteArray()` (`ChannelProvider`).
   - `chunkSize` resumable: 8 МиБ desktop, 4 МиБ Android, JS без изменений. Значение кратно 256 КиБ.
   - Персистентная resumable-сессия: `sessionUri` + offset + id в `configDir/uploads.json` (атомарная запись, срок 6 дней). После рестарта или нового окна `WorkManager` загрузка продолжается с offset.
4. **QW-3. Индекс.**
   - Внутри `IndexUpdater` — мутабельная карта, снимок по запросу.
   - `store.save(snapshot)` — вне `IndexUpdater.mutex`, под отдельным `saveMutex`.
   - Новые поля `FileSyncRecord` — с `@EncodeDefault(EncodeDefault.Mode.NEVER)`.
   - Токен ленты хранится в отдельном маленьком файле `change-token` через `SyncStateStore.saveToken`. По умолчанию метод вызывает полный `save`, а `JsonSyncStateStore` и `ObsidianSyncStateStore` переопределяют его. Холостой прогон не переписывает `index.json`.
5. **QW-6 / N-10. Токены OAuth.**
   - RAM-кэш `OAuthTokens` в `RefreshingTokenSource`; сброс при `refresh`/`save`/`clear`/401.
   - Отдельно, ради корректности: `EncryptedSecretStore.get` не удаляет токен при временном сбое Keystore. Удаление — только при `AEADBadTagException`/`KeyPermanentlyInvalidatedException`.
6. **JS: главный поток.**
   - QW-5: кэш `decryptName` на время одного `listAll`/`getChanges`.
   - Дробление циклов шифрования, хэша и `decryptName` через `yield()` каждые ≤ 50 мс.
   - Бюджет: ни один непрерывный участок не длиннее 100 мс на эталонной машине (замер в jsTest/браузере).
7. **M-4. Крипто и хэш.**
   - `expect/actual Sha256`: на JVM/Android — `MessageDigest` в `ThreadLocal`, на JS/Wasm — текущий чистый Kotlin.
   - Переиспользование рабочих буферов внутри одного `EncryptingSource`/`DecryptingSource`; `HashingSource` без двойной копии.
   - Совместимость проверяется векторами rclone.
8. **Прочее:**
   - gzip (`ContentEncoding` + `gzip` в `User-Agent`) в composition root;
   - `OVERFLOW` в `NioWatchServiceVaultWatcher` вызывает полный рескан (D1);
   - `DriveDownloader.streamScope` отменяется в `close()` (A9).
9. **B6. Заморозка токена при проблемах.**
   - Токен двигается и при проблемах отдельных путей. Проблемные пути сохраняются в индексе (`SyncIndex.retryPaths`) и включаются в план следующего прогона независимо от ленты.
   - Тест: проблемный путь повторяется и после N прогонов.
10. **QW-4. Канарейка** (решение §9-6):
    - при наличии `.canary_hash` делается **один** `stat` канарейки (существование и `md5Checksum`) без чтения содержимого;
    - полная проверка — при расхождении `md5Checksum` или отсутствии файла.
11. **Android: синхронизация в foreground service** (решение §9-4: всегда при синхронизации).
    - Любой прогон на Android идёт с уведомлением foreground service типа `dataSync`. Постоянного сервиса вне прогона нет: уведомление живёт только во время прогона. Это не противоречит не-цели спеки `2026-11-07-android-sync-lifecycle-fix-design.md` («постоянная ForegroundService»).
    - **Фон:** `MimirSyncWorker` и `VaultChangeWorker` вызывают `setForeground(ForegroundInfo(id, notification, FOREGROUND_SERVICE_TYPE_DATA_SYNC))` в начале `doWork()`. Это разрешённый путь запуска FGS из фона (long-running worker).
    - **Передний план:** прогон, начатый в UI, при `onStop` не отменяется (`cancelRunner = true` убирается для этого пути). Он передаётся в уже идущий FGS-воркер, а `scheduleExpedited()` остаётся запасным путём при отказе запуска FGS (`ForegroundServiceStartNotAllowedException`).
    - **Манифест:** `FOREGROUND_SERVICE`, `FOREGROUND_SERVICE_DATA_SYNC`, `POST_NOTIFICATIONS` (Android 13+), сервис `androidx.work.impl.foreground.SystemForegroundService` с `foregroundServiceType="dataSync"`.
    - **Уведомление:** канал «Синхронизация» (низкая важность, без звука); текст «Синхронизация: done из total, осталось ~M мин»; действие «Остановить». Обновляется не чаще раза в 2 с.
    - **Без разрешения `POST_NOTIFICATIONS`:** FGS всё равно запускается (уведомление скрыто системой). На экране статуса — подсказка включить уведомления.
    - **Лимит Android 15+:** `dataSync` — до 6 ч за 24 ч. По `onTimeout`/`onStopped` воркер сохраняет индекс и resumable-сессию, завершается с `Result.retry()`, следующий запуск — обычный expedited/периодический без FGS до сброса лимита.
    - Инвариант AGENTS.md про `blocked=APP_BACKGROUND` после `onStop` обновляется после реализации: процесс с FGS не попадает под блокировку.

### Ф6. Персистентная карта id (DS-1)

Начинается только после Ф1 (E-1, п. 26) и Ф2.

- **Sidecar адаптера** `configDir/drive-cache.json` (решение §9-8): `fileId`/`folderId ↔ (parentId, encryptedName, md5Checksum)` и `snapshotToken`. Он принадлежит `:libs:drive`, core о `fileId` не знает. Запись атомарная и пакетная (как `IndexUpdater`).
- `DefaultSyncEngine` вместо `hasListedAllInSession` спрашивает адаптер `ChangeFeedStorage.isSnapshotWarm()`. Это `true`, если sidecar загружен и его токен совпадает с токеном индекса.
- **Fallback на `listAll`:**
  - изменение папки;
  - `unresolved = true`;
  - `404`/`410` токена;
  - расхождение версий sidecar и индекса;
  - раз в 24 ч.
- `SyncScheduler` берёт стартовый токен из индекса, а не из `getLatestChangeToken()`.

### Вне спеки (отложено)

- OkHttp/HTTP/2 — только по данным Ф0.
- `parallelism` записи выше 6.
- Фильтр `listAll` по родителям (rclone `--fast-list`) — после DS-1, если `listAll` останется частым.
- Заявка на повышение квоты проекта (решение §9-5).
- Физическое объединение существующих дубликатов папок в Drive (решение §9-2).
- Блокировка синхронизации при чужом `customClientId` (решение §9-9).

---

## 5. Изменения контрактов

| Контракт | Изменение | Совместимость |
|---|---|---|
| `ChangeFeedStorage` | + `peekChanges(token): ChangePeek` (дефолт через `getChanges`); + `isSnapshotWarm()` (дефолт `false`) | Фейки и JS-клиенты продолжают работать |
| `RemoteChangesResult` | + `unresolved: Boolean = false` | Добавочное поле |
| `RemoteStorage` | + `ensureDirectories`, `move`, `contentDigest`, `read(path, range)`; все с дефолтом | Дефолт повторяет прежнее поведение |
| `StorageCapabilities` | + `move`, `contentDigest`, `rangeRead` (по умолчанию `false`) | Добавочные поля |
| `SyncAction` | + `Move(from, to)` | Только внутри core |
| `SyncStatus` | + `NeedsConfirmation(count)`, `Paused(reason)` | `:libs:ui`, `:libs:client` (DTO с `@EncodeDefault(NEVER)`), все клиенты обрабатывают `when` |
| `SyncProgress` | + `runStats`, `anomalies`, ETA по модели §4 Ф4 | Добавочные поля |
| `SyncStateStore` | + `saveToken(token)` (дефолт — полный `save`) | Дефолт сохраняет поведение |
| `SyncMetrics` | новый порт, no-op по умолчанию | — |
| HTTP API демона | + `POST /sync/confirm-deletions` | Новый маршрут |
| `index.json` | + `retryPaths` (опционально) | `@EncodeDefault(NEVER)`, старый индекс читается |

---

## 6. Бюджет IO

Обозначения: N — файлов, F — папок, K — изменений, P = ⌈(N+F)/1000⌉ — страниц `listAll`. Бюджет-тесты параметризованы по N = 100 и N = 10 000 (ревью §4.4).

| Сценарий | Сейчас | После Ф1–Ф5 | После Ф6 |
|---|---|---|---|
| **Init** (облако пусто) — HTTP | `2N + 2F + ~6` | `N + F + ⌈(N+F)/100⌉ generateIds + ~5`; записей `N + F` | то же |
| **Init** — время, 5 331 файл | ~67 мин, обрывы `Offline` | 35–50 мин (≤ 3 write/с), 0 обрывов от временных ошибок | то же |
| **Init** — запись `index.json` | ⌈N/100⌉ полных перезаписей под мьютексом | ⌈N/100⌉ вне мьютекса | то же |
| **Второе устройство** (Download) | `P` + N `get` при 4 потоках | `P` + N `get` при `readParallelism` 8; ≤ 150 000 ед./мин | то же |
| **Слияние** (`Reconcile`, нет индекса) | N полных скачиваний | N × (`get` диапазона 32 Б) при `contentDigest` | то же |
| **Idle, та же сессия** | `changes` 1 + полный обход ФС + перезапись индекса при смене токена | `peek` 1; при `syncNow` — `changes` 1, 0 перезаписей `index.json` | то же |
| **Idle после рестарта** | `startPageToken` + P `listAll` + канарейка 2–3 + 2.7 МБ записи | `startPageToken` + P + канарейка `stat` 1; 0 перезаписей `index.json` | `changes` 1 + канарейка `stat` 1 |
| **Inc** (K изменений, та же сессия) | `changes` 1 + K × (1–2) + ⌈K/100⌉ перезаписей | `changes` 1 + K записей | то же |
| **Переименование папки** с M файлами | 2M записей + M загрузок | M записей `move` | то же |
| **Удаление в облаке** | может не примениться (E-1) | применяется в ближайшем прогоне | то же |

**Параллелизм и диспетчеры:**
- запись — 4 воркера + пейсер ≤ 3 write/с;
- чтение — 8/4/2 воркера (desktop/Android/Obsidian) + квотный лимитёр;
- блокирующая ФС и CPU — `ioDispatcher`, внедряемый в `commonMain`;
- в JS — главный поток с `yield()`.

**Память:** пиковые буферы загрузки — ≤ `chunkSize` × `writeParallelism` (8 МиБ × 4 desktop, 4 МиБ × 4 Android).

---

## 7. Бюджет-тесты (TDD, сначала падающие)

| Фаза | Тест | Утверждение |
|---|---|---|
| Ф0 | `DriveHttpClientMetricsTest` | Каждая попытка даёт ровно один `onRequest` с классом операции и `reason` для 403 |
| Ф1 | `DuplicateFoldersEndToEndTest` (`libs/drive/commonTest`: MockEngine → `GoogleDriveStorage` → `EncryptedRemoteStorage` → `DefaultSyncEngine`) | Две папки `A` с разными детьми, индекс содержит файл из «неканонической» → `DeleteLocal` = 0, файл виден; два порядка страниц `listAll` → одна каноническая папка |
| Ф1 | `DuplicateFilesAreDeterministicTest` | Два одноимённых файла → под путём файл с max `modifiedTime` (при равенстве min `id`) при любом порядке страниц, `RemoteAnomaly` = 1, удалений нет |
| Ф2 | `DuplicateFilesBecomeConflictCopiesTest` | «Проигравший» одноимённый файл переименован в Drive в имя конфликт-копии и скачан под ним |
| Ф1 | `ChangeFeedTwoConsumersTest` | `peekChanges` (планировщик) + `getChanges` (движок) на одном адаптере → удаление применено |
| Ф1 | `GoogleDriveChangeFeedTest` | Холодный кэш, `removed` → `unresolved = true`; файл вне корня — отброшен; переименование известного id → старый путь удалён, новый появился |
| Ф1 | `MassDeletionGuardTest` | 60 `DeleteLocal` при индексе 100 → `NeedsConfirmation(60)`, ФС не тронута; ниже порога — файлы в `.mimir/trash` |
| Ф1 | `PluginSyncControllerTest` (jsTest) | `getLatestChangeToken` вызван до `engine.syncNow()` |
| Ф2 | `DriveHttpClientRetryTest` | (а) 8 подряд 429 → успех без исключения; (б) 429 `Retry-After: 2` у одного из 4 вызывающих → остальные не шлют запросов до `currentTime ≥ 2000`; (в) `IOException` на GET → повтор; `IOException` на multipart `create` без id → повтора нет |
| Ф2 | `DriveUploaderIdempotencyTest` | 503, затем 409 → `files.get(id)` → успех; `POST` без `id` = 0 |
| Ф2 | `SyncEngineNetworkFailureTest` | Сетевой сбой одного файла → прогон продолжается; 3 подряд → `Offline` |
| Ф3 | `DriveUploaderLookupBudgetTest` | Пустое облако → `listAll` → 50 файлов в 5 папок: запросов `files?q=name='<file>'` = 0, `POST` = 50 |
| Ф3 | `StatIgnoresSnapshotFlagTest` (отрицательный) | После авторитативного `listAll` `stat(отсутствующий путь)` делает живой запрос |
| Ф3 | `DrivePathResolverConcurrencyTest` | `createFolder` задержан на 10 с (виртуальное время) → резолв закэшированной папки завершается при `currentTime == 0` |
| Ф3 | `SyncEngineIoBudgetTest`: `directories are ensured once before transfers` | N = 200, F = 20 → `ensureDirectories` один раз с 20 путями до первого `write` |
| Ф4 | `WritePacerTest` | 100 `create` за виртуальное время ≥ 100/3 с; по 403 скорость ×0.5 |
| Ф4 | `SyncEngineIoBudgetTest`: `reads and writes use separate limits` | Максимум одновременных `read` = 8, `write` = 4 |
| Ф4 | `SyncProgressEtaTest` | При пейсере 2.5 write/с и 1 000 мелких файлах ETA ≈ 400 с ± 10% |
| Ф4 | `PluginProgressCounterTest` (jsTest) | `done` растёт выше 200 |
| Ф5 | `ReconcileDigestTest` | Совпадающий файл: `read(range 0..31)` 1 раз, полный `read` 0 |
| Ф5 | `SyncPlanMoveTest` + `SyncEngineIoBudgetTest` | Переименование папки с 50 файлами → 50 `move`, 0 `write`, 0 `delete` |
| Ф5 | `ResumableSessionPersistenceTest` | Обрыв на 60% и новый экземпляр uploader → `PUT` начинается с offset |
| Ф5 | `IndexUpdaterTest` | Смена только токена → `saves == 0`, `saveToken == 1`; во время медленного `save` `update()` не ждёт |
| Ф5 | `RefreshingTokenSourceTest` | 1 000 `token()` → `storage.load` 1 раз |
| Ф5 | `EncryptedSecretStoreTest` (Android unit) | Временный сбой Keystore → токен не удалён |
| Ф5 | `RcloneCipher*Test`, векторы rclone | Бит-в-бит совместимость; `Sha256` JVM == common |
| Ф5 | JS-бюджет главного потока (jsTest) | `listAll` 10 000 записей с `decryptName` — нет непрерывного участка > 100 мс |
| Ф5 | `RetryPathsTest` | Проблемный путь повторяется через N прогонов при сдвинутом токене |
| Ф5 | `MimirSyncWorkerForegroundTest` (Android unit, `WorkManagerTestInitHelper`) | `doWork()` вызывает `setForeground` с типом `dataSync` до первого сетевого вызова; `onStopped` сохраняет индекс и возвращает `retry` |
| Ф5 | `SyncNotificationThrottleTest` | 1 000 событий прогресса за 10 с → не больше 5 обновлений уведомления |
| Ф6 | `SyncEngineIoBudgetTest`: `idle run after engine restart uses change feed only` (нужен `CountingRemoteStorage` с `ChangeFeedStorage`, N-13) | Новый движок с тем же store и sidecar: `listAll == 0`, `getChanges == 1`, `read/write == 0`; изменение папки → `listAll == 1` |

Реальный лимит Drive в CI не проверяется. Соответствие пейсера реальному Drive проверяется ручной процедурой Ф0.

---

## 8. Риски

| Риск | Мера |
|---|---|
| Пейсер удлиняет прогон на Android | FGS `dataSync` на всё время прогона (Ф5-11); персистентная resumable-сессия и пакетное сохранение индекса на случай лимита 6 ч |
| FGS на каждом прогоне раздражает уведомлениями при частых мелких синхронизациях | Канал низкой важности без звука; уведомление снимается сразу по завершении; при жалобах — порог по размеру плана отдельным решением |
| Google Play требует обоснование `FOREGROUND_SERVICE_DATA_SYNC` | Описание в листинге и форме декларации: пользовательская синхронизация файлов; тип `dataSync` соответствует назначению |
| Канонизация S-0 меняет видимый путь у существующих пользователей с дубликатами | Union детей — файлы только появляются; предупреждение `RemoteAnomaly`; ни одного удаления по результату канонизации в первом прогоне после обновления (флаг миграции в индексе) |
| `peekChanges` пропускает изменения из-за эхо-фильтра | Фильтр сравнивает только `md5Checksum` собственных записей; движок всё равно читает полную ленту по своему токену |
| Повтор `PATCH` содержимого после сбоя перезаписывает более новую чужую версию | Существующий риск (ревью E-3), не ухудшается; условная запись — открытый вопрос §10 |
| Квота проекта, общая для всех установок | `ReadQuotaLimiter` с консервативным дефолтом; метрика `rateLimitExceeded` (проект) отдельно от `userRateLimitExceeded` |
| `NeedsConfirmation` блокирует headless-демон | Состояние видно в статусе и в API; подтверждение — через web-ui/desktop/`POST /sync/confirm-deletions` |
| Регрессия совместимости с rclone crypt (Move, `contentDigest`, M-4) | Векторы rclone, ручной `rclone cryptcheck` на тестовом корне перед релизом |

---

## 9. Решения пользователя (приняты 2026-11-15)

| # | Вопрос | Решение | Где в спеке |
|---|---|---|---|
| 1 | Цель первичной заливки | ≤ 50 мин без обрывов, надёжность важнее скорости; пейсер стартует с 2.5 write/с | §2, Ф4 |
| 2 | Существующие дубликаты папок | Объединять только при чтении, в Drive не переносить, показывать предупреждение | Ф1-1 |
| 3 | Массовое локальное удаление | Корзина `.mimir/trash` (Obsidian — `.trash`) на 30 дней + подтверждение при `DeleteLocal > max(50, 10% индекса)` | Ф1-5 |
| 4 | Android foreground service | **Всегда при синхронизации:** каждый прогон идёт с уведомлением FGS `dataSync`, вне прогона сервиса нет | Ф5-11 |
| 5 | Квота проекта | Лимит чтения 150 000 ед./мин на клиента, заявку на повышение не подавать | Ф4-3 |
| 6 | Канарейка | `stat` канарейки (1 запрос) при известном хэше, полная проверка при расхождении | Ф5-10 |
| 7 | Move | Включить в эту спеку | Ф5-2 |
| 8 | Хранилище карты id | Sidecar адаптера `drive-cache.json` в `:libs:drive` | Ф6 |
| 9 | Чужой `customClientId` в Obsidian | Предупреждение в настройках плагина; защита от пустого облака остаётся на `SyncAbortedException` | Ф1 (UX) |

---

## 10. Открытые вопросы (закрываются Ф0 и экспериментом на тестовом аккаунте)

- **Q1.** Устойчивая скорость `create` для личного Gmail — 2 или 3 write/с?
- **Q2.** Шлёт ли `changes.list` события для потомков при перемещении, переименовании или удалении папки? До ответа любое изменение папки → `listAll`.
- **Q3.** Считаются ли batch-создания папок в лимит записи поштучно?
- **Q4.** Есть ли штраф за параллельные `create` в одного родителя (H3)? Если да — чередовать родителей в очереди `Upload`.
- **Q5.** Считаются ли `PUT` resumable-чанков записями (E-6)?
- **Q6.** Условная запись для `PATCH` (защита от слепой перезаписи чужой версии, E-3): `files.get` перед `PATCH` с проверкой `md5Checksum` против индекса стоит +1 запрос (5 ед.), но не тратит лимит записи. Оценить по Ф0.
- **Q7.** RAM-кэш токенов при нескольких процессах с одним `tokens.json` (desktop со встроенным демоном + отдельный демон): нужна ли инвалидация по mtime?

---

## 11. Инварианты Mimir

**Платформы.**
- Вся логика синхронизации, пейсер, барьер, лимитёры и метрики живут в `commonMain` (`:libs:core`, `:libs:drive`). Платформенные части:
  - `Sha256`/MD5 — через `expect/actual`: JDK на JVM/Android, чистый Kotlin на JS/Wasm;
  - корзина ФС — `FileSystemLocalVault` (JVM/Android) и `vault.trash` (Obsidian);
  - настройки — composition root.
- Linux, Windows и macOS получают изменения через общий JVM-демон.
- Docker настраивается только env: `MIMIR_SYNC_PARALLELISM`, `MIMIR_SYNC_READ_PARALLELISM`, `MIMIR_SYNC_WRITE_RATE`, `MIMIR_SYNC_TRACE`.
- Android получает отдельный выигрыш от FGS `dataSync` на время прогона, персистентной resumable-сессии, QW-6, канарейки `stat` и DS-1. Исправление `EncryptedSecretStore` — корректность входа. FGS проверяется на устройстве с Android 14, 15 и 16: запуск из фона через `WorkManager`, поведение без `POST_NOTIFICATIONS`, лимит 6 ч.
- Obsidian и расширение: E-1 через `peekChanges`, N-6, бюджет главного потока 100 мс, реальный счётчик прогресса.
- Ручная проверка — по `mimir-build-verify`: Arch, VM `win11`, Android-устройство. Ни одна платформа на момент спеки руками не проверялась.

**Дизайн.**
- **Порты и адаптеры:** новые возможности (`ensureDirectories`, `move`, `contentDigest`, `read(range)`, `peekChanges`, `isSnapshotWarm`) — опциональные методы порта с дефолтом и флаги `StorageCapabilities`. В core нет `is GoogleDriveStorage`.
- **Декоратор и компонент:** метрики, `RetryPolicy`, `DriveRateGate`, `WritePacer`, `ReadQuotaLimiter` встраиваются в `DriveHttpClient`. Эталон — `RetryPolicy`.
- **Стратегия:** раздельные лимиты чтения и записи — параметры `DefaultSyncEngine`.
- **План → исполнение:** `Move`, `NeedsConfirmation` и `retryPaths` встраиваются в `SyncPlanBuilder`/`ActionExecutor`, а не в обход плана.
- **Состояние адаптера:** авторитативность кэша, пул `generateIds`, sidecar `drive-cache.json` принадлежат `:libs:drive`. Core о `fileId` не знает.
- **Владение лентой:** кэш путей мутирует один владелец (Ruling E-1).
- **Тестовые двойники:** `CountingRemoteStorage` + `ChangeFeedStorage` и фейк с одноимёнными узлами — в `dev.mimir.core.testing`.
- **Документация:** скиллы `mimir-sync-io` и `mimir-design-patterns` описывают несуществующий `Sha256Jvm`. Исправить вместе с M-4.

**IO.**
- Бюджеты — §6, тесты — §7.
- Записи первичной заливки — `N + F`, ≤ 3 write/с на аккаунт.
- Холостой прогон после Ф6 — 1 запрос и 0 перезаписей индекса.
- Переименование — 1 запись на файл.
- Слияние — 32 Б на файл вместо полного скачивания.
- Чтение ограничено квотой единиц/мин с учётом общей квоты проекта.
- Потоки — `Source`/`Sink`, без `readByteArray()` на файлах vault.
- Блокирующая работа идёт на внедрённом диспетчере.
- Отмена кооперативная.
- Бюджет-тесты параметризованы по N = 100 и N = 10 000.

**UX.**
- Временный rate limit или разрыв соединения — не `Offline`, а «Google Drive ограничил скорость — продолжаем».
- ETA — по файлам и фактическому write/с.
- Первая заливка большого vault сопровождается текстом об ожидаемом времени.
- Дневной лимит — понятное состояние `Paused`.
- Дубликаты папок и файлов — предупреждение с путём и конфликт-копия, без тихого удаления.
- Массовое локальное удаление — только после подтверждения; удалённое попадает в корзину.
- Счётчик Obsidian показывает реальное число.
- Блокировки интерфейса Obsidian дольше 100 мс недопустимы.
- Новые тексты — через `SyncTexts`, токены темы — через `MimirTokens`, визуальная проверка — по `mimir-ui-test`.

---

## 12. Критерии приёмки

1. Все тесты §7 зелёные. Проходят `:libs:core:allTests`, `:libs:drive:allTests`, `:libs:runtime:allTests`, `:apps:daemon:test`, `:apps:obsidian-plugin:jsTest`, `:apps:browser-extension:jsTest` и `mise run build` без Android SDK.
2. Ручная процедура Ф0 на тестовом аккаунте (≥ 2 000 файлов) после Ф4:
   - устойчивые 2–3 write/с;
   - 0 переходов в `Offline` от временных ошибок;
   - число запросов `list-q` на новые файлы = 0.
3. Сценарий E-1 на демоне: файл удалён на втором устройстве и исчезает локально (в корзину) в ближайшем прогоне без рестарта.
4. Сценарий S-0: искусственно созданный дубликат папки в тестовом корне не приводит ни к одному локальному удалению.
5. `rclone cryptcheck` на тестовом корне после Move, загрузок и слияния — без расхождений.
6. В Obsidian (desktop) первая синхронизация 2 000 файлов не даёт предупреждений о длинных задачах (> 100 мс) в профилировщике.
7. Android: первичная заливка ≥ 2 000 файлов при выключенном экране идёт с уведомлением FGS без обрывов и без `blocked=APP_BACKGROUND` в `dumpsys netpolicy`; после прогона уведомление снято.
