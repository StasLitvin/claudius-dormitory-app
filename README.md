# Claudius — веб-приложение учёта проживания (расширенная версия)

Веб-приложение на Flask: учёт проживающих в общежитии, авторизация и сброс пароля, загрузка документов, плюс модуль машинного обучения (`model.py`) для аналитики. Данные — в MySQL.

> Развитие проекта `DB`: добавлены ML-модель и расширенный функционал.

## Файлы

- `app.py` — Flask-приложение: маршруты, сессии, авторизация, CSRF, восстановление пароля.
- `base.py` — доступ к MySQL.
- `model.py` — ML-модель (scikit-learn/joblib): обучение и инференс.
- `config.py` — конфигурация (подключение к БД, папка загрузок, шаблоны).
- `main.py` — бизнес-логика.
- `mail.py` — отправка писем по SMTP.
- `css/`, `img/` — стили и графика; `templates/` — HTML-шаблоны.
- `good.csv` / `good.tsv` / `good.txt` — наборы данных для модели.

## Технологии

Flask, Werkzeug, MySQL (mysql-connector-python), scikit-learn, pandas, NumPy, joblib, SMTP.

## Настройка (`.env`)

```env
DB_HOST=localhost
DB_USER=...
DB_PASSWORD=...
DB_NAME=claudius
MAIL_USER=...@gmail.com
MAIL_PASSWORD=...
SECRET_KEY=...
```

## Запуск

```bash
pip install -r requirements.txt
python app.py
```

## ⚠️ Замечания

- Секреты (БД, SMTP, `SECRET_KEY`) переведены на переменные окружения; ранее опубликованные значения следует сменить.
- Из репозитория исключены SQL-дампы (`Dump_*.sql`) и загруженные документы (`static/dok/`) — могут содержать персональные данные. Для развёртывания подготовьте чистую схему БД отдельно.
- Исключены `flask_session/` и `__pycache__/` (рантайм).
- Зависимости — в `requirements.txt` (`pip install -r requirements.txt`).
