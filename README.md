# FastAPI Todo App

A full-stack todo application built with **FastAPI**, **SQLAlchemy** and **Jinja2** templates. Users can register, log in with JWT authentication, and manage their own todos. Admin users get extra routes.

![Python](https://img.shields.io/badge/Python-3.11-blue)
![FastAPI](https://img.shields.io/badge/FastAPI-009688)
![SQLite](https://img.shields.io/badge/Database-SQLite-lightgrey)

> Based on the learning project [roman-bista/fastapi-learning](https://github.com/roman-bista/fastapi-learning). I ran it locally, fixed setup issues and bugs, and wrote the front-end scripts that were missing. See [What I changed](#what-i-changed).

## Screenshots

| Login | Todo list | Add todo |
|---|---|---|
| ![Login](docs/screenshots/login.png) | ![List](docs/screenshots/todo-list.png) | ![Add](docs/screenshots/add-todo.png) |

## Features

- User registration and login
- JWT authentication with bcrypt password hashing
- Create, read, update, complete and delete todos
- Each user sees only their own todos
- Role-based access (`admin` and `user`)
- Interactive API docs at `/docs` (Swagger UI)
- Bootstrap pages rendered with Jinja2 templates

## Tech stack

| Area | Tools |
|---|---|
| Backend | Python 3, FastAPI, Uvicorn |
| Database | SQLAlchemy ORM, SQLite (local), PostgreSQL (Docker) |
| Auth | JWT (python-jose), Passlib (bcrypt), OAuth2 password flow |
| Frontend | Jinja2 templates, Bootstrap, vanilla JavaScript (`fetch`) |
| Tooling | Alembic, Pytest, Docker Compose |

## Project structure

```
fastapi-todo-app/
├── TodoApp/
│   ├── routers/        # auth, todos, admin, users
│   ├── templates/      # login, register, todo list, add/edit pages
│   ├── static/         # JavaScript and CSS
│   ├── database.py     # engine, session, Base
│   ├── models.py       # Users and Todos tables
│   └── main.py         # app entry point
├── .env.example        # copy to .env and fill in
├── Dockerfile
├── docker-compose.yml
├── requirements.txt
└── README.md
```

## Run locally

**Requirements:** Python 3.10+ and Git.

```bash
# 1. Clone the repository
git clone https://github.com/yokesh-45/fastapi-todo-app.git
cd fastapi-todo-app

# 2. Create and activate a virtual environment
python -m venv .venv
.venv\Scripts\activate          # Windows
source .venv/bin/activate       # macOS / Linux

# 3. Install dependencies
pip install -r requirements.txt

# 4. Create your .env file
copy .env.example .env          # Windows
cp .env.example .env            # macOS / Linux

# 5. Start the app
uvicorn TodoApp.main:app --reload
```

Then open:

- App: http://127.0.0.1:8000/auth/login-page
- API docs: http://127.0.0.1:8000/docs

The tables are created automatically in `todosapp.db` the first time the app starts.

### Environment variables

Set these in `.env`. Never commit this file.

| Variable | Example | Purpose |
|---|---|---|
| `DATABASE_URL` | `sqlite:///./todosapp.db` | Database connection string |
| `SECRET_KEY` | a long random string | Signs JWT tokens |
| `ALGORITHM` | `HS256` | JWT algorithm |
| `ACCESS_TOKEN_EXPIRE_MINUTES` | `30` | Token lifetime in minutes |

Generate a strong secret key with:

```bash
python -c "import secrets; print(secrets.token_hex(32))"
```

## Usage

1. Register a user (role `admin` or `user`).
2. Log in at `/auth/login-page`.
3. Add a todo. The title needs at least 3 characters, the description 10 to 100 characters, and the priority is 1 to 5.
4. Edit, complete or delete todos from the edit page.

## API overview

| Method | Route | Description |
|---|---|---|
| POST | `/auth/` | Create a user |
| POST | `/auth/token` | Log in and get a JWT |
| GET | `/todos/` | List the current user's todos |
| GET | `/todos/{id}` | Get one todo |
| POST | `/todos/todo` | Create a todo |
| PUT | `/todos/{id}` | Update a todo |
| DELETE | `/todos/{id}` | Delete a todo |

Full details are in the Swagger docs at `/docs`.

## Tests

```bash
pytest
```

## What I changed

- Set the project up to run locally with SQLite and a `.env` file
- Wrote the missing JavaScript for the login, add-todo and edit-todo pages, using `fetch` with the JWT sent in the `Authorization` header and stored in a cookie
- Fixed `get_current_user` so an invalid token returns a clean `401` instead of crashing
- Made the token lifetime come from `ACCESS_TOKEN_EXPIRE_MINUTES` instead of a hard-coded value
- Made user registration accept both JSON and form data

## Known issues and next steps

- [ ] Connect the register page script
- [ ] Add search, due dates and filters for todos
- [ ] Deploy the app (Render, Railway or similar)
- [ ] Add CI with GitHub Actions to run the tests

## Credits

Original learning project by [Roman Bista](https://github.com/roman-bista/fastapi-learning). Setup, fixes and front-end scripts by [Yokesh S](https://github.com/yokesh-45).