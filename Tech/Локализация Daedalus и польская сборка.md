# Локализация Daedalus и польская сборка

Дата исследования: 2026-08-04.

## Короткий вывод

Для TheReef лучше не переносить все тексты из рабочих `.d` в UID-константы и не поддерживать вторую ветку исходников. Рекомендуемая модель — **локализация на этапе сборки**:

1. Текущее русское дерево остаётся единственным редактируемым source of truth.
2. Для неизменённых vanilla-файлов польская сборка берёт готовый польский файл из закреплённой версии Unified Gothic 1 scripts.
3. Для изменённых vanilla-файлов и собственных файлов TheReef генератор сохраняет текущий код и заменяет только локализуемые string-токены и комментарии OutputUnits по persistent-каталогу RU → PL.
4. Генератор пишет отдельный временный польский build-root в CP1250 и отдельный корневой `.src`.
5. Из этого root обычным способом собираются польские Game DAT и OutputUnits. `OU.CSL`/`OU.BIN` остаются производными артефактами, а не главным хранилищем перевода.

Это закрывает одним механизмом:

- `C_INFO.description`;
- строки `Info_AddChoice`;
- имена NPC и предметов, журналы, документы, экранные сообщения;
- subtitle-комментарии у `AI_Output`, из которых строятся OutputUnits.

При обычной русской разработке этот генератор вообще не нужен. Он запускается только при извлечении новых строк, проверке каталога и польской сборке, поэтому опасение о тяжёлом шаге на каждом локальном изменении снимается.

## Ранее сделанный задел

Предыдущее обсуждение — чат **«План локализации мода»**, thread `019f37f8-01c9-7b91-b1fe-5cd62babd623` от 6 июля 2026 года. Его результат:

- `docs/superpowers/plans/2026-07-06-localization-ready-scripts.md` — план двух locale manifests, двух DAT и двух комплектов OutputUnits;
- `Gothic/_work/data/Scripts/Content/TheReef/ReefText.d` — уже начатое решение для строк, которые раньше были раскиданы по пользовательским полям (`name`, `description`, `TEXT[]`, строки документов и так далее), в частности по `ReefItems.d`;
- Workshop staging уже создаёт `languages.yaml` с `russian` и `polish`;
- `TheReef_pl.ini` пока является launcher-visible заглушкой и указывает на тот же русский `.mod`, что и `TheReef_ru.ini`.

Старый план предлагал продолжить эту нормализацию и разделить результат на `ReefText_RU.d`/`ReefText_PL.d`. Само вынесение уже полезно: оно убирает пользовательский текст из механического описания предметов и делает связи вроде `ItWrPirateDiary_NAME`, `ItWrPirateDiary_TEXT0` и `ItWrPirateDiary_BODY1_1` явными.

Новый постпроцессинг не должен отменять или разворачивать эту работу. Он меняет только масштаб обязательной миграции:

- уже вынесенные строки остаются в `ReefText.d` и получают особенно хорошие стабильные keys от имён `const string`;
- новые строки можно и дальше выносить туда, когда это улучшает структуру конкретного mod-файла;
- но перевод не блокируется требованием сначала переписать в такой стиль все vanilla и dialogue scripts;
- `AI_Output` comments, `C_INFO.description` и `Info_AddChoice` всё равно требуют более общего extractor/renderer слоя.

## Что подтверждено в текущем репозитории

### Текущая граница vanilla/mod уже вычислима без физической перекладки файлов

За baseline принят commit `955d28788c3535d9b656ffaff046978f9dd3636f` с импортом Unified Snowball scripts. При сравнении его `Scripts/` с текущим `Gothic/_work/data/Scripts/` по относительному пути и Git blob hash на 2026-08-04 получается:

| Категория | Файлов |
|---|---:|
| Неизменённые оригинальные | 390 |
| Изменённые оригинальные | 46 |
| Новые/mod-owned | 49 |
| Удалённые оригинальные | 860 |

Следовательно, раскладывать всё дерево руками по `mdk`, `mdk-overrides` и `mod` для локализации не обязательно. Эту классификацию может каждый раз детерминированно строить небольшой provenance manifest. Физические GMBT layers можно сделать позднее в рамках `docs/gmbt-full-build-plan.md`.

### Реальная переводческая поверхность заметно меньше всего дерева

Грубый CP1251-скан только изменённых и новых `.d` показал:

