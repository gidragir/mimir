---
name: mimir-ci-scope
description: Use when a Mimir task is about CI/CD, GitHub Actions workflows, release pipeline, build/test speed, flaky CI, runner matrix, mise tasks or Gradle build wiring — "улучши CI", "ускорь сборку", "почему упал CI", ревью/спека/план CI, Windows/macOS-раннер, MSI/APK/Docker/Arch-пакеты.
---

# CI-задачи Mimir: закрытая поверхность

## Суть

CI Mimir живёт в ~15 файлах ниже. Код приложения (`libs/*/src`, `apps/*/src`) — не вход CI-задачи. Ответ готов, когда каждое утверждение опирается на `файл:строка` из этой таблицы.

## CI-поверхность

| Что | Файл |
|---|---|
| PR/push-матрица: `detect-changes`, `paths-filter`, `os_matrix`, `package_msi`, `build`, пропуск релизного слияния | `.github/workflows/ci.yml` |
| Релиз: gate `verify` (быстрая проверка тега), msi/apk/zip, arch, docker | `.github/workflows/release.yml`, `release-please.yml`, `.github/release-please-config.json` |
| Таски и тулчейн | `mise.toml` |
| `ciJvmTests`, `mustRunAfter` для `kotlinWasmNpmInstall`, dependency-analysis | корневой `build.gradle.kts` |
| JVM-таргет, KMP/Karma (`useConfigDirectory`), Android | `build-logic/src/main/kotlin/mimir.*.gradle.kts`, `gradle/karma.config.d/` |
| Флаги сборки: `mimir.bundleWebUi` | `apps/daemon/build.gradle.kts` |
| `mimir.screenshots` | `libs/ui/build.gradle.kts` |
| `packageMsi`, jvmArgs | `apps/desktop/build.gradle.kts` |
| `packageReleaseApk`, подпись | `apps/android/build.gradle.kts` |
| Память/кэш Gradle | `gradle.properties` |
| Пакеты | `packaging/arch/build-arch.sh`, `packaging/docker/Dockerfile`, `.dockerignore` |

Правила CI из `AGENTS.md` уже в контексте: это раздел «Выборочный запуск CI…» и соседние пункты. Перечитывать его не нужно.

## Порядок работы

1. Сопоставить вопрос со строками таблицы и выписать 2–5 файлов.
2. В каждом файле найти ключ (имя job, step, таска, флага) через `rtk rg -n '<ключ>' <файл>`, затем прочитать диапазон `sed -n A,Bp`. Целиком читается только `ci.yml`, когда меняется он сам.
3. Факты прогонов брать так:
   - длительности: `gh run view <id> --json jobs`;
   - причина падения: `gh run view <id> --log-failed`.
   Хватает одного последнего релевантного прогона.
4. Граф Gradle проверять для конкретной задачи: `./gradlew <task> --dry-run`.
5. Остановиться, когда у каждого пункта ответа есть `файл:строка`. Если чего-то нет в таблице, это либо гипотеза («проверить: …»), либо повод для шага 6.
6. Выход за таблицу — только по наблюдаемому триггеру:
   - Лог/стектрейс указывает на `X.kt:N` → читать диапазон вокруг `N` в `X.kt`.
   - Нужен список платформозависимых тестов → `rtk rg -l '<API>' --glob '*Test.kt'`. Получится список путей, сами тесты не читать.
   - Изменение затрагивает новый модуль → `settings.gradle.kts` и его `build.gradle.kts`.

## «Инварианты Mimir» для CI-задачи

Для спеки, плана и отчёта используется этот шаблон. Код для него искать не нужно.

- **Платформы:** какие раннеры и цели затронуты (ubuntu, windows, macos, Arch, Docker, Android) и что меняется на каждом.
- **Дизайн:** конвенция `build-logic`, mise-таск или composite action, куда встраивается изменение. Если изменение только в YAML — «неприменимо: не код приложения».
- **IO:** «неприменимо: Drive и vault не затрагиваются». Вместо этого — стоимость CI: минуты раннеров (Windows ×2, macOS ×10), число вызовов Gradle, кэш.
- **UX:** «неприменимо», либо изменённый вывод и сообщения CI.

## Делегирование

Ревьюер или субагент получает дифф, файлы из шага 1 и этот скилл. Обзорную карту проекта (`context_pack all`, `git ls-files | xargs wc`) ему не передавать: для CI из context-init нужны максимум L1 `build-logic` и `packaging`.

## Инварианты CI, упаковки и релиза

- **Матрица `ci.yml` (`detect-changes`)**: коммиты `chore(main): release *` полностью пропускают `ci.yml` (бинарники собирает `release.yml`); релизные PR (`release-please--*`) гоняют `[ubuntu-latest, windows-latest]` с `package_msi=false` для закрытия Required Status Checks; `macos-latest` — только по `schedule` (03:00 UTC) или `workflow_dispatch` (`run_macos=true`). Везде первым идёт `./gradlew ciJvmTests`.
- **Web UI и ресурсы демона**: Web UI попадает в `static/` демона только при `-Pmimir.bundleWebUi=true` или задачах упаковки (`package*`, `installDist`, `distTar`, `distZip`); `WebUiServedTest` берёт `index.html` через `processTestResources` без Wasm-сборки. В `:apps:web-ui` нет своих `wasmJs*Test` (логика покрыта в `:libs:core:wasmJsNodeTest`, `:libs:client:wasmJsNodeTest`, `:libs:ui:desktopTest`).
- **Релиз (`release.yml`) и Android APK**: стартует с gate-джобы `verify` (сверка тега с `mimir.version`); `:apps:android:packageReleaseApk` выпускает `mimir-<ver>.apk` при наличии `MIMIR_KEYSTORE_*` или `mimir-<ver>-unsigned.apk` (суффикс обязателен для `GitHubReleasesChannel.classify`); `lintVitalRelease` и `testReleaseUnitTest` отключены. `actions/download-artifact@v4` скачивает строго по именам (`msi`, `apk`, etc.), а `dist/` сплющивается перед `sha256sums.txt`.
- **Windows Runners и MSI**: экспортировать `JAVA_HOME=$(mise where java | tr '\\' '/')` в `$GITHUB_ENV`/`$GITHUB_PATH`, включать Developer Mode (`AllowDevelopmentWithoutDevLicense=1`), `LongPathsEnabled=1` и `core.symlinks=true`. В `<app>.cfg` лаунчера через `createDistributable` (`appImage`) патчем добавляется `win.norestart=true`; `MajorUpgrade` MSI срабатывает только при росте версии (ошибка 1638 при той же версии).
- **Karma и Yarn Lockfiles**: общий каталог `gradle/karma.config.d/` (`headless.js` с `--no-sandbox --disable-dev-shm-usage --headless=new`, `mocha-timeout.js` 120 с для scrypt) подключается через `useConfigDirectory`. Пути лок-файлов `YarnRootExtension` и `WasmYarnRootExtension` задаются через `lockFileDirectoryProperty.set(...)` (`gradle/yarn/**`); после правок проверять `./gradlew kotlinNpmInstall kotlinWasmNpmInstall` (в корне не должен появляться `kotlin-js-store/`).

## Проверка

`mise run ci:fast` (токены + `skills:check` + `win:test` + `jactionlint --profile correctness` + `ciJvmTests`). Релиз проверяется без публикации: `gh workflow run release.yml --ref <ветка> -f tag=v<версия> -f dry_run=true`.
