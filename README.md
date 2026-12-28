# TwenBlock AI 2026 · RU/EN 5.1

[Русский](#ru) · [English](#en) · [SHA-256](#sha-256)

<a id="ru"></a>

## Русский

**Tianwen Block AI 2026 (TwenBlock AI)** — среда разработки для программирования микроконтроллеров и плат. В ней можно собрать программу из визуальных блоков, просмотреть код, подключить расширения для датчиков и дисплеев, собрать проект и загрузить его на плату.

Программа поддерживает ASRPRO, APM32F103, TW32F003, ESP32C3, C51, STC12, STC15, STC8, STC32G12K, STC32G144K, CH32V003, CH32V103, Tianwen Vision и другие аппаратные платформы. В планах развития — поддержка дополнительных типов микросхем, автономное программирование и инструменты на основе искусственного интеллекта для ускорения разработки проектов.

**Системные требования программы** — Windows 7 и новее, 32- или 64-разрядная система. Совместимость пакета перевода со всеми этими конфигурациями отдельно не проверялась.

### Скачать программу

- [Скачать Tianwen Block AI 2026 с Google Диска](https://drive.google.com/file/d/1j9sc1b6IW1iR2B7MuSE9mij4BpVSJQJD/view?usp=sharing)
- [Скачать ZIP с сайта twen51.com](http://twen51.com/video/new/zipfiles/aisoftware_download/twenBlock_AI_2026_1207.zip)

<<<<<<< HEAD
**RU/EN 5.1** — неофициальное обновление для установленной TwenBlock AI **0.2.12** под Windows. Ссылки выше ведут к базовой программе. Для обновления нужен отдельный пакет `TwenBlock_AI_0.2.12_RU_EN_5.1_FULL.zip`.
=======
### Двуязычный интерфейс RU/EN

**RU/EN 4.5** — неофициальное обновление интерфейса для установленной программы. Если вы устанавливаете TwenBlock впервые, сначала скачайте программу по одной из ссылок выше. Затем установите полный пакет перевода. Если у вас уже есть RU/EN 4.4, достаточно обновления.

| Параметр | Значение |
| --- | --- |
| Требуемая версия TwenBlock AI | 0.2.12 от 7 декабря 2026 года |
| Файл запуска | `twenblock_RU_EN.exe` |
| Язык при первом запуске | Русский |
>>>>>>> 76fa91db787af4b9780ab55db8170be2f2929f1a

### История изменений

#### 5.1 — до 63 команд, группы и контроль памяти

- **64 голосовых шаблона.** Один шаблон занимает фраза активации, остальные доступны для 1–63 команд. Добавлены русские и английские списки на 47 и 63 команды. Режим свыше 31 команды экспериментальный.
- **Восемь групп (0–7).** При обучении и выборочном удалении прошивка учитывает группу команды. Все группы используют общую память. Выбор группы не ограничивает распознавание её командами.
- **Диагностика через UART.** Блок «Свободная память →» выводит текущую оценку свободной динамической памяти и минимум среди замеров. Редактор отдельно рассчитывает объём записей во Flash по плану обучения.
- **Исправлен конфликт ID.** Для выборочного удаления зарезервированы номера 13001–13063. При переходе с 5.0 с включённым удалением по ID заново создайте модель и загрузите новую прошивку.

#### 5.0 — настройка самообучения ASRPRO

- В блоке самообучения появился выбор от 1 до 31 команды и одного или двух повторов. Для старых проектов сохранены 10 команд и два повтора.
- Пороги активации и команд регулируются отдельно. Начальные значения — 37 и 35. Уменьшение порога повышает чувствительность и риск ложных срабатываний.
- Редактор Speech сохраняет план в проекте, импортирует и экспортирует JSON, проверяет повторяющиеся фразы и показывает заполнение шаблонов. При сборке проверяются ID команд и подсказок.
- Появилось выборочное удаление для переобучения одной команды. По умолчанию оно отключено. Добавлены списки на 12 и 31 команду и подготовка русских и английских ответов и подсказок в WAV.

#### 4.X — двуязычный интерфейс и расширения

- Добавлены русский и английский интерфейсы с сохранением выбора. Переведены меню, настройки, подсказки, контекстные команды, комментарии редактора и сообщения при завершении работы.
- Уточнены предупреждения при смене режима, сохранении, удалении фона и импорте модели. В меню «Проект» команда сохранения указывает, что будет сохранено — блоки или код.
- Переведены названия примеров и реплики «Голосового диалога». Добавлены редактор русских фраз и инструменты Windows для подготовки голосовых ответов.
- В каталоге расширений появился поиск по переведённым названиям. Переведён 141 тип блоков в 12 расширениях ASRPRO, включая WS2812, DHTxx, ST7735, TM1650, TM1637, ModbusMaster, ESP-WIFI, cJSON и MiBox. Отдельно обновлены блоки, списки и подсказки 11 вариантов ST7789.
- В окне «Создать с ИИ» переведены выбор ядра, панель блоков, роли файлов, сообщения чата и ошибки. Исправлено отображение Tianwen Vision.
- Удалены встроенный ключ Google API и запрос к устаревшему сервису сокращения ссылок. Полная ссылка на проект формируется локально.

### Установка и обновление

<<<<<<< HEAD
1. Сохраните проект и закройте TwenBlock. Проверьте версию в `version.json` рядом с `twenblock.exe`. Сделайте резервную копию установки, проектов, моделей и списков фраз.
2. Распакуйте пакет в отдельную папку. Из `RU_EN` скопируйте **`app`, `asrpro` и `twenblock_RU_EN.exe`** в каталог с `twenblock.exe`. Объедините одноимённые папки с заменой совпадающих файлов. Сохраните `_internal` и остальные файлы программы.
3. Проверьте, что `asrpro` и `toolchains` находятся рядом. Папку `Speech` храните отдельно от собственных списков. Папку `ORIGINAL` при установке не копируйте.
4. Запустите `twenblock_RU_EN.exe`. При первом запуске выбран русский язык. Для отката восстановите резервную копию установки и проекта. Файлы на плате при этом не меняются.
=======
Используйте полный комплект 4.5. В нём исправлены и 17 копий скриптов в `ORIGINAL`. Если вы обновляете распакованный комплект вручную, обновите обе папки — `RU_EN` и `ORIGINAL`. В старых архивах и истории Git ключ может сохраняться. Обновление не отзывает ключ и не меняет историю репозитория.
>>>>>>> 76fa91db787af4b9780ab55db8170be2f2929f1a

### Как сменить язык

| Куда переключиться | Путь в текущем интерфейсе | Быстрый доступ |
| --- | --- | --- |
| На английский | Ещё → Настройки → Язык интерфейса → English | Ещё → Язык / EN |
| На русский | More → Settings → Interface language → Русский | More → Language / RU |

Дождитесь сообщения о сохранении выбора, сохраните проект и **перезапустите программу** через `twenblock_RU_EN.exe`. Смена языка сохраняет содержимое проекта и введённые фразы. Очистка данных встроенного браузера может сбросить настройку.

### Первый проект с голосовым управлением

1. В стандартном режиме ASRPRO откройте копию примера 1.18 или добавьте один блок **Распознавание речи → Самообучение речи**. Если нужно сохранить модель проекта, при открытии примера выберите «Сохранить текущие файлы».
2. Нажмите **Ctrl+Alt+R** или выберите «Речь и самообучение…» в контекстном меню блока. Откройте `Speech/phrases_ru_12.json`. Отредактируйте фразы и ответы, нажмите «Применить к блоку» и сохраните проект. Для резервной копии экспортируйте JSON.
3. Назначьте действия в `ASR_CODE`. ID 10300 служит для активации, 10301 пропускается, команды занимают 10302–10364. Например, назначьте включение светодиода на 10302 и выключение на 10303.
4. Создайте модель. Если нужны голосовые ответы, подготовьте их через `Speech/MakeVoice.cmd` по инструкции `Speech/README_RU.txt`. Для этого потребуется подходящий голос Windows, доступный через `System.Speech`.
5. Соберите и загрузите прошивку. Обучите плату своим голосом и проверьте команды после перезапуска питания. Смена языка интерфейса и импорт JSON сами по себе не обучают плату.

### Проверка памяти

Настройте свободный UART и выберите ту же скорость в мониторе порта. Добавьте блок **«Свободная память →»** для этого UART в отдельную задачу с паузой 1000 мс. Сравните показания при обучении, воспроизведении и после перезапуска. В файле `Speech/Memory_RU.txt` описан порядок проверки.

| Поле UART | Что показывает в байтах |
| --- | --- |
| `free` | Оценка свободной памяти, сумма `tail` и `reuse` |
| `low` | Наименьшее значение `free` среди замеров после запуска |
| `tail` | Резерв до конца области кучи |
| `reuse` | Свободные блоки внутри уже выделенной области |

Короткие пики расхода памяти между замерами могут остаться незамеченными. Значение `free` не гарантирует, что доступен один непрерывный блок такого размера.

### Если что-то пошло не так

| Проблема | Что проверить |
| --- | --- |
| Нет переключателя языка | Проверьте заголовок окна и путь запуска. Файл `twenblock_RU_EN.exe` должен находиться рядом с исходным `twenblock.exe`, а обновлённые файлы — в `app`, без вложенной папки `app/app`. |
| Язык не сохранился | Полностью закройте программу и запустите её снова. Если появилось сообщение об ошибке сохранения, проверьте доступность локального хранилища встроенного браузера. |
| Остались китайские или русские надписи | Системные диалоги, отдельные окна EXE, внешние сервисы, новые расширения и пользовательские проекты могут сохранять исходный язык. Часть английского перевода выполнена автоматически. |

---

<a id="en"></a>

## English

**Tianwen Block AI 2026 (TwenBlock AI)** is a development environment for microcontrollers and boards. You can build programs with visual blocks, inspect the generated code, add sensor and display extensions, compile projects and upload them to a board.

Supported platforms include ASRPRO, APM32F103, TW32F003, ESP32C3, C51, STC12, STC15, STC8, STC32G12K, STC32G144K, CH32V003, CH32V103, Tianwen Vision and others. Planned improvements include support for more chip families, offline programming and AI-assisted tools to speed up project development.

**Application requirements** — Windows 7 or later, 32-bit or 64-bit. The language pack has not been tested on every supported Windows configuration.

### Download the application

- [Download Tianwen Block AI 2026 from Google Drive](https://drive.google.com/file/d/1j9sc1b6IW1iR2B7MuSE9mij4BpVSJQJD/view?usp=sharing)
- [Download the ZIP from twen51.com](http://twen51.com/video/new/zipfiles/aisoftware_download/twenBlock_AI_2026_1207.zip)

<<<<<<< HEAD
**RU/EN 5.1** is an unofficial update for an existing installation of TwenBlock AI **0.2.12** on Windows. The links above download the base application. The update requires the separate `TwenBlock_AI_0.2.12_RU_EN_5.1_FULL.zip` package.
=======
### Bilingual RU/EN interface

**RU/EN 4.5** is an unofficial interface update for an existing installation. If you are new to TwenBlock, first install the application from either link above. Then install the full language pack. If you already have RU/EN 4.4, use the smaller patch.

| Item | Value |
| --- | --- |
| Required TwenBlock AI version | 0.2.12, December 7, 2026 |
| Launcher | `twenblock_RU_EN.exe` |
| First launch | Russian |
>>>>>>> 76fa91db787af4b9780ab55db8170be2f2929f1a

### Release history

#### 5.1 — Up to 63 commands, groups and memory monitoring

- **64 voice templates.** One slot holds the wake phrase, leaving room for 1–63 commands. New Russian and English sample lists cover 47 and 63 commands. Configurations above 31 commands are experimental.
- **Eight groups (0–7).** Firmware uses group IDs when registering or deleting individual recordings. Groups share the same slots. Selecting a group does not restrict recognition to that group.
- **UART diagnostics.** The Free heap block reports estimated free heap space and the lowest sampled value. The editor separately estimates Flash usage from the training plan.
- **ID conflict resolved.** Individual deletion now uses IDs 13001–13063. When upgrading from 5.0 with deletion by ID enabled, regenerate the model and upload the new firmware.

#### 5.0 — Configurable ASRPRO training

- The training block introduced a choice of 1–31 commands and one or two repetitions. Older projects retain the defaults of 10 commands and two repetitions.
- Wake and command thresholds can be adjusted independently. The defaults are 37 and 35. Lower thresholds increase sensitivity and the risk of false triggers.
- Speech saves training plans in projects, imports and exports JSON, checks for duplicate phrases and displays planned template usage. The build checks command and prompt IDs.
- Optional deletion by ID lets you retrain a single command. It is off by default. This release added 12- and 31-command sample lists and WAV preparation for Russian and English replies and prompts.

#### 4.X — Bilingual interface and extensions

- Added Russian and English interfaces and saved language preferences. Translated menus, settings, tooltips, context menus, editor comments and the closing screen.
- Clarified warnings for mode changes, saving, background removal and model imports. The Project menu identifies whether Save applies to blocks or code.
- Translated example titles and Voice Dialog phrases. Added a Russian phrase editor and Windows tools for preparing audio replies.
- Added catalog search by translated name. Translated 141 block types across 12 ASRPRO extensions, including WS2812, DHTxx, ST7735, TM1650, TM1637, ModbusMaster, ESP-WIFI, cJSON and MiBox. Updated blocks, dropdowns and tooltips for 11 ST7789 variants.
- Translated the core selector, block pane, file roles, chat messages and errors in Create with AI. Corrected the Tianwen Vision label.
- Removed the embedded Google API key and the obsolete URL shortening request. Full project links are generated locally.

### Installation and updates

<<<<<<< HEAD
1. Save your project and close TwenBlock. Check `version.json` beside `twenblock.exe`. Back up the installation, projects, models and phrase lists.
2. Extract the package separately. Copy **`app`, `asrpro` and `twenblock_RU_EN.exe`** from `RU_EN` into the folder containing `twenblock.exe`. Merge directories and replace matching files. Keep `_internal` and all other application files.
3. Verify that `asrpro` and `toolchains` are sibling directories. Keep `Speech` separate from your own lists. Leave `ORIGINAL` out of the installation.
4. Launch `twenblock_RU_EN.exe`. Russian is the default language. To roll back, restore your installation and project backups. This leaves the board firmware unchanged.
=======
Use the full 4.5 package. It also includes 17 corrected script copies in `ORIGINAL`. If you patch an unpacked distribution manually, update both `RU_EN` and `ORIGINAL`. Older archives and Git history may still contain the key. This update does not revoke the key or rewrite repository history.
>>>>>>> 76fa91db787af4b9780ab55db8170be2f2929f1a

### Switching languages

| Target language | Menu path in the current interface | Shortcut |
| --- | --- | --- |
| English | Ещё → Настройки → Язык интерфейса → English | Ещё → Язык / EN |
| Russian | More → Settings → Interface language → Русский | More → Language / RU |

Wait for the confirmation, save your project and **restart the application** using `twenblock_RU_EN.exe`. Switching languages leaves project content and user-entered phrases intact. Clearing the embedded browser’s profile data may reset your preference.

### Your first voice project

1. In ASRPRO standard mode, open a copy of example 1.18 or add one **Speech recognition → Speech training** block. To preserve your existing model, choose Keep current files when opening the example.
2. Press **Ctrl+Alt+R** or right-click the block and choose Speech and training. Open `Speech/phrases_en_12.json`, edit the phrases and replies, select Apply to block and save the project. Export JSON for a backup.
3. Assign actions in `ASR_CODE`. The wake phrase uses ID 10300. Skip 10301 and use 10302–10364 for commands. For example, assign 10302 to turn the LED on and 10303 to turn it off.
4. Generate the model. For custom replies, run `Speech/MakeVoice.cmd` as described in `Speech/README_EN.txt`. You need a matching Windows voice available to `System.Speech`.
5. Build and upload the firmware. Train the board with your voice and test the commands after a power cycle. Changing the interface language or importing JSON alone does not train the board.

### Memory monitoring

Configure an unused UART and match its baud rate in the serial monitor. Run **Free heap →** on that UART in a separate task with a 1000 ms delay. Compare readings during training, playback and after restarting. See `Speech/Memory_EN.txt` for the test procedure.

| UART field | Meaning in bytes |
| --- | --- |
| `free` | Estimated free heap, the sum of `tail` and `reuse` |
| `low` | Lowest sampled `free` since startup |
| `tail` | Uncommitted space at the end of the heap |
| `reuse` | Free blocks within the existing allocation arena |

Sampling can miss short peaks in memory usage. The reported `free` value does not guarantee a single contiguous allocation of that size.

### Troubleshooting

| Problem | What to check |
| --- | --- |
| The language selector is missing | Check the window title and launcher path. Place `twenblock_RU_EN.exe` next to the original `twenblock.exe`. Updated files belong in `app`. Check for an accidental `app/app` directory. |
| The language did not change | Close the application completely and reopen it. If you saw a save error, check whether the embedded browser can use local storage. |
| Some labels are still in Chinese or Russian | System dialogs, some native windows, external services, new extensions and user projects may retain their original language. Some English text was machine translated. |

---


<<<<<<< HEAD
=======
Контрольные суммы относятся только к двум архивам перевода 4.5. Для проверки выполните в PowerShell команду для скачанного файла и сравните результат с таблицей.

These checksums apply only to the two 4.5 language pack archives. Run the command for your download in PowerShell and compare the result with the table.
>>>>>>> 76fa91db787af4b9780ab55db8170be2f2929f1a
