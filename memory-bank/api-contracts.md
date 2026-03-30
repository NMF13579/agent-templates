# api-contracts.md — Контракты API и схемы данных

> Здесь документируются ключевые API-эндпоинты, типы и схемы БД.
> Агент сверяется с этим файлом при работе с данными.

---

## Схема базы данных

### Таблица: [table_name]

```sql
CREATE TABLE [table_name] (
  id          uuid DEFAULT gen_random_uuid() PRIMARY KEY,
  created_at  timestamptz DEFAULT now() NOT NULL,
  updated_at  timestamptz DEFAULT now() NOT NULL
  -- добавь поля
);

-- RLS
ALTER TABLE [table_name] ENABLE ROW LEVEL SECURITY;
```

| Поле | Тип | Обязательное | Описание |
|---|---|---|---|
| id | uuid | ✅ | PK |
| created_at | timestamptz | ✅ | Дата создания |
| [field] | [type] | [✅/❌] | [описание] |

---

## Edge Functions / API-эндпоинты

### [GET/POST] `/[endpoint]`

**Назначение:** [что делает]  
**Auth:** [требуется / публичный]  
**Параметры:**
```typescript
interface RequestBody {
  // [описание]
}
```
**Ответ:**
```typescript
interface Response {
  // [описание]
}
```

---

## TypeScript-типы

```typescript
// Основные типы проекта
export type UserRole = 'admin' | '[role2]' | '[role3]';

export interface User {
  id: string;
  email: string;
  role: UserRole;
  // добавь поля
}
```
