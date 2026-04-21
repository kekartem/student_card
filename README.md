# 🎓 Student Card — Карточка ученика онлайн-школы

Минималистичный интерфейс карточки ученика. Flask + Jinja2, готов к деплою.

---

## Локальный запуск

```bash
# 1. Создай виртуальное окружение
python3 -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate

# 2. Установи зависимости
pip install -r requirements.txt

# 3. Запусти
python app.py
# → http://127.0.0.1:5000
```

---

## Деплой на Render (рекомендуется, бесплатно)

**Render** — самый простой вариант, Heroku больше не имеет бесплатного тарифа.

1. Зарегистрируйся на [render.com](https://render.com)
2. Нажми **New → Web Service**
3. Подключи GitHub-репозиторий (или вставь URL)
4. Настройки:
   - **Build Command**: `pip install -r requirements.txt`
   - **Start Command**: `gunicorn app:app`
   - **Python version**: 3.12
5. Нажми **Deploy** — через ~2 минуты получишь публичный URL

---

## Деплой на Railway (альтернатива, тоже просто)

```bash
# Установи Railway CLI
npm i -g @railway/cli

railway login
railway init
railway up
```

Railway сам определит Flask-проект и задеплоит. Бесплатный tier — $5/мес кредитов.

---

## Деплой на Heroku

```bash
heroku create my-student-card
git push heroku main
heroku open
```

Требует привязки карты (с 2022 года нет бесплатного тарифа).

---

## Структура проекта

```
student-card/
├── app.py              # Flask-приложение, mock-данные с комментариями
├── templates/
│   └── card.html       # Jinja2-шаблон интерфейса
├── requirements.txt
├── Procfile            # Для Heroku/Render
├── runtime.txt         # Версия Python
└── README.md
```

---

## Следующие шаги (интеграции)

| Раздел          | Источник       | Как подключить                          |
|-----------------|----------------|-----------------------------------------|
| Class level     | AMO CRM        | `amocrm-api` Python SDK, OAuth2         |
| Learning goal   | AMO CRM        | то же                                   |
| Engagement      | Бэк-офис (БО)  | REST API или прямой запрос к БД         |
| Attendance      | Бэк-офис (БО)  | то же                                   |
| Course info     | AMO + AI       | агрегация данных + LLM-рекомендация     |
| Tutor notes     | Форма тьютора  | добавить POST-эндпоинт + SQLite/Postgres|
