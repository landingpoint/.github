## Frontend (TypeScript / React) PR

### What & why
<!-- Summary + linked Jira key -->

### Changes

### Testing
<!-- vitest output / screenshots / manual UX check -->

### Frontend checklist
- [ ] `ci/lint` (eslint + tsc) and `ci/test` (vitest) green
- [ ] **Data-fetching / side-effects live in `services`/`hooks`, not inside components**
- [ ] Shared types in `types/` (not duplicated inline); `tsc` strict passes
- [ ] No secrets in client code; new env vars are `VITE_`-prefixed in `.env.example`
- [ ] Contract/API break → `breaking-change` label
