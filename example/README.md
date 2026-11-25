# Example — Журнал сменных заметок

Маленький, но полный пример пары «требования / решение» для веб-приложения
из двух подсистем: **web-app** (SS-01) и **db** (SS-02).

- `requirements/` — цели, сценарии, FR/NFR, трассировка, аллокация, базлайн
- `solution/` — архитектура, ADR, карточки подсистем, ICD, верификация

Правила и шаблоны, по которым собран пример: `../principles/`.

```mermaid
flowchart LR
    subgraph REQ["requirements/"]
        G["GOAL"] --> UC["UC"] --> F["FR / NFR"]
        AL["allocation.md<br/>FR × подсистема"]
        BS["baselines.md<br/>req-v1.0"]
    end
    subgraph SOL["solution/"]
        ADR["ADR-001"]
        SS1["SS-01 web-app"]
        SS2["SS-02 db"]
        ICD["ICD-01"]
    end
    F --> AL
    AL --> SS1
    AL --> SS2
    ADR --> SS2
    SS1 <--> ICD
    ICD <--> SS2
    SS2 -.->|порождает FR-DB-001| F
    BS -.->|верифицируется| SOL
```
