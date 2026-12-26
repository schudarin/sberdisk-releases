<div align="center">

<img src="assets/icon.png" width="88" height="88" alt="SberDisk">

<h1>SberDisk</h1>

<p>Нативный клиент СберДиска для macOS и Windows: двусторонняя синхронизация, панель быстрого сброса, редактор скриншотов и CLI.</p>

<p>
  <a href="https://github.com/schudarin/sberdisk-releases/releases/latest">
    <img src="https://img.shields.io/github/v/release/schudarin/sberdisk-releases?label=%D0%A0%D0%B5%D0%BB%D0%B8%D0%B7&color=28C958&labelColor=161B18&style=flat-square" alt="Последний релиз">
  </a>
  <img src="https://img.shields.io/badge/macOS-13%2B%20Apple%20Silicon-28C958?labelColor=161B18&style=flat-square" alt="macOS 13+ Apple Silicon">
  <img src="https://img.shields.io/badge/Windows-11%20x64-28C958?labelColor=161B18&style=flat-square" alt="Windows 11 x64">
  <img src="https://img.shields.io/badge/%D0%9E%D0%B1%D0%BD%D0%BE%D0%B2%D0%BB%D0%B5%D0%BD%D0%B8%D1%8F-ECDSA%20P--256-28C958?labelColor=161B18&style=flat-square" alt="Обновления ECDSA P-256">
</p>

<p>
  <a href="#скачать">Скачать</a> ·
  <a href="#возможности">Возможности</a> ·
  <a href="#cli-и-агенты">CLI и агенты</a> ·
  <a href="#установка-и-первый-запуск">Первый запуск</a> ·
  <a href="https://github.com/schudarin/sberdisk-releases/releases">Все релизы</a> ·
  <a href="https://github.com/schudarin/sberdisk-releases/issues/new/choose">Сообщить об ошибке</a>
</p>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/hero-dark.png">
  <source media="(prefers-color-scheme: light)" srcset="assets/hero-light.png">
  <img src="assets/hero-dark.png" width="100%" alt="Главное окно SberDisk">
</picture>

</div>

## Скачать

