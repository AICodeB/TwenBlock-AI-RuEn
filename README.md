# TwenBlock AI 2026 · RU/EN

[Русский](#ru) · [English](#en)

> **Статус публикации.** Сейчас на GitHub опубликован только файл `README.md`. **Распространение файлов локализации и модификаций официального дистрибутива TwenBlock начнётся только после получения разрешения от компании-правообладателя Tianwen.**
>
> **Publication status.** This GitHub repository currently contains only `README.md`. **Localization files and modifications to the official TwenBlock distribution will be distributed only after the rights holder, Tianwen, grants permission.**

<a id="ru"></a>

## Русский

Это независимый проект русской и английской локализации TwenBlock AI 2026. Базовая версия программы — **0.2.13** (сборка 1215). Текущая версия доработок — **5.5.1**. Номера ниже обозначают этапы разработки. Архивы, исполняемые файлы, библиотеки и исходный код в репозитории не опубликованы.

### О программе

**Tianwen Block AI 2026 (TwenBlock AI)** — среда разработки для программирования микроконтроллеров и плат. В ней можно собрать программу из визуальных блоков, просмотреть код, подключить расширения для датчиков и дисплеев, собрать проект и загрузить его на плату.

Программа поддерживает ASRPRO, APM32F103, TW32F003, ESP32C3, C51, STC12, STC15, STC8, STC32G12K, STC32G144K, CH32V003, CH32V103, Tianwen Vision и другие аппаратные платформы. В планах развития — поддержка дополнительных типов микросхем, автономное программирование и инструменты на основе искусственного интеллекта для ускорения разработки проектов.

**Системные требования программы** — Windows 7 и новее, 32- или 64-разрядная система. Совместимость пакета перевода со всеми этими конфигурациями отдельно не проверялась.

[Оригинальная TwenBlock 0.2.13 на сайте производителя](https://haohaodada.com/video/new/zipfiles/aisoftware_download/twenBlock_AI_2026_1215.zip). Локализация и доработки проекта в этот дистрибутив не входят.

### История разработки

#### 5.5.1 — чат с ИИ

- Переведены подписи участников, кнопки показа и скрытия рассуждений, история диалогов, счётчики и подсказки.
- Для удаления текущего и сохранённого диалога предусмотрены разные уведомления. По умолчанию выбрана «Отмена».

#### 5.5 — нативные модули и два независимых пакета

- В пакет № 1 входят локализация, отдельные приложения для русского и английского языков, Speech, AI Guard и три 32-разрядные библиотеки. В них перенесена часть логики выбора языка, проверки голосовых ресурсов и ограничения доступа ИИ. При запуске проверяется целостность библиотек.
- Отключён запрос статистики установки `installStatisticsQT`. Другие сетевые функции остаются активными.
- В пакет № 2 выделены 40 файлов исправлений сборки и прошивки. Два исправления интерфейса ASRPRO и Vision входят в пакет № 1. Файлы пакетов не пересекаются.

#### 5.4 — AI Guard

При первом запросе можно выбрать чат без локальных инструментов или доступ к папке `AI_Share`. Для просмотра списка файлов, чтения и создания нового TXT требуется отдельное подтверждение. Произвольные команды, удаление и перезапись файлов через инструменты помощника заблокированы. В журнале фиксируются действия и расход баллов, если сервис его сообщает.

Ограничения относятся к инструментам встроенного чата. Текст сообщений, вставленный код и разрешённые результаты могут передаваться сервису ИИ. Не вводите пароли, ключи и конфиденциальные данные.

#### 5.3 — исправления сборки

Исправлены обработка ошибок преобразования файлов, проверка результатов сборки и передача кодов завершения. Добавлены проверки в редакторах ASRPRO и Vision.

#### 5.2–5.2.1 — голосовые подсказки

Добавлены 149 встроенных русских подсказок и шесть папок для пользовательских записей RU1–RU3 и EN1–EN3. При сборке учитывается, что нескольким командам может соответствовать один звуковой файл. Для собственных записей используется WAV PCM, 16 кГц, 16 бит, моно.

#### 5.1 — до 63 команд, группы и контроль памяти

- **План на 64 голосовых шаблона.** Один шаблон занимает фраза активации, остальные доступны для 1–63 команд. Добавлены русские и английские списки на 47 и 63 команды. Режим свыше 31 команды экспериментальный.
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
- В каталоге расширений появился поиск по переведённым названиям. Выполнен перевод 141 типа блоков в 12 расширениях ASRPRO, включая WS2812, DHTxx, ST7735, TM1650, TM1637, ModbusMaster, ESP-WIFI, cJSON и MiBox. Отдельно обновлены блоки, списки и подсказки 11 вариантов ST7789.
- В окне «Создать с ИИ» переведены выбор ядра, панель блоков, роли файлов, сообщения чата и ошибки. Исправлено отображение Tianwen Vision.
- Удалены встроенный ключ Google API и запрос к устаревшему сервису сокращения ссылок. Полная ссылка на проект формируется локально.

### Как устроено самообучение ASRPRO

В тестовой сборке редактор Speech открывается по **Ctrl+Alt+R**. В нём задаются фразы и ответы, а в блоке `ASR_CODE` каждому ID назначается действие. Например, команда 10302 может включать светодиод, а 10303 — выключать. Фраза активации использует ID 10300. Номер 10301 пропускается.

Озвучка отвечает за воспроизведение подсказок. Для распознавания пользователь записывает команды своим голосом на плате. Смена языка интерфейса или импорт JSON сами по себе не обучают плату. Готовая русская акустическая модель в проект не входит.

### Проверка памяти

Настройте свободный UART и выберите ту же скорость в мониторе порта. Добавьте блок **«Свободная память →»** для этого UART в отдельную задачу с паузой 1000 мс. Сравните показания при обучении, воспроизведении и после перезапуска.

| Поле UART | Что показывает в байтах |
| --- | --- |
| `free` | Оценка свободной памяти, сумма `tail` и `reuse` |
| `low` | Наименьшее значение `free` среди замеров после запуска |
| `tail` | Резерв до конца области кучи |
| `reuse` | Свободные блоки внутри уже выделенной области |

Короткие пики расхода памяти между замерами могут остаться незамеченными. Значение `free` не гарантирует, что доступен один непрерывный блок такого размера.

### Что проверено

В Chromium проверены отдельные сценарии интерфейса на обоих языках. Код DLL проверялся в эмуляторе x86. Полный запуск в Windows, работа с сервером и физическая поддержка 64 шаблонов на ASRPRO пока не подтверждены. В отдельных системных окнах, внешних сервисах и новых расширениях могут оставаться непереведённые надписи.

---

<a id="en"></a>

## English

This independent project provides Russian and English localization for TwenBlock AI 2026 **0.2.13** (build 1215). The current development version is **5.5.1**. The versions below describe development milestones. No archives, executables, libraries or source code have been published in this repository.

### About the application

**Tianwen Block AI 2026 (TwenBlock AI)** is a development environment for microcontrollers and boards. You can build programs with visual blocks, inspect the generated code, add sensor and display extensions, compile projects and upload them to a board.

Supported platforms include ASRPRO, APM32F103, TW32F003, ESP32C3, C51, STC12, STC15, STC8, STC32G12K, STC32G144K, CH32V003, CH32V103, Tianwen Vision and others. Planned improvements include support for more chip families, offline programming and AI-assisted tools to speed up project development.

**Application requirements** — Windows 7 or later, 32-bit or 64-bit. The language pack has not been tested on every supported Windows configuration.

[Original TwenBlock 0.2.13 on the manufacturer’s website](https://haohaodada.com/video/new/zipfiles/aisoftware_download/twenBlock_AI_2026_1215.zip). The vendor package does not include this project’s localization or modifications.

### Development history

#### 5.5.1 — AI chat

- Localized participant labels, reasoning controls, conversation history, counters and tooltips.
- Separate prompts explain what happens when deleting the current chat or a saved conversation. Cancel is selected by default.

#### 5.5 — Native modules and two independent packages

- Package 1 contains the localization, separate Russian and English launchers, Speech, AI Guard and three 32-bit libraries. The libraries handle parts of language selection, voice resource validation and AI access control. The launchers check library integrity at startup.
- The `installStatisticsQT` installation statistics request is disabled. Other network features remain active.
- Package 2 contains 40 build and flashing fixes. Two additional ASRPRO and Vision interface fixes are part of package 1. The packages share no files.

#### 5.4 — AI Guard

The first request offers a choice between chat without local tools and access to the `AI_Share` folder. Each directory listing, file read and new TXT file requires approval. Chat tools cannot run arbitrary commands, delete files or overwrite existing files. The activity log records actions and point charges when the service reports them.

These restrictions apply to built-in chat tools. Messages, pasted code and approved tool results may reach the AI service. Keep passwords, keys and confidential information out of chat.

#### 5.3 — Build fixes

Improved conversion error handling, build output checks and exit code reporting. Added checks in the ASRPRO and Vision editors.

#### 5.2–5.2.1 — Voice prompts

Added 149 built-in Russian prompts and six folders for custom recordings, RU1–RU3 and EN1–EN3. The build process handles multiple commands sharing the same audio file. Custom recordings use 16 kHz, 16-bit mono PCM WAV.

#### 5.1 — Up to 63 commands, groups and memory monitoring

- **Planning for 64 voice templates.** One slot holds the wake phrase, leaving room for 1–63 commands. New Russian and English sample lists cover 47 and 63 commands. Configurations above 31 commands are experimental.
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

### How ASRPRO voice training works

In the test build, **Ctrl+Alt+R** opens the Speech editor. Define phrases and replies there, then assign actions to IDs in `ASR_CODE`. For example, command 10302 can turn an LED on and 10303 can turn it off. The wake phrase uses ID 10300. ID 10301 is skipped.

Voice prompts control audio playback. For recognition, the user records commands on the board. Changing the interface language or importing JSON alone does not train the board. The project includes no pretrained Russian acoustic model.

### Memory monitoring

Configure an unused UART and match its baud rate in the serial monitor. Run **Free heap →** on that UART in a separate task with a 1000 ms delay. Compare readings during training, playback and after restarting.

| UART field | Meaning in bytes |
| --- | --- |
| `free` | Estimated free heap, the sum of `tail` and `reuse` |
| `low` | Lowest sampled `free` since startup |
| `tail` | Uncommitted space at the end of the heap |
| `reuse` | Free blocks within the existing allocation arena |

Sampling can miss short peaks in memory usage. The reported `free` value does not guarantee a single contiguous allocation of that size.

### Test coverage

Selected interface workflows were tested in Chromium in both languages. The native DLL code was tested in an x86 emulator. Full Windows operation, live server integration and support for 64 templates on physical ASRPRO hardware remain unverified. Some system dialogs, external services and new extensions may retain untranslated text.
