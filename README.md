<div align="center">

<img src="assets/banner.svg" alt="Modtool — Public Mods" width="100%">

<br>

<img src="assets/badge-version.svg" alt="Modtool 1.04">
<img src="assets/badge-updater.svg" alt="Updates: GitHub Releases">
<img src="assets/badge-platform.svg" alt="Windows · Crashday">
<img src="assets/badge-language.svg" alt="Languages: Russian, English">
<img src="assets/badge-license.svg" alt="Strict proprietary license">

<br><br>

**[⬇ Download / Скачать](https://github.com/AIkalIl/Modtool/releases/latest)** ·
**[Updates / Обновления](https://github.com/AIkalIl/Modtool/releases)** ·
**[Telegram: t.me/crashday](https://t.me/crashday)** ·
**[License / Лицензия](LICENSE)**

<br>

**[English](#english) · [Русский](#русский)**

</div>

---

---

## English

> [!IMPORTANT]
> This repository publishes **finished builds and brief information only**. Source
> code is not published. Use of the files is governed by the strict proprietary
> license ([`LICENSE`](LICENSE)): copying, repackaging, mirrors and modification
> are prohibited.

### 🎮 About the project

**Modtool** — everything for **Crashday (Steam)** in one window: launch the game,
manage public mods, tune settings and stay up to date.

- 🔄 **Updates** — automatic checks and installation from GitHub Releases.
- 🛠 **Reliability** — game file verification and repair.
- ⚙ **Comfort** — graphics, chat, interface and map-loading settings.
- 🌐 **Multiplayer** — community master server, Steam and local network together.

> Requires the installed Steam version of **Crashday**.

> [!WARNING]
> The build is under active development: bugs, crashes and errors are possible.
> Keep backups of your saves and settings.
> After the 1.04 networking rework, severe player desyncs are possible in online
> games; the 1.03 build has more stable, well-tested networking code.

> **The master server is currently started occasionally for testing only.**
> **24/7** operation will be enabled after the stable game release. Details and
> announcements: **[t.me/crashday](https://t.me/crashday)**.

### 💻 Implementation languages

| Language | Used for |
|---|---|
| C++ | game core, mods, Modtool, network facade |
| Rust | network client and master server, protocol, update server |
| Python | build, patches, checks and helper tools |
| PowerShell | build scripts |
| C | selected built-in features (for example, music) |


### 🌐 Interface and documentation languages

| What | Russian | English |
|---|---|---|
| Modtool interface (auto by Windows language + switch button) | ✅ | ✅ |
| Modtool help and settings | ✅ | ✅ |
| GitHub README | ✅ | ✅ |
| Release notes | ✅ | ✅ |
| README in the archive | ✅ | ✅ |
| License | ✅ (binding legal text) | ✅ (English summary) |

### 📦 What's included

- **Community master server (required, cannot be disabled)** — lobbies up to 16
  players, chat with translation, voice, emotes, player icons and honest ping.
- **Local game (LAN / direct connection)** — play through **Radmin VPN**,
  Hamachi, ZeroTier, Tailscale and other virtual LAN programs, or connect
  directly by IP.
- **Steam multiplayer, the community master server and local mode work simultaneously.**
- **Map folders** — convenient folders in track selection, multiplayer and the
  editor.
- **Data transfer** — saves, records, replays and settings are stored in the game
  folder.
- **Suspension fix** — wheels and body no longer sink into the ground or objects
  on hard cornering and landings.
- **Car collision fix** — built-in mod, always enabled: cars no longer sink into each other in collisions.
- **Fast load** — faster map loading without changing visuals; an optional
  general setting skips shadow baking for even faster loading.
- **[DXVK](https://github.com/doitsujin/dxvk)** — improved graphics for modern
  PCs, disabled by default. On RTX 40/50, limit FPS (60/120/144/165/240) if
  textures flicker.
- **Menu car** — choose the car, parts, colour and wheels in the main menu.

### ✨ What's changed and improved

- **Chat:** smooth scrolling, more history, clickable links, tidy rows and
  photos, hidden on pages where it gets in the way.
- **Chat translation:** choose the language and sources, translate mixed
  messages, slang and swearing without censorship, preserve colours — works in
  Steam mode too.
- **Steam mode:** lobby system messages returned, menu, icon and crash fixes.
- **Graphics and sound:** widescreen fix for wide screens (optional), improved
  radar, adjustable draw distance, custom music, DXVK (optional), Suspension fix.
- **Multiplayer:** up to 16 players, chat with photos and emotes, translation,
  voice and voice typing, player icons, game rules selection, stable matches and
  host transfer; local LAN/direct-IP mode through Radmin VPN and other programs.
  Steam multiplayer, the community master server and local mode work simultaneously.
- **Modtool:** game file verification and repair, GitHub updates, convenient
  interface and help, required useful mods (map folders, data transfer, master
  server).

### 📚 Third-party projects

The authors of these projects **did not participate** in Modtool development
and do not cooperate with the project — they are credited only as sources of
ideas and third-party components.

- **[DXVK](https://github.com/doitsujin/dxvk)** — Philip Rebohle (doitsujin) and
  project contributors; used as an optional third-party component.
- **[CDRE_WidescreenFix](https://github.com/fxkCD/CDRE_WidescreenFix)** — Fixik
  (Свинота); idea and base for the widescreen fix.
- Third-party components — in [`THIRD-PARTY-NOTICES.txt`](THIRD-PARTY-NOTICES.txt).

### 💾 Installation

1. Download the latest build from
   **[Releases](https://github.com/AIkalIl/Modtool/releases/latest)**.
2. Unpack the archive next to the installed game.
3. Run **`modtool.exe`**.
4. Allow network access if Windows asks on first launch.

Settings, saves and mods are preserved. A backup is created before files are
replaced.

### 📦 Previous builds

The **1.03** build (before 1.04) is also available in
**[Releases](https://github.com/AIkalIl/Modtool/releases)**, along with short
change lists per version. Its networking code is more stable and well-tested,
but the master server may be unstable or unavailable on it. In **1.04**, after
the networking rework, severe player desyncs are possible in online games.

### 🔄 Updates

- Press **Check for updates** at the top of the window.
- Updates are published on **GitHub Releases** and verified for authenticity.
- Close the game before installing; Modtool will offer to restart itself.
- Settings, saves, icons and selected mods are preserved.

### 🛠 FAQ

| Problem | Solution |
|---|---|
| Update check error | Check your internet and access to GitHub, then press Retry |
| Game does not start | Press **Check files** in Modtool |
| Want to play over LAN | Use LAN mode or connect by IP; you can use Radmin VPN, Hamachi, ZeroTier, Tailscale and other programs |
| Textures flicker with DXVK | Limit FPS or disable DXVK in the mod list |
| Need to move settings | Copy the whole game folder |

### 🖥 System requirements

- Windows 10 / 11
- Crashday (Steam version)
- For DXVK — a Vulkan-capable graphics card (optional)

### 📜 License

> [!CAUTION]
> **All rights reserved. Strict proprietary license.**
> Copying, distribution, mirroring, repackaging, modification, decompilation,
> bypassing checks, commercial use and AI training are prohibited. Full text —
> in [`LICENSE`](LICENSE).

- The official source is **[GitHub Releases](https://github.com/AIkalIl/Modtool/releases)** only.
- Downloading from third-party sites, mirrors and torrents is prohibited and unsafe.
- Crashday and its components belong to their respective rightsholders.
- Files are provided "as is", without warranties.

---

## Русский

> [!IMPORTANT]
> Здесь публикуются **только готовые сборки и краткая информация**. Исходный код не
> публикуется. Использование файлов регулируется жёсткой проприетарной лицензией
> ([`LICENSE`](LICENSE)): копирование, переупаковка, зеркала и модификация запрещены.

### 🎮 О проекте

**Modtool** — всё для **Crashday (Steam)** в одном окне: запуск игры, публичные
моды, удобные настройки и обновления.

- 🔄 **Обновления** — автоматическая проверка и установка через GitHub Releases.
- 🛠 **Надёжность** — проверка и восстановление файлов игры.
- ⚙ **Комфорт** — настройки графики, чата, интерфейса и загрузки карт.
- 🌐 **Мультиплеер** — мастер-сервер сообщества, Steam и локальная сеть вместе.

> Нужна установленная **Crashday** (Steam-версия).

> [!WARNING]
> Сборка находится в активной разработке: возможны баги, вылеты и ошибки.
> Сохраняйте резервные копии сохранений и настроек.
> После переделки сетевого кода в 1.04 возможны сильные рассинхронизации
> игроков в сети; в 1.03 сетевой код более стабильный и проверенный.

> **Мастер-сервер пока включается изредка, для тестов.** Режим **24/7** будет
> включён только после выхода стабильной версии игры. Подробности и анонсы —
> в Telegram: **[t.me/crashday](https://t.me/crashday)**.

### 💻 Языки реализации

| Язык | Где используется |
|---|---|
| C++ | игровое ядро, моды, Modtool, сетевой фасад |
| Rust | сетевой клиент и мастер-сервер, протокол, сервер обновлений |
| Python | сборка, патчи, проверки и служебные инструменты |
| PowerShell | сборочные скрипты |
| C | отдельные встроенные фичи (например, музыка) |


### 🌐 Языки интерфейса и документации

| Что | Русский | English |
|---|---|---|
| Интерфейс Modtool (авто по языку Windows + кнопка) | ✅ | ✅ |
| Справка и настройки Modtool | ✅ | ✅ |
| README на GitHub | ✅ | ✅ |
| Описания релизов | ✅ | ✅ |
| README в архиве | ✅ | ✅ |
| Лицензия | ✅ (юридический текст) | ✅ (English summary) |

### 📦 Что входит в сборку

- **Мастер-сервер сообщества (обязателен, не отключается)** — лобби до 16 игроков,
  чат с переводом, голос, эмоции, иконки и честный ping.
- **Локальная игра (LAN / прямое подключение)** — играйте через **Radmin VPN**,
  Hamachi, ZeroTier, Tailscale и другие программы виртуальной локальной сети
  или подключайтесь напрямую по IP.
- **Steam-мультиплеер, мастер-сервер сообщества и локальный режим работают одновременно.**
- **Папки карт** — удобные папки в выборе трасс, мультиплеере и редакторе.
- **Перенос данных** — сохранения, рекорды, реплеи и настройки хранятся в папке игры.
- **Suspension fix** — колёса и кузов не проваливаются при контактах и приземлениях.
- **Исправление столкновений** — встроенный мод, всегда включён: машины не проваливаются друг в друга при столкновениях.
- **Быстрая загрузка** (Fast load) — более быстрая загрузка карт без изменения внешнего вида;
  в общих настройках можно включить пропуск запекания теней для ещё более быстрой загрузки.
- **[DXVK](https://github.com/doitsujin/dxvk)** — улучшенная графика для современных
  ПК, по умолчанию выключена. На RTX 40/50 при мигании текстур ограничьте FPS
  (60/120/144/165/240).
- **Машина в меню** — выбор машины, деталей, цвета и колёс в главном меню.

### ✨ Что изменено и улучшено

- **Чат:** плавная прокрутка, больше истории, кликабельные ссылки, аккуратные
  строки и фото, скрытие там, где чат мешает.
- **Перевод чата:** выбор языка и источников, перевод смешанных сообщений,
  сленга и нецензурной лексики без смягчения, сохранение цветов — работает и
  в Steam-режиме.
- **Steam-режим:** возвращены системные сообщения лобби, исправлены меню,
  иконка и вылеты.
- **Графика и звук:** вайдскрин-фикс для широких экранов (по желанию),
  улучшенный радар, регулируемая дальность прорисовки, своя музыка,
  DXVK (по желанию), Suspension fix.
- **Мультиплеер:** до 16 игроков, чат с фото и эмоциями, перевод, голос и
  голосовой набор, иконки игроков, выбор правил игры, стабильные матчи и
  передача хоста; локальный режим LAN/direct-IP через Radmin VPN и другие
  программы. Steam-мультиплеер, мастер-сервер сообщества и локальный режим работают
  одновременно.
- **Modtool:** проверка и восстановление файлов игры, обновления через GitHub,
  удобный интерфейс и справка, обязательные полезные моды (папки карт, перенос
  данных, мастер-сервер).

### 📚 Сторонние проекты

Авторы этих проектов **не участвовали** в разработке Modtool и не
сотрудничают с проектом — они указаны только как источники идей и сторонних
компонентов.

- **[DXVK](https://github.com/doitsujin/dxvk)** — Philip Rebohle (doitsujin) и
  участники проекта; используется как опциональный сторонний компонент.
- **[CDRE_WidescreenFix](https://github.com/fxkCD/CDRE_WidescreenFix)** — Fixik
  (Свинота); идея и база вайдскрин-фикса.
- Сторонние компоненты — в [`THIRD-PARTY-NOTICES.txt`](THIRD-PARTY-NOTICES.txt).

### 💾 Установка

1. Скачайте последнюю сборку в разделе
   **[Releases](https://github.com/AIkalIl/Modtool/releases/latest)**.
2. Распакуйте архив рядом с установленной игрой.
3. Запустите **`modtool.exe`**.
4. При первом запуске разрешите игре доступ к сети, если Windows спросит.

Настройки, сохранения и моды сохраняются. Перед заменой файлов создаётся резервная копия.

### 📦 Предыдущие сборки

В разделе **[Releases](https://github.com/AIkalIl/Modtool/releases)** также
доступна сборка **1.03** (перед 1.04), а также краткие списки изменений по
версиям. В **1.03 сетевой код более стабильный и проверенный**, но
мастер-сервер на ней может работать нестабильно или быть недоступен. В **1.04**
после переделки сетевого кода возможны сильные рассинхронизации игроков в сети.

### 🔄 Обновления

- Нажмите **«Проверка обновлений»** вверху окна.
- Обновления публикуются в **GitHub Releases** и проверяются на подлинность.
- Перед установкой закройте игру; Modtool сам предложит перезапуск.
- Настройки, сохранения, иконки и выбранные моды сохраняются.

### 🛠 Частые вопросы

| Проблема | Решение |
|---|---|
| Ошибка проверки обновлений | Проверьте интернет и доступ к GitHub, нажмите «Повторить» |
| Игра не запускается | Нажмите **«Проверить файлы»** в Modtool |
| Нужно поиграть по локальной сети | Режим LAN или подключение по IP; можно через Radmin VPN, Hamachi, ZeroTier, Tailscale и другие программы |
| Мигают текстуры с DXVK | Ограничьте FPS или выключите DXVK в списке модов |
| Нужно перенести настройки | Скопируйте папку игры целиком |

### 🖥 Системные требования

- Windows 10 / 11
- Crashday (Steam-версия)
- Для DXVK — видеокарта с поддержкой Vulkan (опционально)

### 📜 Лицензия

> [!CAUTION]
> **Все права защищены. Строгая проприетарная лицензия.**
> Копирование, распространение, зеркалирование, переупаковка, модификация,
> декомпиляция, обход проверок, коммерческое использование и обучение нейросетей
> запрещены. Полный текст — в [`LICENSE`](LICENSE).

- Официальный источник — только **[GitHub Releases](https://github.com/AIkalIl/Modtool/releases)**.
- Скачивание со сторонних сайтов, зеркал и торрентов запрещено и небезопасно.
- Crashday и её компоненты принадлежат их правообладателям.
- Файлы предоставляются «как есть», без гарантий.

<div align="center">

**Modtool 1.04 · by Alkalll**

</div>