Актуальные сборки и подписанный манифест `latest.json` публикуются на странице [последнего релиза](https://github.com/schudarin/sberdisk-releases/releases/latest).

| Платформа | Требования | Архив | Ссылка |
| --- | --- | --- | --- |
| **macOS** | Apple Silicon (M1–M4), macOS 13+ | `SberDisk-<версия>-macos-arm64.zip` | [Скачать](https://github.com/schudarin/sberdisk-releases/releases/latest) |
| **Windows** | Windows 11 (x64, сборка 22000+) | `SberDisk-<версия>-windows-x64.zip` | [Скачать](https://github.com/schudarin/sberdisk-releases/releases/latest) |

Сборки для Intel Mac (`x86_64`) пока не выпускаются. Ранние бета-сборки публикуются как версионные пререлизы на [странице релизов](https://github.com/schudarin/sberdisk-releases/releases) (переключить канал можно в «Настройки → О приложении»).

## Возможности

- **Двусторонняя синхронизация и выборочные папки.** Приложение связывает локальную папку на компьютере со СберДиском. В разделе «Настроить папки» можно оставить только нужные каталоги, а шапка окна показывает состояние («Синхронизировано», прогресс передачи, пауза, ошибка) и кнопку «Обновить».
- **Четыре вида файлов и предпросмотр.** Переключайтесь между карточками, плиткой, списком и колонками, ищите по именам, сортируйте по дате, имени или размеру и открывайте правую панель предпросмотра.
- **Панель быстрого сброса (Drop Shelf).** Перетащите файлы, папки или ссылки из браузера в верхний маяк, выберите одну из четырёх быстрых папок или откройте диалог выбора и создания каталога. После загрузки приложение показывает уведомление с копированием публичной ссылки.
- **Снимки экрана и встроенный редактор.** Горячие клавиши для области, окна и всего экрана (на macOS по умолчанию `⌥⌘E` для области). После съёмки появляется плавающее превью; клик по миниатюре открывает редактор со стрелками, прямоугольником, карандашом, текстом, обрезкой и размытием.
- **Автообновления с проверкой подписи.** Клиент сам проверяет манифест `latest.json` через отдельную сессию без cookies, сверяет подпись ECDSA P-256 по `latest.json.sig` и проверяет SHA-256 архива перед заменой файлов.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/showcase-dropshelf-dark.png">
    <source media="(prefers-color-scheme: light)" srcset="assets/showcase-dropshelf-light.png">
    <img src="assets/showcase-dropshelf-dark.png" width="100%" alt="Панель быстрого сброса SberDisk">
  </picture>
  <br>
  <sub>Панель быстрого сброса: четыре быстрых каталога и диалог выбора или создания папки.</sub>
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/showcase-editor-dark.png">
    <source media="(prefers-color-scheme: light)" srcset="assets/showcase-editor-light.png">
    <img src="assets/showcase-editor-dark.png" width="100%" alt="Редактор скриншотов SberDisk">
  </picture>
  <br>
  <sub>Встроенный редактор скриншотов: аннотации, размытие фрагментов, обрезка и копирование в буфер.</sub>
</p>

## CLI и агенты

В комплект входит консольная утилита `sberdisk` (на Windows `sberdisk-cli.exe`) и скилл `SKILL.md` для AI-агентов. Утилита читает локальную сессию приложения (только на чтение) и обращается напрямую к API СберДиска, не затрагивая локальную папку синхронизации. На macOS симлинк и скилл ставятся в один клик в разделе «Настройки → CLI и агенты».

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/showcase-cli-dark.png">
    <source media="(prefers-color-scheme: light)" srcset="assets/showcase-cli-light.png">
    <img src="assets/showcase-cli-dark.png" width="100%" alt="Раздел настроек CLI и агенты">
  </picture>
  <br>
  <sub>Управление CLI, скиллом для агентов и примерами команд в настройках приложения.</sub>
</p>

```bash
# Проверить сессию и квоту
sberdisk status

# Показать содержимое папки (поддерживаются --folders-only и --json)
sberdisk ls /Документы

# Создать папку со всеми родительскими сегментами
sberdisk mkdir /Проекты/Макеты

# Загрузить файл и получить публичную ссылку
sberdisk upload report.pdf --to /Документы

# Загрузить папку и вернуть одну общую ссылку на неё
sberdisk upload ./assets --to /Проекты --share-folder

# Получить активную ссылку или создать новую (вывод в JSON)
sberdisk link /Документы/report.pdf --json

# Переместить, переименовать или отправить в корзину
sberdisk mv /Документы/report.pdf --to /Архив
sberdisk rename /Архив/report.pdf "Отчёт 2026.pdf"
sberdisk rm /Архив/temp.txt
```

## Установка и первый запуск

### macOS

1. Распакуйте `SberDisk-<версия>-macos-arm64.zip` и перенесите `SberDisk.app` в `/Applications` (или `~/Applications`).
2. Сборка пока не проходит нотаризацию Apple, поэтому macOS может заблокировать первый запуск. Снимите карантин командой в Терминале:

   ```bash
   xattr -dr com.apple.quarantine /Applications/SberDisk.app
   ```

   Альтернатива без Терминала: попробуйте открыть приложение, затем перейдите в «Системные настройки → Конфиденциальность и безопасность» и нажмите «Всё равно открыть».
3. Если вы пользуетесь снимками экрана по горячим клавишам, выдайте доступ «Запись экрана» в онбординге или в настройках.

### Windows

1. Распакуйте `SberDisk-<версия>-windows-x64.zip` в постоянную папку (например, `%LocalAppData%\SberDisk`).
2. Запустите `SberDisk.exe`.
3. Архив не подписан коммерческим сертификатом, поэтому при первом запуске Windows SmartScreen может показать предупреждение. Нажмите «Подробнее», затем «Выполнить в любом случае».

## Безопасность и статус проекта

- SberDisk: неофициальный клиент. Проект не связан со Сбером и не аффилирован с сервисом СберДиск.
- Вход проходит через официальное окно Sber ID (`WKWebView` на macOS, `WebView2` на Windows). Приложение не запрашивает и не хранит ваш пароль.
- Клиент работает напрямую с серверами СберДиска (`apigw.sberdisk.ru`, `upload.sberdisk.ru`, `download.sberdisk.ru`) без сторонних прокси.
- Сессионные cookies хранятся только локально на устройстве: на macOS в `~/Library/Application Support/SberDisk/session-cookies.json` с правами `0600`, на Windows в защищённом хранилище DPAPI.
- Манифест автообновления `latest.json` подписывается ключом ECDSA P-256 (`latest.json.sig`). Если подпись или SHA-256 архива не совпадают, обновление отклоняется.

## Каналы релизов и обратная связь

- **Публичный (`vX.Y.Z`)**: основные проверенные выпуски. Включён в приложении по умолчанию.
- **Бета (`vX.Y.Z-beta.N`)**: ранние сборки с новыми функциями. Архивы для ручного скачивания находятся в версионных пререлизах, а технический тег `beta` хранит скользящий манифест канала и обновляется как из бета-сборок, так и из финальных релизов.

Если нашли ошибку или хотите предложить улучшение, создайте задачу в [Issues](https://github.com/schudarin/sberdisk-releases/issues/new/choose).
