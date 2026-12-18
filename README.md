# Library Manager

> **Live demo:** <https://momen-demo-library.vercel.app>
>
> Demo login - Username: `demo@demo.com` | Password: `Demo1234!`
>
> Seeded with realistic data so every page has something to show.



A Django web app for a small library: a book catalog, user registration, profiles and a record of borrowed books.

## What is in the code

- `books`: `Book` with title, author, published date, description, cover image and availability
- `registration`: sign up and login, with a profile picture field
- `my_profile`, `all_users`: profile page and users list
- `borrowed`: `BorrowedBook` linking a user, a book, borrow time and return date
- Django admin

## What is interesting here

- Borrowing is a rule, not a form: a borrow refuses a book that is already out and stamps a two-week return date instead of trusting the caller.
- Staff and regular users get different loan lists: staff see every loan, a user sees only their own.

## Tech stack

Python, Django, PostgreSQL, Pillow (image fields), HTML, JavaScript. The repository has no `requirements.txt`.

## Setup

Requirements: Python 3.10+ and PostgreSQL.

1. Clone and install:

```bash
git clone https://github.com/Momen-elagamy/Library_manger.git
cd Library_manger
python -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate
pip install django psycopg2-binary pillow
```

2. Configure the database **before migrating**. `mysite/settings.py` uses PostgreSQL database `dj-mans2`, user `postgres`, host `localhost`, port `5432`, with a development password written in the file. Create the database and set your own password in `DATABASES`. No environment variables are read.

3. Migrate and run:

```bash
python manage.py migrate
python manage.py createsuperuser
python manage.py runserver
```

Open http://127.0.0.1:8000/ and the admin at `/admin/`. `SECRET_KEY` and `DEBUG = True` are development values; change them before any deployment.

## Routes

| Path | App |
|---|---|
| `/` | books |
| `/registration/` | registration |
| `/my_profile/` | profile |
| `/all_users/` | users list |
| `/borrowed/` | borrowed books |
| `/admin/` | admin |

## Tests

Test files exist but contain no test cases, so `python manage.py test` runs 0 tests.

## Verification note

Setup below was checked in a clean Python 3.10 virtual environment with `manage.py check` and `migrate`, using a temporary in-memory SQLite database in place of PostgreSQL. A real PostgreSQL server was not available, so the PostgreSQL steps were not run.
