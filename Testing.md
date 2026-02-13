# Testing

## Overview
Fitiva has **40 comprehensive unit tests** covering all major backend functionality.

**Test Coverage:**
- ✅ Authentication (8 tests)
- ✅ User Profiles (9 tests)
- ✅ Exercise Templates (4 tests)
- ✅ Workout Programs (7 tests)
- ✅ Recommendations (2 tests)
- ✅ Schedules (2 tests)
- ✅ Workout Sessions (2 tests)

---

## Running Tests

### All Tests
```docker-compose exec backend python manage.py test api```

**Expected Output:**

Found 40 test(s).

Creating test database for alias 'test_fitiva_db'...

........................................

Ran 40 tests in 6.023s

OK

Destroying test database for alias 'test_fitiva_db'...

---

### With Verbose Output
See each test name as it runs:

```docker-compose exec backend python manage.py test api --verbosity=2```

**Sample Output:**

test_user_signup_success (api.tests.test_authentication.UserSignupTests) ... ok
test_trainer_signup_success (api.tests.test_authentication.UserSignupTests) ... ok
test_create_workout_program_as_trainer (api.tests.test_workout_programs.WorkoutProgramTests) ... ok
...


---

### Run Specific Test File

(bash)
# Authentication tests only
docker-compose exec backend python manage.py test api.tests.test_authentication

# Profile tests only
docker-compose exec backend python manage.py test api.tests.test_profiles

# Program tests only
docker-compose exec backend python manage.py test api.tests.test_workout_programs
(bash)

---

### Run Specific Test Class

(bash)
docker-compose exec backend python manage.py test api.tests.test_authentication.UserSignupTests
(bash)

---

### Run Single Test

(bash)
docker-compose exec backend python manage.py test api.tests.test_authentication.UserSignupTests.test_user_signup_success
(bash)

---

## Test Structure

Tests are organized in `backend/api/tests/`:
```
backend/api/tests/
├── init.py
├── test_authentication.py # Signup, login, logout
├── test_profiles.py # Profile CRUD operations
├── test_exercise_templates.py # Exercise library management
├── test_workout_programs.py # Program creation & editing
├── test_recommendations.py # Recommendation algorithm
├── test_schedules.py # Schedule generation
└── test_workout_sessions.py # Session tracking
```


---

## Test Coverage Details

### Authentication Tests (test_authentication.py)
- ✅ Successful user signup
- ✅ Successful trainer signup with trainer_data
- ✅ Duplicate email rejection
- ✅ Duplicate username rejection
- ✅ Weak password validation
- ✅ Password mismatch rejection
- ✅ Login with valid credentials (email/username)
- ✅ Login with invalid credentials
- ✅ Logout functionality
- ✅ Current user endpoint

### Profile Tests (test_profiles.py)
- ✅ Create profile with valid data
- ✅ Invalid age rejection (< 13 years)
- ✅ Get existing profile
- ✅ Cannot create duplicate profile
- ✅ Update profile fields
- ✅ Unauthenticated access blocked
- ✅ Invalid experience level rejection
- ✅ Multiple fitness focuses support

### Exercise Template Tests (test_exercise_templates.py)
- ✅ Trainer can create templates
- ✅ Regular user cannot create templates
- ✅ Search templates by name
- ✅ Time-based vs rep-based exercises

### Workout Program Tests (test_workout_programs.py)
- ✅ Trainer creates program with nested structure
- ✅ Regular user cannot create programs
- ✅ Multiple focus areas support
- ✅ Soft delete (is_deleted flag)
- ✅ Cannot delete other trainer's programs
- ✅ List excludes deleted programs
- ✅ Include deleted programs in stats view

### Recommendations Tests (test_recommendations.py)
- ✅ Get programs matching user's fitness_focus
- ✅ Handle users without profile

### Schedule Tests (test_schedules.py)
- ✅ Generate workout schedule
- ✅ Get active schedule with calendar events

### Workout Session Tests (test_workout_sessions.py)
- ✅ Start workout session
- ✅ Complete workout session with duration

---

## Test Database

Django automatically creates a test database:
- **Name**: `test_fitiva_db`
- **Isolated**: Separate from development database
- **Temporary**: Created before tests, destroyed after

**Keep test database between runs (faster):**

(bash)
docker-compose exec backend python manage.py test api --keepdb
(bash)

---

## Troubleshooting Tests

### Tests Fail to Run

(bash)
# Check if backend container is running
docker-compose ps

# View backend logs
docker-compose logs backend

# Restart backend
docker-compose restart backend
(bash)

### Database Errors

(bash)
# Tests use a separate test database
# If issues persist, rebuild containers
docker-compose down -v
docker-compose up --build
(bash)

---

## Best Practices

### Test Naming
- ✅ `test_user_signup_success` - Clear and descriptive
- ❌ `test1` - Unclear purpose

### Test Independence
- Each test should run independently
- Use `setUp()` for test data
- Don't rely on test execution order

### Assertions
- Test one thing per test
- Use descriptive assertion messages
- Check both success and failure cases
