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

> **Мастер-сервер пока включается изредка, для тестов.** Режим **24/7** будет
> включён только после выхода стабильной версии игры. Подробности и анонсы —
> в Telegram: **[t.me/crashday](https://t.me/crashday)**.

## 📦 Что входит в сборку

- **Наш мастер-сервер (обязателен, не отключается)** — лобби до 16 игроков,
  чат с переводом, голос, эмоции, иконки и честный ping.
- **Папки карт** — удобные папки в выборе трасс, мультиплеере и редакторе.
- **Перенос данных** — сохранения, рекорды, реплеи и настройки хранятся в папке игры.
- **Suspension fix** — колёса и кузов не проваливаются при контактах и приземлениях.
- **[DXVK](https://github.com/doitsujin/dxvk)** — слой D3D9 → Vulkan, по умолчанию
  выключен. На RTX 40/50 при мигании текстур ограничьте FPS (60/120/144/165/240).
- **Машина в меню** — выбор машины, деталей, цвета и колёс в главном меню.

## ✨ Что изменено и улучшено

**Общие улучшения — работают и в Steam-режиме, и на нашем мастер-сервере:**

- чат: плавная прокрутка, кэш текста, увеличенная ёмкость, кликабельные
  http(s)-ссылки, скрытие на не-чатовых страницах и экране загрузки,
  исправленная вёрстка строк и фото;
- перевод чата: включение, родной язык, выбор языков-источников, кнопка
  «Микс RU/EN», сохранение цветов и перевод смешанных фраз;
- вайдскрин-фикс 16:9 / 21:9 в «Общих настройках» (по идее и базе
  CDRE_WidescreenFix — Fixik / Свинота);
- исправленный радар и цифры высоты следующей контрольной точки (цифры можно
  отключить в «Общих настройках»);
- регулируемая дальность прорисовки;
- папка `music` в корне игры: 17 встроенных треков, поддержка своих
  OGG/MP3/WAV, переключение трека по F1;
- Suspension fix — колёса и кузов не проваливаются при контактах и
  приземлениях;
- DXVK 3.2.1 x32 (опционально, по умолчанию выключен) — D3D9 → Vulkan с
  исправлением возврата в полноэкранный режим;
- до 16 игроков в мультиплеере, старт матча без ожидания готовности всех
  игроков, защита от вылетов, исправления реплеев и иконок.

**Steam-режим:**

- перевод чата в лобби и матче, включая смешанные RU/EN сообщения;
- возвращены первичные системные сообщения лобби: MOTD, замена машины, новый
  владелец;
- чат скрывается на не-чатовых страницах и экране загрузки, исправлены его
  размеры и прокрутка;
- кнопка правил игры от нашего лобби не показывается в Steam-лобби;
- исправления Steam-иконки, меню и вылетов.

**Наш мастер-сервер (обязателен) и custom-мультиплеер:**

- лобби до 16 игроков, наш мастер-сервер, LAN и direct-IP;
- чат с переводом, фото, GIF-эмоциями, индикатором печати, историей и
  быстрыми сообщениями;
- голосовой чат Opus с отдельными настройками и голосовой набор в чат (RU/EN);
- иконки игроков (изображение, GIF или видео), честный ping, цвета чата и
  авто-покраска;
- выбор правил игры хостом и синхронизация со всеми участниками;
- Bomb Run, CTF с отбором флага по коллизии на хосте, синхронизация машин
  с частотой 15 мс, direct motion mesh, NAT/STUN/relay, IPv4/IPv6;
- проверка версии клиента на сервере, устойчивый перенос хоста и стабильный
  старт матча.

**Modtool и моды:**

- проверка и восстановление файлов игры, подробный отчёт о состоянии;
- автоматическое обновление через GitHub Releases с проверкой подлинности;
- классический интерфейс, справка по разделам, настройки в отдельных окнах;
- обязательные моды: папки карт, перенос данных из AppData и наш
  мастер-сервер (всегда включён);
- «Папки карт»: четыре стандартные папки, копирование карьерных и redline-трасс
  в `user\Career`; «Машина в меню»: выбор машины, деталей, цвета и колёс.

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
доступна последняя сборка **1.03** (перед 1.04), а также полные списки
изменений по версиям. 1.03 — старая версия: мастер-сервер на ней может
работать нестабильно или быть недоступен. Для игры на нашем мастер-сервере
используйте **1.04**.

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

The latest **1.03** build (before 1.04) is also available in Releases. It is an
older version: the master server may be unstable or unavailable on it. Use
**1.04** for playing on our master server.

## 🌐 English summary

**Modtool** is a mod manager and release repository for public mods for
Crashday (Steam). Download the latest build from
[Releases](https://github.com/AIkalIl/Modtool/releases/latest), unpack it next
to the game and run `modtool.exe`.

- Manage public mods, verify/repair game files, configure the game and install updates.
  Our master server is a required part of the build and cannot be disabled.
- Improvements cover both Steam mode (chat translation, lobby notices, chat UI,
  widescreen fix, music folder, crash fixes) and our master server (up to 16
  players, voice, emotes, icons, game rules, direct motion mesh).
- Full per-version change lists are published in Releases.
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
