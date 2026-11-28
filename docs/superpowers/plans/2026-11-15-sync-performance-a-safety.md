# Скорость синхронизации, план A: метрики и сохранность данных (Ф0–Ф1) — план реализации

> **Для исполнителей-агентов:** ОБЯЗАТЕЛЬНЫЙ ПОДСКИЛЛ: superpowers:subagent-driven-development (рекомендуется) или superpowers:executing-plans. Шаги отмечаются чекбоксами (`- [ ]`).

**Цель:** измерять каждый запрос к Drive и закрыть дефекты сохранности данных до ускорения:
- дубликаты папок перестают вести к безвозвратному `DeleteLocal`;
- ленту изменений читают без двойного потребления;
- неразрешимые изменения ленты не теряются;
- удалённое локально уходит в корзину;
- массовое удаление требует подтверждения.

**Архитектура:**
- **Ф0.** Порт `SyncMetrics` в `:libs:core` с no-op по умолчанию и реализацией `RecordingSyncMetrics`. В него пишет `DriveHttpClient`: каждая попытка запроса размечена классом `DriveOp`. Итог прогона — `SyncProgress.runStats`.
- **Ф1. Дубликаты.** Канонизация одноимённых папок с алиасами живёт внутри адаптера (`GoogleDriveStorage`, `DrivePathResolver`, `DrivePathCache`).
- **Ф1. Лента.** Новые методы порта с дефолтами: `ChangeFeedStorage.peekChanges` — неразрешающий опрос, `RemoteChangesResult.unresolved` — запрос полного `listAll`.
- **Ф1. Удаление.** Корзина — метод порта `LocalVault.trash`. Порог массового удаления проверяется в `DefaultSyncEngine` и даёт новое состояние `SyncStatus.NeedsConfirmation`, которое доходит до демона, клиентов и UI.

**Стек:** Kotlin 2.4.21 KMP (jvm, js, wasmJs, android), kotlinx.coroutines, kotlinx.io, Ktor client + `MockEngine`, Compose (`:libs:ui`), JDK 27, Gradle через `mise`.

**Спека:** `docs/superpowers/specs/2026-11-15-sync-performance-design.md`, разделы §4 Ф0 и Ф1, §5, §7 (строки Ф0/Ф1), §9 (решения 2, 3, 9) и §11. Обоснование — ресерч `docs/superpowers/research/2026-11-15-sync-performance-research.md` и ревью `…-research-review.md`, пункты E-1, E-3, S-0.

**Декомпозиция спеки на планы.** Фазы обязаны идти по порядку (спека §4):

| План | Фазы | Когда пишется |
|---|---|---|
| **A (этот)** | Ф0 метрики, Ф1 сохранность | сейчас |
| B | Ф2 повторы и `generateIds` (включая конфликт-копии одноимённых файлов), Ф3 латентность | после слияния A |
| C | Ф4 пейсер, лимиты, ETA; Ф5 трафик, Move, FGS Android, индекс, крипто | после слияния B и замеров Ф0 |
| D | Ф6 карта id (DS-1) | после C |

## Глобальные ограничения

- Логика синхронизации — только в `commonMain` (`:libs:core`, `:libs:drive`). В `:libs:core` нет `is GoogleDriveStorage`. Новые возможности хранилища — методы порта с дефолтом.
- Новые опциональные поля разделяемых DTO (`DaemonStatusDto`, `DaemonErrorBody`) помечаются `@EncodeDefault(EncodeDefault.Mode.NEVER)`.
- `CancellationException` всегда пробрасывается. В Kotlin/JS нативные ошибки ловятся как `Throwable`.
- В тестах с тикерами (`SyncScheduler`, `MimirRuntime`) запрещён `advanceUntilIdle()`: используйте `advanceTimeBy`, фейк `SyncRunner` или `scope.cancel()`.
- Корзина: `<vault>/.mimir/trash/<yyyy-MM-dd>/<относительный путь>`, срок хранения 30 дней. В Obsidian — `.trash/<относительный путь>`.
- Порог массового удаления: `DeleteLocal > max(50, ceil(0.10 × записей индекса))`.
- Каноническая папка среди одноимённых в одном родителе — минимальный `createdTime`, при равенстве — минимальный `id`.
- Файл под путём среди одноимённых — максимальный `modifiedTime`, при равенстве — минимальный `id`.
- Тексты UI на русском, через `SyncTexts`. Цвета — только токены `MimirTokens`.
- Сборка и проверки — только через `rtk ./gradlew … --max-workers=4`, в конце `rtk ./gradlew --stop`. Коммиты — Conventional Commits на английском.

## Фокус ревью

1. **Дубликат папки при холодном кэше.** После `invalidate` или нового процесса `stat("A/x.md")` должен найти файл, лежащий в неканонической копии `A`. Ожидание: `stat != null`, `DeleteLocal` не выполняется. Тест — в задаче 5.
2. **Удаление на другом устройстве во время собственной заливки.** Эхо-фильтр `peekChanges` не должен скрыть чужое удаление файла, который этот клиент недавно загрузил. Ожидание: `hasChanges = true`. Тест — в задаче 6.
3. **Повторный запуск после «Пропустить».** Файлы остаются на месте и в следующем прогоне загружаются обратно, а не удаляются. Ожидание: 0 `DeleteLocal`, N `Upload`. Тест — в задаче 10.
4. **Коллизия имени в корзине.** Тот же путь удалён дважды за день: второй файл не затирает первый (суффикс ` (2)`). Тест — в задаче 9.
5. **Порог при пустом индексе (первый прогон).** Порог `max(50, …)` не мешает обычной работе на маленьких vault. Ожидание: 10 удалений при индексе 12 записей не требуют подтверждения. Тест — в задаче 10.

---

## Ф0. Инструментирование

Не входит в план A (YAGNI до замеров):
- JSONL-трейс;
- байты в `RequestSample`;
- переключатель трассировки в настройках разработчика Android и Obsidian.

`runStats` доступен на всех платформах через `SyncProgress`, а печать строки лога — только в демоне. Если базовый замер покажет, что этого мало, недостающее войдёт в план C.

### Задача 1: порт `SyncMetrics` и агрегатор `RecordingSyncMetrics`

**Файлы:**
- Создать: `libs/core/src/commonMain/kotlin/dev/mimir/core/api/SyncMetrics.kt`
- Создать: `libs/core/src/commonMain/kotlin/dev/mimir/core/sync/RecordingSyncMetrics.kt`
- Тест: `libs/core/src/commonTest/kotlin/dev/mimir/core/RecordingSyncMetricsTest.kt`

**Интерфейсы:**
- Создаёт (пакет `dev.mimir.core`):

```kotlin
data class RequestSample(
    val op: String, val isWrite: Boolean, val durationMs: Long,
    val status: Int?, val reason: String?, val attempt: Int,
    val waitedBeforeMs: Long, val networkError: Boolean,
)
data class OpStats(val count: Int, val p50Ms: Long, val p95Ms: Long)
data class RunStats(
    val durationMs: Long, val requests: Int, val writes: Int,
    val writesPerSecond: Double, val requestsPerSecond: Double,
    val byOp: Map<String, OpStats>,
    val rateLimitedUser: Int,      // 403 userRateLimitExceeded
    val rateLimitedProject: Int,   // 403 rateLimitExceeded
    val tooManyRequests: Int,      // 429
    val serverErrors: Int,         // 5xx
    val networkErrors: Int,
    val retrySleepMs: Long,
    val lockWaitMs: Map<String, Long>,
    val outcome: String,
)
interface SyncMetrics {
    suspend fun onRequest(sample: RequestSample) {}
    suspend fun onLockWait(name: String, waitedMs: Long) {}
    suspend fun runStarted() {}
    suspend fun runFinished(outcome: String): RunStats? = null
    companion object { val None: SyncMetrics = object : SyncMetrics {} }
}
fun RunStats.toLogLine(): String
```

- `class RecordingSyncMetrics(private val clock: Clock = Clock.System) : SyncMetrics`:
  - накапливает выборки под `Mutex` между `runStarted()` и `runFinished()`;
  - `runFinished` возвращает агрегат и обнуляет накопленное;
  - перцентиль — nearest-rank: `sorted[ceil(p·n) − 1]`.

