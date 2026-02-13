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