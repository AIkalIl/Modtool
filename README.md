<div align="center">

<img src="assets/banner.svg" alt="Crashday Rev — Modtool & Public Mods" width="100%">

<br>

<img src="assets/badge-version.svg" alt="Modtool 1.04">
<img src="assets/badge-updater.svg" alt="Updates: GitHub Releases">
<img src="assets/badge-platform.svg" alt="Windows · Crashday">
<img src="assets/badge-license.svg" alt="Strict proprietary license">

<br><br>

**[⬇ Скачать](https://github.com/AIkalIl/Crashday-Rev/releases/latest)** ·
**[Обновления](https://github.com/AIkalIl/Crashday-Rev/releases)** ·
**[Telegram: t.me/crashday](https://t.me/crashday)** ·
**[Лицензия](LICENSE)**

</div>

---

> [!IMPORTANT]
> Здесь публикуются **только готовые сборки и краткая информация**. Исходный код не
> публикуется. Использование файлов регулируется жёсткой проприетарной лицензией
> ([`LICENSE`](LICENSE)): копирование, переупаковка, зеркала и модификация запрещены.

## 🎮 О проекте

**Crashday Rev** — набор улучшений и менеджер **Modtool** для Steam-версии
Crashday. В одном окне: запуск игры, управление модами, настройки и обновления.

- ✅ удобное управление публичными модами;
- 🔄 автоматическая проверка и установка обновлений;
- 🛠 проверка и восстановление файлов игры;
- ⚙ настройки графики, чата и интерфейса;
- 🌐 наш мастер-сервер (обязателен) и локальная сеть.

> Для игры нужна установленная **Crashday** (Steam-версия).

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

## 🙏 Авторы

- **[DXVK](https://github.com/doitsujin/dxvk)** — Philip Rebohle (doitsujin) и
  участники проекта.
- **[CDRE_WidescreenFix](https://github.com/fxkCD/CDRE_WidescreenFix)** — Fixik
  (Свинота), идея и база вайдскрин-фикса.
- Сторонние компоненты — в [`THIRD-PARTY-NOTICES.txt`](THIRD-PARTY-NOTICES.txt).

## 💾 Установка

1. Скачайте последнюю сборку в разделе
   **[Releases](https://github.com/AIkalIl/Crashday-Rev/releases/latest)**.
2. Распакуйте архив рядом с установленной игрой.
3. Запустите **`modtool.exe`**.
4. При первом запуске разрешите игре доступ к сети, если Windows спросит.

Настройки, сохранения и моды сохраняются. Перед заменой файлов создаётся резервная копия.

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

- Официальный источник — только **[GitHub Releases](https://github.com/AIkalIl/Crashday-Rev/releases)**.
- Скачивание со сторонних сайтов, зеркал и торрентов запрещено и небезопасно.
- Crashday и её компоненты принадлежат их правообладателям.
- Файлы предоставляются «как есть», без гарантий.

## 🌐 English summary

**Crashday Rev** is a release repository for **Modtool** and public mods for
Crashday (Steam). Download the latest build from
[Releases](https://github.com/AIkalIl/Crashday-Rev/releases/latest), unpack it next
to the game and run `modtool.exe`.

- Manage public mods, verify/repair game files, configure the game and install updates.
  Our master server is a required part of the build and cannot be disabled.
- The master server is currently started occasionally for testing only; 24/7
  operation will be enabled after the stable game release. Details:
  [t.me/crashday](https://t.me/crashday).
- Credits: [DXVK](https://github.com/doitsujin/dxvk) and
  [CDRE_WidescreenFix](https://github.com/fxkCD/CDRE_WidescreenFix) by Fixik (Свинота).
- No source code is published. All files are proprietary — see
  [`LICENSE`](LICENSE) and [`THIRD-PARTY-NOTICES.txt`](THIRD-PARTY-NOTICES.txt).

<div align="center">

**Crashday Rev · Modtool 1.04 · by Alkalll**

</div>
