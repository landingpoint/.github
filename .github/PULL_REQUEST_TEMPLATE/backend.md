## Backend (FastAPI) PR

### What & why
<!-- Summary + linked Jira key -->

### Changes

### Testing
<!-- pytest output / manual verification of endpoints -->

### Backend checklist
- [ ] `ci/lint` (ruff + mypy) and `ci/test` (pytest) green
- [ ] **No business logic in endpoints** — logic lives in `services/`, data access in `repositories/`
- [ ] Pydantic schemas at the API boundary (no ORM models leaked to the API)
- [ ] DB/schema change → Alembic migration added **and** `needs-schema-review` label
- [ ] Contract/API break → `breaking-change` label + cross-team review
- [ ] New env vars added to `.env.example` (placeholders only)
