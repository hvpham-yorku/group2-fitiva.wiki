# Setup & Installation

## Prerequisites
- Docker Desktop installed and running
- Git installed
- Ports 3000, 8000, and 3307 available on localhost

---

## Instructions

### 1. Clone & Checkout
```bash
git clone https://github.com/hvpham-yorku/project-group-2-fitiva.git
cd project-group-2-fitiva
```

### 2. Start with Docker
`docker-compose up --build`
Wait for all services to start. You should see containers db, backend(:8000), frontend(:3000) running.

### 3. Initialize Database (First Time Only)
Open a new terminal and run:
```bash
# Apply database migrations
docker-compose exec backend python manage.py migrate
```

### 4. Verify Setup
```bash
# Check backend is responding
curl http://localhost:8000/api/auth/csrf/

# Check frontend is running
You can simply go to http://localhost:3000 on ur browser.
```

### 5. Access Application
- Frontend: http://localhost:3000/
- Backend API: http://localhost:8000/api/

# Testing the Web App

## Option 1: Manual Testing
- Create an account using the UI,
- Or use the following 2 example accounts already created:
- User --> username: NormalUser, password: User123@
- Trainer --> username: testTrainer, password: Trainer123@
- And then manually test every feature inside the web app.

## Option 2: Testing via Test Classes Generated
- You can run the backend tests we have created at backend/api/tests/
- Run the following command at the project root after starting containers: 
```bash
# Run all tests
docker-compose exec backend python manage.py test api

# Run with detailed output
docker-compose exec backend python manage.py test api --verbosity=2

# Run specific test file
docker-compose exec backend python manage.py test api.tests.test_authentication

# Run specific test class
docker-compose exec backend python manage.py test api.tests.test_workout_programs.WorkoutProgramTests
```
---

## Iteration2: Setup & Installation

These setup instructions apply to both Iteration 1 and Iteration 2.  
All new features introduced in Iteration 2 (training analytics, feedback system, and dashboard improvements) run within the same Docker environment and require no additional setup steps.