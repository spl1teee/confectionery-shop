# Система управления кондитерским цехом

Веб-приложение для управления заказами, складом ингредиентов, ресурсами и расписанием операций.

## Технологии

- Backend: `Python`, `FastAPI`, `SQLAlchemy`, `Alembic`
- База данных: `PostgreSQL`
- Frontend: `React`, `Vite`

## Быстрый запуск

### 1. Подготовка БД

```sql
CREATE DATABASE confectionery;
```

### 2. Запуск backend

```powershell
cd backend
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
$env:DATABASE_URL="postgresql+psycopg://postgres:zxcv@localhost:5432/confectionery"
.\.venv\Scripts\python.exe -m alembic upgrade head
.\.venv\Scripts\python.exe -m uvicorn app.main:app --reload --port 8000
```

API docs: [http://127.0.0.1:8000/docs](http://127.0.0.1:8000/docs)

### 3. Запуск frontend

```powershell
cd frontend
npm install
npm run dev
```

Frontend: [http://127.0.0.1:5173](http://127.0.0.1:5173)

## Структура проекта

Подробная структура: `PROJECT_STRUCTURE.md`.

## Ключевые API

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
