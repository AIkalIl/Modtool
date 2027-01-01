<div align="center">

<img src="assets/banner.svg" alt="Modtool — Public Mods" width="100%">

<br>

<img src="assets/badge-version.svg" alt="Modtool 1.04">
<img src="assets/badge-updater.svg" alt="Updates: GitHub Releases">
<img src="assets/badge-platform.svg" alt="Windows · Crashday">
<img src="assets/badge-license.svg" alt="Strict proprietary license">

<br><br>

**[⬇ Скачать](https://github.com/AIkalIl/Modtool/releases/latest)** ·
**[Обновления](https://github.com/AIkalIl/Modtool/releases)** ·
**[Telegram: t.me/crashday](https://t.me/crashday)** ·
**[Лицензия](LICENSE)**

</div>

---

> [!IMPORTANT]
> Здесь публикуются **только готовые сборки и краткая информация**. Исходный код не
> публикуется. Использование файлов регулируется жёсткой проприетарной лицензией
> ([`LICENSE`](LICENSE)): копирование, переупаковка, зеркала и модификация запрещены.

## 🎮 О проекте

**Modtool** — менеджер модов и улучшений для Steam-версии Crashday. В одном окне: запуск игры, управление модами, настройки и обновления.

- ✅ удобное управление публичными модами;
- 🔄 автоматическая проверка и установка обновлений;
- 🛠 проверка и восстановление файлов игры;
- ⚙ настройки графики, чата и интерфейса;
- 🌐 наш мастер-сервер (обязателен) и локальная сеть.

> Для игры нужна установленная **Crashday** (Steam-версия).

> [!WARNING]
> Сборка находится в активной разработке: возможны баги, вылеты и ошибки.
> Сохраняйте резервные копии сохранений и настроек.
> После переделки сетевого кода в 1.04 возможны сильные рассинхронизации
> игроков в сети; в 1.03 сетевой код более стабильный и проверенный.

> **Мастер-сервер пока включается изредка, для тестов.** Режим **24/7** будет
> включён только после выхода стабильной версии игры. Подробности и анонсы —
> в Telegram: **[t.me/crashday](https://t.me/crashday)**.

## 📦 Что входит в сборку

- **Наш мастер-сервер (обязателен, не отключается)** — лобби до 16 игроков,
  чат с переводом, голос, эмоции, иконки и честный ping.
- **Локальная игра (LAN / прямое подключение)** — играйте через **Radmin VPN**,
  Hamachi, ZeroTier, Tailscale и другие программы виртуальной локальной сети
  или подключайтесь напрямую по IP.
- **Steam-мультиплеер, наш мастер-сервер и локальный режим работают одновременно.**
- **Папки карт** — удобные папки в выборе трасс, мультиплеере и редакторе.
- **Перенос данных** — сохранения, рекорды, реплеи и настройки хранятся в папке игры.
- **Suspension fix** — колёса и кузов не проваливаются при контактах и приземлениях.
- **[DXVK](https://github.com/doitsujin/dxvk)** — улучшенная графика для современных
  ПК, по умолчанию выключена. На RTX 40/50 при мигании текстур ограничьте FPS
  (60/120/144/165/240).
- **Машина в меню** — выбор машины, деталей, цвета и колёс в главном меню.

## ✨ Что изменено и улучшено

- **Чат:** плавная прокрутка, больше истории, кликабельные ссылки, аккуратные
  строки и фото, скрытие там, где чат мешает.
- **Перевод чата:** выбор языка и источников, перевод смешанных сообщений,
  сохранение цветов — работает и в Steam-режиме.
- **Steam-режим:** возвращены системные сообщения лобби, исправлены меню,
  иконка и вылеты.
- **Графика и звук:** вайдскрин-фикс для широких экранов (по желанию),
  улучшенный радар, регулируемая дальность прорисовки, своя музыка,
  DXVK (по желанию), Suspension fix.
- **Мультиплеер:** до 16 игроков, чат с фото и эмоциями, перевод, голос и
  голосовой набор, иконки игроков, выбор правил игры, стабильные матчи и
  передача хоста; локальный режим LAN/direct-IP через Radmin VPN и другие
  программы. Steam-мультиплеер, наш мастер-сервер и локальный режим работают
  одновременно.
- **Modtool:** проверка и восстановление файлов игры, обновления через GitHub,
  удобный интерфейс и справка, обязательные полезные моды (папки карт, перенос
  данных, мастер-сервер).

## 📚 Сторонние проекты

Авторы этих проектов **не участвовали** в разработке Modtool и не
сотрудничают с проектом — они указаны только как источники идей и сторонних
компонентов.

- **[DXVK](https://github.com/doitsujin/dxvk)** — Philip Rebohle (doitsujin) и
  участники проекта; используется как опциональный сторонний компонент.
- **[CDRE_WidescreenFix](https://github.com/fxkCD/CDRE_WidescreenFix)** — Fixik
  (Свинота); идея и база вайдскрин-фикса.
- Сторонние компоненты — в [`THIRD-PARTY-NOTICES.txt`](THIRD-PARTY-NOTICES.txt).

## 💾 Установка

1. Скачайте последнюю сборку в разделе
   **[Releases](https://github.com/AIkalIl/Modtool/releases/latest)**.
2. Распакуйте архив рядом с установленной игрой.
3. Запустите **`modtool.exe`**.
4. При первом запуске разрешите игре доступ к сети, если Windows спросит.

Настройки, сохранения и моды сохраняются. Перед заменой файлов создаётся резервная копия.

## 📦 Предыдущие сборки

В разделе **[Releases](https://github.com/AIkalIl/Modtool/releases)** также
доступна сборка **1.03** (перед 1.04), а также краткие списки изменений по
версиям. В **1.03 сетевой код более стабильный и проверенный**, но
мастер-сервер на ней может работать нестабильно или быть недоступен. В **1.04**
после переделки сетевого кода возможны сильные рассинхронизации игроков в сети.

## 🔄 Обновления

- Нажмите **«Проверка обновлений»** вверху окна.
- Обновления публикуются в **GitHub Releases** и проверяются на подлинность.
- Перед установкой закройте игру; Modtool сам предложит перезапуск.
- Настройки, сохранения, иконки и выбранные моды сохраняются.

## 🛠 Частые вопросы

| Проблема | Решение |
|---|---|
| Ошибка проверки обновлений | Проверьте интернет и доступ к GitHub, нажмите «Повторить» |
| Игра не запускается | Нажмите **«Проверить файлы»** в Modtool |
| Нужно поиграть по локальной сети | Режим LAN или подключение по IP; можно через Radmin VPN, Hamachi, ZeroTier, Tailscale и другие программы |
| Мигают текстуры с DXVK | Ограничьте FPS или выключите DXVK в списке модов |
| Нужно перенести настройки | Скопируйте папку игры целиком |

## 🖥 Системные требования

- Windows 10 / 11
- Crashday (Steam-версия)
- Для DXVK — видеокарта с поддержкой Vulkan (опционально)

## 📜 Лицензия

> [!CAUTION]
> **Все права защищены. Строгая проприетарная лицензия.**
> Копирование, распространение, зеркалирование, переупаковка, модификация,
> декомпиляция, обход проверок, коммерческое использование и обучение нейросетей
> запрещены. Полный текст — в [`LICENSE`](LICENSE).

- Официальный источник — только **[GitHub Releases](https://github.com/AIkalIl/Modtool/releases)**.
- Скачивание со сторонних сайтов, зеркал и торрентов запрещено и небезопасно.
- Crashday и её компоненты принадлежат их правообладателям.
- Файлы предоставляются «как есть», без гарантий.

## 📦 Previous builds

The **1.03** build (before 1.04) is also available in Releases. Its networking
code is more stable and well-tested, but the master server may be unstable or
unavailable on it. In **1.04**, after the networking rework, severe player
desyncs are possible in online games.

## 🌐 English summary

**Modtool** is a mod manager and release repository for public mods for
Crashday (Steam). Download the latest build from
[Releases](https://github.com/AIkalIl/Modtool/releases/latest), unpack it next
to the game and run `modtool.exe`.

- Manage public mods, verify/repair game files, configure the game and install updates.
  Our master server is a required part of the build and cannot be disabled.
- Local multiplayer (LAN / direct IP) works through Radmin VPN, Hamachi,
  ZeroTier, Tailscale and similar virtual LAN programs; direct IP connection is
  also supported. Steam multiplayer, our master server and local mode work
  simultaneously.
- Improvements cover both Steam mode (chat translation, lobby notices, chat UI,
  widescreen fix, music folder, crash fixes) and our master server (up to 16
  players, voice, emotes, player icons, game rules).
- Short per-version change lists are published in Releases.
- The build is under active development; bugs, crashes and errors are possible.
  Keep backups of your saves and settings.
- The master server is currently started occasionally for testing only; 24/7
  operation will be enabled after the stable game release. Details:
  [t.me/crashday](https://t.me/crashday).
- Third-party projects: [DXVK](https://github.com/doitsujin/dxvk) (optional
  third-party component) and
  [CDRE_WidescreenFix](https://github.com/fxkCD/CDRE_WidescreenFix) (idea/base
  for the widescreen fix). Their authors did not participate in Modtool.
- No source code is published. All files are proprietary — see
  [`LICENSE`](LICENSE) and [`THIRD-PARTY-NOTICES.txt`](THIRD-PARTY-NOTICES.txt).

<div align="center">

**Modtool 1.04 · by Alkalll**

</div>
