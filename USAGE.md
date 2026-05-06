# Инструкция по использованию

## Подготовка

1. Установите PostgreSQL.
2. Создайте базу данных `confectionery`.
3. Убедитесь, что знаете логин/пароль пользователя БД.
4. Установите Node.js (вместе с npm).

## Запуск backend

```powershell
cd backend
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
$env:DATABASE_URL="postgresql+psycopg://postgres:YOUR_PASSWORD@localhost:5432/confectionery"
.\.venv\Scripts\python.exe -m alembic upgrade head
.\.venv\Scripts\python.exe -m uvicorn app.main:app --reload --port 8000
```

Проверка: [http://127.0.0.1:8000/docs](http://127.0.0.1:8000/docs)

## Запуск frontend

```powershell
cd frontend
npm install
npm run dev
```

Открыть: [http://127.0.0.1:5173](http://127.0.0.1:5173)

## Работа в интерфейсе

- `Заказы`: создание, изменение, удаление заказов.
- `Ресурсы`: ингредиенты, приход, сотрудники, оборудование.
- `Календарь`: просмотр операций и запуск планирования.
- `Техкарты`: просмотр рецептов и шагов производства.

## Частые проблемы

- `password authentication failed`  
  Проверьте `DATABASE_URL` и пароль PostgreSQL.

- `Activate.ps1` заблокирован  
  Используйте `.\.venv\Scripts\python.exe ...` без активации окружения.

- `npm` не найден  
  Установите Node.js и откройте новый PowerShell.
