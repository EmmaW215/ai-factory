# Skill: tdd-workflow
# Purpose: Test-Driven Development standard for AI Factory projects.
# Apply when: Implementing any new feature, endpoint, or workflow component.
# Last updated: March 2026

---

## TDD Cycle (Red → Green → Refactor)

```
1. RED    → Write a failing test that defines the desired behavior
2. GREEN  → Write the minimum code to make the test pass
3. REFACTOR → Clean up code without breaking tests
```

**Never skip step 1.** Writing the test first forces you to define the contract before the implementation.

---

## Python / FastAPI — Test-First Template

### Step 1: Write the test FIRST

```python
# tests/test_activity_service.py
import pytest
from unittest.mock import AsyncMock, patch
from app.services.activity_service import ActivityService

class TestActivityService:
    """Tests for ActivityService — written BEFORE implementation."""

    # ── Happy Path ──────────────────────────────────────────────────────────
    @pytest.mark.asyncio
    async def test_get_activities_returns_list_for_valid_city(self):
        """Given a valid city, returns a list of activities."""
        service = ActivityService()
        result = await service.get_activities(city="Oakville", days=3)
        
        assert isinstance(result, list)
        assert len(result) > 0
        assert "name" in result[0]
        assert "datetime" in result[0]

    # ── Edge Case ───────────────────────────────────────────────────────────
    @pytest.mark.asyncio
    async def test_get_activities_returns_empty_list_for_no_results(self):
        """Given a city with no activities in range, returns empty list (not error)."""
        service = ActivityService()
        with patch.object(service, "_fetch_raw_data", return_value=[]):
            result = await service.get_activities(city="Oakville", days=3)
        assert result == []

    # ── Error Case ──────────────────────────────────────────────────────────
    @pytest.mark.asyncio
    async def test_get_activities_raises_for_invalid_city(self):
        """Given an unsupported city, raises ValueError with descriptive message."""
        service = ActivityService()
        with pytest.raises(ValueError, match="Unsupported city"):
            await service.get_activities(city="InvalidCity", days=3)
```

### Step 2: Write minimum implementation to pass

```python
# app/services/activity_service.py
from typing import Optional

SUPPORTED_CITIES = {"Oakville", "Burlington", "Mississauga"}

class ActivityService:
    """Fetches and filters drop-in recreation activities by city and date range."""

    async def get_activities(self, city: str, days: int = 3) -> list[dict]:
        """
        Fetch upcoming drop-in activities for a city.

        Args:
            city: One of Oakville, Burlington, Mississauga
            days: Number of days ahead to search (1-14)

        Returns:
            List of activity dicts with keys: name, datetime, location, type

        Raises:
            ValueError: If city is not supported
        """
        if city not in SUPPORTED_CITIES:
            raise ValueError(f"Unsupported city: {city}. Must be one of {SUPPORTED_CITIES}")

        raw = await self._fetch_raw_data(city=city, days=days)
        return self._transform(raw)

    async def _fetch_raw_data(self, city: str, days: int) -> list[dict]:
        # TODO(emma): implement actual scraper / API call
        return []

    def _transform(self, raw: list[dict]) -> list[dict]:
        return raw
```

### Step 3: Run tests, then refactor

```bash
# Run tests
pytest tests/ -v --tb=short

# Run with coverage
pytest tests/ --cov=app --cov-report=term-missing

# Target: > 80% coverage on core service/logic layer
```

---

## FastAPI Endpoint Test Template

```python
# tests/test_api_activities.py
from fastapi.testclient import TestClient
from unittest.mock import AsyncMock, patch
from app.main import app

client = TestClient(app)

class TestActivitiesEndpoint:

    def test_get_activities_200_for_valid_city(self):
        """GET /activities?city=Oakville returns 200 with activity list."""
        with patch("app.routes.activities.activity_service.get_activities",
                   new_callable=AsyncMock,
                   return_value=[{"name": "Swimming", "datetime": "2026-03-05T10:00"}]):
            response = client.get("/activities?city=Oakville")
        
        assert response.status_code == 200
        data = response.json()
        assert "activities" in data
        assert len(data["activities"]) == 1

    def test_get_activities_422_missing_city(self):
        """GET /activities without city param returns 422 validation error."""
        response = client.get("/activities")
        assert response.status_code == 422

    def test_get_activities_400_invalid_city(self):
        """GET /activities?city=InvalidCity returns 400 with error message."""
        response = client.get("/activities?city=InvalidCity")
        assert response.status_code == 400
        assert "city" in response.json()["detail"].lower()
```

---

## React Native / Expo — Test Template (Jest)

```typescript
// __tests__/ActivityList.test.tsx
import React from 'react';
import { render, fireEvent, waitFor } from '@testing-library/react-native';
import ActivityList from '../components/ActivityList';

describe('ActivityList', () => {
  const mockActivities = [
    { id: '1', name: 'Swimming Drop-In', datetime: '2026-03-05T10:00', location: 'Oakville Pool' }
  ];

  // Happy path
  it('renders a list of activities', () => {
    const { getByText } = render(<ActivityList activities={mockActivities} />);
    expect(getByText('Swimming Drop-In')).toBeTruthy();
  });

  // Edge case
  it('renders empty state when no activities', () => {
    const { getByText } = render(<ActivityList activities={[]} />);
    expect(getByText(/no activities/i)).toBeTruthy();
  });

  // Interaction
  it('calls onSelect when activity is tapped', () => {
    const onSelect = jest.fn();
    const { getByText } = render(
      <ActivityList activities={mockActivities} onSelect={onSelect} />
    );
    fireEvent.press(getByText('Swimming Drop-In'));
    expect(onSelect).toHaveBeenCalledWith(mockActivities[0]);
  });
});
```

---

## TDD Checklist (run before marking any feature DONE)

- [ ] Tests written BEFORE implementation (or simultaneously for bug fixes)
- [ ] Happy path covered
- [ ] At least 1 edge case covered
- [ ] At least 1 error/exception case covered
- [ ] All tests pass locally (`pytest -v` or `jest`)
- [ ] Coverage meets threshold (≥80% for service/logic layer)
- [ ] No test uses real external APIs — all external calls are mocked
- [ ] Tests are deterministic — same result every run
- [ ] Test file is committed alongside implementation file

---

## TDD Anti-Patterns to Avoid

| Anti-Pattern | Problem | Fix |
|--------------|---------|-----|
| Writing tests after implementation | Tests written to match code, not spec | Write test before touching implementation |
| Testing implementation details | Tests break on refactor | Test behavior/output, not internal methods |
| Using real APIs in tests | Tests are slow, flaky, have cost | Always mock external calls |
| One giant test | Hard to diagnose failures | One assertion per test method |
| No edge case tests | Bugs hide in edge cases | Always add at least 1 edge case |