| Категория | Файлов с кириллицей | Строковых литералов | Прямых `AI_Output` с русским subtitle-комментарием |
|---|---:|---:|---:|
| Изменённые оригинальные | 25 | 706 | 0 |
| Новые/mod-owned | 20 | 186 | 655 |

Это верхняя оценка: среди 892 литералов есть технические и непользовательские строки. Но она показывает важное свойство схемы:

- 390 неизменённых original-файлов не надо прогонять через ручной перевод — их можно целиком взять из польского upstream;
- переводы 706 унаследованных строк в изменённых оригиналах можно в основном автоматически засеять сопоставлением русской и польской vanilla-базы;
- вручную переводятся прежде всего новые и действительно изменённые фразы TheReef.

## Что показал внешний research

### Unified scripts действительно предназначены для multilingual mod base

[VaanaCZ/gothic-1-classic-scripts](https://github.com/VaanaCZ/gothic-1-classic-scripts) содержит оригинальные и unified-ветки на нескольких языках. Автор прямо описывает unified scripts как согласованную базу для мультиязычных модов.

Важные ограничения:

- латинские языки, включая польский, используют Windows-1250, а русские scripts — Windows-1251;
- Gothic не поддерживает Unicode/multibyte scripts, и для польских глифов нужна подходящая fontmap texture;
- между языками встречаются не только разные литералы, но и структурные отличия. Например, в польском `G_CanNotUse` изменён порядок конкатенации строк ради польской грамматики;
- обычная генерация OU в Spacer может обрезать финальный extended-ASCII символ. Автор рекомендует завершать реплики ASCII-знаком пунктуации.

Отсюда следует: глобальной замены одинаковых RU-строк на PL недостаточно. Нужны контекстные ключи и редкий escape hatch для структурных locale-патчей.

### В Gothic 1 уже есть живой проект с отдельной translation database

[auronen/Gothic-1-localization](https://github.com/auronen/Gothic-1-localization) поддерживает единый кодовый базис Gothic 1, отдельные каталоги переводов и согласованные compiled scripts/OutputUnits. Переводы лежат в `.translations/<locale>/*.csv`, разбиты по доменам (`Items.csv`, `Cutscenes.csv`, `SVM.csv`, `Text_Constants.csv`, диалоговые группы), и редактируются через Weblate.

Это не значит, что TheReef надо немедленно перевести на его source tree: такой переход дал бы большой diff и потребовал бы отдельного аудита функциональной эквивалентности. Но проект подтверждает, что модель «общий Daedalus code + persistent CSV + генерируемые language artifacts» уже реально используется именно для Gothic 1.

Практическое применение для TheReef:

- взять у проекта формат и разделение каталога как референс;
- использовать польские CSV как дополнительную translation memory;
- не менять текущий Snowball-based source tree без отдельной миграции.

### GMBT подходит как orchestration layer

[GMBT](https://github.com/Szmyk/gmbt) официально описывает последовательные asset layers `mdk`, `mdk-overrides`, `thirdparty`, `mod`, merge scripts, reparse и обновление subtitles. В конфиге также есть `pre`/`post` hooks для `assetsMerge` и `subtitlesUpdate`.

Поэтому генератор не должен встраиваться внутрь GMBT или ZenGin. Достаточно:

1. перед `assetsMerge` сформировать locale-specific script layer;
2. дать GMBT смержить его поверх польской базы;
3. разрешить штатное обновление subtitles из уже польских `AI_Output` comments;
4. собрать DAT и OU обычным reparse flow.

### `zReparse` и zParserExtender — компиляторы/инжекторы, а не нужный препроцессор локализации

Обычный [`zReparse`](https://gothic-modding-community.github.io/gmc/zengin/scripts/general_info/compilation/) заставляет движок перечитать `.src` и собрать `.dat`. Сам по себе он не предоставляет hook «перед каждым string literal вызвать внешний переводчик».

[`zParserExtender`](https://gothic-modding-community.github.io/gmc/zengin/scripts/extenders/zparserextender/daedalus_injection/) умеет:

- runtime injection `.d`/`.src` из `System/Autorun`;
- hook/override функций, instances и variables;
- `-zReparse_Game` и `-zReparse_OU`;
- сохранить изменённые Game DAT и OU;
- возвращать runtime-локализованную строку через [`Str_GetLocalizedString`](https://gothic-modding-community.github.io/gmc/zengin/scripts/extenders/zparserextender/externals/string/);
- менять значения отдельных parser symbols.

Но использовать его как основной localization layer для TheReef невыгодно:

1. Не каждый литерал является отдельным symbol. Строки внутри `Info_AddChoice`, `Log_AddEntry`, `Doc_PrintLines` и других вызовов нечего универсально менять через symbol API.
2. Текст OutputUnits находится в source-комментариях/OU и нужен до runtime; `Str_GetLocalizedString` его не покрывает.
3. Для `C_INFO` пришлось бы hook-ать множество instances. Документация zParserExtender отдельно предупреждает, что dialogue hook пока может оставлять одновременно старый и новый диалог.
4. Runtime-функция встраивает несколько языков в исходники/DAT и добавляет зависимость от выбранного языка Union. Это противоречит требованию иметь отдельный польский DAT и отдельную Workshop-конфигурацию.
5. Такой подход не использует готовый оригинальный польский перевод vanilla scripts.

Итого: zParserExtender полезен в самом конце как удобный compiler (`-zReparse_Game -zReparse_OU`), но не как место, где должна жить translation database.

## Сравнение подходов

| Подход | Плюсы | Главные проблемы | Вердикт |
|---|---|---|---|
| Две полные ветки RU/PL scripts | Просто понять runtime | Постоянный merge logic changes, огромные дубли и риск расхождения | Не использовать |
| Продолжать вынос полевых строк в `ReefText_RU/PL.d` | Уже хорошо решает разбросанные `name`/`description`/`TEXT[]` в mod-файлах; явные имена | Если сделать обязательным для всего дерева, массово переписывает vanilla style; отдельно не покрывает OU comments | Сохранить как полезную нормализацию mod-кода, но дополнить общим pipeline |
| Патчить только `OU.CSL/BIN` | Быстрый старт для subtitles | Не покрывает `C_INFO.description`, choices, items, logs; создаёт второй source of truth | Только одноразовый импорт/аварийный hotfix |
| Runtime-localization через zParserExtender | Один DAT, переключение языка на runtime | Не покрывает все literals и OU; hooks; runtime dependency | Не соответствует release model |
| Полный постпроцессинг всего русского дерева | Не трогает canonical source | Придётся переводить весь vanilla заново, если не использовать польскую базу | Лучше, но избыточно |
| **Гибрид: PL vanilla base + generated overlay** | Использует оригинальный польский перевод, один canonical mod code, покрывает literals и OU | Нужен extractor/renderer и редкие structural patches | **Рекомендуется** |

## Рекомендуемая архитектура

### Трёхсторонняя locale-сборка

У генератора есть три исходных состояния:

- `B_ru` — закреплённая русская Unified baseline, соответствующая импортированному состоянию;
- `B_pl` — соответствующая закреплённая польская Unified baseline;
- `M_ru` — текущее русское дерево TheReef.

Результат `M_pl` строится по файловым правилам:

| Состояние файла | Источник польского результата |
|---|---|
| `M_ru == B_ru` | взять файл целиком из `B_pl` |
| Файл новый в TheReef | взять `M_ru`, заменить локализуемые spans из каталога, записать CP1250 |
| Файл изменён относительно `B_ru` | сохранить код `M_ru`, автоматически засеять унаследованные переводы из пары `B_ru`/`B_pl`, заменить новые/изменённые строки из каталога |
| Файл удалён TheReef | не включать его в итоговый `.src`; отдельно проверять manifest deleted originals |

```mermaid
flowchart LR
    BR[Закреплённая RU baseline] --> P[Provenance + semantic alignment]
    BP[Закреплённая PL baseline] --> P
    MR[Текущие RU scripts TheReef] --> P
    C[UTF-8 RU → PL catalog] --> R[Token-preserving renderer]
    P --> R
    S[Редкие structural PL patches] --> R
    R --> ROOT[Generated PL root, CP1250]
    ROOT --> G[GMBT / zReparse Game + OU]
    G --> DAT[PL DAT]
    G --> OU[PL OU.CSL + OU.BIN]
```

### Каталог переводов

Не использовать простую map по русскому тексту: одинаковая русская фраза может требовать разных польских форм в разных контекстах. Нужен стабильный semantic key.

Предпочтительный формат для первого этапа — UTF-8 CSV по доменам, близкий к `Gothic-1-localization` и совместимый с Weblate/табличным редактированием:

```text
Tools/Localization/catalog/
  pl/
    dialogues.csv
    choices.csv
    items.csv
    journals.csv
    ui.csv
```

Минимальные колонки:

```csv
key,source_ru,translation_pl,kind,owner
ou:DIA_BARON_HERBS_STILL_NEEDED_00_10,"Черт... Дай мне посидеть спокойно.","...",output_unit,DIA_Baron
field:DIA_BARON_HERBS_STILL_NEEDED.description,"Я принёс травы.","...",c_info_description,DIA_BARON_HERBS_STILL_NEEDED
choice:DIA_BARON_HERBS_INFO:DIA_BARON_HERBS_ASK,"Что тебе нужно?","...",info_choice,DIA_BARON_HERBS_INFO
```

Правила ключей:

- OutputUnit: `ou:<OUTPUT_UNIT_ID>` — ID уже стабилен и уникален;
- field: `field:<INSTANCE>.<FIELD>` или `field:<INSTANCE>.<FIELD>[<INDEX>]`;
- const: `symbol:<CONST_NAME>`;
- choice: `choice:<OWNER_FUNCTION>:<CALLBACK_FUNCTION>`, occurrence number только если пара реально повторяется;
- прочий call argument: `call:<OWNER_SYMBOL>:<CALLEE>:arg<N>:<SEMANTIC_ORDINAL>`.

Путь и номер строки хранятся как обновляемая reference для переводчика, но не являются identity: строки двигаются слишком часто.

`source_ru` нужен для review и stale detection. Если русский текст при том же key изменился, extractor обновляет source и помечает польский перевод требующим проверки, а не молча применяет старое значение.

Для уже вынесенных значений из `ReefText.d` ключ `symbol:<CONST_NAME>` предпочтительнее file/field context: он напрямую сохраняет проделанную привязку строки к смысловому полю (`_NAME`, `_DESC`, `_TEXT0`, `_HEADER`, `_BODY...`). Renderer заменяет значение константы только в generated PL copy; рабочий CP1251 `ReefText.d` остаётся русским.

### Extractor должен быть token-aware

Regex полезен только для первичной инвентаризации. Рабочий extractor должен понимать как минимум Daedalus string tokens, comments, enclosing symbol и call arguments.

Для TheReef можно переиспользовать lexer/parser из DaedalusMock или сделать узкий tokenizer, который сохраняет byte offsets. Полный pretty-print AST не нужен и нежелателен.

Нужны два слоя обнаружения:

1. Semantic rules для известных пользовательских поверхностей:
   - `C_INFO.description`;
   - `Info_AddChoice`;
   - `C_NPC.name`;
   - item `name`, `description`, `TEXT[]`;
   - log/document/print functions;
   - subtitle-комментарий конкретного `AI_Output` ID.
2. Safety scan всех кириллических literals/comments, чтобы новая пользовательская поверхность не прошла мимо rules.

Technical strings должны исключаться по типизированному правилу, а не по общему «похоже на uppercase»: waypoints, routines, visuals, animation/sceme names, WAV/SFX, fonts, resource paths, function names.

### Renderer должен менять только конкретные spans

Renderer читает canonical `.d` как CP1251 и заменяет только ранее извлечённые диапазоны:

- содержимое string token;
- текст после `//` у соответствующего `AI_Output`;
- при необходимости locale-specific structural patch.

Всё остальное — пробелы, комментарии, идентификаторы, регистр, порядок кода и line endings — остаётся байт-в-байт тем же. Итоговый PL-файл кодируется в CP1250.

Полезный основной invariant: render с locale `ru` и identity-каталогом должен воспроизводить canonical файлы байт-в-байт. Если это не так, генератор меняет больше, чем должен.

### Structural locale patches — редкий, но обязательный escape hatch

Некоторые языковые различия нельзя выразить заменой литерала: польский может требовать другой порядок конкатенации или иной format string. Для таких случаев допустим маленький каталог патчей:

```text
Tools/Localization/patches/pl/
  Content/_intern/G_Functions/G_CanNotUse.patch
```

Правила:

- patch содержит только языковую структуру, а не общую gameplay-логику;
- должен применяться к ожидаемому canonical source hash;
- конфликт блокирует PL build;
- по возможности целое предложение переводится одной строкой/format string, а не собирается из грамматических фрагментов;
- полный PL override-файл допустим только как явно документированное исключение.

Для неизменённых vanilla-файлов такие патчи не нужны: структурно правильная польская версия уже приходит из `B_pl`.

## OutputUnits

### Не патчить OU как главный workflow

Если польский generated root уже содержит польские комментарии:

```d
AI_Output(self, other, "DIA_..._00_10"); // Polski napis.
```

то GMBT/OU update может построить польский CSL, после чего reparse создаёт польский BIN. В результате один catalogue entry `ou:<ID>` управляет и source review, и итоговым subtitle.

Преимущества перед прямым CSL patching:

- ID и WAV stem остаются в том же вызове и легко проверяются;
- нет отдельной RU → PL базы исключительно для OU;
- новая реплика автоматически попадает в missing-translation check;
- C_INFO/choices и subtitle переводятся одним pipeline.

Прямое редактирование `OU.CSL` имеет смысл только:

- для одноразового импорта уже готового перевода;
- если конкретный OU tool не может корректно пересобрать часть оригинального архива;
- как диагностический эксперимент в копии, но не как canonical storage.

### Обязательные OU invariants

- набор OutputUnit IDs в RU и PL совпадает;
- WAV stems совпадают с ID и не переводятся;
- все новые PL subtitles имеют перевод;
- PL subtitle не заканчивается extended-ASCII буквой без ASCII-пунктуации, чтобы не попасть под известный trimming bug Spacer;
- `OU.CSL` и `OU.BIN` собираются как согласованная пара для каждого языка;
- gameplay test подтверждает одновременно польский subtitle и ожидаемый русский/выбранный WAV.

## Встраивание в build pipeline

Предлагаемый интерфейс инструмента:

```text
localize inventory              # классификация файлов и список surface
localize extract --locale pl    # обновить каталог, не теряя переводов
localize check --locale pl      # missing/stale/encoding/invariant checks
localize render --locale pl     # создать disposable CP1250 root
localize build --locale pl      # render + GMBT orchestration
```

Целевые каталоги:

```text
Tools/Localization/
  catalog/pl/*.csv              # tracked
  patches/pl/*.patch            # tracked, редко
  manifests/upstreams.lock      # tracked RU/PL revisions and path mapping
  out/pl/...                    # ignored/generated
```

GMBT integration:

1. `pre assetsMerge` вызывает `localize render --locale pl`.
2. Polish config использует закреплённую PL base и generated overlay.
3. Subtitle update запускается после merge, уже по PL sources.
4. `zReparse_Game` и `zReparse_OU` создают language-specific artifacts.
5. Workshop build упаковывает отдельный польский DAT/OU и меняет `TheReef_pl.ini`, чтобы он больше не ссылался на русский content binding.

RU workflow остаётся быстрым:

- разработчик редактирует существующие CP1251 `.d`;
- обычные DaedalusMock-тесты не требуют PL render;
- быстрый `localize inventory/check-changed` можно запускать в CI или перед release;
- полный PL render и GMBT нужны только при проверке/сборке польского варианта.

## Проверки, без которых pipeline будет хрупким

### Provenance

- каждое текущее script path относится ровно к одной категории;
- baseline revisions закреплены hash-ами, не плавающими branch names;
- rename/path-case обрабатываются явно;
- deleted originals имеют отдельный manifest;
- Ikarus/LeGo gitlinks не считаются vanilla blob-файлами.

### Каталог

- semantic keys уникальны;
- удалённые keys не исчезают молча, а становятся obsolete;
- изменение `source_ru` делает перевод stale;
- для required PL entry нет пустого перевода;
- translator видит owner, kind и source reference;
- glossary фиксирует имена, термины и обращения.

### Render

- RU identity render байт-в-байт совпадает с canonical input;
- PL output полностью кодируется CP1250;
- вне разрешённых technical contexts в PL root не остаётся кириллица;
- после удаления локализуемых spans token stream RU и PL одинаков для файлов без structural patch;
- structural patch применяется только к ожидаемому source hash;
- `.src` содержит правильные файлы и сохраняет parse order.

### Compile/package

- отдельные DAT действительно различаются по локализованным strings;
- PL `C_INFO.description` и `Info_AddChoice` видны в игре;
- PL OU subtitle соответствует тому же ID/WAV;
- польская fontmap отображает `ąćęłńóśźż`;
- Workshop launcher выбирает реально польский `.ini`, DAT и OU;
- compiled artifacts свежее исходных/generated `.d`.

## Предлагаемая последовательность внедрения

### Этап 0. Ничего не реструктурировать, сделать read-only inventory

Сначала реализовать только:

- Git provenance classifier;
- token-aware extraction;
- отчёт по `kind`, owner, key, source, path/line;
- CSV skeleton без генерации файлов.

Это проверит качество ключей и реальную поверхность без риска для текущей сборки.

### Этап 1. Proof of concept на трёх поверхностях

Взять:

- один mod dialogue с `AI_Output`;
- его `C_INFO.description`/`Info_AddChoice`;
- один изменённый vanilla-файл, например item/text script.

Сделать каталог, CP1250 render и проверки token equivalence. На этом этапе не запускать GMBT автоматически; сначала осмотреть generated diff.

### Этап 2. Bootstrap vanilla translation memory

Закрепить RU/PL upstream revisions и автоматически сопоставить строки `B_ru` ↔ `B_pl` по semantic key. Неуверенные/неоднозначные пары оставить на ручную проверку.

Особенно проверить известные structural differences, перечисленные в Unified scripts, и завести PL patches только там, где изменённый TheReef-файл пересекается с таким отличием.

### Этап 3. Покрыть все mod-owned и modified файлы

- заполнить PL catalog;
- добавить missing/stale/CP1250 checks;
- включить Cyrillic leak scan;
- не расширять старое вынесение в `ReefText.d` без практической необходимости.

### Этап 4. Собрать PL DAT и OU

Подключить отдельный generated `.src`, собрать в изолированном root и провести smoke playtest:

- меню выбора диалога;
- вложенный `Info_AddChoice`;
- обычная реплика и voice;
- journal/document/item text;
- сохранение/загрузка с существующим C_INFO state.

### Этап 5. Связать с GMBT и Workshop

Только после доказанного ручного round trip:

- добавить locale-specific GMBT config/hook;
- собирать отдельные RU/PL artifacts;
- обновить `Tools/Build`, чтобы `TheReef_pl.ini` ссылался на PL content;
- сохранить текущий русский build entrypoint без обязательного locale generation.

## Решения, которые стоит принять до реализации

1. Какой upstream считать `B_pl`: Vaana Unified PL или snapshot из `Gothic-1-localization`. Для минимального diff логичнее начать с соответствующей Vaana Unified PL базы, а CSV Auronen использовать как translation memory.
2. Хранить CSV по доменам или gettext PO. Для текущего Gothic/Weblate ecosystem CSV проще; PO полезнее, если сразу нужен развитый fuzzy/context workflow.
3. Где держать upstream snapshots: Git submodule, cached download по lock file или генерируемый local checkout. Не стоит копировать 390 неизменённых файлов в основной mod source tree.
4. Нужна ли польская озвучка сейчас. Если нет, PL package сохраняет те же OutputUnit IDs и русские WAV, меняются только subtitles/text.
5. Как назвать compiled artifacts и разделить `.mod` archives. Это packaging decision и не должно влиять на format каталога.

## Итоговая рекомендация

Начать не с переноса строк в UID и не с патчинга `OU.CSL`, а с **read-only extractor + persistent contextual CSV**. Затем построить польский root по трёхсторонней модели `B_ru + B_pl + M_ru`.

Такой подход:

- сохраняет живые русские `.d` удобными для разработки;
- использует оригинальный польский перевод там, где vanilla не менялась;
- не создаёт вторую gameplay-ветку;
- делает C_INFO, choices и OU частями одной translation database;
- естественно встраивается в будущую GMBT layer architecture;
- оставляет zParserExtender на правильной границе — компиляция DAT/OU, а не управление переводческой базой.

## Источники

- [Gothic 1 Classic Scripts: unified scripts, encodings and language differences](https://github.com/VaanaCZ/gothic-1-classic-scripts)
- [Gothic 1 Localization: common code base, CSV catalogs and Weblate](https://github.com/auronen/Gothic-1-localization)
- [GMBT: asset layers, subtitle update and hooks](https://github.com/Szmyk/gmbt)
- [Daedalus compilation and SRC/DAT model](https://gothic-modding-community.github.io/gmc/zengin/scripts/general_info/compilation/)
- [zParserExtender Daedalus injection](https://gothic-modding-community.github.io/gmc/zengin/scripts/extenders/zparserextender/daedalus_injection/)
- [zParserExtender hooking limitations and model](https://gothic-modding-community.github.io/gmc/zengin/scripts/extenders/zparserextender/daedalus_injection/hooks/)
- [zParserExtender runtime string localization functions](https://gothic-modding-community.github.io/gmc/zengin/scripts/extenders/zparserextender/externals/string/)
- [zParserExtender compile/export options](https://gothic-modding-community.github.io/gmc/zengin/scripts/extenders/zparserextender/daedalus_injection/other/)