- [ ] **Шаг 1: падающий тест**

```kotlin
class RecordingSyncMetricsTest {
    @Test fun aggregatesByOpAndCountsRateLimitsSeparately() = runTest {
        val clock = TestClock()
        val m = RecordingSyncMetrics(clock)
        m.runStarted()
        listOf(100L, 200L, 300L, 400L).forEach {
            m.onRequest(RequestSample("upload-multipart", true, it, 200, null, 1, 0, false))
        }
        m.onRequest(RequestSample("list-q", false, 50, 403, "userRateLimitExceeded", 1, 0, false))
        m.onRequest(RequestSample("list-q", false, 60, 403, "rateLimitExceeded", 2, 1000, false))
        m.onRequest(RequestSample("list-q", false, 70, 429, null, 3, 2000, false))
        m.onRequest(RequestSample("get-media", false, 10, null, null, 1, 0, true))
        m.onLockWait("folderCreation", 150)
        clock.advance(10.seconds)
        val s = assertNotNull(m.runFinished("ok"))
        assertEquals(8, s.requests); assertEquals(4, s.writes)
        assertEquals(0.4, s.writesPerSecond, 1e-9)
        assertEquals(OpStats(4, 200, 400), s.byOp["upload-multipart"])
        assertEquals(1, s.rateLimitedUser); assertEquals(1, s.rateLimitedProject)
        assertEquals(1, s.tooManyRequests); assertEquals(1, s.networkErrors)
        assertEquals(3000, s.retrySleepMs); assertEquals(150L, s.lockWaitMs["folderCreation"])
        assertNull(m.runFinished("ok")?.takeIf { it.requests > 0 }) // накопленное сброшено
    }
}
```

`TestClock` — существующий `dev.mimir.core.testing.TestClock`. Если у него нет `advance(Duration)`, добавьте его в этой задаче.

- [ ] **Шаг 2:** `rtk ./gradlew :libs:core:jvmTest --tests 'dev.mimir.core.RecordingSyncMetricsTest' --max-workers=4`. Ожидается: FAIL, ошибка компиляции.
- [ ] **Шаг 3:** реализовать интерфейсы выше. `toLogLine()` выдаёт одну строку `sync-run outcome=<o> dur=<s>s req=<n> writes=<w> wps=<x.xx> 403u=<…> 403p=<…> 429=<…> 5xx=<…> net=<…> sleep=<ms> <op>=<count>/p50=<ms>/p95=<ms> …`, операции отсортированы по имени.
- [ ] **Шаг 4:** тот же тест и `rtk ./gradlew :libs:core:jsTest --max-workers=4`. Ожидается: PASS.
- [ ] **Шаг 5:** `git commit -m "feat(core): add SyncMetrics port and run statistics aggregator"`

### Задача 2: разметка запросов Drive (`DriveOp`) и метрики в `DriveHttpClient`

**Файлы:**
- Создать: `libs/drive/src/commonMain/kotlin/dev/mimir/drive/client/DriveOp.kt`
- Изменить:
  - `libs/drive/src/commonMain/kotlin/dev/mimir/drive/client/DriveHttpClient.kt`: конструктор, `executeWithRetry`, `executeStreaming`;
  - `libs/drive/src/commonMain/kotlin/dev/mimir/drive/client/RetryPolicy.kt`: `rateLimitReason`;
  - все вызовы `executeWithRetry`/`executeStreaming` в `GoogleDriveStorage.kt`, `DriveDownloader.kt`, `upload/DriveUploader.kt`, `path/DrivePathResolver.kt`;
  - `DrivePathResolver.resolveOrCreateFolderInternal`: замер ожидания мьютекса.
- Тест: `libs/drive/src/commonTest/kotlin/dev/mimir/drive/client/DriveHttpClientMetricsTest.kt`

**Интерфейсы:**
- Использует: `SyncMetrics`, `RequestSample` (задача 1).
- Создаёт:
  - `enum class DriveOp(val wire: String, val isWrite: Boolean)` со значениями:

    | Значение | `wire` | `isWrite` |
    |---|---|---|
    | `ListQuery` | `"list-q"` | false |
    | `ListAllPage` | `"list-all-page"` | false |
    | `ChangesPage` | `"changes-page"` | false |
    | `StartToken` | `"start-token"` | false |
    | `FolderCreate` | `"folder-create"` | true |
    | `UploadMultipart` | `"upload-multipart"` | true |
    | `UploadInit` | `"upload-init"` | true |
    | `UploadChunk` | `"upload-chunk"` | false (учёт как записи решает Ф4, спека Q5) |
    | `UploadStatus` | `"upload-status"` | false |
    | `GetMedia` | `"get-media"` | false |
    | `GetMeta` | `"get-meta"` | false |
    | `Trash` | `"trash"` | true |
    | `Other` | `"other"` | false |

  - `DriveHttpClient(…, val metrics: SyncMetrics = SyncMetrics.None)`. Новый параметр — последним в обоих конструкторах.
  - `suspend fun executeWithRetry(op: DriveOp = DriveOp.Other, block: suspend (token: String) -> HttpResponse): HttpResponse`.
  - `suspend fun <T> executeStreaming(op: DriveOp = DriveOp.Other, request: …, consume: …): T`.
  - `internal suspend fun rateLimitReason(response: HttpResponse): String?`. Функция `isRateLimit403` выражается через неё.

- [ ] **Шаг 1: падающий тест** (`MockEngine` по образцу `DriveHttpClientTest`)

```kotlin
@Test fun everyAttemptProducesOneSampleWithOpAndReason() = runTest {
    val recorded = mutableListOf<RequestSample>()
    val metrics = object : SyncMetrics { override suspend fun onRequest(sample: RequestSample) { recorded += sample } }
    // ответы по очереди: 403 userRateLimitExceeded → 429 (Retry-After: 1) → 200
    val client = clientWith(responses = listOf(rateLimit403("userRateLimitExceeded"), tooMany(retryAfter = "1"), ok()), metrics = metrics)
    client.executeWithRetry(DriveOp.ListQuery) { token -> client.httpClient.get("https://www.googleapis.com/drive/v3/files") }
    assertEquals(listOf(403, 429, 200), recorded.map { it.status })
    assertEquals(listOf("userRateLimitExceeded", null, null), recorded.map { it.reason })
    assertEquals(listOf(1, 2, 3), recorded.map { it.attempt })
    assertTrue(recorded.all { it.op == "list-q" && !it.isWrite })
    assertEquals(1000L, recorded[2].waitedBeforeMs)
}
@Test fun networkFailureIsRecordedBeforeRemoteUnavailable() = runTest {
    // MockEngine бросает IOException
    assertFailsWith<RemoteUnavailableException> { client.executeWithRetry(DriveOp.GetMeta) { … } }
    assertEquals(listOf(true), recorded.map { it.networkError })
}
```

`clientWith`, `rateLimit403`, `tooMany`, `ok` — приватные хелперы теста в стиле `DriveHttpClientTest`.

- [ ] **Шаг 2:** `rtk ./gradlew :libs:drive:jvmTest --tests '*DriveHttpClientMetricsTest' --max-workers=4`. Ожидается: FAIL.
- [ ] **Шаг 3: реализация.**
  - Длительность каждой попытки замеряется через `TimeSource.Monotonic`.
  - Выборка отправляется после получения статуса, до решения о повторе. Сетевой сбой даёт выборку с `networkError = true` перед пробросом исключения.
  - `waitedBeforeMs` — фактическая пауза `delay` перед этой попыткой.
- [ ] **Шаг 4: разметка вызовов.**

  | Вызов | `DriveOp` |
  |---|---|
  | `getLatestChangeToken` | `StartToken` |
  | `getChanges` | `ChangesPage` |
  | `fetchFilesPage` из `listAll` | `ListAllPage` |
  | `fetchFilesPage` из `list` | `ListQuery` |
  | `delete` | `Trash` |
  | `fetchFileById` | `GetMeta` |
  | `listFilesByQuery` | `ListQuery` |
  | `createFolder` | `FolderCreate` |
  | `uploadSimple` | `UploadMultipart` |
  | инициализация resumable | `UploadInit` |
  | чанк | `UploadChunk` |
  | запрос статуса | `UploadStatus` |
  | `DriveDownloader` | `GetMedia` |

  В `resolveOrCreateFolderInternal` время между вызовом `withLock` и входом в блок передаётся в `client.metrics.onLockWait("folderCreation", ms)`.
