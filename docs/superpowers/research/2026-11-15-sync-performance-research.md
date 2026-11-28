# Исследование производительности синхронизации Mimir

**Дата:** 2026-11-15
**Вход:** `docs/superpowers/reports/2026-11-15-sync-performance-deep-review.md` (далее — «отчёт»), инцидент: первичная заливка 5 331 файла, `parallelism = 4`, ~241 файл за 181 с (1.33 файла/с, ~67 мин на vault).
**Метод:** чтение кода на `main` (2a1641b + рабочее дерево), официальная документация Google Drive API и Workspace, документация rclone, JVM-микрозамер (временный тест, удалён).

---

## 1. Резюме

1. **Главная поправка к отчёту: потолок задаёт лимит записи Drive, а не HTTP/1.1, GC или индекс.** Google требует не превышать **~3 устойчивых write/insert-запроса в секунду на аккаунт**, и этот лимит не повышается ([Workspace: large migration best practices](https://knowledge.workspace.google.com/admin/getting-started/google-drive-large-migration-best-practices?hl=en)). rclone на практике выходит на «about 2 files per second» ([rclone Drive](https://rclone.org/drive/)). Первичная заливка — это `N + F` записей (5 331 файл + F папок). Отсюда **нижний предел ≈ 30–32 мин при 3 write/с и ≈ 45–48 мин при 2 write/с** (F ≈ 300–500). Сейчас заливка идёт 67 мин, то есть достижимо ускорение **в ~1.4–2.2 раза**, но никак не в 10–20. Оценки отчёта «4–8 мин» и «3–6 мин» требуют 15–30 записей в секунду и **недостижимы** на одном аккаунте.
2. **Подтверждено и стоит делать первым:**
   - лишний `GET files?q=` на каждый новый файл в `DriveUploader.upload`: он стоит 100 квотных единиц против 50 у `files.create`;
   - `folderCreationMutex` берётся до проверки кэша, и после пустого `listAll` перед созданием каждой папки делается бесполезный `queryFolderInFolder`;
   - бюджет повторов `RetryPolicy` слишком короткий: суммарно 7.5–15 с, после чего `RemoteUnavailableException` переводит **весь прогон** в `Offline`;
   - `hasListedAllInSession` заставляет делать полный `listAll` после каждого рестарта.
3. **Подтверждено, но вклад во время пренебрежим (замерено):**
   - O(N²) в `SyncIndex.withRecord` — 110 мс на все 5 331 записи;
   - `SyncIndexJson.encode` — 7 мс на 2.7 МБ;
   - CPU шифрования и хэша — 53 мкс на заметку 8 КиБ;
   - `decryptName` — 12 мкс на вызов, около 0.25 с на `listAll`;
   - чтение токена на JVM.

   Их стоит исправлять ради GC, износа флеш-памяти и Android, но не ради 67 минут.
4. **Опровергнуто или переоценено:**
   - HTTP/2 как источник выигрыша: при 4–6 запросах в полёте keep-alive HTTP/1.1 достаточен;
   - повышение `parallelism` до 8–16: при задержке `files.create` ~1–1.5 с четырёх воркеров уже хватает на 3 write/с, остальное превращается в 403/429;
   - «случайный порядок из `Set`»: на деле порядок — отсортированный DFS локального обхода;
   - `resolveRootFolderId` в `fetchRemoteSnapshot` не тратит запрос — корень уже закэширован канарейкой;
   - Scrypt не выполняется на каждую пересборку движка — только в `initialize/unlock`.
5. **Новое, что отчёт пропустил:**
   - (а) **риск потери данных при дубликатах папок.** `listAll`/`list`/`walkFolders` оставляют одну папку из одноимённых, содержимое остальных «исчезает». Для проиндексированных файлов это даёт `DeleteLocal`, и проверка `stat` смотрит в ту же «победившую» папку. Дубликат возникает при одновременном создании папки двумя устройствами или при повторе `POST` после 5xx;
   - (б) повтор `POST` создания файла или папки не идемпотентен. Лечится через `files.generateIds` с проверкой 409;
   - (в) сетевой `IOException` не повторяется вообще: один сброс сокета обрывает прогон;
   - (г) Obsidian-плагин и расширение зовут `getChanges` с холодным кэшем путей. Удаления молча отбрасываются через `CryptException → null`, лента выглядит пустой, и удалённое удаление не применяется. Плагин к тому же берёт токен **после** `syncNow`, теряя изменения, пришедшие во время прогона;
   - (д) `Reconcile` при первом слиянии двух устройств скачивает **весь** vault ради хэша. Сравнение по nonce + MD5 шифротекста (как `rclone cryptcheck`) обходится 32 байтами на файл;
   - (е) повторы чтения и записи делят один пул и один `parallelism`. Скачивание не ограничено лимитом записи, ему можно давать больше параллелизма;
   - (ж) на Android `RefreshingTokenSource` через `SecretStoreTokenStorage` на **каждый** HTTP-запрос делает Keystore IPC (`KeyStore.load` + AES-GCM) под мьютексом;
   - (з) `EchoFilter.mark` — O(M) копирование карты в CAS-цикле на каждую запись при скачивании;
   - (и) `OVERFLOW` в `NioWatchServiceVaultWatcher` не вызывает пересканирование.

---

## 2. Верификация утверждений отчёта

Обозначения: **П** — подтверждено, **О** — опровергнуто, **Ч** — частично. Цитаты ≤5 строк, ссылки — актуальные `path:line`.

### 2.1. Сеть и Drive-адаптер

| # | Утверждение отчёта | Вердикт | Актуальная ссылка и цитата | Комментарий |
|---|---|---|---|---|
| A1 | `DriveUploader.upload` безусловно зовёт `resolvePath(path)`, и для нового файла это живой `GET files?q=` | **П** | `libs/drive/src/commonMain/kotlin/dev/mimir/drive/upload/DriveUploader.kt:60-61` — `val parentFolderId = pathResolver.resolveOrCreateFolderPath(...)` / `val existingFile = pathResolver.resolvePath(path)`; `DrivePathResolver.kt:113-119` — `cache.fileAt(path)?.let { return it }` … `queryFileInFolder(parentFolderId, segments.last())` | Кэш не знает, что снимок после `listAll` авторитативен. Каждый промах — `files.list` с `q` (100 квотных единиц, [limits](https://developers.google.com/workspace/drive/api/guides/limits)), около 0.3–0.6 с. Проверка к тому же не атомарна с созданием (TOCTOU) и от гонки двух устройств не защищает — пропуск после свежего `listAll` риска не добавляет |
| A2 | `folderCreationMutex` захватывается до проверки кэша | **П** | `DrivePathResolver.kt:132-133` — `if (!createIfMissing) return walkFolders(dir, createIfMissing = false)` / `return folderCreationMutex.withLock { walkFolders(dir, createIfMissing = true) }` | Когда все папки в кэше, мьютекс держится микросекунды. Вред — во время создания папки: `queryFolderInFolder` + `createFolder` (`:148-151`), ~1–1.5 с, все воркеры стоят. После пустого `listAll` запрос `queryFolderInFolder` заведомо пуст — лишний `files.list` на каждую папку (пропущено в отчёте) |
| A3 | `2N + 2F + 3` запросов на первичную заливку | **Ч** | Канарейка: `Canary.kt:29` → `CanaryVerifier.kt:56-68` (`stat` + `read`/`write`) | Ближе к `2N + 2F + 6`: корень (1) + канарейка (2) + `startPageToken` (1) + `listAll` (1) + опрос планировщика `getChanges` каждые 30 с. Порядок верный |
| A4 | `resolveRootFolderId()` — отдельный GET в `fetchRemoteSnapshot` | **О** | `DrivePathResolver.kt:35-43` (кэш `rootId`) | Корень уже разрешён канарейкой в той же сборке (`EngineAssembler.kt:43`) |
| A5 | HTTP/1.1 (CIO) без мультиплексирования объясняет медленность | **Ч / переоценено** | `apps/daemon/src/main/kotlin/dev/mimir/daemon/Main.kt:44-46` — `HttpClient(ClientCIO) {`; `apps/android/.../AndroidRuntimeFactory.kt:45-49` — `HttpClient(CIO) {` | CIO действительно HTTP/1.1. Но при 4 запросах в полёте пул keep-alive держит 4 соединения, TLS-рукопожатие одно на соединение. HTTP/2 сэкономит единицы RTT на старте — потолок 3 write/с он не снимает |
| A6 | Таймауты: `requestTimeout = INFINITE` для метаданных | **П** | `DriveHttpClient.kt:39-45` — `requestTimeoutMillis = HttpTimeoutConfig.INFINITE_TIMEOUT_MS`; `:167-168` | Зависшее соединение ждёт `socketTimeout` 30 с. Влияет на хвосты, не на среднее |
| A7 | `head.readByteArray()` копирует до 5 МиБ | **П** | `DriveUploader.kt:66` — `val bytes = head.readByteArray()` | Для заметок КиБ это пренебрежимо. Важно для RAM при 5 МиБ × `parallelism` на Android |
| A8 | `chunkSize = 1 MiB` для resumable, `copyOfRange` на хвосте | **П** | `DriveUploader.kt:37` — `private val chunkSize: Int = 1024 * 1024,`; `:188` — `chunk.copyOfRange(from, chunkLen)` | 100 МБ дают 100 последовательных `PUT`. Для vault с крупными вложениями выигрыш реален (8 МиБ на desktop) |
| A9 | `DriveDownloader.streamScope` не отменяется | **П** | `DriveDownloader.kt:29` — `private val streamScope = CoroutineScope(SupervisorJob() + Dispatchers.Default)` | Утечка `Job` на каждую пересборку (`CloudStorageFactory.kt:15-18` создаёт новый `GoogleDriveStorage`). На скорость не влияет |
| A10 | Obsidian: `downloadChunkBytes = 8 MiB`, тело материализуется целиком | **П** | `apps/obsidian-plugin/.../sync/SyncAssembler.kt:42` — `GoogleDriveStorage(c, DrivePathResolver(c, root), downloadChunkBytes = 8L * 1024 * 1024)` | Ограничение `requestUrl` Obsidian; оставить |
| A11 | Нет общего координатора 429; при длительном лимите `RemoteUnavailableException` роняет прогон в `Offline` | **П (усилено)** | `DriveHttpClient.kt:101-107` — `if (attempt >= retryPolicy.maxAttempts) { throw RemoteUnavailableException(failure) }`; `RetryPolicy.kt:24-26` — `maxAttempts = 5, baseDelay = 1.seconds, maxDelay = 32.seconds`; `DefaultSyncEngine.kt:75` — `is RemoteUnavailableException -> SyncStatus.Offline` | Отчёт пишет «1s..32s», но при `maxAttempts = 5` паузы — 1, 2, 4, 8 с ×[0.5..1], **в сумме 7.5–15 с**, до 32 с дело не доходит. Google советует усечённый backoff с потолком 32–64 с и продолжением попыток ([limits](https://developers.google.com/workspace/drive/api/guides/limits)) |
| A12 | `RefreshingTokenSource.token()` → `storage.load()` на каждый запрос | **П** | `AccessTokenSource.kt:28-29` — `override suspend fun token(): String = mutex.withLock {` / `val tokens = storage.load()` | JVM: `FileTokenStorage.kt:16-19` — `Files.readString` + JSON, ~десятки мкс, вклад ≈ 0. **Android** (fallback на Desktop-клиент): `SecretStoreTokenStorage.kt:12-13` → `EncryptedSecretStore.get` → `AndroidKeystoreSecretStore.kt:19-25,27-28` — `KeyStore.getInstance(PROVIDER).apply { load(null) }` + `getKey` + AES-GCM в keystore2 (IPC) на каждый запрос под мьютексом. GIS-путь (`GisTokenSource.kt:22-29`) кэширует |
| A13 | `DrivePathCache` — один `Mutex` | **П / пренебрежимо** | `DrivePathCache.kt:9,25-29` | Операции в памяти, микросекунды |
| A14 | Нет предсоздания дерева папок; порядок «вперемешку из `Set`» | **Ч** | `SyncPlanBuilder.kt:35-37` — `(localMap.keys + remoteMap.keys + index.records.keys)…toSet()`; `FileSystemLocalVault.kt:114` — `SystemFileSystem.list(dir).sortedBy { it.name }` | `LinkedHashSet` сохраняет отсортированный DFS. Файлы одной папки идут подряд, и все 4 воркера одновременно упираются в одну новую папку, а затем пишут в одного родителя |

### 2.2. Движок, индекс, лента изменений

| # | Утверждение | Вердикт | Ссылка и цитата | Комментарий |
|---|---|---|---|---|
| B1 | `hasListedAllInSession` в RAM, сохранённый `remoteChangeToken` игнорируется после рестарта | **П** | `DefaultSyncEngine.kt:63` — `private var hasListedAllInSession = false`; `:143-149` — `if ( hasListedAllInSession && remoteStorage is ChangeFeedStorage && … token != null && index.records.isNotEmpty() )` | Флаг — сознательная защита: без тёплого `DrivePathCache` лента ненадёжна (B2). Снимать его можно только вместе с персистентной картой id→путь (DS-1) |
| B2 | При холодном кэше удаления из `getChanges` теряются: `RemotePath(fileId)` → `CryptException` → `null` | **П (в движке сейчас недостижимо, в JS-клиентах — да)** | `GoogleDriveStorage.kt:77-81` — `pathResolver.resolvePathById(change.fileId) ?: pathResolver.invalidateById(change.fileId) ?: RemotePath(change.fileId)`; `EncryptedRemoteStorage.kt:33-34` — `} catch (_: CryptException) { null }` | Движок идёт в ленту только после `listAll` в этой же сессии, кэш тёплый. **Уязвимы** `PluginSyncController.kt:259-279` и `ExtensionVaultCache.kt:75-86`: после перезагрузки плагина или расширения лента из одних удалений возвращает пустой список, прогон пропускается, удаление не применяется до следующего «настоящего» изменения |
| B3 | Для изменённых файлов при холодном кэше — живые `GET files/{parentId}` вверх по дереву | **П** | `DrivePathResolver.kt:75-79` — `cache.pathOf(parentId) ?: run { val parent = fetchFileById(parentId) ?: return null …` | Плюс новый дефект: `GoogleDriveStorage.kt:84` — `?: RemotePath(file.name)`. Файл вне корня vault (`drive.file` видит **все** файлы приложения, например старый `rootFolder`) попадает в корень vault под своим именем |
| B4 | Перемещение или переименование папки в ленте не обновляет пути детей | **П** | `DefaultSyncEngine.kt:164-169` — `if (change.isDeleted || entry == null) {…} else if (!entry.isDirectory) { remoteMap[key] = entry }` | Расхождение длится до следующего `listAll`; данные при этом не теряются (новый путь даст Download, старый — `DeleteLocal` после `stat`). Поведение Drive (изменение приходит только для папки) в документации прямо не описано ([changes guide](https://developers.google.com/workspace/drive/api/guides/manage-changes)) — открытый вопрос Q2 |
| B5 | `SyncScheduler.changeToken` при старте `null`, лишние `getLatestChangeToken()` и `triggerSync()` | **Ч** | `SyncScheduler.kt:200-206` | `triggerSync()` на первом тике и есть стартовый прогон. Лишний ровно 1 запрос `startPageToken` (движок берёт свой, `DefaultSyncEngine.kt:173-175`) |
| B6 | При `hasProblems` токен не обновляется весь прогон | **П** | `DefaultSyncEngine.kt:119-121` — `val hasProblems = …problems?.isNotEmpty() == true` / `if (!hasProblems && nextChangeToken != null && …)` | Одна «вечная» проблема (заблокированный файл на Windows, недопустимое имя) замораживает токен. Лента растёт с каждым прогоном (в том числе эхо собственных загрузок) |
| B7 | O(N²) в `SyncIndex.withRecord` | **П / пренебрежимо** | `SyncIndex.kt:26-27` — `copy(records = records + (record.relativePath to record))`; `ActionExecutor.kt:36-37` | **Замер:** 5 331 последовательных `withRecord` = **110 мс** суммарно (JVM 27). Мусор ~14 M ссылок — заметно для GC на Android, не для времени |
| B8 | `store.save` каждые 100 изменений под `IndexUpdater.mutex` | **П / пренебрежимо по времени** | `IndexUpdater.kt:30-34` — `index = transform(index)` / `unsaved++` / `if (unsaved >= saveEvery) saveLocked()`; `JsonSyncStateStore.kt:28-30` | **Замер:** `encode` 5 331 записей = **6.8 мс**, 2.68 МБ. `fsync` нет (`AtomicFiles.kt:10-29`). 54 сохранения ≈ 0.4 с CPU и **~145 МБ записи на диск** за заливку — износ флеш-памяти, но не 67 минут |
| B9 | Перезапись `index.json` при смене токена в холостом прогоне | **П** | `DefaultSyncEngine.kt:120-121` + `:130` (`index.flush()`) | После рестарта токен почти всегда новый (`tokenBeforeList`), значит 2.7 МБ на каждый холостой прогон |
| B10 | Полный скан ФС каждый прогон, 3–4 `stat` на файл | **Ч** | `FileSystemLocalVault.kt:117,121,133` — `isSymbolicLink(child)`, `metadataOrNull(child)`, `lastModifiedMillis(file)` | Три системных вызова, не 3–4. Desktop: ~100–200 мс на 5 331 файл. Android FUSE `/sdcard`: секунды |
| B11 | Последовательный `localHash` в `buildPlan` | **П** | `SyncPlanBuilder.kt:41-56`, `:90`, `:104`, `:122` | Важно только при массовой смене mtime (git checkout, восстановление из архива) |
| B12 | `takeLast(200)` на каждый файл | **П / пренебрежимо** | `DefaultSyncEngine.kt:266-268` | Плюс `counted.subList(...).toList()` на каждое действие (`:242`) — тоже копия ≤ `UPCOMING_LIMIT` |
| B13 | Scrypt при `EngineAssembler.assemble` | **О** | `MimirRuntime.kt:128` — `passwordProvider()?.takeIf { it.isNotEmpty() }?.let { cipher = cipherFactory(it) }`; `RcloneCipher.kt:117-131` | Scrypt выполняется в `initialize`/`unlock`, `rebuild()` использует готовый `cipher`. На Android — один раз на холодный старт процесса |

### 2.3. Криптография

| # | Утверждение | Вердикт | Ссылка и цитата | Комментарий |
|---|---|---|---|---|
| C1 | Нет `MessageDigest` на JVM, `Sha256` — чистый Kotlin без `expect/actual` | **П** | `libs/core/src/commonMain/kotlin/dev/mimir/core/crypto/Sha256.kt:3` — `object Sha256 {`; в `libs/core/src` нет `expect` для SHA (есть только `randomNonce`, `isSymbolicLink`, `lastModifiedMillis`) | **Расхождение с документацией:** `mimir-design-patterns` («`Sha256`» в строке `expect/actual`) и `mimir-sync-io` («`Sha256Jvm`») описывают несуществующее. **Замер:** Kotlin SHA-256 — 64 МиБ за 204 мс (~315 МБ/с), JDK `MessageDigest` — 49 мс (~1.3 ГБ/с, **×4.2**) |
| C2 | Аллокации на каждый 64-КиБ блок в `RcloneCipher`/`SecretBox`/`XSalsa20`/`Poly1305` («zero-allocation уже сделан» — неверно) | **П** | `RcloneCipher.kt:167` — `val out = ByteArray(size)`; `:153` — `val out = base.copyOf()`; `XSalsa20.kt:7-11` — `nonce24.copyOfRange(0, 16)`, `ByteArray(length)`, `IntArray(16)`×2; `SecretBox.kt:9-12` — `ByteArray(TAG_SIZE + plain.size)`, `ks.copyOfRange(0, POLY_KEY_SIZE)`; `Poly1305.kt:25,92` | ~200 КБ мусора на 64 КБ данных. **Замер:** шифрование + хэш одного потока — 64 МиБ за 372 мс (~172 МБ/с); 5 331 заметка по 8 КиБ — **282 мс суммарно** (53 мкс на файл). Для времени заливки ≈ 0; для GC на Android и больших вложений — да |
| C3 | `HashingSource` делает лишние копии | **П** | `HashingSource.kt:24-29` — `sink.copyTo(copyBuffer, before, before + read)` / `copyBuffer.readAtMostTo(scratch, …)` / `hasher.update(scratch, 0, n)` | Две копии на чтение; при `Sha256Jvm` с `update(ByteBuffer)` уходят обе |
| C4 | Повторное `decryptName` общих префиксов в `listAll` | **П / мало** | `EncryptedRemoteStorage.kt:43-44`, `:61` — `RemotePath.of(path.segments.map(cipher::decryptName))` | **Замер:** `decryptName` — 12.3 мкс (20 000 вызовов = 246 мс). JVM: ~0.25 с на `listAll`, кэш экономит ~0.15–0.2 с. В JS/Wasm в 5–10 раз медленнее — там смысл есть |
| C5 | `CanaryVerifier.verifyOrInit` без `knownCanaryHash` | **П** | `Canary.kt:29` — `when (val result = CanaryVerifier.verifyOrInit(remote, cipher)) {`; `.canary_hash` читается только в `verifyOfflineCanary` (`:42-49`) | 2 запроса (`stat` = `files.list q`, `read` = `get alt=media`, 200 единиц) + разрешение корня, на каждую сборку движка: рестарт, `unlock`, вход, каждый холодный `WorkManager` |

### 2.4. Точки входа

| # | Утверждение | Вердикт | Ссылка | Комментарий |
|---|---|---|---|---|
| D1 | `NioWatchServiceVaultWatcher` игнорирует `OVERFLOW` | **П** | `NioWatchServiceVaultWatcher.kt:114` — `if (kind == OVERFLOW) continue` | Нужно отдавать событие «полный рескан» |
| D2 | Obsidian: `getLatestChangeToken()` после каждого `syncNow()` | **П (+ гонка)** | `PluginSyncController.kt:291-294` — `engine.syncNow()` … `secrets.saveChangeToken(feed.getLatestChangeToken())` | Токен, взятый **после** прогона, перескакивает удалённые изменения, пришедшие во время прогона: следующий таймерный тик увидит пустую ленту (`:269`) |
| D3 | Расширение: при любом изменении `NeedsFullList` | **П** | `ExtensionVaultCache.kt:81-85` — `if (result.changes.isEmpty()) {…Unchanged…} else { IncrementalSyncCheck.NeedsFullList(result.nextToken) }` | Плюс B2: только удаление при холодном кэше даёт `Unchanged`, и удалённая заметка остаётся в дереве |
| D4 | Android: холодный старт воркера = Scrypt + канарейка + `listAll` | **П** | `MimirWorkerFactory.kt:32-37` — `if (!rt.isReady) { rt.initialize() }` / `rt.syncOnce()` | Каждое окно `WorkManager` начинается с ~10 запросов и Scrypt. При потолке ~2–3 файла/с за окно ~10 мин уходит 1 200–1 800 файлов |

### 2.5. Оценки отчёта (§5, сводная таблица)

| Оценка отчёта | Вердикт | Почему |
|---|---|---|
| QW-1 «−50% запросов, ~2× ускорение» | **Ч** | Запросов действительно −50%. Время снизится на RTT поиска (~0.3–0.6 с из ~3 с на файл), то есть на ~15–25%, а дальше упрётся в 3 write/с |
| «После QW: 18–25 мин» | **Ч / оптимистично** | Реально ~35–45 мин; ниже 30 мин мешает лимит записи |
| «+M: 4–8 мин», «+DS: 3–6 мин» | **О** | Требует 15–30 write/с. Нарушает лимит Google (3 write/с устойчиво, не повышается) |
| M-1 HTTP/2 → `parallelism` 8–12 | **О** | Закон Литтла: 4 воркера × 1/(1.0–1.5 с) ≈ 2.7–4 create/с — уже потолок. Больший параллелизм даёт `403 userRateLimitExceeded`/`429` |
| QW-3 «устранение 14.2 M копий / GC» | **Ч** | Верно по счёту, но 110 мс суммарно |
| QW-6 «10 000+ чтений `tokens.json`» | **Ч** | Верно для JVM, но ≈ 0 по времени. Значимо только для Android Keystore |

---

## 3. Ограничения Google Drive API

| Ограничение | Значение | Источник | Следствие для Mimir |
|---|---|---|---|
| Квота на проект | 1 000 000 квотных единиц/мин | [Usage limits](https://developers.google.com/workspace/drive/api/guides/limits) | Не ограничивает |
| Квота на пользователя (в проекте) | 325 000 единиц/мин | там же | Не ограничивает: сейчас 150 единиц на файл → ≤2 166 файлов/мин; без поиска 50 → ≤6 500 файлов/мин |
| Стоимость методов | create/update/delete/patch — **50**; `files.list`, `changes.list` — **100**; `files.get` без `alt=media` — 5, с `alt=media` — **200**; `generateIds` — 5 | там же | Поиск `GET files?q=` дороже создания вдвое. Скачивание в 4 раза дороже записи по квоте, но **не** под лимитом записи |
| **Устойчивая скорость записи** | **«avoid exceeding 3 requests per second of sustained write or insert requests, per account… can't be increased»** | [Workspace: Drive large migration best practices](https://knowledge.workspace.google.com/admin/getting-started/google-drive-large-migration-best-practices?hl=en) | Главный потолок первичной заливки: файлы **и папки** — записи. Лимит общий для всех устройств одного аккаунта |
| Эмпирика rclone | «limited to transferring about 2 files per second only»; по умолчанию pacer 100 мс / burst 100 | [rclone Drive](https://rclone.org/drive/) | Независимое подтверждение порядка 2–3 файла/с |
| Ошибки лимита | `403 userRateLimitExceeded` / `rateLimitExceeded`; бэкенд также отдаёт `429` | [Usage limits](https://developers.google.com/workspace/drive/api/guides/limits) | `RetryPolicy` эти коды распознаёт, но сдаётся через 7.5–15 с |
| Backoff | `min(2^n + rand_ms, max)`, max **32–64 с**, после потолка продолжать попытки | там же | Нужен долгий и общий для клиента backoff |
| Загрузка в день | 750 ГБ/пользователь | там же | Не ограничивает |
| Batch | ≤100 вызовов; **медиа (upload/download) в batch не поддерживается**; n вызовов = n по квоте | [Performance tips](https://developers.google.com/workspace/drive/api/guides/performance) | Batch годится только для **создания папок** и `trash`. Лимит записи он не обходит: экономит RTT и соединения, но не write/с |
| gzip | Нужны `Accept-Encoding: gzip` **и** `gzip` в `User-Agent` | там же | В проекте нет (`ContentEncoding` не установлен). `listAll` ~2 МБ JSON → ~0.5 МБ; полезно на мобильных сетях |
| `fields=` | Частичный ответ | там же | Есть везде, кроме `createFolder` (`DrivePathResolver.kt:198-203`) и `startPageToken` — ответы и так малы |
| `files.generateIds` | id для `create`/`copy`; `space=drive`, `type=files` | [generateIds](https://developers.google.com/workspace/drive/api/reference/rest/v3/files/generateIds) | Повтор `create` с тем же id → `409 fileIdInUse`, а не дубликат. В официальной reference не описано; подтверждено практикой ([kiprosh](https://blog.kiprosh.com/google-drive-file-upload-pre-generated-file-id-for-uploads/), [duckdb-gdrive PR #39](https://github.com/DataZooDE/duckdb-gdrive/pull/39)). Принимать 409 как успех только после неоднозначной первой попытки и проверить `files.get(id)` |
| `changes.list` | `pageSize` ≤1000; `includeRemoved` — «include changes indicating that items have been removed»; `restrictToMyDrive`; `spaces=drive,appDataFolder` | [changes.list](https://developers.google.com/workspace/drive/api/reference/rest/v3/changes/list) | Используется корректно (`GoogleDriveStorage.kt:62-66`). Семантика перемещения папок не документирована (Q2) |
| HTTP/2 | Ktor CIO — только HTTP/1.x; OkHttp (JVM/Android) и Java HttpClient (JVM) умеют h2 | Документация Ktor engines | Выигрыш — меньше соединений и рукопожатий, но не write/с. Низкий приоритет |
| Scope `drive.file` | Видны только файлы, созданные приложением; `files.list` без фильтра по родителю отдаёт и файлы старых корней | Поведение scope | Важно для B3 (fallback `RemotePath(file.name)`) |

**Реалистичный нижний предел первичной заливки 5 331 файла.** Допущения: F ≈ 300–500 папок, средний файл ≤ 5 МиБ (multipart), один аккаунт, канал ≥ 20 Мбит/с.

| Режим | Записей | При 3 write/с | При 2 write/с |
|---|---|---|---|
| Как сейчас (поиск не тратит лимит записи, но удлиняет цикл) | 5 331 + F | — (сейчас 67 мин, latency-bound) | — |
| Без поиска, папки заранее, write-pacer | 5 631–5 831 | **31–32 мин** | **47–49 мин** |
| Плюс batch-создание папок (если batch-записи считаются как n записей — да) | то же | ≈ то же; экономия только RTT на F папок | — |

Вывод: **цель — 30–40 мин, ~2 файла/с устойчиво**, без обрывов в `Offline`. Оценки 3–8 мин недостижимы без смены модели хранения (упаковка мелких файлов в контейнеры), а это ломает совместимость с rclone crypt и в рамки проекта не входит.

---

## 4. Новые находки (не в отчёте)

| ID | Находка | Где (`path:line`) | Влияние |
|---|---|---|---|
| N-1 | **Дубликаты папок прячут файлы и ведут к `DeleteLocal`.** `listAll` хранит одну запись на имя в родителе (`byName[file.name] = file` по максимальному `modifiedTime`), то же в `list` и `queryFolderInFolder`. Файлы в «проигравшей» одноимённой папке не видны; для проиндексированных путей план даёт `DeleteLocal`, а `stat` (`ActionExecutor.kt:157-160` → `resolvePath` → тот же `folderId`) подтверждает отсутствие | `GoogleDriveStorage.kt:142-147`, `:103-107`; `DrivePathResolver.kt:184-186` | **Сохранность данных.** Возникает при: (а) двух устройствах, одновременно создающих новую папку; (б) повторе `POST createFolder` после 5xx, когда первый запрос прошёл (`DrivePathResolver.kt:198-204` под `executeWithRetry`). Оптимизации (предсоздание папок, рост параллелизма) повышают вероятность. Исправить **до** перф-работ: объединять детей одноимённых папок в `listAll`/`walkFolders` и создавать папки по `generateIds` |
| N-2 | Повтор `POST` загрузки (multipart) и `createFolder` при 5xx/429 не идемпотентен — возможен дубликат файла | `DriveUploader.kt:106-112`; `DriveHttpClient.kt:101-107` | Мусор в Drive, расход квоты; для папок — N-1. Лечится `generateIds` + id в `FileMetadata` + обработка 409 |
| N-3 | Сетевые исключения (`IOException`, таймаут) **не повторяются**: сразу `RemoteUnavailableException` → весь прогон в `Offline`, следующая попытка через 30 с с повторным `listAll` (токен в индексе ещё `null`) | `DriveHttpClient.kt:88-94` — `} catch (e: Exception) { throw e.asRemoteUnavailableOrSelf() }` | На 67-минутной заливке каждый сброс TCP — это −30 с, повторный `listAll` (6–7 GET) и потеря файлов в полёте. Повторять идемпотентные запросы (GET, resumable PUT, create с id) 2–3 раза до объявления `Offline` |
| N-4 | `RetryPolicy` в сумме ≤15 с — меньше одного окна квоты (минута). Под устойчивым лимитом записи прогон обрывается | `RetryPolicy.kt:24-26`, `:36-41` | Наиболее вероятный источник «рваной» скорости при росте параллелизма |
| N-5 | Obsidian и расширение: `getChanges` на холодном кэше теряет удаления (B2) и делает GET на каждого предка изменённого файла (B3) | `PluginSyncController.kt:259-279`; `ExtensionVaultCache.kt:75-86`; `GoogleDriveStorage.kt:77-86` | Устаревшее состояние; в плагине до следующей локальной правки |
| N-6 | Плагин берёт токен ленты **после** `syncNow()` — изменения, пришедшие во время прогона, теряются для таймерной проверки | `PluginSyncController.kt:291-294` | Свежесть данных. Брать токен до прогона (как движок, `DefaultSyncEngine.kt:173-175`) |
| N-7 | `GoogleDriveStorage.getChanges`: файл вне корня vault разрешается в `RemotePath(file.name)` (корень vault) | `GoogleDriveStorage.kt:84` — `?: RemotePath(file.name)` | `drive.file` видит файлы старого `rootFolder`. Если имя расшифровывается тем же паролем, это ложный Download в корень. Отбрасывать (`null`) |
| N-8 | `Reconcile` при первом слиянии (оба устройства уже имеют vault, индекса нет) скачивает **каждый** файл целиком ради хэша | `SyncPlanBuilder.kt:70`; `ActionExecutor.kt:114-116` — `val remoteHash = remoteStorage.read(action.remoteEntry.path).sha256Hex()` | Весь vault по сети (мобильный трафик) и 200 единиц на файл. Аналог `rclone cryptcheck`: `Range: bytes=0-31` → nonce, локально зашифровать тем же nonce, MD5 шифротекста сравнить с `md5Checksum` (уже есть в `RemoteEntry.revision`). Трафик ↓ в ~размер файла / 32 Б, запросов столько же |
| N-9 | Один `parallelism` на чтения и записи. Скачивания не подпадают под 3 write/с | `DefaultSyncEngine.kt:224-238` | Свежее устройство (5 331 Download) можно качать с 8–12 потоками, оставив запись на 4 + pacer |
| N-10 | Android: `RefreshingTokenSource` + `SecretStoreTokenStorage` → Keystore IPC на каждый запрос под мьютексом | `AccessTokenSource.kt:28-29`; `AndroidKeystoreSecretStore.kt:19-28` | Миллисекунды на запрос, сериализованно; плюс батарея. RAM-кэш `OAuthTokens` |
| N-11 | `EchoFilter.mark` копирует всю карту (`filterValues` + `plus`) в CAS-цикле на каждую локальную запись | `EchoFilter.kt:14-21` | O(M²) при массовом скачивании, CAS-повторы между 4 воркерами. CPU, не сеть |
| N-12 | Планировщик во время долгого прогона каждые 30 с зовёт `getChanges`, и эхо собственных загрузок ставит `rerunRequested` → сразу после заливки второй прогон (`getChanges` по ~5 331 изменению, ~6 страниц) | `SyncScheduler.kt:208-210`, `:160-163` | Лишние 6–7 запросов и пересчёт плана; безвредно, но заметно в логе. Отфильтровывать изменения, чья `md5`/ревизия совпадает с индексом |
| N-13 | `CountingRemoteStorage` не реализует `ChangeFeedStorage`, и бюджет-тесты движка не могут проверить ветку `getChanges` | `libs/core/.../testing/CountingRemoteStorage.kt:15` | Пробел в тестах для DS-1 |
| N-14 | После пустого `listAll` (первая заливка) `walkFolders` всё равно делает `queryFolderInFolder` перед каждым `createFolder` | `DrivePathResolver.kt:148-151` | +F `files.list` под мьютексом |
| N-15 | Новый `DrivePathResolver` (и кэш) на каждую сборку движка | `CloudStorageFactory.kt:15-18` | `unlock`/вход/смена настроек = холодный кэш = `listAll` |

---

## 5. Модель времени (~3.0 с на файл на воркер)

### 5.1. Разложение

Наблюдение: 4 воркера, 241 файл за 181 с → **3.0 с на файл на воркер**, 1.33 create/с. Плюс F' новых папок за это время (в отсортированном DFS заметки обычно по 5–20 на папку → F' ≈ 15–40).

| Составляющая | Оценка на файл | Основание | Тип |
|---|---|---|---|
| Чтение + SHA-256 + XSalsa20/Poly1305 (8–64 КиБ) | 0.05–0.5 мс | **замер** 53 мкс на 8 КиБ | CPU |
| `token()` (JVM, `tokens.json`) | ~0.05 мс × 2 запроса | чтение файла из кэша страниц + JSON | IO |
| `GET files?q=` (поиск файла) | **0.3–0.6 с** | типичная задержка `files.list` с `q` | RTT + поиск Drive |
| `POST upload multipart` | **0.8–1.5 с** | типичная задержка создания в Drive | RTT + запись Drive |
| Ожидание `folderCreationMutex` | F' × (0.3–0.6 + 0.5–1.0) с всей группой воркеров → **0.15–0.6 с на файл** | 2 запроса на папку, все воркеры стоят | блокировка |
| `IndexUpdater` (`withRecord`, раз в 100 — `save`) | ~0.02 мс + 10–30 мс / 100 | **замер** 110 мс на 5 331, `encode` 7 мс | CPU + IO |
| Прогресс, `StateFlow`, `EchoFilter` | < 0.1 мс | — | CPU |
| Повторы 429/403 | 0 … 1+ с (среднее неизвестно) | `RetryPolicy` 0.5–1 с на первый повтор | квота |
| **Сумма без 429** | **≈ 1.3–2.7 с** | | |

Остаток (0.3–1.7 с до наблюдаемых 3.0 с) объясняют либо паузы 429/403, либо более высокая, чем допущено, задержка создания в Drive при параллельной записи в одного родителя (DFS-порядок, гипотеза H3).

**Доминирует сетевая задержка двух последовательных вызовов Drive на файл (поиск + создание, ~60–75%), затем блокировка папок (~10–20%).** CPU, индекс и токены вместе — <1%. Записей в секунду сейчас 1.33 + F'/181 ≈ 1.5 — **ниже** лимита 3/с, значит прогон **latency-bound, а не quota-bound**. Отсюда:

- Убрать поиск (QW-1) и не держать мьютекс (QW-2) → ~1.0–1.5 с на файл на воркер → 4 воркера ≈ 2.7–4 файла/с → упор в 3 write/с. Дальше нужен **write-pacer** (≤3 write/с, AIMD вниз по 403/429), а не рост параллелизма.
- Ожидаемый итог: **~2–3 файла/с, 30–45 мин** вместо 67.

### 5.2. Гипотезы для проверки на реальном прогоне

| H | Гипотеза | Как опровергнуть |
|---|---|---|
| H1 | Поиск `files?q=` стоит 0.3–0.6 с (p50) | p50/p95 по классу `list-q` |
| H2 | Блокировка папок даёт ≥10% wall time | Суммарное ожидание `folderCreationMutex` / wall time |
| H3 | Параллельные create в одного родителя медленнее, чем в разные папки | p50 `create` в зависимости от числа create в полёте с тем же `parentId` |
| H4 | 403/429 редки при 4 воркерах | Число ответов 403 (с `reason`) и 429 на 1 000 запросов, суммарный sleep в повторах |
| H5 | Обрывы в `Offline` (N-3/N-4) случаются за 67 мин | Счётчик `RemoteUnavailableException` по причинам (сеть / исчерпание повторов) |

### 5.3. Что инструментировать

Паттерн — **декоратор** (`mimir-design-patterns`): Ktor-плагин или обёртка `DriveHttpClient` в `:libs:drive` плюс порт `SyncMetrics` в `:libs:core/api` с no-op по умолчанию. Включается из composition root (`MIMIR_SYNC_TRACE=1`). Без `is GoogleDriveStorage` в core.

1. **На каждый HTTP-запрос** (`DriveHttpClient.executeWithRetry/executeStreaming`): класс операции (`list-q`, `list-all-page`, `changes-page`, `start-token`, `folder-create`, `upload-multipart`, `upload-init`, `upload-chunk`, `get-media`, `get-meta`, `trash`), длительность попытки, статус, `reason` для 403, номер попытки, фактическая пауза перед повтором, `Retry-After`, байты вверх/вниз, число запросов в полёте (gauge).
2. **Мьютексы:** ожидание и удержание `folderCreationMutex`, `IndexUpdater.mutex`, `RefreshingTokenSource.mutex`.
3. **На действие** (`ActionExecutor.execute`): время до первого байта сети, общее, локальное открытие.
4. **Итог прогона** (одна строка в лог демона и в `SyncProgress`): `writes/s`, `requests/s`, p50/p95 по классам, количество 403/429/5xx/IOException, суммарный sleep в повторах, причина завершения.
5. **JSONL-трейс** (опционально): `{t, op, ms, status, attempt, inflight, parent}` для офлайн-анализа H3.

---

## 6. Приоритизированная таблица улучшений

Сортировка — по отношению «выигрыш / риск» (сверху лучшее). «Выигрыш» — для первичной заливки 5 331 файла (Init), холостого прогона после рестарта (Idle-R) и K изменений (Inc). Риск — для сохранности данных.

| ID | Суть | Файлы | Выигрыш | Риск для данных | Сложность | Зависимости |
|---|---|---|---|---|---|---|
| **S-0** (новое, N-1) | Объединять детей одноимённых папок в `listAll`/`list`/`walkFolders` (union), а не прятать «проигравшую» папку; для дубликата папки предупреждать в UX | `GoogleDriveStorage.kt:142-147,103-107`; `DrivePathResolver.kt:184-186` | Не скорость: убирает ложный `DeleteLocal` | **Снижает** риск | M | Нет; делать **первым** — предсоздание папок и рост параллелизма повышают шанс дубликатов |
| **QW-1** | Не искать новый файл: после авторитативного `listAll` в текущем прогоне (флаг в `DrivePathCache`, сбрасывается в `resetPaths`/`clearAll`) и для папки, созданной в этом прогоне, отсутствие в кэше = отсутствие в Drive | `DriveUploader.kt:60-61`; `DrivePathResolver.kt:101-122`; `DrivePathCache.kt` | Init: −N запросов (−5 331 × 100 единиц), −0.3–0.6 с на файл (~15–25% времени) | Низкий: TOCTOU есть и сейчас, а дубликат имени при гонке двух устройств закрывает S-0 | S | S-0 желательно |
| **QW-2 + N-14** | Быстрый путь `walkFolders` без мьютекса при полном попадании в кэш; под мьютексом перепроверка; после авторитативного `listAll` не делать `queryFolderInFolder` | `DrivePathResolver.kt:128-160` | Init: −F `files.list`, воркеры не стоят на чужих папках (~10–20% wall) | Низкий (повторная проверка под мьютексом) | S | — |
| **R-1** (N-3, N-4, M-2) | Устойчивые повторы: (а) долгий усечённый backoff до 64 с с продолжением, без обрыва прогона; (б) общий для `DriveHttpClient` барьер `nextAllowedAt` по 429/403 + **write-pacer** (токен-ведро ~3 write/с, AIMD: ×0.5 по 403/429, +0.1/с при успехе); (в) повтор идемпотентных запросов при `IOException` 2–3 раза | `DriveHttpClient.kt:80-162`; `RetryPolicy.kt`; новый `DriveRateLimiter` в `:libs:drive` | Init: нет обрывов в `Offline`, ровно ~2–3 write/с; основа для параллелизма 6 | Низкий (`create` повторять только с id → G-1) | M | G-1 для повтора `create` после `IOException` |
| **G-1** (N-2) | `files.generateIds` (пакетом по 100–1000, 5 единиц) → `id` в `FileMetadata` для create файлов и папок; 409 после неоднозначной попытки → `files.get(id)` и принять как успех | `DriveUploader.kt:83-87,129-133`; `DrivePathResolver.kt:192-209` | Init: безопасные повторы, нет дубликатов; −1 RTT на неоднозначный сбой | **Снижает** (нет дубликатов, нет N-1) | M | R-1 |
| **QW-4** | Передавать `.canary_hash` в `verifyOrInit`; при первом `CryptException` в прогоне сбрасывать хэш и перепроверять в облаке | `Canary.kt:26-40` | Idle-R/Android: −2–3 запроса на сборку | Низкий (пароль проверяется локально тем же KDF) | S | — |
| **QW-6 / N-10** | RAM-кэш `OAuthTokens` в `RefreshingTokenSource` (сброс при `refresh`/`save`/`clear`, 401) | `AccessTokenSource.kt:28-46` | Android: −Keystore IPC на каждый запрос; JVM ≈ 0 | Низкий | S | — |
| **DS-2** | Предсоздание недостающих папок перед фазой переносов (BFS по уровням, параллельно в пределах уровня, через pacer); опциональный метод порта `ensureDirectories(paths)` с дефолтом no-op в `RemoteStorage`, реализация в `EncryptedRemoteStorage` (шифрует сегменты) и `GoogleDriveStorage` | `DefaultSyncEngine.kt:190-217`; `RemoteStorage.kt`; `EncryptedRemoteStorage.kt`; `DrivePathResolver.kt` | Init: папки создаются за F/3 с, без ожидания в загрузках; можно batch (≤100) — экономия RTT | Низкий при S-0 + G-1 | M | QW-2, G-1, S-0 |
| **N-9** | Раздельные лимиты: чтение (Download/Reconcile) — `readParallelism` 8, запись — 4 + pacer | `DefaultSyncEngine.kt:224-238`; `DaemonConfig.kt` | Свежее устройство: скачивание ×2 | Нет | S | R-1 |
| **N-5 / N-6 / N-7** | JS-клиенты: токен до прогона; при `getChanges` с холодным кэшем (или неразрешимым удалением) — `NeedsFullList`; в `GoogleDriveStorage.getChanges` неразрешимый путь → пропуск, а не `RemotePath(fileId/name)`, плюс флаг `unresolved` в результате | `PluginSyncController.kt:259-294`; `ExtensionVaultCache.kt:75-89`; `GoogleDriveStorage.kt:77-86`; `EncryptedRemoteStorage.kt:21-38` | Корректность свежести; меньше GET-ов предков | **Снижает** | S–M | — |
| **QW-3** | `SyncIndex` через мутабельную карту внутри `IndexUpdater` (снимок по запросу); `save` снимка вне `mutex`; не сохранять индекс только ради токена в холостом прогоне — токен в отдельном маленьком файле или троттлинг | `SyncIndex.kt:26-44`; `IndexUpdater.kt`; `DefaultSyncEngine.kt:120-121`; `SyncStateStore` | Idle-R: −2.7 МБ записи на прогон; Init: −145 МБ записи, −110 мс CPU | Низкий (атомарность `writeFileAtomically` сохраняется) | S–M | — |
| **DS-1** | Персистентная карта `fileId`/`folderId ↔ (parentId, encName)` (sidecar `drive-cache.json` в `:libs:drive` или опциональные поля в индексе с `@EncodeDefault(NEVER)`) → `getChanges` после рестарта без `listAll`; изменение **папки** или 410 токена → `listAll` | `DrivePathCache.kt`; `DrivePathResolver.kt`; `GoogleDriveStorage.kt`; `DefaultSyncEngine.kt:138-183`; `SyncScheduler.kt` | Idle-R: 6–7 `listAll` + `startPageToken` → **1** `changes`; −20 K `decryptName`; Android-окна короче | **Средний**: устаревший кэш → неверные пути. Защита: fallback на `listAll` при любом изменении папки и при неразрешимом id; периодический полный `listAll` (раз в сутки) | L | QW-4, N-13 (тесты), S-0 |
| **M-3** | Потоковый multipart без `readByteArray`; `chunkSize` 8 МиБ (desktop) / 2–4 МиБ (Android, JS) | `DriveUploader.kt:37,54-119` | Крупные вложения: в 4–8 раз меньше `PUT`; RAM −5 МиБ × P | Низкий (кратность 256 КиБ) | S | — |
| **N-8** | Сравнение при `Reconcile` по nonce + MD5 шифротекста (Range 32 Б) вместо полного скачивания; MD5 в `:libs:core` (`expect/actual`: JDK `MessageDigest` / чистый Kotlin для JS) и `Cipher.encryptWithNonce` | `ActionExecutor.kt:114-130`; `RcloneCipher.kt`; новый `Md5` | Первое слияние: трафик с ~размера vault до 32 Б × N | Низкий (при несовпадении — прежний путь) | M | — |
| **M-4** | Переиспользование буферов в `EncryptingSource`/`DecryptingSource`/`SecretBox`/`XSalsa20`; `expect/actual` SHA-256 (`MessageDigest` в `ThreadLocal`) для JVM/Android; `HashingSource` без двойной копии | `RcloneCipher.kt:152-233`; `SecretBox.kt`; `XSalsa20.kt`; `Sha256.kt`; `HashingSource.kt` | CPU: SHA ×4.2 (замер); GC на Android и для больших файлов; время заливки ≈ 0 | Средний (совместимость с rclone; защищена векторами) | M | — |
| **DS-3 / D1** | Один системный вызов на файл (`readAttributes` с `NOFOLLOW_LINKS`); точечный скан по `VaultChange`, полный — при старте, `OVERFLOW` и ручном запуске; `OVERFLOW` → событие «рескан» | `FileSystemLocalVault.kt:112-134`; `NioWatchServiceVaultWatcher.kt:114` | Android FUSE: секунды на прогон; desktop ≈ 0.1 с | Средний (пропуск локальной правки) | M | — |
| **QW-5** | Кэш `decryptName` на время одного `listAll`/`getChanges` | `EncryptedRemoteStorage.kt:43-63` | JVM −0.2 с; JS −1–2 с | Нет | S | — |
| **N-11** | `EchoFilter` — `ConcurrentHashMap`/ленивая очистка вместо копирования карты | `EchoFilter.kt:14-21` | CPU при массовом скачивании | Нет | S | — |
| **N-12** | Игнорировать эхо собственных записей в тике планировщика (ревизия = индекс) | `SyncScheduler.kt:208-210` | −1 лишний прогон после заливки | Нет | S | — |
| **B6** | Токен ленты не замораживать из-за проблем отдельных путей: хранить список проблемных путей для повторной проверки | `DefaultSyncEngine.kt:119-121`; `SyncIndex` | Лента не растёт бесконечно | Средний (не потерять повтор) | M | DS-1 |
| **M-5** | Применять дельту `getChanges` к кэшу расширения; при изменении папки или неразрешимом id — `listAll` | `ExtensionVaultCache.kt:119-131` | Открытие расширения: 1 запрос вместо 6–7 | Низкий | M | N-5 |
| **M-1** | OkHttp-движок (h2) на JVM/Android, отдельный `requestTimeout` 30 с для метаданных | `Main.kt:44-46`; `AndroidRuntimeFactory.kt:45-49`; `libs.versions.toml` | Меньше соединений и рукопожатий; **не** write/с | Низкий | M | После R-1; только по данным метрик |
| **gzip** | `ContentEncoding` + `gzip` в `User-Agent` | composition root | `listAll`/`changes` трафик ×~4 меньше | Нет | S | — |
| **M-6** | Параллельный `localHash` в `buildPlan` | `SyncPlanBuilder.kt:41-56` | Только при массовой смене mtime | Нет | S–M | — |

### 6.1. Минимальные бюджет-тесты (TDD, сначала падающие)

| ID | Тест (модуль / класс) | Утверждение |
|---|---|---|
| S-0 | `libs/drive/commonTest` `GoogleDriveStorageListAllTest`: `duplicate folders are merged, not hidden` | MockEngine отдаёт две папки `A` (разный `modifiedTime`) с разными детьми → `listAll` содержит детей обеих. Плюс в `libs/core` сценарий: индекс содержит файл в «старой» папке → план без `DeleteLocal` |
| QW-1 | `libs/drive/commonTest` `DriveUploaderTest`: `upload after listAll makes no file lookup` | Пустое облако → `listAll` → загрузка 50 файлов в 5 папок: `files?q=` с `name = '<file>'` — **0**, `POST upload` — 50 |
| QW-2 | `DrivePathResolverTest`: `cached folder walk does not wait for folder creation` | `runTest`, MockEngine задерживает `createFolder` на 10 с; параллельный `resolveOrCreateFolderPath` для закэшированной папки завершается при `currentTime == 0` |
| N-14 | `DrivePathResolverTest`: `after authoritative empty listAll folders are created without lookup` | F новых папок → ровно F `POST files`, 0 запросов с `mimeType = folder` |
| R-1 | `DriveHttpClientTest`: `429 from one caller gates all callers until Retry-After`; `rate limit longer than old budget does not throw` | (а) 4 корутины, одна получает `429 Retry-After: 2` → остальные не шлют запросов до `currentTime ≥ 2000`; (б) 8 подряд 429 → успех без `RemoteUnavailableException`; (в) pacer: 100 `create` за виртуальное время ≥ 100/3 с |
| N-3 | `DriveHttpClientTest`: `idempotent GET retried on IOException` | Первая попытка бросает `IOException`, вторая — 200 → результат 200, попыток 2 |
| G-1 | `DriveUploaderTest`: `retried create after 5xx reuses generated id and treats 409 as success` | 503, затем 409 `fileIdInUse` → `files.get(id)` → возвращён файл; `POST` без `id` — 0 |
| QW-4 | `libs/runtime/jvmTest` `CanaryTest`: `known canary hash skips remote` | При наличии `.canary_hash` `CountingRemoteStorage.stat/read/list == 0` |
| QW-6 | `RefreshingTokenSourceTest`: `token is loaded once per process until refresh` | 1 000 вызовов `token()` → `storage.load` 1 раз; после `refresh()` — ещё 1 |
| DS-2 | `libs/core/commonTest` `SyncEngineIoBudgetTest`: `directories are ensured once before transfers` | N = 200 в F = 20 папках → `ensureDirectories` 1 вызов с 20 путями, до первого `write` |
| N-9 | `SyncEngineIoBudgetTest`: `reads and writes use separate limits` | Фейк с задержкой: максимум одновременных `read` = 8, `write` = 4 |
| N-5/N-7 | `GoogleDriveChangeFeedTest`: `unresolvable removal is reported, not dropped`; `file outside root is skipped` | Холодный кэш, `removed = true` → результат помечен `unresolved` (или путь отсутствует), а не `RemotePath(fileId)`; файл с чужим родителем → отсутствует |
| N-6 | `apps/obsidian-plugin/jsTest` `PluginSyncControllerTest`: `change token is captured before sync` | `getLatestChangeToken` вызван до `engine.syncNow()` |
| QW-3 | `IndexUpdaterTest`: `token-only change is not a full index rewrite`; `save happens outside update lock` | Холостой прогон со сменой токена → `CountingSyncStateStore.saves == 0` (или запись только в store токена); во время медленного `save` `update()` не ждёт |
| DS-1 | `SyncEngineIoBudgetTest`: `idle run after engine restart uses change feed only` (нужен `ChangeFeed`-вариант `CountingRemoteStorage`, N-13) | Новый `DefaultSyncEngine` с тем же store: `listAllCalls == 0`, `getChangesCalls == 1`, `read/write == 0`; изменение папки в ленте → `listAllCalls == 1` |
| M-3 | `DriveUploaderTest`: `resumable 20 MiB uses 3 chunks of 8 MiB` | Число `PUT` = 3 |
| N-8 | `ActionExecutorTest`: `reconcile of equal file downloads only header` | Удалённый `read(range 0..31)` 1 раз, полного `read` 0, совпадение MD5 → `UpdateMetadata` |
| M-4 | `RcloneCipher*Test` + векторы rclone (без изменений) + jvmTest на аллокации (необязательно) | Бит-в-бит совместимость; `Sha256` JVM == common на векторах |
| N-11 | `EchoFilterTest`: `marking 10 000 paths is linear` | Время или число копий O(M) |

### 6.2. Где отчёт ошибся или переоценил

1. Итоговые сроки 3–8 мин недостижимы (лимит записи 3/с на аккаунт); реалистично 30–45 мин.
2. HTTP/2 и параллелизм 8–16 как путь к ускорению — нет; нужен pacer.
3. O(N²) индекс, `index.json`, крипто, токены на JVM — подтверждены, но в сумме <1 с из 67 мин.
4. Порядок действий — не «вперемешку из `Set`», а отсортированный DFS (это усиливает конфликт за новую папку).
5. Scrypt и `resolveRootFolderId` не стоят ничего на сборку движка (вопреки §2.1).
6. «1s..32s» в `RetryPolicy` — реально ≤ 8 с на попытку и ≤ 15 с суммарно.
7. Удаление, теряемое на холодном кэше, в движке сейчас недостижимо (защищено `hasListedAllInSession`), но реально в Obsidian-плагине и расширении. Отчёт этого не отметил.
8. Пропущены: N-1 (дубликаты папок → `DeleteLocal`), отсутствие повтора сетевых ошибок, неидемпотентный повтор `create`, полное скачивание при `Reconcile`.

---

## 7. Открытые вопросы

- **Q1.** Реальная устойчивая скорость `files.create` для аккаунта пользователя (личный Gmail или Workspace) — 2 или 3/с? Ответят метрики §5.3 на прогоне с pacer 2.5/3/3.5.
- **Q2.** Шлёт ли `changes.list` события для потомков при перемещении или переименовании папки и при её удалении в корзину? В документации не описано. Нужен ручной эксперимент на тестовом аккаунте (не в CI).
- **Q3.** Считаются ли batch-вызовы создания папок в лимит 3 write/с поштучно? По документации — n запросов по квоте; по скорости записи — не сказано.
- **Q4.** Есть ли у Drive штраф за параллельные create в одного родителя (H3)?
- **Q5.** Политика `OAuthTokens` в RAM при нескольких процессах с одним `tokens.json` (desktop со встроенным демоном + отдельный демон) — допустим ли кэш без инвалидации по mtime?
- **Q6.** Где хранить DS-1: sidecar `libs/drive` (адаптер владеет id) или поля индекса (общий `index.json` для всех клиентов)? Рекомендация — sidecar адаптера: `core` не должен знать `fileId`.
- **Q7.** Как обрабатывать уже существующие дубликаты папок (S-0): объединять в Drive (перенос детей) или только в чтении?

---

## 8. Инварианты Mimir

**Платформы.** Все изменения ядра (QW-3, DS-2, N-9, N-8, M-4, QW-5) остаются в `commonMain` `:libs:core` и `:libs:drive`. Платформенные части — через `expect/actual` (SHA-256 и MD5: JDK `MessageDigest` на JVM/Android, чистый Kotlin на JS/Wasm) или в composition root (HTTP-движок, gzip, pacer-настройки, `MIMIR_SYNC_TRACE`). Android получает отдельный выигрыш от QW-4, QW-6/N-10 и DS-1 (короткие окна `WorkManager`, Keystore IPC). Obsidian и расширение — N-5/N-6/M-5 в их модулях поверх общего `GoogleDriveStorage`. Docker настраивается только env (`MIMIR_SYNC_PARALLELISM`, будущий `MIMIR_SYNC_READ_PARALLELISM`, `MIMIR_SYNC_TRACE`). Windows и macOS не затронуты, кроме общего JVM-кода. Не проверено руками ни на одной платформе: замеры только JVM (Arch, JDK 27).

**Дизайн.**
- Pacer и барьер 429 — декоратор и компонент `DriveHttpClient` в `:libs:drive` (эталон — `RetryPolicy`).
- Метрики — порт `SyncMetrics` с no-op и декоратор, без `is GoogleDriveStorage` в core.
- `ensureDirectories` — опциональный метод порта `RemoteStorage` с дефолтом (как `listAll`), шифрование путей — в `EncryptedRemoteStorage`.
- Авторитативность кэша — внутреннее состояние адаптера (`DrivePathCache`), порт не меняется.
- `generateIds` — деталь адаптера.
- DS-1 — sidecar адаптера (Q6), выбор по флагу `isChangeFeedSupported`, а не по типу.
- Раздельные лимиты чтения и записи — параметры `DefaultSyncEngine` (стратегия). План → исполнение сохраняется.
- Тестовые двойники — `CountingRemoteStorage` с вариантом `ChangeFeedStorage` в `dev.mimir.core.testing` (N-13).

**IO (бюджет, N = 5 331, F папок, K изменений).**

| Сценарий | Сейчас | Цель |
|---|---|---|
| Init | `2N + 2F + ~6` запросов | `N + F + ⌈F/100⌉ batch + ~5` |
| Idle-R | `listAll` 6–7 + `startPageToken` + канарейка 2–3 + 2.7 МБ записи индекса | `changes` 1, канарейка 0, запись индекса 0 |
| Inc (та же сессия) | `changes` 1 + K × (1–2) | `changes` 1 + K |
| Скорость записи | — | ≤ 3 write/с устойчиво (pacer) |
| Трафик первого слияния | ≈ размер vault | 32 Б × N (N-8) |
| CPU | — | CPU < 1% wall на заливке (замер) |

**UX.**
- Временный 429 и сброс сокета не должны переводить экран в `Offline`. Показывать «Google Drive ограничил скорость, продолжаем…» (`SyncTexts`) с честным ETA по фактическим write/с.
- Итог прогона — средняя скорость; ожидаемое время заливки большого vault — минуты десятками, о чём сказать текстом при `total > 1000`.
- Дубликаты папок (S-0) — предупреждение с путём, без молчаливого удаления.
- Плагин и расширение должны показывать удалённые удаления сразу (N-5/N-6).

---

### Приложение A. Замеры (JVM)

Команда: `rtk ./gradlew :libs:core:jvmTest --tests 'dev.mimir.core.TmpPerfProbeTest' --max-workers=4`. Временный тест удалён, рабочее дерево не изменено. Хост — Arch/CachyOS, JDK 27.

| Замер | Результат |
|---|---|
| encrypt + SHA-256 (`HashingSource` → `RcloneCipher.encrypt`), 64 МиБ | 372 мс (~172 МБ/с) |
| SHA-256 Kotlin, 64 МиБ | 204 мс (~315 МБ/с) |
| SHA-256 JDK `MessageDigest`, 64 МиБ | 49 мс (~1.3 ГБ/с) |
| encrypt only, 64 МиБ | 178 мс (~360 МБ/с) |
| 5 331 × 8 КиБ encrypt + SHA | 282 мс |
| 20 000 `decryptName` / `encryptName` | 246 мс / 102 мс |
| 5 331 × `SyncIndex.withRecord` (O(N²)) | 110 мс |
| `SyncIndexJson.encode` / `decode`, 5 331 записей (2.68 МБ) | 6.8 мс / 22 мс |

### Приложение B. Источники

- Google Drive API — Usage limits: https://developers.google.com/workspace/drive/api/guides/limits
- Google Workspace — Drive large migration best practices: https://knowledge.workspace.google.com/admin/getting-started/google-drive-large-migration-best-practices?hl=en
- Google Drive API — Performance tips (batch, gzip, fields, patch): https://developers.google.com/workspace/drive/api/guides/performance
- Google Drive API — `files.generateIds`: https://developers.google.com/workspace/drive/api/reference/rest/v3/files/generateIds
- Google Drive API — `changes.list`: https://developers.google.com/workspace/drive/api/reference/rest/v3/changes/list
- Google Drive API — Manage changes: https://developers.google.com/workspace/drive/api/guides/manage-changes
- rclone — Google Drive backend: https://rclone.org/drive/
- rclone issue #7384 (write-only limiter): https://github.com/rclone/rclone/issues/7384
- generateIds + 409 practice: https://blog.kiprosh.com/google-drive-file-upload-pre-generated-file-id-for-uploads/, https://github.com/DataZooDE/duckdb-gdrive/pull/39
