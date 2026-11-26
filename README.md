# FastAPI authentication API

This repository is a small FastAPI service for account registration, sign-in, and user administration. It stores user data in MySQL with SQLAlchemy, tracks schema changes with Alembic, and protects routes with JWT access tokens.

## Capabilities

- Register and authenticate users with a username or email
- Issue JWT access tokens and retrieve the signed-in user's profile
- Request a password reset and set a replacement password
- Manage users through role-protected CRUD endpoints
- Run the test suite against an isolated SQLite database

Passwords are hashed with bcrypt before storage. The relevant helpers are in `app/core/security.py`.

## Repository map

```text
app/             API routes, schemas, models, services, and configuration
alembic/         Database migration environment and revisions
docs/            Project, API, architecture, and development notes
tests/           Authentication and user endpoint tests
.env.example     Environment variable template
```

More detail is available in the [project overview](docs/PROJECT.md), [architecture notes](docs/ARCHITECTURE.md), [API reference](docs/API.md), [database guide](docs/DATABASE.md), and [development guide](docs/DEVELOPMENT.md). The [features list](docs/FEATURES.md) and [changelog](docs/CHANGELOG.md) track the current state of the project.

## Run it locally

The steps below use PowerShell. You will need Python and a running MySQL server. MySQL Workbench is optional.

Create and activate a virtual environment, then install the dependencies:

```powershell
python -m venv venv
venv\Scripts\activate
pip install -r requirements.txt
```

Create a `.env` file in the repository root. You can start with `.env.example` and set values for your local MySQL instance and token settings. The application expects these variables:

```env
DB_HOST=localhost
DB_PORT=3306
DB_NAME=fastapi_auth
DB_USER=root
DB_PASSWORD=your_password
JWT_SECRET=replace-with-a-long-random-secret
JWT_ALGORITHM=HS256
ACCESS_TOKEN_EXPIRE_MINUTES=30
RESET_TOKEN_EXPIRE_MINUTES=15
```

Create the database if it does not exist, using the same name as `DB_NAME`:

```sql
CREATE DATABASE fastapi_auth;
```

Apply the existing migrations and launch the development server:

```powershell
alembic upgrade head
uvicorn app.main:app --reload
```

The API runs at `http://127.0.0.1:8000`. Interactive docs are at `/docs`; the OpenAPI document is at `/openapi.json`. The root and `/db-test` routes are also available for a basic application and database check.

## API quick guide

Use the interactive docs at `/docs` to try these endpoints:

| Action | Method and path | Notes |
| --- | --- | --- |
| Register | `POST /api/auth/register` | Submit username, email, and password |
| Sign in | `POST /api/auth/login` | Accepts a username or email and password; returns a bearer token |
| OAuth2 token | `POST /api/auth/token` | Used by Swagger's built-in Authorize form |
| View your profile | `GET /api/auth/me` | Requires a valid access token |
| Start password reset | `POST /api/auth/forgot-password` | Submit the account email |
| Complete password reset | `POST /api/auth/reset-password` | Submit the reset token and new password |
| List users | `GET /api/users` | Admin access required |
| Create a user | `POST /api/users` | Admin access required |
| Read, update, or delete a user | `/api/users/{user_id}` | See the API docs for method details and access rules |

After using the JSON login endpoint, copy its `access_token` into Swagger's Authorize dialog as `Bearer <token>`. Alternatively, the OAuth2 form can sign in through `/api/auth/token` for you.

## Database changes

When a SQLAlchemy model changes, create a migration and then apply it:

```powershell
alembic revision --autogenerate -m "describe the change"
alembic upgrade head
```

Use `alembic current` and `alembic history` to inspect the database's migration state. Avoid changing the schema directly in MySQL; keep schema updates in Alembic revisions.

## Tests

Run the suite from the project root:

```powershell
pytest -q
```

Tests use SQLite, so they do not require the local MySQL database.

## Contributing changes

Keep work on a short-lived branch and open a pull request against `main`. Before submitting, review `git diff`, run the tests, and include an Alembic migration if the schema changed. Do not commit `.env` files or credentials.

```powershell
git checkout -b feature/short-description
# make and review your changes
pytest -q
git add .
git commit -m "describe the change"
git push -u origin feature/short-description
```

Use `fix/`, `refactor/`, `test/`, or `chore/` instead of `feature/` when those better describe the work.