- [ ] **Шаг 5:** `rtk ./gradlew :libs:drive:allTests --max-workers=4`. Ожидается: PASS, все прежние тесты Drive зелёные.
- [ ] **Шаг 6:** `git commit -m "feat(drive): classify Drive requests and report per-attempt metrics"`

### Задача 3: итог прогона в движке, проводка метрик и `MIMIR_SYNC_TRACE`

**Файлы:**
- Изменить:
  - `libs/core/src/commonMain/kotlin/dev/mimir/core/sync/SyncProgress.kt`: поле `runStats: RunStats? = null`;
  - `libs/core/src/commonMain/kotlin/dev/mimir/core/sync/DefaultSyncEngine.kt`: параметр конструктора `metrics: SyncMetrics = SyncMetrics.None`, вызовы `runStarted`/`runFinished`;
  - `libs/runtime/src/commonMain/kotlin/dev/mimir/runtime/CloudStorageFactory.kt`: в `create` добавлен параметр `metrics: SyncMetrics = SyncMetrics.None`, `googleDriveFactory` передаёт его в `DriveHttpClient`;
  - `libs/runtime/src/commonMain/kotlin/dev/mimir/runtime/EngineAssembler.kt`: один `RecordingSyncMetrics` на сборку, передаётся в фабрику и движок;
  - `libs/runtime/src/commonMain/kotlin/dev/mimir/runtime/MimirRuntime.kt`: параметр `traceSink: ((String) -> Unit)? = null`. Если он задан, при `progress.phase == Finished && runStats != null` вызывается `traceSink(runStats.toLogLine())`;
  - `apps/daemon/src/main/kotlin/dev/mimir/daemon/DaemonConfig.kt`: `syncTrace: Boolean`, читается из `MIMIR_SYNC_TRACE` (`1`/`true`, без учёта регистра);
  - `apps/daemon/src/main/kotlin/dev/mimir/daemon/Main.kt`: `traceSink = { System.err.println(it) }`, только если `syncTrace`.
- Тест:
  - `libs/core/src/commonTest/kotlin/dev/mimir/core/SyncEngineRunStatsTest.kt`;
  - `apps/daemon/src/test/kotlin/dev/mimir/daemon/DaemonConfigTest.kt` — дописать.

**Интерфейсы:**
- Использует: `SyncMetrics`, `RecordingSyncMetrics`, `RunStats.toLogLine()` (задача 1).
- Создаёт: `SyncProgress.runStats`. Строки `outcome`: `"ok"`, `"cancelled"`, `"offline"`, `"auth"`, `"aborted"`, `"needs-confirmation"` (задача 10), `"error"`.

- [ ] **Шаг 1: падающие тесты**

```kotlin
@Test fun finishedProgressCarriesRunStatsAndOutcome() = runTest {
    val metrics = RecordingSyncMetrics(TestClock())
    val engine = DefaultSyncEngine(InMemoryLocalVault(), InMemoryRemoteStorage(), InMemorySyncStateStore(), metrics = metrics)
    engine.syncNow()
    val p = assertNotNull(engine.progress.value)
    assertEquals(SyncPhase.Finished, p.phase)
    assertEquals("ok", assertNotNull(p.runStats).outcome)
}
// DaemonConfigTest
@Test fun syncTraceFromEnv() {
    assertTrue(loadConfig(env = mapOf("MIMIR_SYNC_TRACE" to "TRUE")).syncTrace)
    assertFalse(loadConfig(env = emptyMap()).syncTrace)
}
```

Имена фабрики конфига и фейка `SyncStateStore` возьмите из существующих тестов: `DaemonConfigTest` и `SyncEngineIoBudgetTest`.

- [ ] **Шаг 2:** `rtk ./gradlew :libs:core:jvmTest --tests '*SyncEngineRunStatsTest' :apps:daemon:test --tests '*DaemonConfigTest' --max-workers=4`. Ожидается: FAIL.
- [ ] **Шаг 3:** реализовать.
  - `runStarted()` вызывается в начале `performSync`.
  - `runFinished(outcome)` вызывается в `finally` метода `syncNow` под `NonCancellable`. `outcome` выводится из типа исключения так же, как статус в `syncNow`.
  - Результат кладётся в `progress.runStats` тем же `_progress.update`, что выставляет `Finished`.
- [ ] **Шаг 4:** `rtk ./gradlew :libs:core:allTests :libs:runtime:allTests :apps:daemon:test --max-workers=4`. Ожидается: PASS.
- [ ] **Шаг 5:** `git commit -m "feat(sync): expose per-run Drive statistics and MIMIR_SYNC_TRACE log line"`

---

## Ф1. Сохранность данных

### Задача 4: канонизация одноимённых папок и файлов в `listAll`/`list`, `drainAnomalies`

**Файлы:**
- Изменить:
  - `libs/core/src/commonMain/kotlin/dev/mimir/core/api/RemoteStorage.kt`: `RemoteAnomaly`, метод порта `drainAnomalies()`;
  - `libs/core/src/commonMain/kotlin/dev/mimir/core/crypto/EncryptedRemoteStorage.kt`: расшифровка путей аномалий;
  - `libs/drive/src/commonMain/kotlin/dev/mimir/drive/api/` (DTO): `GoogleDriveFile.createdTime: String? = null`;
  - `libs/drive/src/commonMain/kotlin/dev/mimir/drive/GoogleDriveStorage.kt`: `listAll`, `list`, `FILE_LIST_FIELDS` (+`createdTime`), накопитель аномалий;
  - `libs/drive/src/commonMain/kotlin/dev/mimir/drive/path/DrivePathCache.kt`: алиасы папок;
  - `libs/core/src/commonMain/kotlin/dev/mimir/core/sync/SyncProgress.kt`: `anomalies: List<RemoteAnomaly> = emptyList()`;
  - `DefaultSyncEngine.kt`: после получения снимка `_progress.update { it?.copy(anomalies = remoteStorage.drainAnomalies()) }`.
- Тест:
  - `libs/drive/src/commonTest/kotlin/dev/mimir/drive/GoogleDriveStorageDuplicatesTest.kt`;
  - поправить `GoogleDriveStorageListAllTest`: строка `fields` получает `createdTime`; `dup.md` остаётся `md5-dupNew`, правило «max `modifiedTime`» сохраняется.

**Интерфейсы:**
- Создаёт (пакет `dev.mimir.core`):

```kotlin
enum class RemoteAnomalyKind { DuplicateFolder, DuplicateFile }
data class RemoteAnomaly(val path: RemotePath, val kind: RemoteAnomalyKind, val copies: Int)
// в interface RemoteStorage:
suspend fun drainAnomalies(): List<RemoteAnomaly> = emptyList()
```

- `DrivePathCache`:
  - `suspend fun putAliases(canonicalId: String, aliasIds: List<String>)`;
  - `suspend fun aliasesOf(folderId: String): List<String>` — возвращает `[folderId] + алиасы`.
  - Алиасы сбрасываются в `resetPaths`/`clearAll`.
- **Алгоритм `listAll`.** Для каждого родителя дети группируются по имени:
  - **группа папок** → каноническая папка (min `createdTime`, затем min `id`). Дети всех папок группы обходятся под каноническим путём, все id группы регистрируются как алиасы;
  - **группа файлов** (после объединения) → под путём файл с max `modifiedTime`, затем min `id`;
  - **группа больше одного элемента** → `RemoteAnomaly(путь, kind, copies = размер группы)`.

  Папка и файл с одним именем — разные группы: папка уходит в обход, файл в результат, как сейчас. `list(dir)` идёт по детям всех алиасов `dir` и применяет те же правила. `EncryptedRemoteStorage.drainAnomalies()` расшифровывает пути и отбрасывает аномалии с `CryptException`.

- [ ] **Шаг 1: падающие тесты** (`MockEngine` по образцу `GoogleDriveStorageListAllTest.storage`)

