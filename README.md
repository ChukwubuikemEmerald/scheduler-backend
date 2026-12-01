# Student Scheduler Backend

A FastAPI backend for the Student Scheduler project. The current codebase includes user registration and authentication, role-protected access, and course-management endpoints backed by SQL through SQLAlchemy.

> **Project status:** Under development. The API surface and database schema may change. The sync request model is present in the application code, but this README does not claim that end-to-end client synchronisation is complete.

## Technology

- **Python**
- **FastAPI** — HTTP API
- **Pydantic / pydantic-settings** — request validation and configuration
- **SQLAlchemy** — database engine and SQL execution
- **PyJWT** — signed access tokens
- **pwdlib** — password hashing
- **SlowAPI** — request rate limiting

A database driver compatible with the configured `DATABASE_URL` is also required.

## Implemented API areas

### Authentication

| Method | Endpoint | Purpose |
|---|---|---|
| POST | `/api/auth/register` | Register a user |
| POST | `/api/auth/login` | Authenticate and issue access/refresh tokens |
| POST | `/api/auth/refresh` | Rotate a refresh token |
| POST | `/api/auth/logout` | Revoke a refresh token |
| GET | `/api/users/me` | Return the authenticated user |
| GET | `/api/test-auth` | Inspect a validated access-token payload |
| GET | `/api/admin/test` | Example admin-only route |

The code configures 30-minute access tokens and 24-hour refresh tokens. Login is limited to five requests per minute per client address.

### Courses

| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/api/courses` | List courses |
| GET | `/api/courses/{course_id}` | Retrieve one course |
| POST | `/api/courses` | Create a course |
| PUT | `/api/courses/{course_id}` | Replace a course |
| PATCH | `/api/courses/{course_id}` | Update supplied course fields |

The API returns a conflict response when a course code violates the database uniqueness constraint.

## Configuration

The application reads configuration from environment variables (and a local `.env` file):

```env
DATABASE_URL=postgresql+psycopg://username:password@localhost:5432/student_scheduler
SECRET_KEY=replace_with_a_long_random_secret
```

Never commit real credentials or production secrets. Use a separate secret and database for each environment.

## Run locally

Create and activate a virtual environment, install the Python dependencies used by the project, configure the environment variables above, then start the ASGI application:

```bash
python -m venv .venv
source .venv/bin/activate
uvicorn main:app --reload
```

To let an Android emulator or another device on your LAN reach the development server, bind it to all interfaces (restrict access with your firewall):

```bash
uvicorn main:app --host 0.0.0.0 --port 8000 --reload
```

The Flutter client accepts its API address through `--dart-define=API_BASE_URL=...`.

On Windows, activate the environment with:

```powershell
.venv\Scripts\Activate.ps1
```

The dependency manifest and database bootstrap/migration instructions should be added to the repository as the setup process is standardised.

## Automated checks

GitHub Actions currently installs the declared dependencies, compiles the Python sources, and verifies that the FastAPI application imports with CI-only configuration. A database-backed functional test suite is still to be added.

## API documentation

When the server is running, FastAPI exposes interactive API documentation at:

- `/docs` — Swagger UI
- `/redoc` — ReDoc

## Security and engineering notes

- Passwords are hashed before storage.
- Access tokens are signed and validated before protected user lookups.
- Refresh tokens are stored as SHA-256 hashes and can be revoked.
- Admin access is checked against the user's role.
- SQL statements use bound parameters for request-supplied values.

This is a learning and development project, not a production-ready authentication service. Before production use, review token lifecycle and rotation, secret management, database migrations, CORS policy, logging, automated tests, and deployment configuration.

## Related project

The Flutter client is maintained in [Scheduler_app](https://github.com/ChukwubuikemEmerald/Scheduler_app).
