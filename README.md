# [PROJECT_NAME]

> [Одна строка — суть проекта]

## Быстрый старт

```bash
git clone [repo-url]
cd [project-name]
npm install
cp .env.example .env.local   # заполни переменные
npm run dev
```

## Документация проекта

| Файл | Содержание |
|---|---|
| [`CLAUDE.md`](./CLAUDE.md) | Контракт AI-агента: правила, стек, запреты |
| [`START.md`](./START.md) | Быстрый контекст для старта сессии |
| [`HANDOFF.md`](./HANDOFF.md) | Журнал передачи — последнее состояние работы |
| [`docs/ROADMAP.md`](./docs/ROADMAP.md) | План разработки по этапам |
| [`memory-bank/project-status.md`](./memory-bank/project-status.md) | Текущий статус проекта |
| [`memory-bank/features.md`](./memory-bank/features.md) | Журнал реализованных фич |
| [`memory-bank/fixes.md`](./memory-bank/fixes.md) | Журнал исправленных багов |
| [`memory-bank/decisions.md`](./memory-bank/decisions.md) | Архитектурные решения (ADR) |
| [`memory-bank/api-contracts.md`](./memory-bank/api-contracts.md) | API-контракты и схемы данных |

## Структура проекта

```
[PROJECT_NAME]/
├── src/
│   ├── components/
│   ├── pages/
│   ├── lib/
│   ├── hooks/
│   └── types/
├── supabase/
│   ├── migrations/
│   └── functions/
├── docs/
├── memory-bank/
├── CLAUDE.md
├── START.md
└── HANDOFF.md
```

## Стек

[Перечисли технологии с ссылками]

## Лицензия

[MIT / Private]