```kotlin
@Test fun duplicateFoldersAreMergedUnderCanonical() = runTest {
    val items = listOf(
        folder("a1", "A", "mimir_root", created = "2026-10-01T00:00:00Z"),
        folder("a2", "A", "mimir_root", created = "2026-10-02T00:00:00Z"),
        file("x", "x.md", "a1"), file("y", "y.md", "a2"),
    )
    for (order in listOf(items, items.reversed())) {
        val (drive, _) = storage(order)
        assertEquals(setOf("A/x.md", "A/y.md"), drive.listAll().map { it.path.value }.toSet())
        assertEquals(listOf(RemoteAnomaly(RemotePath("A"), RemoteAnomalyKind.DuplicateFolder, 2)), drive.drainAnomalies())
        assertEquals(emptyList(), drive.drainAnomalies())
    }
}
@Test fun duplicateFilesAreDeterministic() = runTest {
    val items = listOf(
        file("f2", "n.md", "mimir_root", modified = "2026-10-23T10:00:00Z"),
        file("f1", "n.md", "mimir_root", modified = "2026-10-23T10:00:00Z"),
    )
    for (order in listOf(items, items.reversed())) {
        val (drive, _) = storage(order)
        assertEquals("md5-f1", drive.listAll().single().revision) // равный mtime → min id
        assertEquals(RemoteAnomalyKind.DuplicateFile, drive.drainAnomalies().single().kind)
    }
}
@Test fun sameNameFileInBothFolderCopiesIsOneEntryAndAnomaly() = runTest { /* x.md в a1 (старше) и в a2 (новее) → одна запись A/x.md с md5 из a2 + DuplicateFolder + DuplicateFile */ }
```

Хелпер `folder(...)` получает параметр `created`, `file(...)` — параметр `created` со значением по умолчанию.

- [ ] **Шаг 2:** `rtk ./gradlew :libs:drive:jvmTest --tests '*GoogleDriveStorageDuplicatesTest' --max-workers=4`. Ожидается: FAIL.
- [ ] **Шаг 3:** реализовать по алгоритму выше; поправить строку `fields` в `GoogleDriveStorageListAllTest`.
- [ ] **Шаг 4:** `rtk ./gradlew :libs:drive:allTests :libs:core:allTests --max-workers=4`. Ожидается: PASS.
- [ ] **Шаг 5:** `git commit -m "fix(drive): merge same-name folders deterministically instead of hiding their files"`

### Задача 5: резолвер путей с алиасами и сквозной тест «дубликат папки не ведёт к `DeleteLocal`»

**Файлы:**
- Изменить: `libs/drive/src/commonMain/kotlin/dev/mimir/drive/path/DrivePathResolver.kt` — `queryFolderInFolder`, `queryFileInFolder`, `walkFolders`, `resolvePath`, `listFilesByQuery` (`fields` + `createdTime`).
- Тест:
  - `libs/drive/src/commonTest/kotlin/dev/mimir/drive/path/DrivePathResolverAliasesTest.kt`;
  - `libs/drive/src/commonTest/kotlin/dev/mimir/drive/DuplicateFoldersEndToEndTest.kt`.

**Интерфейсы:**
- Использует: `DrivePathCache.putAliases`/`aliasesOf` (задача 4).
- Меняет приватную логику:
  - `queryFolderInFolder(parentIds: List<String>, name)` возвращает каноническую папку из всех найденных и регистрирует алиасы. Запрос: `(<'id' in parents or …>) and name = '…' and mimeType = folder and trashed = false`;
  - `queryFileInFolder(parentIds: List<String>, name)` ищет во всех алиасах родителя; среди найденных — max `modifiedTime`, затем min `id`;
  - `walkFolders` на каждом шаге передаёт `cache.aliasesOf(currentParentId)`.
- Публичные сигнатуры `DrivePathResolver` не меняются.

- [ ] **Шаг 1: падающие тесты**

```kotlin
// DrivePathResolverAliasesTest
@Test fun statFindsFileInNonCanonicalFolderCopyOnColdCache() = runTest {
    // MockEngine: в mimir_root две папки "A" (a1 старше, a2 новее); x.md лежит только в a2
    val resolver = DrivePathResolver(client, "Mimir")   // кэш пуст
    val file = assertNotNull(resolver.resolvePath(RemotePath("A/x.md")))
    assertEquals("x", file.id)
    assertTrue(lastFileQuery().contains("'a1' in parents or 'a2' in parents"))
}
// DuplicateFoldersEndToEndTest: MockEngine → GoogleDriveStorage → EncryptedRemoteStorage(TestCiphers) → DefaultSyncEngine
@Test fun fileInNonCanonicalCopyIsNotDeletedLocally() = runTest {
    // индекс и локальный vault содержат A/y.md; в Drive y.md лежит в a2 (неканоническая копия A)
    engine.syncNow()
    assertTrue(localVault.exists("A/y.md"))
    assertEquals(0, localVault.deleteCalls)
    assertEquals(RemoteAnomalyKind.DuplicateFolder, engine.progress.value!!.anomalies.single().kind)
}
```

Шифр из `dev.mimir.core.testing.TestCiphers`. Имена в `MockEngine` зашифрованы тем же шифром: хелпер `enc(name)`. `localVault` — `CountingLocalVault` поверх `InMemoryLocalVault`.

- [ ] **Шаг 2:** `rtk ./gradlew :libs:drive:jvmTest --tests '*DrivePathResolverAliasesTest' --tests '*DuplicateFoldersEndToEndTest' --max-workers=4`. Ожидается: FAIL.
- [ ] **Шаг 3:** реализовать.
- [ ] **Шаг 4:** `rtk ./gradlew :libs:drive:allTests --max-workers=4`. Ожидается: PASS, `DrivePathResolverTest` зелёный.
- [ ] **Шаг 5:** `git commit -m "fix(drive): resolve paths across duplicate folder copies so stat sees every file"`

### Задача 6: неразрушающий `peekChanges`, эхо-фильтр, планировщик на `peek`

**Файлы:**
- Изменить:
  - `libs/core/src/commonMain/kotlin/dev/mimir/core/api/RemoteStorage.kt`: `ChangePeek`, `ChangeFeedStorage.peekChanges`;
  - `libs/core/src/commonMain/kotlin/dev/mimir/core/crypto/EncryptedRemoteStorage.kt`: делегирование `peekChanges` во внутреннее хранилище;
  - `libs/drive/src/commonMain/kotlin/dev/mimir/drive/GoogleDriveStorage.kt`: `peekChanges` и учёт собственных записей;
  - `libs/drive/src/commonMain/kotlin/dev/mimir/drive/upload/DriveUploader.kt` и `DrivePathResolver.createFolder`: сообщают о собственной записи;
  - `libs/runtime/src/commonMain/kotlin/dev/mimir/runtime/SyncScheduler.kt`: `tick` вызывает `peekChanges`.
- Тест:
  - `libs/drive/src/commonTest/kotlin/dev/mimir/drive/GoogleDriveChangePeekTest.kt`;
  - `libs/drive/src/commonTest/kotlin/dev/mimir/drive/ChangeFeedTwoConsumersTest.kt`;
  - `libs/runtime/src/commonTest/kotlin/dev/mimir/runtime/SyncSchedulerTest.kt` — дописать.

**Интерфейсы:**
- Создаёт (пакет `dev.mimir.core`):

```kotlin
data class ChangePeek(val hasChanges: Boolean, val nextToken: String)
// в interface ChangeFeedStorage, дефолт сохраняет поведение фейков:
suspend fun peekChanges(sinceToken: String): ChangePeek =
    getChanges(sinceToken).let { ChangePeek(it.changes.isNotEmpty(), it.nextToken) }
```

- **`GoogleDriveStorage.peekChanges`:**
  - постранично вызывает `changes.list` с `fields=newStartPageToken,nextPageToken,changes(fileId,removed,file(md5Checksum,trashed,mimeType))`;
  - **не** обращается к `pathResolver`;
  - `hasChanges = true`, если есть изменение, не являющееся эхом.
- **Эхо** — изменение, у которого одновременно:
  - `removed == false` и `file.trashed != true`;
  - `fileId` есть в `ownWrites`;
  - `ownWrites[fileId] == file.md5Checksum`. Для папок значение `null` и `md5Checksum` тоже `null`.
