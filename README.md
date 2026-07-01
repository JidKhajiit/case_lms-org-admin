# LMS Org Admin

Multi-tenant LMS admin: org limits, course placement, CSV export тестов.

**Источник:** Sira Academy (40 коммитов, course placement + export tests).

## Проблема

LMS с организациями (B2B): каждая org имеет лимиты на курсы, инструкторов, файлы. Админ создаёт курсы для org. Нужен export результатов тестов.

## Решение

| Вкладка | Функционал |
|---------|------------|
| Organizations | Лимиты, toggle canCreateCourses, edit dialog |
| Course placement | Create course с проверкой лимитов |
| Export tests | CSV для одного студента или всего курса |

## Запуск

```bash
npm install && npm run dev
```

## Senior-сигнал

Multi-tenant RBAC UI, limit enforcement, client-side CSV generation.

## Сценарии

1. Beta School — 3/3 courses → попытка создать 4-й → alert
2. Export → выбрать курс → скачать CSV
