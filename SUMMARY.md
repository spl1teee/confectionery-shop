# Итог проекта

## Что сделано

- Проект переведен на модульную структуру backend:
  - `app/models`
  - `app/schemas`
  - `app/routers`
  - `app/services`
- Монолитный frontend на `web/app.js` заменен на `React + Vite` в `frontend/`.
- Обновлена документация и удалены устаревшие файлы старой структуры.

## Текущий стек

- `Python`, `FastAPI`, `SQLAlchemy`, `Alembic`, `PostgreSQL`
- `React`, `Vite`, `Node.js`, `npm`

## Основной функционал

- Авторизация (базовый вход).
- CRUD заказов.
- Склад ингредиентов и приход.
- Управление сотрудниками и оборудованием.
- Автопланирование операций и календарный просмотр.
- Просмотр технологических карт.

## Backend API

- `POST /api/auth/login`
- `GET/POST /api/ingredients`
- `POST /api/ingredients/{id}/receive`
- `GET/PATCH/DELETE /api/equipment/{id}`
- `GET/POST/PATCH/DELETE /api/employees/{id}`
- `GET /api/products`
- `GET /api/recipes`
- `GET/POST/PUT/DELETE /api/orders`
- `GET /api/operations`
- `POST /api/planning/run`
- `GET /api/schedule/{date}`

## Состояние проекта

- Архитектура приведена к целевой структуре.
- Документация синхронизирована с текущим кодом.
- Проект готов к локальному запуску и коммиту.
