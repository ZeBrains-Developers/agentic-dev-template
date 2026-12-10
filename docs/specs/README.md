# Спеки (SDD)

Одна задача — одна папка `YYYY-MM-DD-slug/` с тремя обязательными файлами из [_template/](_template/):

- `spec.md` — что и зачем: бизнес-контекст, скоуп, acceptance criteria;
- `plan.md` — как: TDD-задачи с конкретными файлами, тесты и негативные кейсы;
- `review.md` — сдача: гейт тестов, Code Review, Architecture Review, гейт ADR.

Опционально рядом: `api.md`, `ui.md`, `migration.md`, `eval.md`.

## Статусы

Draft → Ready → In Progress → Implemented → Released | Rejected | Superseded

Разработка без спеки Ready не начинается. Для оперативных багфиксов — фаст-трек (AGENTS.md, раздел 4): спека-лайт + failing-тест на баг + Code Review.

## Definition of Done

- все acceptance criteria покрыты задачами плана и тестами;
- тесты зелёные, гейт тестов в review.md подтверждён;
- Code Review и Architecture Review — pass;
- ADR-достойные решения оформлены;
- статус спеки и индекс ниже обновлены.

## Индекс

| Спека | Статус | Владелец | Примечание |
|---|---|---|---|
