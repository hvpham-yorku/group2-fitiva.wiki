# Fitiva — TA Setup Guide

## Prerequisites

Make sure the following are installed on your machine before starting:
- Git (https://git-scm.com)
- Docker Desktop (https://www.docker.com/products/docker-desktop)
  - This includes both Docker and Docker Compose
  - Make sure Docker Desktop is running before proceeding

---

## Step 1: Clone the Repository

> If you downloaded the ZIP from the GitHub tag, skip this step.
> Just unzip the folder and open a terminal inside it.

```bash
git clone https://github.com/hvpham-yorku/group2-fitiva.git
cd project-group-2-fitiva
```

---

## Step 2: Navigate to the Backend Folder

```bash
cd backend
```

---

## Step 3: Environment Configuration

No setup required. All environment variables are pre-configured
in `docker-compose.yml` inside the `backend/` folder, including:
- MySQL database credentials
- Django debug settings
- Frontend API URL (http://localhost:8000)

The database is also automatically migrated and seeded with
exercise data on container startup via the docker-compose command.

Simply proceed to Step 4.

---

## Step 4: Build and Start the Containers

Run the following command from inside the `backend/` folder
(this is where `docker-compose.yml` lives for this project):

```bash
docker compose up --build -d
```

This will:
- Build the Django backend container
- Build the MySQL database container
- Build the Next.js frontend container
- Start all services in the background

Wait about 30–60 seconds for all containers to fully start.

To confirm all containers are running:

```bash
docker compose ps
```

You should see three services with status "Up":
- backend
- db
- frontend

---

## Step 5 & 6: Migrations & Seed Data

Everything runs automatically on container startup:
- Database migrations
- Exercise seed data
- Default user/trainer accounts

No need to do anything, proceed to Step 7 to access the application.

---

## Step 7: Default Login Credentials

After the docker automatically loads seed data and you run the command given above, you can log in with these accounts:

Regular User:
```
Username: User_TA
Password: TestingTA123!
```

Trainer Account 1:
```
Username: Trainer_TA
Password: TestingTA123!
```

Trainer Account 2:
```
Username: trainer_TA2
Password: TestingTA123!
```

Admin Panel (if needed, localhost:8000/admin):
```
Username: admin
Password: TestingTA123!
```

---

## Step 8: Access the Application

Frontend (main app):
```
http://localhost:3000
```

Backend API:
```
http://localhost:8000/api/
```

Django Admin Panel:
```
http://localhost:8000/admin/
```

---

## Step 9: Running the Tests

### Understanding the Test Folder

Our tests are organized by User Story to ensure full coverage of every feature requirement. Each test file contains a mix of unit and integration logic to verify both individual functions and end-to-end API flows.

**Unit Tests:** Focus on isolated logic, such as ensuring the system awards the correct number of points for a workout or verifying that the schedule generator calculates rest days accurately.

**Integration Tests:** Verify that multiple components work together, such as ensuring a completed workout session correctly triggers badge rewards and updates your training history in the database.

We use an in-memory SQLite database for testing. This temporary database is created at the start of the run and destroyed immediately after completion.
---

### Run ALL tests (in detail with --verbosity=2):

```bash
docker compose exec backend python manage.py test --verbosity=2
```

### Run a specific user story test:

```bash
# Example: Run tests only for User Story 3.1 (Record Workout Completion)
docker compose exec backend python manage.py test tests.test_userStory3_1

# Example: Run tests only for User Story 4.2 (Unlock Badges)
docker compose exec backend python manage.py test tests.test_userStory4_2
```

Expected result: 121 tests, all passing (OK).

> **Note:** Lines like `Forbidden: /api/auth/me/` and `Bad Request: /api/...`
> that might appear during the test run are **NORMAL**. These are intentional
> error-case tests verifying that the API correctly rejects invalid
> requests. They are not failures. Only the final line matters — it
> should say **OK**.

---

## Step 10: Verify Dependency Injection (Stub vs Real DB)

The database source is controlled by a single line in:

```
backend/repository/__init__.py
```

Current (real DB — default):
```python
from .db_repository import DBRepository as Repository
```

To switch to stub (one line change):
```python
from .stub_repository import StubRepository as Repository
```

This single change automatically propagates everywhere because
`api/views.py` simply imports whatever `Repository` is set to:

```python
from repository import Repository; db = Repository()
```

So swapping the one line in `repository/__init__.py` is all that
is needed to switch the entire application between the real
database and the stub — no other files need to be touched.

### Switching to Stub

1. In `backend/repository/__init__.py`, comment out the DB line and uncomment the stub line:
```python
# from .db_repository import DBRepository as Repository
from .stub_repository import StubRepository as Repository
```

2. Clear cache and rebuild:
```bash
find . -type d -name __pycache__ -exec rm -rf {} +
docker compose down
docker compose build --no-cache
docker compose up -d
```

### Switching Back to Real DB

1. Revert the line in `backend/repository/__init__.py`:
```python
from .db_repository import DBRepository as Repository
# from .stub_repository import StubRepository as Repository
```

2. Clear cache and rebuild:
```bash
find . -type d -name __pycache__ -exec rm -rf {} +
docker compose down
docker compose build --no-cache
docker compose up -d
```

### Verify Which Repository is Active

```bash
docker compose exec backend python manage.py shell -c "
from repository import Repository
print(Repository.__name__)
"
```

- Should print `StubRepository` or `DBRepository` depending on your current setting.

### Verify Both Implementations Share the Same Interface

```bash
docker compose exec backend python manage.py shell -c "
from repository.db_repository import DBRepository
from repository.stub_repository import StubRepository
db_methods = {m for m in dir(DBRepository) if not m.startswith('_')}
stub_methods = {m for m in dir(StubRepository) if not m.startswith('_')}
missing = db_methods - stub_methods
print('Missing from stub:', missing if missing else 'None — fully compliant!')
"
```

Expected output:
```
Missing from stub: None — fully compliant!
```

---

## Test Structure

```
backend/
└── tests/
    ├── __init__.py
    ├── unit/
    │   ├── __init__.py
    │   ├── test_authentication.py
    │   ├── test_profiles.py
    │   ├── test_exercise_templates.py
    │   ├── test_schedules.py
    │   ├── test_sessions.py
    │   ├── test_summary_dashboard.py
    │   └── test_training_trends.py
    └── integration/
        ├── __init__.py
        └── test_db.py   ← uses real DB, not stub
```

---

## Shutting Down

To stop all containers:

```bash
docker compose down
```

To stop and remove all data (full reset):

```bash
docker compose down -v
```

---

## Troubleshooting

### Containers won't start:
Make sure Docker Desktop is running, then try:
```bash
docker compose down
docker compose up --build -d
```

### Database connection errors:
Wait an extra 30 seconds for MySQL to finish initializing, then retry.

### Migrations fail:
```bash
docker compose exec backend python manage.py migrate --run-syncdb
```

### Port already in use:
Make sure nothing else is running on ports 3000, 8000, or 3306.
You can check with:
```bash
lsof -i :3000
lsof -i :8000
lsof -i :3306
```

### Tests can't find modules:
Make sure you are running test commands from inside the `backend/` folder,
not from the project root.
