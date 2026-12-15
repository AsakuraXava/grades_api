# Student Grades API

REST API для управления студентами, курсами и оценками на базе **FastAPI**, **SQLAlchemy** и **PostgreSQL**.

1. Подготовка базы данных

Запустите контейнер PostgreSQL, создайте базу данных `school` и загрузите схему из файла `student_grades.sql`:

```bash
docker start pg
docker exec pg psql -U postgres -c "CREATE DATABASE school;"
docker exec -i pg psql -U postgres -d school < student_grades.sql
```
2. Настройка переменных окружения (.env)
Создайте файл .env в корне проекта grades_api/ и укажите строку подключения к базе данных:

```bash
Фрагмент кода
DATABASE_URL=postgresql+psycopg2://postgres:your_password@localhost:5432/school
Файл .env добавлен в .gitignore и не должен попадать в репозиторий.
```
3. Установка зависимостей и запуск
Создайте виртуальное окружение, установите зависимости и запустите сервер:

```Bash
python -m venv .venv
# Linux / macOS:
source .venv/bin/activate
# Windows PowerShell:
.venv\Scripts\Activate.ps1

pip install -r requirements.txt
fastapi dev main.py
```
После запуска интерактивная документация Swagger UI доступна по адресу: http://127.0.0.1:8000/docs.

Для запуска приёмочных тестов выполните:

```Bash
pytest -v
```