- **`ownWrites`** — `Map<String, String?>` под `Mutex`, не больше 10 000 записей (вытеснение старейших). Живёт в `DrivePathResolver`: его разделяют `DriveUploader`, `GoogleDriveStorage` и `createFolder`. API:
  - `suspend fun recordOwnWrite(fileId: String, md5: String?)` — вызывается после успешной загрузки, обновления и создания папки;
  - `suspend fun isOwnEcho(fileId: String, md5: String?): Boolean`.
- **`SyncScheduler.tick`:** `feed.peekChanges(token)`; `changeToken = result.nextToken`; при `result.hasChanges` вызывается `requestSync()`.

- [ ] **Шаг 1: падающие тесты**

```kotlin
// GoogleDriveChangePeekTest
@Test fun peekDoesNotTouchPathCache() = runTest {
    resolver.registerPath(RemotePath("docs/old.md"), GoogleDriveFile("known", "old.md", "text/markdown"))
    // changes: known removed
    assertTrue(drive.peekChanges("t1").hasChanges)
    assertEquals(RemotePath("docs/old.md"), resolver.resolvePathById("known"))
}
@Test fun ownUploadIsEchoButForeignDeleteOfSameFileIsNot() = runTest {
    drive.write(RemotePath("n.md"), Buffer().apply { writeString("hi") })    // ответ upload: id=up1, md5=m1
    // changes №1: up1 с md5=m1 → эхо
    assertFalse(drive.peekChanges("t1").hasChanges)
    // changes №2: up1 removed=true
    assertTrue(drive.peekChanges("t2").hasChanges)
}
// ChangeFeedTwoConsumersTest
@Test fun schedulerPeekThenEngineGetChangesStillAppliesRemoval() = runTest {
    // после listAll кэш знает id f1 ↔ "a.md"; лента: f1 removed
    drive.peekChanges("tok")                       // как SyncScheduler.tick
    val res = drive.getChanges("tok")              // как движок
    assertEquals(RemotePath("a.md"), res.changes.single { it.isDeleted }.path)
}
// SyncSchedulerTest
@Test fun tickUsesPeekNotGetChanges() = runTest { /* фейковая лента считает вызовы: после тика peek == 1, getChanges == 0 */ }
```

- [ ] **Шаг 2:** `rtk ./gradlew :libs:drive:jvmTest --tests '*GoogleDriveChangePeekTest' --tests '*ChangeFeedTwoConsumersTest' :libs:runtime:jvmTest --tests '*SyncSchedulerTest' --max-workers=4`. Ожидается: FAIL.
- [ ] **Шаг 3:** реализовать.
- [ ] **Шаг 4:** `rtk ./gradlew :libs:drive:allTests :libs:runtime:allTests :libs:core:allTests --max-workers=4`. Ожидается: PASS.
- [ ] **Шаг 5:** `git commit -m "fix(sync): poll the change feed without mutating the path cache (single owner)"`

### Задача 7: корректный `getChanges` — `unresolved`, файлы вне корня, переименования; fallback движка

**Файлы:**
- Изменить:
  - `RemoteStorage.kt`: `RemoteChangesResult.unresolved: Boolean = false`;
  - `EncryptedRemoteStorage.kt`: проброс `unresolved`;
  - `GoogleDriveStorage.getChanges`;
  - `DrivePathResolver`: путь по метаданным изменения, а не по кэшу id;
  - `DefaultSyncEngine.fetchRemoteSnapshot`: при `unresolved` → ветка `listAll`.
- Тест:
  - `libs/drive/src/commonTest/kotlin/dev/mimir/drive/GoogleDriveChangeFeedTest.kt`: поправить первый тест (неизвестное удаление `file_ch2` больше не отдаётся, вместо этого `unresolved == true`) и дописать новые;
  - `libs/core/src/commonTest/kotlin/dev/mimir/core/SyncEngineUnresolvedFeedTest.kt`.

**Интерфейсы:**
- Создаёт: `data class RemoteChangesResult(val changes: List<RemoteChange>, val nextToken: String, val unresolved: Boolean = false)`.
- Создаёт: `suspend fun DrivePathResolver.resolvePathFromMetadata(file: GoogleDriveFile): RemotePath?`. Путь — путь родителя (из кэша или живым запросом вверх, как в `resolveNodePath`) плюс `file.name`, **без** `cache.pathOf(file.id)`. `null` — вне корня или сирота.
- Правила `getChanges`:

  | Изменение | Результат |
  |---|---|
  | удаление, id известен кэшу | `RemoteChange(path, isDeleted = true)` (как сейчас) |
  | удаление, id неизвестен | изменение пропускается, `unresolved = true` |
  | `file.isDirectory` (любое изменение папки) | `unresolved = true`, изменение не отдаётся |
  | файл, `resolvePathFromMetadata == null` | пропускается; `unresolved` не ставится: файл вне хранилища |
  | файл, новый путь ≠ `cache.pathOf(id)` (переименование или перенос) | `RemoteChange(старый, isDeleted = true)` + `RemoteChange(новый, entry)`, кэш: снять старый, зарегистрировать новый |
  | файл, путь совпадает или id неизвестен | `RemoteChange(путь, entry)`, `registerPath` |

- Движок: если `feed.unresolved`, `fetchRemoteSnapshot` выполняет ветку полного снимка (`getLatestChangeToken` + `listAll`) и возвращает её результат.

- [ ] **Шаг 1: падающие тесты**

```kotlin
@Test fun unknownRemovalMarksUnresolvedInsteadOfFakePath() = runTest {
    val r = drive.getChanges("t1")   // file_ch2 removed, кэш пуст
    assertTrue(r.unresolved); assertTrue(r.changes.none { it.isDeleted })
}
@Test fun fileOutsideRootIsSkipped() = runTest { /* parents=["otherApp"], у otherApp parents=["my_drive"] → changes пусто, unresolved=false */ }
@Test fun folderChangeMarksUnresolved() = runTest { /* изменение папки → unresolved=true */ }
@Test fun renamedKnownFileYieldsDeleteOldAndCreateNew() = runTest {
    resolver.registerPath(RemotePath("old.md"), GoogleDriveFile("f1", "old.md", "text/markdown", parents = listOf("mimir_root")))
    // change: f1 name=new.md parents=[mimir_root]
    val r = drive.getChanges("t1")
    assertEquals(listOf("old.md" to true, "new.md" to false), r.changes.map { it.path.value to it.isDeleted })
}
// SyncEngineUnresolvedFeedTest (фейк ChangeFeedStorage поверх InMemoryRemoteStorage, getChanges → unresolved=true)
@Test fun unresolvedFeedFallsBackToFullListing() = runTest {
    engine.syncNow(); engine.syncNow()     // второй прогон идёт через ленту
    assertEquals(2, fake.listAllCalls)
}
```

- [ ] **Шаг 2:** `rtk ./gradlew :libs:drive:jvmTest --tests '*GoogleDriveChangeFeedTest' :libs:core:jvmTest --tests '*SyncEngineUnresolvedFeedTest' --max-workers=4`. Ожидается: FAIL.
- [ ] **Шаг 3:** реализовать.
- [ ] **Шаг 4:** `rtk ./gradlew :libs:drive:allTests :libs:core:allTests --max-workers=4`. Ожидается: PASS.
- [ ] **Шаг 5:** `git commit -m "fix(drive): never fake paths for unresolvable feed changes; apply renames from the feed"`

### Задача 8: JS-клиенты — опрос через `peek`, токен до прогона

**Файлы:**
- Изменить:
  - `apps/obsidian-plugin/src/jsMain/kotlin/dev/mimir/obsidian/sync/PluginSyncController.kt`: ветка Timer/Resume и сохранение токена;
  - `apps/browser-extension/src/jsMain/kotlin/dev/mimir/extension/vault/ExtensionVaultCache.kt`: `checkChangeFeed`.
- Тест:
  - `apps/obsidian-plugin/src/jsTest/kotlin/dev/mimir/obsidian/sync/PluginSyncControllerTest.kt` — дописать;
  - `apps/browser-extension/src/jsTest/kotlin/dev/mimir/extension/vault/ExtensionVaultCacheTest.kt` — дописать или создать.

