# Источники

Материал в `principles/` — не один готовый фреймворк, а канон системной
инженерии (systems engineering) и прикладной инженерии требований
(requirements engineering), адаптированный под git-репозиторий документации.
Ниже — что откуда взято, с корректными формулировками для внутренних
регламентов: «структура основана на <источник>, адаптирована под проект».

## Стандарты и хендбуки

| Что | Где взято | Ссылка |
|---|---|---|
| Требования как процесс ЖЦ: состав, атрибуты, характеристики качества формулировок (verifiable, unambiguous...), baseline, traceability | **ISO/IEC/IEEE 29148:2018** (Requirements engineering) | <https://www.iso.org/standard/72089.html> |
| Аллокация системных требований на подсистемы, allocated vs derived requirements, интерфейсный менеджмент | **NASA Systems Engineering Handbook** (SP-2016-6105), раздел Requirements + Technical Assessments; бесплатно | <https://www.nasa.gov/wp-content/uploads/2018/09/nasa_systems_engineering_handbook_0.pdf> |
| Системный каркас: lifecycle processes, stakeholder needs → system requirements → system architecture | **INCOSE Systems Engineering Handbook** (актуальна v5, 2015; v6 — 2025) | <https://www.incose.org/products-and-publications/se-handbook> (официальная — платная; изложение в отраслевых курсах свободно) |
| «allocate», «satisfy», «verify» как формальные отношения | **SysML / MBSE**: allocation-отношения в языке моделирования | <https://sysml.org/specs/> |
| Российская адаптация ISO 15288 (системная инженерия) | **ГОСТ Р 57193-2017** | опубликован в базе Росстандарта |
| ТЗ на автоматизированные системы в российском контракте | **серия ГОСТ 34** (ГОСТ 34.602 и др.) | опубликован в базе Росстандарта |

## Книги

| Что | Источник |
|---|---|
| Карточки требований с атрибутами (ID, приоритет, статус, источник), трассировка, версии, метрики качества требований | Karl Wiegers, Joy Beatty, «Software Requirements» (рус. перевод: «Разработка требований к программному обеспечению») |
| ADR как формат фиксации решений | Michael Nygard, «Documenting Architecture Decisions» (2011) — краеугольная статья формата; развивается в adr.github.io |
| User stories «Как <роль>, я хочу..., чтобы...» | Mike Cohn, «User Stories Applied» |
| Given/When/Then как формат критериев приёмки | Dan North, BDD (Behavior-Driven Development) |
| MoSCoW-приоритизация | DSDM-консорциум (метод 1990-х) |

## Отраслевые практики

| Что | Источник |
|---|---|
| ICD (Interface Control Document), ICWG-процессы | Аэрокосмос и оборонка (NASA/DoD standard practices); в гражданском софте то же самое — API-контракты |
| Аллокация требований по подсистемам в agile-масштабе | SAFe Large Solution level: solution intent, allocation, capabilities |
| Матрицы «требование × подсистема» в инструментах | IBM DOORS, Polarion, Jama — так требования живут в реальных RE-инструментах |
| Capability-based planning | INCOSE, DoDAF |
| Бюджеты производительности/надёжности, перемножение доступности последовательной цепочки | Классика reliability/performance engineering, изложена в SE-хендбуках выше |
| Базлайны = теги, верификация релиза против тега | Docs-as-repo практика; в инструментах (DOORS и др.) — формальные baseline-модули |
| NFR как цель (SLO), методика измерения как индикатор (SLI) | Google SRE Book, гл. Service Level Objectives, свободно: <https://sre.google/sre/service-level-objectives/> |

## Что адаптировано мной (не цитата из стандарта)

Конкретные деревья папок `requirements/` и `solution/` из шаблонов, карта
соответствия между ними, набор файлов principles (README, allocation.md,
versioning.md, card-templates.md) — это сборка канона под git-репозиторий,
не копия какого-либо фреймворка. Похожие скелеты встречаются в docs-as-repo
шаблонах, SAFe solution intent и учебных курсах по RE. Для внутреннего
регламента корректно писать: «структура основана на ISO 29148 и NASA/INCOSE
SE Handbook, адаптирована под проект».

## Что читать, если углубляться

1. **NASA SE Handbook** — бесплатно, внятно, allocated/derived и интерфейсный
   менеджмент объяснены лучше всего.
2. **ISO/IEC/IEEE 29148** — формальные определения и минимальный состав
   атрибутов; удобен как «база» для ссылок во внутренних регламентах.
3. **Wiegers/Beatty** — прикладной уровень без аэрокосмической дисциплины:
   лучший вход для команды.
4. **INCOSE SE Handbook + SysML** — модельный подход с явными
   allocate/satisfy/verify.
5. **SAFe glossary** — терминология для agile-процессов (solution intent).
