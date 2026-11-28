# Спецификация: Панель настроек Mimir (`:libs:client`, `:libs:runtime`, `:apps:daemon`, `:libs:ui`, `:apps:desktop`, `:apps:android`, `:apps:web-ui`)

**Дата:** 2026-11-15  
**Статус:** Draft (ожидает согласования открытых вопросов)  
**Область:** `libs/client`, `libs/runtime`, `apps/daemon`, `libs/ui`, `apps/desktop`, `apps/android`, `apps/web-ui`, `design/tokens.json`

---

## 1. Контекст и цель

### 1.1 Проблема
На текущий момент пользователь задаёт базовые параметры только при первом запуске через [`SetupWizardScreen`](file:///home/gidragir/projects/mimir/libs/ui/src/commonMain/kotlin/dev/mimir/ui/screens/SetupWizardScreen.kt) (`vaultPath`, вход в Google, пароль шифрования). После завершения мастера на [`StatusScreen`](file:///home/gidragir/projects/mimir/libs/ui/src/commonMain/kotlin/dev/mimir/ui/screens/StatusScreen.kt) кнопка «Настроить Mimir» скрывается (`if (vaultPath == null || email == null || isLocked)`), а в общем UI (`libs/ui`) полностью отсутствует экран редактирования параметров синхронизации и клиента.

При этом движок и конфигурация уже поддерживают ряд настроек на уровне [`DaemonConfig`](file:///home/gidragir/projects/mimir/apps/daemon/src/main/kotlin/dev/mimir/daemon/DaemonConfig.kt), [`RuntimeConfig`](file:///home/gidragir/projects/mimir/libs/runtime/src/commonMain/kotlin/dev/mimir/runtime/RuntimeConfig.kt) и [`JsonRuntimeSettingsStore`](file:///home/gidragir/projects/mimir/libs/runtime/src/commonMain/kotlin/dev/mimir/runtime/JsonRuntimeSettingsStore.kt):
- `syncParallelism` (`1..16`, по умолчанию `4`) — количество одновременных операций передачи в [`DefaultSyncEngine`](file:///home/gidragir/projects/mimir/libs/core/src/commonMain/kotlin/dev/mimir/core/sync/DefaultSyncEngine.kt);
- `syncIntervalSeconds` (`> 0`, по умолчанию `30L`) — интервал тиков планировщика [`SyncScheduler`](file:///home/gidragir/projects/mimir/libs/runtime/src/commonMain/kotlin/dev/mimir/runtime/SyncScheduler.kt);
- `vaultPath` (`String?`) — путь к локальному хранилищу заметок;
- `rootFolder` (по умолчанию `"MimirVault"`) — имя корневой папки в Google Drive в [`DrivePathResolver`](file:///home/gidragir/projects/mimir/libs/drive/src/commonMain/kotlin/dev/mimir/drive/path/DrivePathResolver.kt);
- `updateCheck` (`Boolean`, по умолчанию `true` в `DaemonConfig`) — включение фоновой проверки обновлений.

Для изменения любого из этих параметров сейчас приходится вручную править `config.json` или `settings.json` и перезапускать процесс, а в Docker/удалённом демоне пользователь не видит, какие параметры переопределены переменными окружения `MIMIR_*`.

### 1.2 Цели
1. Добавить единый экран настроек (`SettingsScreen`) в `:libs:ui` (Compose Multiplatform), доступный с `StatusScreen` в любой момент (и через `Destination.Settings`).
2. Провести настройки через сквозной контракт [`DaemonService`](file:///home/gidragir/projects/mimir/libs/client/src/commonMain/kotlin/dev/mimir/client/DaemonService.kt) (`:libs:client`) и HTTP API демона (`GET /api/v1/settings`, `PATCH /api/v1/settings`) с единой реализацией в [`MimirRuntime`](file:///home/gidragir/projects/mimir/libs/runtime/src/commonMain/kotlin/dev/mimir/runtime/MimirRuntime.kt) и [`HttpDaemonClient`](file:///home/gidragir/projects/mimir/libs/client/src/commonMain/kotlin/dev/mimir/client/HttpDaemonClient.kt).
3. Поддержать отображение переопределений из переменных окружения `MIMIR_*` (для Docker, systemd, `DaemonConfig`) с блокировкой редактирования заблокированных полей в UI и защитой от перезаписи секретов при сохранении `config.json`.
4. Реализовать безопасное применение изменений в `MimirRuntime`: мгновенное для `updateCheck` и отложенную/безопасную пересборку [`AssembledEngine`](file:///home/gidragir/projects/mimir/libs/runtime/src/commonMain/kotlin/dev/mimir/runtime/EngineAssembler.kt) без обрыва активного прогона синхронизации (`SyncStatus.Syncing`).
5. Предусмотреть явное предупреждение о квотах Google Drive при выборе высокого `syncParallelism` (`> 4`) и подтверждение при смене `vaultPath` / `rootFolder`.

### 1.3 Не-цели и границы
- **Секреты и OAuth-конфигурация** (`token`, `password`, `passwordFile`, `googleDesktopClientId/Secret`, `googleDeviceClientId/Secret`) **не** передаются через `/api/v1/settings` и не редактируются в панели настроек (смена пароля/входа — через мастер `SetupWizardScreen`).
- **Сетевые параметры бинда демона** (`bind`, `port`, `configDir`) требуют рестарта процесса и остаются конфигурацией запуска (`DaemonConfig` / `MIMIR_BIND` / `MIMIR_PORT`).
- **Автономные JS-клиенты** (`apps/obsidian-plugin` и `apps/browser-extension`) не используют Compose `libs/ui` и имеют собственную архитектуру настроек (см. § 4.3).

---

## 2. Рассмотренные подходы (Approaches)

| Подход | Описание | Компромиссы | Решение |
|---|---|---|---|
| **1. Локальное редактирование файлов из платформенных точек входа** | UI вызывает колбэк в `apps/desktop` / `apps/android`, который правит `config.json` / `settings.json` и перезапускает `MimirRuntime`. | Не работает для `apps/web-ui`, Docker-демона и `DesktopBackend.Mode.RemoteDaemon`; дублирует валидацию на каждой платформе. | **Отклонён** |
| **2. Немедленный `teardown()` или рестарт демона при сохранении** | При `PATCH /api/v1/settings` сразу вызывается `teardown()` с `cancelRunner = true` и `rebuild()`. | Обрывает идущую синхронизацию посреди передачи файлов, тратит лишние вызовы Drive API; в Docker перезапуск процесса рвёт SSE и контейнер. | **Отклонён** |
| **3. Единый контракт `DaemonService` + `RuntimeSettingsStore` + безопасный reload в `MimirRuntime`** | DTO и методы в `:libs:client`, HTTP-маршруты `GET`/`PATCH /api/v1/settings` в `Routes.kt`, хранение в `RuntimeSettingsStore` (`DaemonSettingsStore` / `JsonRuntimeSettingsStore`), пересборка `AssembledEngine` после завершения активного прогона. | Требует небольшого расширения `RuntimeSettingsStore`, `DaemonHttpTransport` (поддержка `PATCH`) и CORS `HttpMethod.Patch` в `Routes.kt`. | **Выбран** |

---

## 3. Архитектура, контракты и обратная совместимость

### 3.1 Поток данных (UDF + Фасад/Заместитель)
Схема повторяет эталонный паттерн проекта (`DaemonService` ← `MimirRuntime` / `HttpDaemonClient`, `DaemonServiceUiModel` → `MimirUiModel`):

```text
SettingsScreen (:libs:ui)
   │  читает settings: StateFlow<UiSettings?>, вызывает updateSettings(UiSettingsUpdate)
   ▼
MimirUiModel / DaemonServiceUiModel (:libs:ui)
   │  маппит DTO ↔ UI-состояние; сохраняет нечувствительность UI к транспорту
   ▼
DaemonService (:libs:client)
   ├── InProcess / Android: MimirRuntime (:libs:runtime) ──► RuntimeSettingsStore
   │                                                          ├── DaemonSettingsStore (config.json + MIMIR_*)
   │                                                          └── JsonRuntimeSettingsStore (settings.json)
   └── Remote / Web-UI: HttpDaemonClient (:libs:client) ──► GET/PATCH /api/v1/settings (Routes.kt)
```

### 3.2 Контракты DTO (`libs/client/.../DaemonDto.kt`)
В соответствии с инвариантом разделяемых DTO, все опциональные поля с дефолтами помечаются `@OptIn(ExperimentalSerializationApi::class)` и `@EncodeDefault(EncodeDefault.Mode.NEVER)`:

```kotlin
/** Имена параметров конфигурации; сериализуются в JSON как стабильные wire-строки. */
enum class DaemonSettingKey {
    VAULT_PATH,
    SYNC_INTERVAL_SECONDS,
    SYNC_PARALLELISM,
    ROOT_FOLDER,
    UPDATE_CHECK,
}

@OptIn(ExperimentalSerializationApi::class)
@Serializable
data class DaemonSettingsDto(
    val vaultPath: String? = null,
    val syncIntervalSeconds: Long,
    val syncParallelism: Int,
    val rootFolder: String,
    val updateCheck: Boolean = true,
    /**
     * Карта переопределённых параметров: ключ — имя поля в JSON (`vaultPath`, `syncIntervalSeconds`,
     * `syncParallelism`, `rootFolder`, `updateCheck`), значение — имя переменной окружения (`MIMIR_*`).
     */
    @EncodeDefault(EncodeDefault.Mode.NEVER)
    val envOverrides: Map<String, String> = emptyMap(),
    /** Идёт пересборка движка или отложенное применение после текущего прогона синхронизации. */
    @EncodeDefault(EncodeDefault.Mode.NEVER)
    val pendingApply: Boolean = false,
)

@OptIn(ExperimentalSerializationApi::class)
@Serializable
data class DaemonSettingsUpdateDto(
    @EncodeDefault(EncodeDefault.Mode.NEVER)
    val vaultPath: String? = null,
    @EncodeDefault(EncodeDefault.Mode.NEVER)
    val syncIntervalSeconds: Long? = null,
    @EncodeDefault(EncodeDefault.Mode.NEVER)
    val syncParallelism: Int? = null,
    @EncodeDefault(EncodeDefault.Mode.NEVER)
    val rootFolder: String? = null,
    @EncodeDefault(EncodeDefault.Mode.NEVER)
    val updateCheck: Boolean? = null,
)
```

**Обратная совместимость:**
- Старые клиенты, читающие `/api/v1/status` или `DaemonErrorBody`, не затрагиваются.
- Новый клиент против старого демона, где `/api/v1/settings` ещё не реализован (`404 Not Found`), корректно переводит панель настроек в состояние «Не поддерживается подключённой версией демона» без падения основного экрана статуса.
- Существующие файлы `config.json` и `settings.json` без поля `updateCheck` читаются с дефолтом `updateCheck = true` (`Json { ignoreUnknownKeys = true }`).

### 3.3 Методы `DaemonService` и HTTP API демона
В [`DaemonService`](file:///home/gidragir/projects/mimir/libs/client/src/commonMain/kotlin/dev/mimir/client/DaemonService.kt):
- `val settingsFlow: StateFlow<DaemonSettingsDto?>` — реактивный снимок текущих настроек (включая `envOverrides` и `pendingApply`).
- `suspend fun getSettings(): DaemonSettingsDto` — принудительное чтение актуального снимка.
- `suspend fun updateSettings(update: DaemonSettingsUpdateDto): DaemonSettingsDto` — валидация, сохранение и запуск применения в `MimirRuntime`.

В [`Routes.kt`](file:///home/gidragir/projects/mimir/apps/daemon/src/main/kotlin/dev/mimir/daemon/Routes.kt):
- Добавить `allowMethod(HttpMethod.Patch)` в `install(CORS)` (и метод `patch` / `patchJson` в [`DaemonHttpTransport`](file:///home/gidragir/projects/mimir/libs/client/src/commonMain/kotlin/dev/mimir/client/DaemonHttpTransport.kt)).
- `GET /api/v1/settings` → `200 OK` с `DaemonSettingsDto`.
- `PATCH /api/v1/settings` → проверка `isTrustedCaller(call, config)` (как в [`UpdateRoutes.kt`](file:///home/gidragir/projects/mimir/apps/daemon/src/main/kotlin/dev/mimir/daemon/UpdateRoutes.kt), чтобы случайный сайт без CORS preflight не менял `vaultPath`/`rootFolder`), декодирование `DaemonSettingsUpdateDto`, вызов `service.updateSettings(request)`.
  - Коды ошибок:
    - `400 Bad Request` (`DaemonErrorBody`) — ошибка валидации (`syncParallelism` вне `1..16`, `syncIntervalSeconds <= 0`, пустой/невалидный `rootFolder`, несуществующая папка `vaultPath`);
    - `409 Conflict` (`DaemonErrorBody`) — попытка изменить параметр, зафиксированный переменной окружения `MIMIR_*` (или смена пути `vaultPath`/`rootFolder`, требующая подтверждения при активной синхронизации).
- В SSE-потоке `/api/v1/events` дополнительно подписаться на `service.settingsFlow.drop(1)` (или отдельное событие `event: settings`, либо обновление через `getSettings()` после `PATCH` + триггер в SSE) — обновление `pendingApply` сразу дойдёт до всех открытых клиентов (`desktop`, `web-ui`).

### 3.4 Правила валидации
Единая чистая валидация реализуется в `:libs:runtime` (переиспользуется в UI через правила/тексты и гарантируется бэкендом перед записью):

| Параметр | Ограничение (hard) | Порог предупреждения (soft) | Поведение при ошибке |
|---|---|---|---|
| `syncParallelism` | Целое число `1..16` (согласовано с `DefaultSyncEngine` и `DaemonConfig.applyEnv`) | `> 4`: предупреждение о возможных ограничениях скорости со стороны Google Drive | `400 Bad Request` / ошибка под полем ввода |
| `syncIntervalSeconds` | Целое число `>= 1` (`1..86400`), согласовано с `DaemonConfig.applyEnv` (`> 0`) | `< 10`: предупреждение о частых фоновых запросах к Drive и нагрузке на батарею | `400 Bad Request` / ошибка под полем ввода |
| `rootFolder` | Непустая строка после `trim()`, без символов `/`, `\`, `\u0000` и длины `<= 255` | Смена значения при существующем `index.json` требует подтверждения | `400 Bad Request` |
| `vaultPath` | Непустая строка после `trim()`, существующий каталог (`Files.isDirectory`) | Смена значения при существующем `index.json` требует подтверждения | `400 Bad Request` |
| `updateCheck` | `Boolean` | — | `400 Bad Request` при невалидном JSON |

---

## 4. Хранение, применение в `MimirRuntime` и кросс-платформенность

### 4.1 Хранилище настроек и приоритет `MIMIR_*`
1. **Расширение `RuntimeConfig` и `RuntimeSettingsStore`** ([`RuntimeConfig.kt`](file:///home/gidragir/projects/mimir/libs/runtime/src/commonMain/kotlin/dev/mimir/runtime/RuntimeConfig.kt)):
   - Добавить `val updateCheck: Boolean = true` в `RuntimeConfig` и `SettingsFile` внутри [`JsonRuntimeSettingsStore`](file:///home/gidragir/projects/mimir/libs/runtime/src/commonMain/kotlin/dev/mimir/runtime/JsonRuntimeSettingsStore.kt).
   - Добавить `val envOverrides: Map<String, String> = emptyMap()` в `RuntimeConfig` (или отдельный метод `envOverrides(): Map<String, String>` в `RuntimeSettingsStore`, по умолчанию `emptyMap()`).
   - Добавить метод `fun update(transform: (RuntimeConfig) -> RuntimeConfig): RuntimeConfig` в `RuntimeSettingsStore` (сохраняя `saveVaultPath(path)` как обёртку для совместимости).
2. **`DaemonSettingsStore`** ([`DaemonConfig.kt`](file:///home/gidragir/projects/mimir/apps/daemon/src/main/kotlin/dev/mimir/daemon/DaemonConfig.kt)):
   - Хранит `envOverrides: Map<String, String>`, вычисленные при `DaemonConfig.load(env = ...)`:
     - `MIMIR_VAULT` → `"vaultPath"`
     - `MIMIR_SYNC_INTERVAL` → `"syncIntervalSeconds"`
     - `MIMIR_SYNC_PARALLELISM` → `"syncParallelism"`
     - `MIMIR_ROOT_FOLDER` → `"rootFolder"`
     - `MIMIR_UPDATE_CHECK` → `"updateCheck"`
   - При записи настроек в `config.json`: читает чистый файл через `DaemonConfig.readFile(configDir)` (чтобы **никогда** не записать секреты `MIMIR_TOKEN`, `MIMIR_PASSWORD` или env-значения в файл), обновляет разрешённые поля и вызывает `.save(configDir)` с `ownerOnly = true` (POSIX `0600`).
   - Примечание по `configureVault(...)` (мастер первого запуска): если `MIMIR_VAULT` задан в окружении, `SettingsScreen` показывает его как переопределённый (`envOverrides["vaultPath"] = "MIMIR_VAULT"`) и запрещает редактирование через форму настроек, сохраняя совместимость со стартом контейнеров Docker.
3. **Приоритет при запуске и обновлении:**
   - Переменные окружения `MIMIR_*` имеют высший приоритет над `config.json`.
   - Попытка изменить через `PATCH /api/v1/settings` поле, присутствующее в `envOverrides`, отклоняется с `409 Conflict` (`DaemonErrorBody("Setting '<field>' is locked by environment variable <ENV>")`).

### 4.2 Применение изменений в `MimirRuntime` и взаимодействие с активной синхронизацией
Поведение каждого параметра при сохранении:

| Параметр | Нужно ли пересобирать `AssembledEngine` | Влияние на активную синхронизацию (`SyncStatus.Syncing`) | Поведение при изменении |
|---|---|---|---|
| `updateCheck` | Нет | Применяется мгновенно | `MimirRuntime` управляет флагом `updatesEnabled`: при `false` останавливает `UpdateScheduler` и переводит `UpdateFacade` в статус `DISABLED`; при `true` (если передан реальный `UpdateManager`, а не `DisabledUpdateManager`) запускает `UpdateScheduler`. |
| `syncIntervalSeconds` | Да (`SyncScheduler` хранит `val syncInterval`) | Отложенная пересборка после завершения текущего прогона | Новый интервал применяется сразу в `AssembledEngine.scheduler` при следующей сборке. |
| `syncParallelism` | Да (`DefaultSyncEngine` хранит `parallelism` в конструкторе) | Отложенная пересборка после завершения текущего прогона | Пересоздаёт `DefaultSyncEngine` с новым числом параллельных воркеров. |
| `rootFolder` | Да (`DrivePathResolver` кеширует `rootFolderName` и ID папок) | **Небезопасно менять во время прогона** (риск смешения индекса); отложенная пересборка / запрет смены пока `Syncing` | Пересборка с новым `DrivePathResolver`; при смене `rootFolder` устанавливается `holdInitialSync = true` и перепроверяется канарейка/состояние. |
| `vaultPath` | Да (`FileSystemLocalVault`, `VaultWatcher`, `ConflictTracker`) | **Небезопасно менять во время прогона**; отложенная пересборка / запрет смены пока `Syncing` | Обновление `ConflictTracker`, `holdInitialSync`, пересборка движка. |

**Механизм безопасной пересборки (`pendingRebuild`) в [`MimirRuntime`](file:///home/gidragir/projects/mimir/libs/runtime/src/commonMain/kotlin/dev/mimir/runtime/MimirRuntime.kt):**
1. При изменении параметров, требующих пересборки движка (`syncIntervalSeconds`, `syncParallelism`, `rootFolder`, `vaultPath`):
   - Новые значения **сразу** сохраняются в `RuntimeSettingsStore` и в `config` в памяти.
   - Если `assembled?.scheduler?.isRunning != true && _status.value != SyncStatus.Syncing`:
     - выполняется `rebuildLenient()` под `buildMutex` (как обычно).
   - Если идёт активный прогон (`SyncStatus.Syncing` или `scheduler.isRunning`):
     - выставляется флаг `pendingRebuild = true` (отражается в `settingsFlow.value.pendingApply = true`).
     - `scheduler.stop(cancelRunner = false)` и `watcher.stop()` останавливают *новые* триггеры, **не прерывая** текущий прогон (аналогично паттерну [`quiesceForUpdate`](file:///home/gidragir/projects/mimir/libs/runtime/src/commonMain/kotlin/dev/mimir/runtime/MimirRuntime.kt#L166-L177)).
     - В фоновой корутине под `scope` ожидается завершение текущего прогона (через `scheduler.pause(timeout)` или реактивно по переходу `status` из `Syncing`), после чего вызывается `rebuildLenient()`, сбрасывается `pendingRebuild = false`, а `scheduler.resume()` / `scheduler.start()` запускают планировщик уже с новыми настройками.
2. Защита от повторного/параллельного обновления настроек: операции чтения/записи `updateSettings` сериализуются через `settingsMutex` (или `buildMutex` для фазы применения), исключая гонки.
3. Изменение `Apps/Daemon`: в [`Main.kt`](file:///home/gidragir/projects/mimir/apps/daemon/src/main/kotlin/dev/mimir/daemon/Main.kt) [`createDaemonUpdateManager`](file:///home/gidragir/projects/mimir/apps/daemon/src/main/kotlin/dev/mimir/daemon/Main.kt#L57-L63) должен создавать `UpdateManager` (при наличии платформенного аппликера), передавая начальное состояние `updateCheck` в `MimirRuntime` / `UpdateFacade` / [`UpdateRoutes.kt`](file:///home/gidragir/projects/mimir/apps/daemon/src/main/kotlin/dev/mimir/daemon/UpdateRoutes.kt), чтобы включение `updateCheck` из `false` в `true` в рантайме работало без перезапуска демона.

### 4.3 Кросс-платформенный охват и поведение клиентов
1. **Desktop (`apps/desktop`) — `InProcess`, `InProcessWithoutApi`, `RemoteDaemon`:**
   - Работает единый экран `SettingsScreen` через `DaemonServiceUiModel`.
   - Выбор `vaultPath` использует нативный `LocalFolderPicker.current` (`WindowsFolderPicker` / `MacFolderPicker` / `PortalFolderPicker` → `zenity`/`kdialog` → AWT fallback).
   - В режиме `RemoteDaemon` изменения отправляются по HTTP (`PATCH /api/v1/settings`) и применяются в процессе-демоне; локальный `LocalFolderPicker` скрывается или снабжается подсказкой, если демон запущен не на `127.0.0.1`.
2. **Web-UI (`apps/web-ui`) и Docker-демон (`apps/daemon`):**
   - `apps/web-ui` получает и сохраняет настройки через `HttpDaemonClient` (`/api/v1/settings`).
   - Поскольку `LocalFolderPicker.current == null` в Wasm, для `vaultPath` отображается только текстовое поле ввода (без кнопки «Обзор…», аналогично [`VaultStep.kt`](file:///home/gidragir/projects/mimir/libs/ui/src/commonMain/kotlin/dev/mimir/ui/screens/setup/VaultStep.kt#L151)).
   - В Docker параметры, переданные через `MIMIR_*`, приходят в `envOverrides` и отображаются как заблокированные с указанием переменной окружения.
3. **Android (`apps/android`):**
   - Использует `MimirRuntime` напрямую с [`JsonRuntimeSettingsStore`](file:///home/gidragir/projects/mimir/libs/runtime/src/commonMain/kotlin/dev/mimir/runtime/JsonRuntimeSettingsStore.kt).
   - Выбор `vaultPath` вызывает системный `DocumentsUI` через `rememberAndroidFolderPicker` (`LocalFolderPicker`).
   - **Фоновый интервал:** в активном режиме (foreground) используется `syncIntervalSeconds` из `SyncScheduler`; в фоне Android управляет расписанием через [`SyncWorkScheduler`](file:///home/gidragir/projects/mimir/apps/android/src/main/kotlin/dev/mimir/android/work/SyncWorkScheduler.kt) (`WorkManager`, системный минимум 15 минут). В UI под полем интервала на платформах с `backgroundSync != null` показывается краткая заметка, что интервал действует, пока приложение открыто, а в фоне расписанием управляет система.
   - `MimirApp` обеспечивает `safeDrawingPadding()`, `LocalBackHandler` (системная кнопка «Назад» возвращает на `StatusScreen`) и сенсорные мишени `>= 48.dp` (`LocalTouchInput.current == true`).
4. **Автономные JS-клиенты (вне единого `libs/ui` Compose-экрана):**
   - **Obsidian Plugin (`apps/obsidian-plugin`):** имеет собственный DOM-экран [`MimirSettingTab`](file:///home/gidragir/projects/mimir/apps/obsidian-plugin/src/jsMain/kotlin/dev/mimir/obsidian/ui/MimirSettingTab.kt) поверх [`PluginSettingsStore`](file:///home/gidragir/projects/mimir/apps/obsidian-plugin/src/jsMain/kotlin/dev/mimir/obsidian/state/PluginSettings.kt) (`rootFolder`, `parallelism` `1..4`, `forceSyncWithDaemon`, `customClientId/Secret`). Когда запущен локальный демон Mimir Desktop, плагин уступает ему. В скоуп Compose-панели `SettingsScreen` не входит; остаётся на `MimirSettingTab`.
   - **Browser Extension (`apps/browser-extension`):** автономное MV3-расширение с DOM-рендером [`PopupDomView`](file:///home/gidragir/projects/mimir/apps/browser-extension/src/jsMain/kotlin/dev/mimir/extension/ui/PopupDomView.kt) и чтением `settings.rootFolder` в [`Popup.kt`](file:///home/gidragir/projects/mimir/apps/browser-extension/src/jsMain/kotlin/dev/mimir/extension/Popup.kt#L76) из `chrome.storage.local`. Не использует `DaemonService` и `libs/ui`; в скоуп данной спецификации не входит (при необходимости настройки расширения проектируются отдельно в DOM).

---

## 5. UI/UX дизайн в `:libs:ui`

### 5.1 Навигация и точка входа
- В [`Destination.kt`](file:///home/gidragir/projects/mimir/libs/ui/src/commonMain/kotlin/dev/mimir/ui/Destination.kt) добавляется `Destination.Settings` (`fromString("settings")`).
- В [`MimirApp.kt`](file:///home/gidragir/projects/mimir/libs/ui/src/commonMain/kotlin/dev/mimir/ui/MimirApp.kt) в `private enum class Screen` добавляется `Screen.Settings`, с поддержкой `LocalBackHandler` (возврат на `Screen.Status`).
- В [`StatusScreen.kt`](file:///home/gidragir/projects/mimir/libs/ui/src/commonMain/kotlin/dev/mimir/ui/screens/StatusScreen.kt) в верхнем заголовке (рядом с `MimirStatusBadge`) или в строке действий размещается кнопка-иконка / компактная кнопка `Settings` (`MimirIcons.Settings`, `contentDescription = SettingsTexts.OPEN_SETTINGS`, `testTag("open_settings_button")`), доступная **всегда** (независимо от того, настроен ли vault), кроме случаев, когда модель не поддерживает настройки (`EngineMimirUiModel` возвращает `settings = null` / `supportsSettings = false` — кнопка скрыта, чтобы не показывать неработающий функционал).

### 5.2 Структура и компоненты `SettingsScreen`
Экран размещается в прокручиваемом `Column` с шириной контента до `640.dp` по центру (внутри контейнера `MimirApp`), отступами `MimirTokens.Space24` и шагом `MimirTokens.Space16`. Используются только фирменные компоненты [`MimirComponents.kt`](file:///home/gidragir/projects/mimir/libs/ui/src/commonMain/kotlin/dev/mimir/ui/components/MimirComponents.kt), [`MimirIcons.kt`](file:///home/gidragir/projects/mimir/libs/ui/src/commonMain/kotlin/dev/mimir/ui/components/MimirIcons.kt) и [`MimirTokens.kt`](file:///home/gidragir/projects/mimir/libs/ui/src/commonMain/kotlin/dev/mimir/ui/MimirTokens.kt).

**Новый токен и иконки:**
- В [`design/tokens.json`](file:///home/gidragir/projects/mimir/design/tokens.json) добавляется семантический токен `colors.status.warning` (например, `#E5A93C`) и регенерируется `MimirTokens.kt` через `node design/generate-tokens.mjs` — без `Color(0x…)` в коде экранов.
- В [`MimirIcons.kt`](file:///home/gidragir/projects/mimir/libs/ui/src/commonMain/kotlin/dev/mimir/ui/components/MimirIcons.kt) добавляются векторные Lucide-иконки: `Settings` (шестерёнка), `ArrowLeft` (назад), `AlertTriangle` (предупреждение о квотах / разрушительном действии), `Minus`, `Plus` (для степпера потоков). Emoji запрещены.

**Карточки на экране:**
1. **Верхняя панель:** кнопка «Назад» (`MimirButtonVariant.Ghost`, `MimirIcons.ArrowLeft`) + заголовок `SettingsTexts.TITLE` («Настройки»).
2. **Карточка «Хранилище» (`MimirCard`):**
   - *Папка на устройстве (`vaultPath`):* заголовок над полем; строка высоты `56.dp` с `MimirTextField` (`placeholder`, без внутреннего `label` во избежание ступеньки по высоте) + кнопка «Обзор…» (`MimirButtonVariant.Secondary`, высота `56.dp`, скрыта при `LocalFolderPicker.current == null`). Блокировка всего шага на время `picking = true` (паттерн `VaultStep`).
   - *Папка в Google Drive (`rootFolder`):* заголовок над полем, `MimirTextField` (`placeholder = "MimirVault"`), пояснение под полем.
   - Если `vaultPath` или `rootFolder` изменены относительно сохранённых значений — инлайн-предупреждение с последствиями (смена папки перезапустит сверку файлов; при существующем хранилище потребуется подтверждение).
3. **Карточка «Синхронизация» (`MimirCard`):**
   - *Интервал синхронизации (`syncIntervalSeconds`):* быстрые чипы/кнопки выбора (`15 с`, `30 с`, `1 мин`, `5 мин`) + числовое поле ввода в секундах с отображением человекочитаемой длительности (`SyncTexts.duration(...)`). На Android/при `backgroundSync != null` — подпись о системном фоновом расписании.
   - *Параллельные потоки (`syncParallelism`):* компактный степпер `-` / значение (`1..16`) / `+` (или выбор с шагом 1, высота контролов `>= 48.dp` на touch).
   - **Предупреждение о квотах Google Drive:** при `syncParallelism > 4` отображается баннер с цветом `MimirTokens.StatusWarning` и иконкой `MimirIcons.AlertTriangle`: *«Высокое число потоков может вызывать временные ограничения со стороны Google Drive. Рекомендуемое значение — от 2 до 4.»* (без технических терминов вроде `429`, `API`, `rateLimitExceeded`).
4. **Карточка «Обновления и подключение» (`MimirCard`):**
   - Переключатель `updateCheck` («Автоматически проверять обновления»).
   - Информация об аккаунте (`accountEmail`) и кнопка `MimirButtonVariant.Secondary` «Открыть мастер настройки» (`onOpenSetup`) для повторного входа или смены пароля.
5. **Блок сохранения (внизу / закреплённая строка):**
   - Единственная кнопка `Primary`: «Сохранить» (`enabled = hasChanges && !hasValidationErrors && !saving && !picking`, `loading = saving`).
   - Второстепенная кнопка `Ghost` / `Secondary`: «Сбросить» (видна при `hasChanges`).
   - При наличии `pendingApply == true` (синхронизация ещё идёт): инлайн-статус *«Настройки сохранены и применятся сразу после завершения синхронизации»*.
   - При успешном сохранении: инлайн-подтверждение на месте (`MimirIcons.Check` + «Настройки сохранены», без модального окна).
   - Для полей с `envOverrides`: блокировка ввода (`enabled = false`) и подпись *«Задано при запуске (`MIMIR_...`) и недоступно для изменения»*.

### 5.3 Тексты (`SettingsTexts`)
Все строки выносятся в `dev.mimir.ui.screens.SettingsTexts` по-русски и без технического жаргона (`хэш`, `токен`, `индекс`, `diff`, `API`, `HTTP`):
- Заголовки разделов, подписи, подсказки, ошибки валидации («Укажите число от 1 до 16», «Интервал должен быть больше 0 секунд», «Введите имя папки без символов / и \\», «Укажите существующую папку на устройстве»), сообщения об ошибках сохранения («Не удалось сохранить настройки. Проверьте подключение и повторите.»).

---

## 6. Инварианты Mimir

### 6.1 Платформы
| Цель | Реализация / поведение в панели настроек | Запасной путь / ограничения |
|---|---|---|
| **Linux desktop** (Arch/niri, KDE, GNOME, Wayland/X11) | `SettingsScreen` в `libs/ui`; выбор папки через `PortalFolderPicker` → `zenity`/`kdialog`; сохранение через `MimirRuntime` или `HttpDaemonClient` | На безмониторной сессии или при недоступности портала остаётся ручной ввод пути `vaultPath` |
| **Windows desktop** (MSI, JVM) | `SettingsScreen` в `libs/ui`; `WindowsFolderPicker` (нативный проводник); `config.json` пишется через `writeFileAtomically` | `RemoteDaemon` работает по HTTP без локального пикера (скрыт/подсказка при не-loopback) |
| **macOS desktop** (`.app` / DMG) | `SettingsScreen` в `libs/ui`; `MacFolderPicker` (нативный Finder) | Аналогично desktop |
| **Android** (API 36) | `SettingsScreen` в `libs/ui` (`touchInput = true`, `safeDrawingPadding()`, `LocalBackHandler`); `AndroidFolderPicker` (SAF `DocumentsUI`); `JsonRuntimeSettingsStore` | Фоновые прогоны `WorkManager` подчиняются системному минимуму 15 мин; интервал в UI относится к активному окну (пояснено подписью) |
| **Docker-демон + Web-UI** (`apps/daemon`, `apps/web-ui`) | Конфигурация через `GET`/`PATCH /api/v1/settings` из `apps/web-ui` (Wasm Compose); параметры из `MIMIR_*` помечены `envOverrides` и заблокированы от редактирования | `LocalFolderPicker.current == null` → только текстовое поле для `vaultPath` |
| **Obsidian-плагин** (`apps/obsidian-plugin`) | Скрыто/вне скоупа Compose UI: используется собственный нативный `MimirSettingTab` (`PluginSettingsStore`) | При запущенном локальном демоне плагин уступает ему синхронизацию |
| **Browser Extension** (`apps/browser-extension`) | Скрыто/вне скоупа Compose UI: MV3-расширение с DOM-UI (`PopupDomView`) без `DaemonService` | Настройка `settings.rootFolder` при необходимости делается отдельно в DOM-интерфейсе |
| **Engine-only (`EngineMimirUiModel`)** | Модель без настроек (`supportsSettings = false`) | Кнопка настроек на `StatusScreen` скрыта |

### 6.2 Дизайн
- **Паттерны:**
  - *Фасад + удалённый заместитель + адаптер к UI:* `DaemonService` ← `MimirRuntime` / `HttpDaemonClient` → `DaemonServiceUiModel` → `MimirUiModel` (эталон — `DaemonService` + `UpdateFacade` / `UpdateStatusDto`).
  - *Репозиторий + атомарная запись:* `RuntimeSettingsStore` → `DaemonSettingsStore` / `JsonRuntimeSettingsStore` + `writeFileAtomically` (эталон — `SyncStateStore` → `JsonSyncStateStore`).
  - *UDF в Compose:* однонаправленный поток `StateFlow<UiSettingsState>` + `suspend`-методы модели `updateSettings(...)` (эталон — `MimirUiModel`).
- **Разделение файлов:** чтобы не раздувать `DaemonRuntime`/`MimirRuntime` (уже > 300 строк) и `StatusScreen.kt`, логика валидации/применения выносится в отдельный координатор в `:libs:runtime` (например, `RuntimeSettingsCoordinator`), HTTP-маршруты настроек — в `apps/daemon/.../SettingsRoutes.kt`, а UI-экран — в `libs/ui/.../screens/SettingsScreen.kt` + `SettingsTexts.kt` + `libs/ui/.../model/SettingsUiState.kt`.

### 6.3 IO
- Чтение и запись `config.json` / `settings.json` выполняются атомарно (`writeFileAtomically`) и не на UI-потоке (`Dispatchers.IO` / `Mutex`), без лишних обращений к диску при каждом переключении экрана (кэш в памяти `MimirRuntime` / `DaemonSettingsStore`).
- Изменение `syncParallelism` (`1..16`) ограничивает нагрузку на Google Drive API; значения `> 4` сопровождаются явным предупреждением о риске троттлинга квот Drive.
- Пересборка `AssembledEngine` при активном прогоне **не отменяет** идущие сетевые передачи (`cancelRunner = false`), чтобы не тратить впустую уже загруженные/скачанные байты и не оставлять индекс незафиксированным; пересборка откладывается до завершения текущего прогона.
- Смена `rootFolder` или `vaultPath` не запускает автоматическую фоновую синхронизацию вслепую — выставляется `holdInitialSync` / проверка, чтобы избежать случайного удаления или дублирования большого объёма файлов.

### 6.4 UX
**Путь пользователя:**
1. Пользователь открывает `StatusScreen` и нажимает иконку «Настройки» в шапке экрана.
2. Видит сгруппированные карточки («Хранилище», «Синхронизация», «Обновления и подключение») с текущими значениями; поля, заданные через `MIMIR_*`, заблокированы с понятной меткой.
3. Меняет интервал, параллельность (при `> 4` сразу видит предупреждение о Google Drive) или выбирает новую папку; при изменении `vaultPath`/`rootFolder` видит подтверждение последствий.
4. Нажимает «Сохранить» → кнопка показывает спиннер и блокируется → по завершении появляется инлайн-галочка «Настройки сохранены» (либо «Настройки сохранены и применятся после завершения синхронизации», если прогон активен).

**Таблица обязательных состояний экрана (`mimir-ui-ux`):**

| Состояние | Отображение в `SettingsScreen` |
|---|---|
| **Загрузка** | Пока `settings == null` (первый запрос к удалённому демону): карточка со скелетом/индикатором `MimirProgressBar(null)` и текстом «Загружаю настройки…», не пустой экран |
| **Пусто** | Неприменимо при корректном подключении (у всех параметров есть значения по умолчанию); если демон не поддерживает настройки или отключён от них (`supportsSettings = false`) — пояснение «Настройки недоступны для этого подключения» и кнопка «Назад» |
| **Ошибка** | Понятный текст из `SettingsTexts` (без `e.message` и имён исключений) + кнопка «Повторить» (при ошибке загрузки) или подсветка конкретного поля при ошибке валидации |
| **Нет сети** | Локальный демон/Android позволяют менять и сохранять настройки локально; при `DaemonConnectionStatus != Connected` отображается баннер `MimirApp` и кнопка «Сохранить» блокируется с пояснением «Нет связи с сервисом» |
| **Долгая операция** | При пересборке во время идущей синхронизации (`pendingApply = true`): инлайн-плашка «Синхронизация завершится — и новые настройки вступят в силу» |
| **Действие в процессе** | При сохранении (`saving = true`) или выборе папки (`picking = true`): кнопка «Сохранить» с `loading = true`, повторное нажатие заблокировано |
| **Успех** | Инлайн-строка с `MimirIcons.Check` и текстом «Настройки сохранены» рядом с кнопкой (без модальных окон) |
| **Разрушительное действие** | Смена `vaultPath` или `rootFolder` требует подтверждения (встроенный блок подтверждения / диалог с последствиями до отправки `PATCH`) |

---

## 7. Критерии приёмки
1. `GET /api/v1/settings` и `PATCH /api/v1/settings` работают в `:apps:daemon`, защищены `MimirTokenAuth` и `isTrustedCaller`, не возвращают секретов (`token`, `password`, OAuth-секреты) и учитывают `envOverrides`.
2. `DaemonSettingsStore.update(...)` сохраняет в `config.json` только пользовательские настройки (через `DaemonConfig.readFile`) без записи секретов и env-переопределений.
3. Попытка изменить параметр из `envOverrides` по HTTP возвращает `409 Conflict`, невалидные значения (`syncParallelism` вне `1..16`, `syncIntervalSeconds <= 0`, пустой `rootFolder`) — `400 Bad Request`.
4. Изменение настроек во время `SyncStatus.Syncing` в `MimirRuntime` не прерывает текущий прогон и применяет пересборку `AssembledEngine` сразу после его завершения.
5. Переключение `updateCheck` применяется без перезапуска процесса демона.
6. На `StatusScreen` кнопка настроек доступна на Desktop, Android и Web-UI (скрыта для `EngineMimirUiModel`); в `SettingsScreen` реализованы все состояния, векторные иконки `MimirIcons`, токен `StatusWarning` из `design/tokens.json` и предупреждение при `syncParallelism > 4`.
7. Все тесты модулей (`:libs:client`, `:libs:runtime`, `:apps:daemon`, `:libs:ui:desktopTest`) и скриншотная проверка (`mise run screenshots` в светлой и тёмной темах, проверка токенов `node design/generate-tokens.mjs --check`) проходят без ошибок.

---

## 8. Стратегия тестирования (TDD)
1. **`:libs:client` (`commonTest`):**
   - Сериализация/десериализация `DaemonSettingsDto` и `DaemonSettingsUpdateDto` (включая отсутствие опциональных полей при `@EncodeDefault(EncodeDefault.Mode.NEVER)`).
   - Контрактные тесты `HttpDaemonClient` с `MockEngine` (`GET /api/v1/settings`, `PATCH /api/v1/settings`, обработка `400`/`409`/`404`).
2. **`:libs:runtime` (`commonTest`):**
   - `JsonRuntimeSettingsStoreTest`: чтение старого `settings.json` без `updateCheck`, атомарная запись новых полей.
   - `MimirRuntimeSettingsTest`:
     - мгновенное применение `updateCheck`;
     - немедленная пересборка `AssembledEngine` в простое при смене `syncIntervalSeconds` / `syncParallelism` / `rootFolder`;
     - отложенная пересборка при активном прогоне (`SyncStatus.Syncing` через управляемый фейковый `SyncRunner` / `RemoteStorage` без `advanceUntilIdle()`): активный прогон доходит до конца, затем движок пересобирается с новыми параметрами.
3. **`:apps:daemon` (`test`):**
   - `DaemonSettingsStoreTest`: приоритет `MIMIR_*`, проверка `envOverrides`, гарантия незаписи секретов (`MIMIR_PASSWORD`, `MIMIR_TOKEN`) в `config.json`.
   - `SettingsRoutesTest` (`testApplication`): авторизация токеном, проверка `Origin` (`isTrustedCaller`), `200`/`400`/`409`, CORS preflight для `PATCH`.
4. **`:libs:ui` (`desktopTest` + `mimir-ui-test`):**
   - `SettingsScreenTest` на `FakeMimirUiModel`: все 8 состояний (загрузка, ошибка, сохранение, успех, предупреждение `syncParallelism > 4`, заблокированные поля `envOverrides`, отложенное применение `pendingApply`, скрытие кнопки пикера при `LocalFolderPicker == null`, подтверждение смены `rootFolder`/`vaultPath`).
   - `MobileAdaptationTest`: высота интерактивных контролов `>= 48.dp` при `touchInput = true`.
   - `UiScreenshotTest`: рендер `SettingsScreen` в светлой и тёмной темах (`mise run screenshots`) и визуальная проверка в обеих темах.

---

## 9. Открытые вопросы и решения для согласования

1. **Подтверждение при смене `vaultPath` и `rootFolder`:**
   При смене `vaultPath` или `rootFolder` на уже настроенном устройстве локальный `index.json` относится к прежней паре папок. Нужно ли:
   - *(Вариант А, рекомендуемый)* требовать явного подтверждения в UI + сбрасывать/переводить рантайм в `holdInitialSync = true` (как при мастере настройки, через `inspectVault()` / выбор стратегии), чтобы не удалить файлы в новой папке; или
   - *(Вариант Б)* запретить смену `vaultPath`/`rootFolder` в `SettingsScreen` и направлять пользователя в `SetupWizardScreen` («Перенастроить хранилище»)?
2. **Обновление поля `updateCheck` в Docker / headless-демоне:**
   В [`apps/daemon/Main.kt`](file:///home/gidragir/projects/mimir/apps/daemon/src/main/kotlin/dev/mimir/daemon/Main.kt) при `config.updateCheck == false` сейчас вообще не создаётся `UpdateManager` (`createDaemonUpdateManager` возвращает `null`). Приемлемо ли всегда создавать `UpdateManager` (если не запрещено на уровне сборки) и управлять активностью проверки динамическим флагом `updatesEnabled` внутри `MimirRuntime`/`UpdateRoutes` (кроме случая, когда задан `MIMIR_UPDATE_CHECK`)?
3. **Настройка «Только по Wi-Fi» (`wifiOnly`) для Android:**
   В [`MimirApplication.kt`](file:///home/gidragir/projects/mimir/apps/android/src/main/kotlin/dev/mimir/android/MimirApplication.kt#L72) `SyncWorkScheduler` сейчас получает `wifiOnly = { false }`, хотя [`UiBackgroundSync`](file:///home/gidragir/projects/mimir/libs/ui/src/commonMain/kotlin/dev/mimir/ui/model/MimirUiModel.kt#L12) и [`SyncTexts`](file:///home/gidragir/projects/mimir/libs/ui/src/commonMain/kotlin/dev/mimir/ui/screens/SyncTexts.kt#L42) уже имеют состояние «ждёт Wi-Fi». Стоит ли сразу включить переключатель «Фоновая синхронизация только по Wi-Fi» (видимый на Android / когда `backgroundSync != null`) в первую версию `SettingsScreen`, или вынести отдельной задачей?
4. **Прямой вход в настройки из трея (`TrayPopoverScreen` / `DbusStatusNotifierTray`):**
   Достаточно ли входа в настройки с главного экрана [`StatusScreen`](file:///home/gidragir/projects/mimir/libs/ui/src/commonMain/kotlin/dev/mimir/ui/screens/StatusScreen.kt), или в [`TrayPopoverScreen`](file:///home/gidragir/projects/mimir/libs/ui/src/commonMain/kotlin/dev/mimir/ui/screens/TrayPopoverScreen.kt) тоже нужна компактная кнопка-шестерёнка для открытия главного окна сразу на `Destination.Settings`?
5. **Дефолтное имя `rootFolder`:**
   В `DaemonConfig`, `RuntimeConfig` и `JsonRuntimeSettingsStore` значение по умолчанию — `"MimirVault"`, а в конструкторе [`DrivePathResolver`](file:///home/gidragir/projects/mimir/libs/drive/src/commonMain/kotlin/dev/mimir/drive/path/DrivePathResolver.kt#L24) — `"Mimir"`. В спецификации зафиксирован единый дефолт `"MimirVault"` — подтверждаете?
