# Fitiva - Workout Training Planner

**Course**: EECS 2311 X/Z Winter 2026 | **Team**: Group 2, Section Z  
**GitHub**: [project-group-2-fitiva](https://github.com/hvpham-yorku/project-group-2-fitiva)

## Overview
Fitiva is a web app for personalized workout planning serving regular users and fitness trainers.

### Tech Stack
- **Frontend**: Next.js 16.1.6, React 19.2.3, TypeScript
- **Backend**: Django 4.2.8, Python 3.12, Django REST Framework
- **Database**: MySQL 8.0
- **DevOps**: Docker Compose

### ITR1 Features
✅ User/trainer authentication  
✅ Fitness profile management  
✅ Trainer program creation with default/custom exercises  
✅ Trainer view: Program editing and deletion (soft delete)  
✅ Program browsing and adding to schedule  
✅ Workout session tracking  
✅ Full light/dark theme support  

### Quick Start

```bash
git clone https://github.com/hvpham-yorku/project-group-2-fitiva.git
cd project-group-2-fitiva
git checkout ITR1
docker-compose up --build
docker-compose exec backend python manage.py migrate
```

**Access at**: http://localhost:3000

---

## Documentation

🏠 [Home](Home) - Introduction to Fitiva<br>
🏗️ [Architecture](Architecture) - System design and data flow  
📖 [Setup & Installation](Setup) - Complete deployment guide  
📂 [Structure](Structure) - Codebase organization  
🔌 [API Documentation](API-Documentation) - Backend endpoints  
🧪 [Testing](Testing) - Running and writing tests  

---

## Quick Links
- [View Source Code](https://github.com/hvpham-yorku/project-group-2-fitiva)
- [Report Issues](https://github.com/hvpham-yorku/project-group-2-fitiva/issues)
- [Frontend README](../frontend/README.md)
- [Backend Models](../backend/api/models.py)

---

## Support
For any deployment issues, check the [Setup Guide](Setup) or please contact the development team.
(preferably Ege Yesilyurt (egeyesss) - 219701739)