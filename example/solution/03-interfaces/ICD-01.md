# ICD-01 — Контракт между SS-01 web-app и SS-02 db

**Стороны:** SS-01 (потребитель), SS-02 (поставщик)
**Статус:** agreed
**Основание:** аллокация FR-001..FR-003 (R в SS-01 + P в SS-02)

## Протокол

PostgreSQL wire protocol, TCP 5432. Подключение из SS-01 пулом соединений
(макс. 20).

## Схема данных (минимальная)

```sql
CREATE TABLE shifts (
    id        BIGSERIAL PRIMARY KEY,
    starts_at TIMESTAMPTZ NOT NULL
);

CREATE TABLE notes (
    id         BIGSERIAL PRIMARY KEY,
    shift_id   BIGINT NOT NULL REFERENCES shifts(id),
    author     TEXT   NOT NULL,
    title      VARCHAR(100) NOT NULL,
    body       TEXT   NOT NULL CHECK (char_length(body) <= 5000),
    created_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX notes_shift_created ON notes (shift_id, created_at DESC);
```

## Операции по требованиям

| FR | Операция | Семантика ошибок |
|---|---|---|
| FR-001 | INSERT INTO notes | 23505 (дубликат) — не ожидается; 22001 — отклонено SS-01 заранее |
| FR-002 | SELECT ... ORDER BY created_at DESC LIMIT 50 OFFSET ? | пустой результат = пустая смена |
| FR-003 | DELETE FROM notes WHERE id = ? | 0 строк = заметка уже удалена, SS-01 трактует как успех |

## Нефункциональные параметры стыка

- Бюджет SS-02 в операциях FR-001: ≤ 280 мс p95 (NFR-001)
- Таймаут SS-01 на запрос к SS-02: 1500 мс, далее 503 пользователю
- Режим read: SS-01 читает только с primary (упрощение, допустимо при нагрузке ≤ 50)

## Изменение контракта

Правки ICD-01 — ревью обеих сторон. Проверка целостности: каждая пара R+P в
allocation.md должна иметь строку в этом документе (см. allocation.md,
колонка «Производное на стыке»).