**Интерфейсы:**
- Использует: `ChangeFeedStorage.peekChanges` (задача 6).
- **Плагин:**
  - таймерная проверка — `feed.peekChanges(token)`; при `!hasChanges` состояние «актуально», токен = `nextToken`;
  - перед `engine.syncNow()` вызывается `val tokenBefore = feed.getLatestChangeToken()` (ошибки глотаются как сейчас, с пробросом `CancellationException`);
  - после успешного прогона сохраняется `tokenBefore`, а не токен, взятый после прогона.
- **Расширение:** `checkChangeFeed` использует `peekChanges`: `Unchanged(nextToken)` при `!hasChanges`, иначе `NeedsFullList(nextToken)`. Удаление при холодном кэше даёт `hasChanges = true`, то есть полный список.

- [ ] **Шаг 1: падающие тесты**

```kotlin
@Test fun changeTokenIsCapturedBeforeSync() = runTest {
    // фейковая лента и движок пишут события в общий список calls
    controller.syncNow(Trigger.Manual)
    assertEquals(listOf("getLatestChangeToken", "engine.syncNow"), calls.take(2))
    assertEquals("before", secrets.loadChangeToken())
}
@Test fun timerUsesPeek() = runTest { /* после Timer-триггера peek == 1, getChanges == 0 */ }
// ExtensionVaultCacheTest
@Test fun removalOnlyFeedForcesFullList() = runTest {
    val check = checkChangeFeed(fakeFeed(peek = ChangePeek(hasChanges = true, nextToken = "t2")), cachedToken = "t1")
    assertEquals(IncrementalSyncCheck.NeedsFullList("t2"), check)
}
```

- [ ] **Шаг 2:** `rtk ./gradlew :apps:obsidian-plugin:jsTest :apps:browser-extension:jsTest --max-workers=4`. Ожидается: FAIL.
- [ ] **Шаг 3:** реализовать.
- [ ] **Шаг 4:** те же задачи. Ожидается: PASS.
- [ ] **Шаг 5:** `git commit -m "fix(obsidian,extension): poll feed via peek and capture change token before sync"`

### Задача 9: локальная корзина вместо безвозвратного удаления

**Файлы:**
- Изменить:
  - `libs/core/src/commonMain/kotlin/dev/mimir/core/api/LocalVault.kt`: метод порта `trash(id)` с дефолтом;
  - `libs/core/src/commonMain/kotlin/dev/mimir/core/fs/FileSystemLocalVault.kt`: `trash`, `purgeTrash`;
  - `apps/obsidian-plugin/src/jsMain/kotlin/dev/mimir/obsidian/vault/ObsidianLocalVault.kt`: `trash`;
  - `libs/core/src/commonMain/kotlin/dev/mimir/core/sync/ActionExecutor.kt`: `DeleteLocal` вызывает `localVault.trash(action.localId)`;
  - `libs/core/src/commonMain/kotlin/dev/mimir/core/rules/SyncRules.kt`: `BUILTIN_EXCLUDES += ".mimir/**"`;
  - `DefaultSyncEngine.performSync`: один вызов `localVault.purgeTrash(clock.now() - 30.days)` в начале прогона.
- Тест:
  - `libs/core/src/jvmTest/kotlin/dev/mimir/core/fs/FileSystemLocalVaultTrashTest.kt`;
  - `apps/obsidian-plugin/src/jsTest/kotlin/dev/mimir/obsidian/vault/ObsidianLocalVaultTest.kt` — дописать;
  - `libs/core/src/commonTest/kotlin/dev/mimir/core/SyncEngineDeleteSafetyTest.kt` — дописать.

**Интерфейсы:**
- Создаёт в `interface LocalVault`:

```kotlin
/** Убирает файл из vault с возможностью восстановления; по умолчанию — обычное удаление. */
suspend fun trash(id: VaultFileId) = delete(id)
/** Удаляет из корзины всё, что старше [olderThan]; по умолчанию ничего не делает. */
suspend fun purgeTrash(olderThan: Instant) {}
```

- **`FileSystemLocalVault.trash`:**
  - атомарный `move` в `.mimir/trash/<yyyy-MM-dd в UTC от clock>/<путь>`;
  - при занятом имени — суффикс ` (2)`, ` (3)` и так далее перед расширением;
  - перед переносом `watcher?.markWrittenBySync(path)`;
  - символьные ссылки отвергаются как в `deleteByPath`.

  Конструктор получает `clock: Clock = Clock.System`, последним параметром.
- **`purgeTrash`** удаляет каталоги-даты старше границы рекурсивно.
- **`ObsidianLocalVault.trash`:** `fs.mkdir` родителя + `fs.rename(norm, ".trash/<путь>")` с тем же правилом суффиксов, `echo.mark(norm)`. `purgeTrash` не переопределяется: `.trash` — зона Obsidian.

- [ ] **Шаг 1: падающие тесты**

```kotlin
// FileSystemLocalVaultTrashTest (временный каталог)
@Test fun trashMovesFileUnderDatedFolderAndHidesIt() = runTest {
    vault.write("notes/a.md", "x".source()); vault.trash(vault.getEntry("notes/a.md")!!.id)
    assertTrue(exists(".mimir/trash/2026-11-15/notes/a.md")); assertNull(vault.getEntry("notes/a.md"))
    assertTrue(vault.list().none { it.relativePath.startsWith(".mimir") })
}
@Test fun secondTrashOfSamePathSameDayGetsSuffix() = runTest {
    /* дважды → "notes/a.md" и "notes/a (2).md" в той же дате */
}
@Test fun purgeRemovesOnlyOldDates() = runTest {
    /* каталоги 2026-10-01 и 2026-11-14, граница 2026-10-16 → остаётся только 2026-11-14 */
}
// SyncEngineDeleteSafetyTest
@Test fun deleteLocalGoesToTrash() = runTest {
    /* CountingLocalVault: trashCalls == 1, deleteCalls == 0 */
}
```

`CountingLocalVault` получает счётчик `trashCalls`. `InMemoryLocalVault.trash` остаётся дефолтным, то есть удалением.

- [ ] **Шаг 2:** `rtk ./gradlew :libs:core:jvmTest --tests '*FileSystemLocalVaultTrashTest' --tests '*SyncEngineDeleteSafetyTest' :apps:obsidian-plugin:jsTest --max-workers=4`. Ожидается: FAIL.
- [ ] **Шаг 3:** реализовать.
- [ ] **Шаг 4:** `rtk ./gradlew :libs:core:allTests :apps:obsidian-plugin:jsTest --max-workers=4`. Ожидается: PASS.
- [ ] **Шаг 5:** `git commit -m "feat(sync): move locally deleted files to a recoverable trash"`

### Задача 10: порог массового удаления в движке (`NeedsConfirmation`)

**Файлы:**
- Изменить:
  - `libs/core/src/commonMain/kotlin/dev/mimir/core/sync/SyncEngine.kt`: `SyncStatus.NeedsConfirmation`, `DeletionDecision`, `SyncEngine.resolvePendingDeletions`, `label()`;
  - `libs/core/src/commonMain/kotlin/dev/mimir/core/sync/RemoteExceptions.kt`: `MassDeletionException`;
  - `libs/core/src/commonMain/kotlin/dev/mimir/core/sync/DefaultSyncEngine.kt`: проверка порога после `buildPlan`, разовое решение.
- Тест: `libs/core/src/commonTest/kotlin/dev/mimir/core/MassDeletionGuardTest.kt`.

**Интерфейсы:**
- Создаёт (пакет `dev.mimir.core`):

```kotlin
// sealed interface SyncStatus:
data class NeedsConfirmation(val pendingDeletions: Int) : SyncStatus
enum class DeletionDecision { Delete, Keep }
class MassDeletionException(val count: Int) : Exception("…")
// interface SyncEngine:
suspend fun resolvePendingDeletions(decision: DeletionDecision) {}
// label(): NeedsConfirmation -> "Mimir: confirm deletion of $pendingDeletions files"
```

