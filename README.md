<div align="center">

<img src="assets/banner.svg" alt="Crashday Rev — Modtool & Public Mods" width="100%">

<br>

<img src="assets/badge-version.svg" alt="Modtool 1.04 (2701)">
<img src="assets/badge-updater.svg" alt="Updates: GitHub Releases">
<img src="assets/badge-platform.svg" alt="Windows · Crashday">
<img src="assets/badge-license.svg" alt="Strict proprietary license">

<br><br>

**[⬇ Скачать последнюю сборку](https://github.com/AIkalIl/Crashday-Rev/releases/latest)** ·
**[Журнал изменений](https://github.com/AIkalIl/Crashday-Rev/releases)** ·
**[Telegram: t.me/crashday](https://t.me/crashday)** ·
**[Лицензия](LICENSE)**

</div>

---

> [!IMPORTANT]
> В этом репозитории публикуются **только готовые релизные сборки и документация**.
> Исходный код, ключи подписи, служебные материалы и логи не выкладываются.
> Использование файлов регулируется жёсткой проприетарной лицензией: см. [`LICENSE`](LICENSE).
> Неофициальные зеркала, переупаковки и сторонние сборки запрещены.

## 🎮 О проекте

**Crashday Rev** — набор улучшений и менеджер **Modtool** для Steam-версии
Crashday 1.5.44. Modtool помогает устанавливать и обновлять сборку, управлять
модами, настраивать игру и запускать её.

**Modtool 1.04 (2701)** умеет:

- ✅ включать и выключать публичные моды в один клик;
- 🔄 проверять и устанавливать обновления Modtool и модов через **GitHub Releases**;
- 🛡 проверять подлинность и целостность обновлений;
- 🧩 проверять и восстанавливать файлы игры, сохраняя резервные копии;
- ⚙ настраивать графику, чат, иконку игрока, машину в меню и другие параметры;
- 🌐 работать с нашим мастер-сервером и локальной сетью;
- 📁 сохранять настройки, сохранения, иконки и пользовательские моды при обновлениях;
- 🖥 включать вайдскрин-фикс 16:9 / 21:9 в «Общих настройках» (по мотивам
  [`CDRE_WidescreenFix`](https://github.com/fxkCD/CDRE_WidescreenFix) от Fixik (Свинота)).

> [!NOTE]
> Для запуска нужна установленная **Crashday** (Steam-версия) и лицензионная
> копия игры. Modtool не заменяет игру.

> [!IMPORTANT]
> **Наш мастер-сервер (`master_server`) пока включается изредка, для тестов.**
> Круглосуточная работа **24/7** будет включена только после выпуска стабильной
> версии игры. Серверная часть в публичную сборку не входит — в сборке только
> клиентский мод `master_server`. Подробности о включении мастер-сервера и игре
> на нём — в Telegram: **[t.me/crashday](https://t.me/crashday)**.

## 📦 Публичные моды

В официальную сборку входят только перечисленные ниже публичные моды.
Состав сторонних сборок может отличаться.

| Мод | По умолчанию | Назначение |
|---|:---:|---|
| **Наш мастер-сервер** (`master_server`) | Включён | Клиентский мод мастер-сервера: лобби до 16 игроков, чат с переводом, голос, эмоции, иконки и честный ping. Серверная часть в сборку не входит; подробности — [t.me/crashday](https://t.me/crashday) |
| **Папки карт** (`folders`) | Обязателен | Удобные папки карт в выборе трасс, мультиплеере и редакторе |
| **Перенос данных** (`portable`) | Обязателен | Переносит сохранения, рекорды, реплеи и настройки из AppData в папку игры |
| **Suspension fix** | Включён | Исправляет проваливание колёс и кузова при жёстких контактах и приземлениях |
| [**DXVK x32**](https://github.com/doitsujin/dxvk) | Выключен | Слой D3D9 → Vulkan; на RTX 40/50 при мигании текстур ограничьте FPS (60/120/144/165/240) |
| **Машина в меню** (`menu_car`) | Включён | Выбор машины, деталей, цвета и колёс в главном меню |

> [!WARNING]
> **DXVK** по умолчанию выключен. На видеокартах NVIDIA RTX 40/50 при мигании
> текстур включите ограничение FPS (60, 120, 144, 165 или 240). Modtool покажет
> предупреждение при включении.

### Кратко о мастер-сервере

- Лобби до 16 игроков и локальная сеть.
- Чат с переводом, голосовое общение и голосовой набор.
- Эмоции, иконки игроков и честный ping.
- Мастер-сервер пока запускается нерегулярно, для тестов; режим **24/7**
  планируется после выхода стабильной версии игры. Следить за запусками —
  [t.me/crashday](https://t.me/crashday).

## 🙏 Авторы и источники

Мы уважаем работу других авторов:

- **[DXVK](https://github.com/doitsujin/dxvk)** — Philip Rebohle (doitsujin) и
  участники проекта; лицензия zlib. В сборке используется опциональный
  x32-компонент DXVK 3.2.1.
- **[CDRE_WidescreenFix](https://github.com/fxkCD/CDRE_WidescreenFix)** — Fixik
  (Свинота); идея и база вайдскрин-фикса для Crashday Redline Edition.
- Полный список сторонних компонентов и лицензий —
  [`THIRD-PARTY-NOTICES.txt`](THIRD-PARTY-NOTICES.txt).

## 💾 Установка

1. Скачайте последнюю сборку на странице **[Releases](https://github.com/AIkalIl/Crashday-Rev/releases/latest)**.
2. Распакуйте архив в папку установленной **Crashday** (рядом с игрой).
3. Запустите **`modtool.exe`**.
4. При первом запуске разрешите игре доступ к сети, если Windows спросит.
5. Оставьте включённым «Наш мастер-сервер» и нажмите **«Запустить игру»**.

Перед заменой файлов Modtool сохраняет резервные копии, а ваши настройки,
сохранения и моды не удаляет.

## 🔄 Обновления

- Нажмите **«Проверка обновлений»** вверху окна Modtool.
- Обновления публикуются в **GitHub Releases** этого репозитория и проверяются
  на подлинность и целостность.
- Перед установкой закройте Crashday; если игра запущена, Modtool попросит её закрыть.
- Настройки, сохранения, иконки, пользовательские моды и выбранные моды сохраняются.
- Старые версии публичных модов сохраняются в резервной копии.

## 🛠 Частые вопросы

| Проблема | Решение |
|---|---|
| «Не удалось проверить обновления» | Проверьте интернет и доступ к GitHub; нажмите «Повторить» позже |
| Ошибка при запуске | Нажмите **«Проверить файлы»** в Modtool — файлы будут проверены и восстановлены |
| Мигают текстуры с DXVK | Ограничьте FPS (60/120/144/165/240) или выключите DXVK в списке модов |
| Не работают голосовые функции | Проверьте микрофон в настройках Windows и разрешение для игры |
| Нужно перенести настройки | Скопируйте папку игры целиком вместе с сохранениями и настройками |

## 🖥 Системные требования

- **ОС:** Windows 10 / 11
- **Игра:** Crashday (Steam-версия)
- **DXVK:** видеокарта с поддержкой Vulkan (опционально)
- **Место на диске:** около 100 МБ для Modtool, обновлений и резервных копий

## 📜 Лицензия и правовая информация

> [!CAUTION]
> **Все права защищены. Проприетарная лицензия с жёсткими ограничениями.**
> Копирование, распространение, зеркалирование, переупаковка, модификация,
> декомпиляция, обход проверок и коммерческое использование запрещены.
> Полный текст — в файле [`LICENSE`](LICENSE).

- Официальный канал распространения — только
  **[GitHub Releases](https://github.com/AIkalIl/Crashday-Rev/releases)** этого репозитория.
- Скачивать файлы с зеркал, торрентов, сторонних сайтов и сборок **запрещено и небезопасно**.
- Сторонние компоненты (например, DXVK) остаются под своими лицензиями; см.
  [`THIRD-PARTY-NOTICES.txt`](THIRD-PARTY-NOTICES.txt).
- Crashday и её компоненты принадлежат их правообладателям; это соглашение не
  предоставляет прав на игру.
- Файлы предоставляются «как есть», без гарантий; автор не несёт ответственности
  за возможный ущерб или потерю данных.

## 🌐 English summary

**Crashday Rev** is a release repository for **Modtool** and public mods for
Crashday 1.5.44 (Steam). Download the latest build from
[Releases](https://github.com/AIkalIl/Crashday-Rev/releases/latest), unpack it next
to the game and run `modtool.exe`.

- Modtool manages mods, checks and restores game files, configures the game and
  updates itself and public mods through **GitHub Releases** with authenticity and
  integrity checks.
- Public mods: **master_server**, **folders**, **portable**, **Suspension fix**,
  **DXVK x32** (disabled by default), **menu_car**.
- The master server is currently started occasionally for testing only; 24/7
  operation will be enabled after the stable game release. The server side is not
  included in the public build; only the client mod `master_server` ships.
  Details: [t.me/crashday](https://t.me/crashday).
- Credits: [DXVK](https://github.com/doitsujin/dxvk) by Philip Rebohle and
  contributors; widescreen fix inspired by
  [CDRE_WidescreenFix](https://github.com/fxkCD/CDRE_WidescreenFix) by Fixik
  (Свинота).
- No source code or signing keys are published. All files are proprietary;
  copying, redistribution, mirroring, modification, reverse engineering and
  commercial use are prohibited. See [`LICENSE`](LICENSE) and
  [`THIRD-PARTY-NOTICES.txt`](THIRD-PARTY-NOTICES.txt).

<div align="center">

**Crashday Rev · Modtool 1.04 (2701) · by Alkalll**

</div>
