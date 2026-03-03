# Skill: backend-patterns
# Purpose: Standard FastAPI backend architecture patterns for AI Factory projects.
# Apply when: Starting a new backend service, adding endpoints, designing data models.
# Last updated: March 2026

---

## Standard Project Structure (FastAPI)

```
backend/
├── app/
│   ├── main.py              ← FastAPI app entry point
│   ├── config.py            ← Settings via pydantic-settings
│   ├── routes/              ← One file per domain
│   │   ├── __init__.py
│   │   ├── activities.py
│   │   └── users.py
│   ├── services/            ← Business logic (no HTTP concerns)
│   │   ├── __init__.py
│   │   └── activity_service.py
│   ├── models/              ← Pydantic request/response models
│   │   ├── __init__.py
│   │   └── activity.py
│   ├── db/                  ← Database layer (if needed)
│   │   └── database.py
│   └── utils/               ← Shared helpers
│       └── logging.py
├── tests/
│   ├── conftest.py
│   ├── test_api_activities.py
│   └── test_activity_service.py
├── requirements.txt
├── .env.example             ← NEVER commit .env
└── Dockerfile               ← Render deployment
```

---

## main.py Template

```python
# app/main.py
from fastapi import FastAPI
from fastapi.middleware.cors import CORSMiddleware
from app.routes import activities, users
from app.config import settings
import logging

# Structured logging setup
logging.basicConfig(
    level=logging.INFO,
    format='{"time": "%(asctime)s", "level": "%(levelname)s", "msg": "%(message)s"}'
)

app = FastAPI(
    title=settings.APP_NAME,
    version="1.0.0",
    docs_url="/docs" if settings.ENVIRONMENT != "production" else None,  # Hide docs in prod
)

# CORS — restrict in production
app.add_middleware(
    CORSMiddleware,
    allow_origins=settings.ALLOWED_ORIGINS,
    allow_credentials=True,
    allow_methods=["GET", "POST"],
    allow_headers=["*"],
)

# Routers
app.include_router(activities.router, prefix="/activities", tags=["activities"])
app.include_router(users.router, prefix="/users", tags=["users"])

@app.get("/health")
async def health():
    """Health check endpoint — required for Render deployment monitoring."""
    return {"status": "ok", "version": "1.0.0"}
```

---

## config.py Template (pydantic-settings)

```python
# app/config.py
from pydantic_settings import BaseSettings
from typing import list

class Settings(BaseSettings):
    APP_NAME: str = "AI Factory API"
    ENVIRONMENT: str = "development"   # development | staging | production
    ALLOWED_ORIGINS: list[str] = ["http://localhost:3000"]
    
    # Add secrets here — loaded from .env file
    # ANTHROPIC_API_KEY: str  # Uncomment when LLM features added
    
    class Config:
        env_file = ".env"
        case_sensitive = True

settings = Settings()
```

---

## Route + Service Pattern (Clean Separation)

```python
# app/routes/activities.py  ← HTTP layer ONLY
from fastapi import APIRouter, HTTPException, Query
from app.services.activity_service import ActivityService
from app.models.activity import ActivityResponse

router = APIRouter()
activity_service = ActivityService()

@router.get("/", response_model=ActivityResponse)
async def get_activities(
    city: str = Query(..., description="City name: Oakville, Burlington, or Mississauga"),
    days: int = Query(3, ge=1, le=14, description="Days ahead to search")
):
    """Get upcoming drop-in activities for a city."""
    try:
        activities = await activity_service.get_activities(city=city, days=days)
        return {"activities": activities, "count": len(activities)}
    except ValueError as e:
        raise HTTPException(status_code=400, detail=str(e))
    except Exception as e:
        # Never expose internal errors to clients
        logging.error(f"Unexpected error in get_activities: {e}")
        raise HTTPException(status_code=500, detail="Internal server error")
```

```python
# app/services/activity_service.py  ← Business logic, NO HTTP awareness
class ActivityService:
    """All business logic here. No FastAPI imports. Fully testable."""
    
    async def get_activities(self, city: str, days: int) -> list[dict]:
        ...
```

---

## Pydantic Models Template

```python
# app/models/activity.py
from pydantic import BaseModel, Field
from datetime import datetime
from typing import Optional

class Activity(BaseModel):
    id: str
    name: str = Field(..., min_length=1, max_length=200)
    datetime: datetime
    location: str
    city: str
    type: str
    is_premium: bool = False
    
    class Config:
        json_schema_extra = {
            "example": {
                "id": "oak-swimming-001",
                "name": "Adult Swimming Drop-In",
                "datetime": "2026-03-05T10:00:00",
                "location": "Oakville Aquatic Centre",
                "city": "Oakville",
                "type": "swimming",
                "is_premium": False
            }
        }

class ActivityResponse(BaseModel):
    activities: list[Activity]
    count: int
```

---

## Environment & Deployment

### .env.example (commit this, NEVER the actual .env)
```bash
APP_NAME=AI Factory API
ENVIRONMENT=development
ALLOWED_ORIGINS=["http://localhost:3000","http://localhost:8081"]
# ANTHROPIC_API_KEY=sk-ant-...  # Add when LLM features needed
```

### Dockerfile (Render-optimized)
```dockerfile
FROM python:3.12-slim

WORKDIR /app

# Install dependencies first (better layer caching)
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY . .

# Render uses PORT env var
CMD ["sh", "-c", "uvicorn app.main:app --host 0.0.0.0 --port ${PORT:-8000}"]
```

### requirements.txt pattern
```
# Web framework
fastapi==0.115.0
uvicorn[standard]==0.30.0
pydantic-settings==2.3.0

# Testing
pytest==8.2.0
pytest-asyncio==0.23.0
httpx==0.27.0  # Required for FastAPI TestClient async support

# Add here when needed (don't pre-install unused packages):
# anthropic==0.30.0      # LLM calls
# sqlalchemy==2.0.0      # Database
# redis==5.0.0           # Caching
```

---

## Backend Patterns Checklist

- [ ] Routes contain NO business logic — all logic in services
- [ ] All endpoints have Pydantic request/response models
- [ ] All endpoints have error handling (400, 422, 500)
- [ ] `/health` endpoint exists for monitoring
- [ ] Secrets loaded from env vars, never hardcoded
- [ ] CORS restricted to known origins
- [ ] Docs disabled in production
- [ ] Dockerfile tested locally before pushing to Render