- **`DefaultSyncEngine`:**
  - после `buildPlan` считает `n = plan.actions.count { it is SyncAction.DeleteLocal }`;
  - если `n > max(50, ceil(0.10 × index.records.size))` и решения нет, бросает `MassDeletionException(n)` до `applyPlan`. Индекс при этом не меняется;
  - `syncNow` отображает исключение в `NeedsConfirmation(n)`, `outcome = "needs-confirmation"`;
  - `resolvePendingDeletions` запоминает решение на **один** следующий прогон:
    - `Delete` — план исполняется как есть;
    - `Keep` — каждый `DeleteLocal(path)` заменяется на `ForgetRecord(path)`. Файлы остаются локально, а следующий прогон загружает их обратно.

- [ ] **Шаг 1: падающие тесты**

```kotlin
@Test fun overThresholdStopsBeforeAnyDeletion() = runTest {
    // индекс 100 записей, удалённо исчезли 60 → DeleteLocal = 60 > max(50, 10)
    assertFailsWith<MassDeletionException> { engine.syncNow() }
    assertEquals(SyncStatus.NeedsConfirmation(60), engine.status.value)
    assertEquals(0, local.trashCalls)
}
@Test fun deleteDecisionAppliesOnce() = runTest {
    engine.resolvePendingDeletions(DeletionDecision.Delete); engine.syncNow()
    assertEquals(60, local.trashCalls)
}
@Test fun keepDecisionPreservesFilesAndReuploadsNextRun() = runTest {
    engine.resolvePendingDeletions(DeletionDecision.Keep); engine.syncNow()
    assertEquals(0, local.trashCalls); engine.syncNow()
    assertEquals(60, remote.writeCalls)
}
@Test fun smallVaultBelowFloorNeedsNoConfirmation() = runTest {
    // индекс 12, исчезли 10 → 10 ≤ max(50, 2)
    engine.syncNow(); assertEquals(SyncStatus.Idle, engine.status.value); assertEquals(10, local.trashCalls)
}
```

Окружение — `InMemoryRemoteStorage` + `CountingRemoteStorage` + `CountingLocalVault`, как в `SyncEngineDeleteSafetyTest`.

- [ ] **Шаг 2:** `rtk ./gradlew :libs:core:jvmTest --tests '*MassDeletionGuardTest' --max-workers=4`. Ожидается: FAIL.
- [ ] **Шаг 3:** реализовать в `:libs:core`. Код других модулей, где исчерпывающий `when` по `SyncStatus` перестанет компилироваться, правится в задачах 11 и 12. Поэтому на этом шаге собирается только `:libs:core`.
- [ ] **Шаг 4:** `rtk ./gradlew :libs:core:allTests --max-workers=4`. Ожидается: PASS.
- [ ] **Шаг 5:** `git commit -m "feat(sync): require confirmation before mass local deletion"`

### Задача 11: подтверждение через демон и клиент

**Файлы:**
- Изменить:
  - `libs/client/src/commonMain/kotlin/dev/mimir/client/DaemonService.kt`: `resolveDeletions`;
  - `DaemonDto.kt`: `DaemonStatusDto.pendingDeletions: Int? = null` с `@EncodeDefault(NEVER)`, `DaemonResolveDeletionsRequest(val decision: String)` со значениями `"delete"`/`"keep"`;
  - `libs/client/src/commonMain/kotlin/dev/mimir/client/HttpDaemonClient.kt`: код `"needs_confirmation"` → `SyncStatus.NeedsConfirmation(dto.pendingDeletions ?: 0)`, метод `resolveDeletions`;
  - `libs/runtime/src/commonMain/kotlin/dev/mimir/runtime/MimirRuntime.kt`: `resolveDeletions` вызывает `engine.resolvePendingDeletions(decision)`, затем `triggerSync()`;
  - `apps/daemon/src/main/kotlin/dev/mimir/daemon/Routes.kt`: `SyncStatus.code()` + `"needs_confirmation"`, `pendingDeletions` в `toStatusDto`, маршрут `POST /api/v1/sync/confirm-deletions`;
  - `apps/daemon/src/test/kotlin/dev/mimir/daemon/FakeDaemonService.kt`.
- Тест: `apps/daemon/src/test/kotlin/dev/mimir/daemon/RoutesTest.kt` и `libs/client/src/commonTest/kotlin/dev/mimir/client/HttpDaemonClientTest.kt` — дописать.

**Интерфейсы:**
- Использует: `SyncStatus.NeedsConfirmation`, `DeletionDecision`, `SyncEngine.resolvePendingDeletions` (задача 10).
- Создаёт: `suspend fun DaemonService.resolveDeletions(decision: DeletionDecision)`. Маршрут отвечает:
  - `202 {"status":"started"}`;
  - `400 DaemonErrorBody("Expected decision: delete or keep")`;
  - `412`, если синхронизация не настроена (как `/sync`).

- [ ] **Шаг 1: падающие тесты**

```kotlin
// RoutesTest
@Test fun statusExposesPendingDeletions() = testApplication {
    fake.status.value = SyncStatus.NeedsConfirmation(60)
    val dto = client.get("/api/v1/status").body<DaemonStatusDto>()
    assertEquals("needs_confirmation", dto.status); assertEquals(60, dto.pendingDeletions)
}
@Test fun confirmDeletionsForwardsDecision() = testApplication {
    val r = client.post("/api/v1/sync/confirm-deletions") { setBody("""{"decision":"keep"}""") }
    assertEquals(HttpStatusCode.Accepted, r.status); assertEquals(DeletionDecision.Keep, fake.lastDeletionDecision)
}
// HttpDaemonClientTest
@Test fun needsConfirmationStatusIsParsed() = runTest { /* dto status="needs_confirmation", pendingDeletions=60 → NeedsConfirmation(60) */ }
@Test fun idleStatusOmitsPendingDeletions() { /* JSON DaemonStatusDto без pendingDeletions → поле отсутствует в строке */ }
```

- [ ] **Шаг 2:** `rtk ./gradlew :apps:daemon:test --tests '*RoutesTest' :libs:client:allTests --max-workers=4`. Ожидается: FAIL.
- [ ] **Шаг 3:** реализовать.
- [ ] **Шаг 4:** `rtk ./gradlew :libs:client:allTests :libs:runtime:allTests :apps:daemon:test --max-workers=4`. Ожидается: PASS.
- [ ] **Шаг 5:** `git commit -m "feat(daemon): expose pending deletion confirmation over the HTTP API"`

### Задача 12: UX подтверждения и аномалий — `:libs:ui`, Android, Obsidian

**Файлы:**
- Изменить:
  - `libs/ui/src/commonMain/kotlin/dev/mimir/ui/model/MimirUiModel.kt`, `EngineMimirUiModel.kt`, `FakeMimirUiModel.kt`, а также реализация UI-модели поверх `DaemonService` (найти через `rtk rg -n ": MimirUiModel"`): `resolveDeletions(decision)`;
  - `libs/ui/src/commonMain/kotlin/dev/mimir/ui/screens/SyncTexts.kt`: тексты ниже, ветка в `phaseTitle`;
  - `libs/ui/src/commonMain/kotlin/dev/mimir/ui/screens/StatusScreen.kt`: баннер подтверждения с двумя кнопками и баннер аномалий;
  - `libs/ui/src/commonMain/kotlin/dev/mimir/ui/screens/TrayPopoverSections.kt`, `AndroidBanners.kt`, `components/MimirComponents.kt`: ветка `NeedsConfirmation` в исчерпывающих `when`;
  - `apps/android/src/main/kotlin/dev/mimir/android/notify/NotificationContent.kt`, `MimirApplication.kt`: уведомление;
  - `apps/obsidian-plugin/src/jsMain/kotlin/dev/mimir/obsidian/sync/PluginSyncController.kt` и `…/obsidian/ui/`: состояние `PluginState.NeedsConfirmation(count)` и модальное окно с двумя кнопками;
  - `libs/runtime/.../MimirRuntime.kt`: прочие исчерпывающие `when` по `SyncStatus`.
- Тест:
  - `libs/ui/src/desktopTest/kotlin/dev/mimir/ui/SyncTextsTest.kt`, `StatusScreenTest.kt` — дописать;
  - `apps/android/src/test/kotlin/dev/mimir/android/notify/NotificationContentTest.kt` — дописать;
  - `apps/obsidian-plugin/src/jsTest/…/PluginSyncControllerTest.kt` — дописать.

