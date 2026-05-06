# Структура проекта

## Корень

```text
.
├── backend/
├── frontend/
├── .gitignore
├── README.md
├── PROJECT_STRUCTURE.md
├── USAGE.md
├── SCENARIOS_IMPLEMENTATION.md
├── SUMMARY.md
└── ATTRIBUTIONS.md
```

## Backend (`backend/`)

```text
backend/
├── app/
│   ├── __init__.py
│   ├── database.py
│   ├── seed.py
│   ├── main.py
│   ├── models/
│   ├── schemas/
│   ├── routers/
│   └── services/
├── alembic/
│   ├── env.py
│   ├── script.py.mako
│   └── versions/
│       └── 0001_initial.py
├── alembic.ini
├── requirements.txt
└── .env.example
```

## Frontend (`frontend/`)

```text
frontend/
├── src/
│   ├── api/
│   │   └── index.js
│   ├── components/
│   │   ├── Layout.jsx
│   │   └── ui.js
│   ├── pages/
│   │   ├── Login.jsx
│   │   ├── Orders.jsx
│   │   ├── Resources.jsx
│   │   ├── Routes.jsx
│   │   └── Schedule.jsx
│   ├── App.jsx
│   ├── main.jsx
│   └── index.css
├── index.html
├── package.json
├── vite.config.js
├── .env.example
└── .gitignore
```
