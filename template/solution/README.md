# Solution — <название системы>

Реализация требований из `../requirements/`. Связь с ними — по ID, без
цитирования текстов (правила — `../../principles/solution-template.md`).

| Раздел | Содержимое |
|---|---|
| `01-architecture/` | Контекст, декомпозиция, ADR |
| `02-subsystems/` | Карточки подсистем |
| `03-interfaces/` | ICD между подсистемами и внешние контракты |
| `04-data/` | Физическое хранение |
| `05-deployment/` | Стенды, observability, runbooks, capacity |
| `06-verification/` | Методика тестирования, матрица верификации, TC-карточки |

## Карта соответствия с requirements/

| requirements/ | solution/ | Связь |
|---|---|---|
| `00-overview/scope.md` | `01-architecture/context.md` | одна граница с двух сторон |
| `03-functional/FR-*.md` | `02-subsystems/SS-*/README.md` | satisfy-списки (вью на allocation) |
| `04-nonfunctional/*` | `adr/` + `05-deployment/capacity.md` | бюджеты и подтверждение |
| `06-traceability/allocation.md` | satisfy-списки SS | одна матрица, два взгляда |
| `06-traceability/matrix.md` | `06-verification/matrix.md` | замыкание петли |

## Правила связи

- Единственный источник аллокации: `../requirements/06-traceability/allocation.md`.
- Производные требования, порождённые ADR, живут в requirements/03-functional.
- ICD обязателен для каждой пары R+P/R+R в аллокации.
- Методика разовых измерений NFR — в TC-карточках; непрерывных — в
  observability.md. capacity.md фиксирует только результаты.