**Интерфейсы:**
- Использует: `SyncStatus.NeedsConfirmation`, `DeletionDecision`, `DaemonService.resolveDeletions`, `SyncProgress.anomalies`, `RemoteAnomaly`.
- Тексты (`SyncTexts`), дословно:
  - `fun confirmDeletionTitle(n: Int) = "В облаке удалено ${files(n)}. Удалить их и на этом устройстве?"`
  - `const val CONFIRM_DELETION_HINT = "Удалённое попадёт в корзину Mimir (.mimir/trash) и хранится 30 дней."`
  - `const val CONFIRM_DELETION_DELETE = "Удалить"`
  - `const val CONFIRM_DELETION_KEEP = "Оставить и загрузить обратно"`
  - `fun duplicateFolderWarning(path: String) = "В Google Drive несколько папок «$path». Mimir показывает их содержимое вместе — объедините их вручную в Drive."`
  - `fun duplicateFileWarning(path: String) = "В Google Drive несколько файлов «$path». Используется самый свежий, остальные не тронуты."`
  - `phaseTitle(NeedsConfirmation(n))` → `confirmDeletionTitle(n)`.
- Obsidian: те же тексты (плагин не зависит от `:libs:ui`; строки копируются в `obsidian/ui`). В модальном окне `Delete` → `engine.resolvePendingDeletions(Delete)` + прогон.
- Android: уведомление с заголовком `confirmDeletionTitle(n)`, по тапу открывается экран статуса.
- В настройках плагина Obsidian под полем `customClientId` (спека §9-9) — текст `"Свой client ID из другого проекта Google Cloud не видит файлы, загруженные Mimir с другим client ID: облако может показаться пустым."`

- [ ] **Шаг 1: падающие тесты**

```kotlin
// SyncTextsTest
@Test fun needsConfirmationTitle() =
    assertEquals("В облаке удалено 60 файлов. Удалить их и на этом устройстве?", SyncTexts.phaseTitle(SyncStatus.NeedsConfirmation(60), null))
// StatusScreenTest (compose desktopTest)
@Test fun confirmationBannerButtonsCallModel() = runComposeUiTest {
    val model = FakeMimirUiModel(status = SyncStatus.NeedsConfirmation(60))
    setContent { StatusScreen(model) }
    onNodeWithText("Оставить и загрузить обратно").performClick()
    assertEquals(DeletionDecision.Keep, model.lastDeletionDecision)
}
@Test fun duplicateFolderAnomalyShowsWarning() = runComposeUiTest { /* progress.anomalies = [DuplicateFolder "A"] → виден текст duplicateFolderWarning("A") */ }
// NotificationContentTest
@Test fun needsConfirmationNotification() { /* заголовок = confirmDeletionTitle(60) */ }
// PluginSyncControllerTest
@Test fun massDeletionMovesPluginToNeedsConfirmation() = runTest { /* фейковый движок бросает MassDeletionException(60) → state == PluginState.NeedsConfirmation(60) */ }
```

- [ ] **Шаг 2:** `rtk ./gradlew :libs:ui:desktopTest :apps:obsidian-plugin:jsTest --max-workers=4` (+ `:apps:android:testDebugUnitTest`, если есть Android SDK). Ожидается: FAIL.
- [ ] **Шаг 3:** реализовать. Компилятор находит все исчерпывающие `when` по `SyncStatus`, обработать каждый. Список мест: `rtk rg -n "SyncStatus.Offline ->" --type kotlin`.
- [ ] **Шаг 4:** визуальная проверка по скиллу `mimir-ui-test`: светлая и тёмная тема, баннер подтверждения и предупреждение о дубликате на экране статуса desktop. Скриншоты — в `.superpowers/sdd/2026-11-15-sync-performance-a-safety/`.
- [ ] **Шаг 5:** `rtk mise run build` (без Android SDK — с сообщением `Android SDK not found: skipping Android targets`). Ожидается: BUILD SUCCESSFUL.
- [ ] **Шаг 6:** `git commit -m "feat(ui): confirm mass deletions and warn about duplicate Drive folders"`

### Задача 13: финальная проверка фазы

**Файлы:** `AGENTS.md` (правила шифрования и синхронизации), `.context-init/`.

- [ ] **Шаг 1:** полный прогон: `rtk ./gradlew :libs:core:allTests :libs:drive:allTests :libs:runtime:allTests :libs:client:allTests :apps:daemon:test :apps:obsidian-plugin:jsTest :apps:browser-extension:jsTest :libs:ui:desktopTest --max-workers=4 && rtk mise run build`. Ожидается: всё зелёное.
- [ ] **Шаг 2:** в `AGENTS.md`, раздел «Шифрование и синхронизация», одна строка: «`DeleteLocal` переносит в `.mimir/trash` (Obsidian — `.trash`), порог массового удаления `max(50, 10%)` → `NeedsConfirmation`; ленту изменений мутирует только движок, планировщик и JS-таймеры зовут `peekChanges`; одноимённые папки Drive объединяются (каноническая — min `createdTime`, `id`)».
- [ ] **Шаг 3:** `rtk context-init update . --compact`, затем `rtk context-init check --compact`. Ожидается: дрейфа нет.
- [ ] **Шаг 4:** `rtk ./gradlew --stop`.
- [ ] **Шаг 5:** `git commit -m "docs: record sync safety invariants for duplicate folders, trash and change feed"`
- [ ] **Шаг 6:** ручная процедура Ф0 (спека §4 Ф0, «ручная процедура замера»):
  - демон с `MIMIR_SYNC_TRACE=1` на тестовом аккаунте и vault ≥ 2 000 файлов;
  - строку `sync-run …` записать в `.superpowers/sdd/2026-11-15-sync-performance-a-safety/progress.md` как `Ruling: baseline`.

  Это вход для плана C (значения пейсера) и проверка гипотез H1–H5 ресерча.

---

## Инварианты Mimir

**Платформы.**
- Ядро и адаптер Drive — `commonMain`; метрики, канонизация и `peekChanges` работают на JVM, Android и JS.
- Корзина: `FileSystemLocalVault` (desktop, Android, Docker) и `ObsidianLocalVault` (`.trash`). Расширение не удаляет локальные файлы, поэтому корзина его не касается.
- `MIMIR_SYNC_TRACE` — только демон и Docker, через env.
- Подтверждение удаления доступно в desktop/web-ui (экран статуса), через API демона (headless), в Android (уведомление → экран статуса) и в Obsidian (модальное окно).
- Ручная проверка: Arch (desktop), VM `win11` (`mise run win:test`) — корзина на NTFS (move в пределах тома), Android — `.mimir/trash` в каталоге vault.

**Дизайн.**
- **Порты с дефолтами:** `drainAnomalies`, `peekChanges`, `RemoteChangesResult.unresolved`, `LocalVault.trash`/`purgeTrash`, `SyncEngine.resolvePendingDeletions`.
- **Декоратор:** метрики встроены в `DriveHttpClient` и передаются из composition root (`EngineAssembler`).
- **Состояние адаптера:** алиасы папок и эхо собственных записей живут в `:libs:drive`.
- **План → исполнение:** порог проверяется между планом и исполнением, решение `Keep` переписывает план (`DeleteLocal` → `ForgetRecord`), а не обходит его.
- В core нет проверки типа адаптера.

**IO.**
- Метрики не добавляют запросов.
- `peekChanges` — `changes.list` (100 ед./страница) с узким `fields`, тот же объём, что и сейчас у планировщика, но без живых `GET files/{parent}` на разрешение путей.
- Канонизация не добавляет запросов в `listAll`. Поиск в алиасах — тот же один `files.list`, но с `or` по родителям.
- Fallback `unresolved` → `listAll` (P страниц) — только при неразрешимом изменении.
- Корзина — `move` в пределах тома, без копирования.
- Порог проверяется до любой записи.

**UX.**
- Новое состояние «подтвердите удаление» с двумя явными действиями и пояснением о корзине.
- Предупреждения о дубликатах в Drive с путём.
- Никакого тихого удаления.
- Тексты на русском, через `SyncTexts`; визуальная проверка в светлой и тёмной теме по `mimir-ui-test`.
