# Промпт: исполнение плана A «метрики и сохранность данных» (Ф0–Ф1)

**План:** `docs/superpowers/plans/2026-11-15-sync-performance-a-safety.md`
**Спека:** `docs/superpowers/specs/2026-11-15-sync-performance-design.md` (§4 Ф0–Ф1, §5, §7, §9, §11). При конфликте с планом права спека.
**Прогресс:** `.superpowers/sdd/2026-11-15-sync-performance-a-safety/progress.md` (`Ruling:`).

## Скиллы

- `superpowers:subagent-driven-development` (или `superpowers:executing-plans` при исполнении в одной сессии).
- `superpowers:test-driven-development` — в каждой задаче.
- По областям:
  - `mimir-sync-io` — задачи 1–10;
  - `mimir-design-patterns` — все задачи;
  - `mimir-cross-platform` — задачи 8, 9, 12;
  - `mimir-ui-ux` и `mimir-ui-test` — задача 12;
  - `mimir-build-verify` — проверки;
  - `mimir-storage-adapter` — задачи 4–7.

## Контекст (вместо чтения всего репозитория)

```bash
rtk context-init pack libs_core_commonmain_kotlin_dev_mimir_core_sync --compress
```

| Задачи | Подсистема для `rtk context-init pack <id> --compress` |
|---|---|
| 2, 4–7 | `libs_drive` |
| 1, 4, 6, 7, 9 | `libs_core_commonmain_kotlin_dev_mimir_core` |
| 3, 6, 11 | `libs_runtime_commonmain_kotlin_dev_mimir_runtime` |
| 11 | `apps_daemon`, `libs_client` |
| 12 | `libs_ui_commonmain_kotlin_dev_mimir_ui_screens` |
| 8, 9, 12 | `apps_obsidian-plugin_jsmain_kotlin_dev_mimir_obsidian` |
| 8 | `apps_browser-extension_jsmain_kotlin_dev_mimir_extension` |

## Границы файлов

- Файлы меняются только из блока «Файлы» своей задачи. Исключение — исчерпывающие `when` по `SyncStatus` в задаче 12: их находит компилятор.
- Задачи последовательны, параллельных реализаторов нет. Задачи 4–5 и 6–7 трогают одни и те же файлы адаптера Drive.
- Батчинг для реализатора:
  - 1+2+3 (Ф0);
  - 4+5 (дубликаты);
  - 6+7 (лента);
  - 8;
  - 9+10 (удаление);
  - 11;
  - 12;
  - 13 — контроллер.
- Не трогать: `RcloneCipher`, `DriveUploader` вне `recordOwnWrite` и разметки `DriveOp`, `RetryPolicy` вне `rateLimitReason`. Это планы B и C.

## Команды проверки

Таргетные — в шагах задач. Конец фазы:

```bash
rtk ./gradlew :libs:core:allTests :libs:drive:allTests :libs:runtime:allTests :libs:client:allTests :apps:daemon:test :apps:obsidian-plugin:jsTest :apps:browser-extension:jsTest :libs:ui:desktopTest --max-workers=4
```

```bash
rtk mise run build
```

```bash
rtk ./gradlew --stop
```

Финальное ревью (`opus`) — на отфильтрованном диффе:

```bash
rtk git diff main..HEAD -- . ':!.context-init' ':!docs/'
```
