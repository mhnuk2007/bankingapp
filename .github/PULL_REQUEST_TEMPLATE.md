## What and why

<!-- What changed, and why. Link the issue: Closes #123 -->

## Type of change

- [ ] Bug fix
- [ ] Feature / enhancement
- [ ] Refactor (no behavior change)
- [ ] Documentation
- [ ] Build / configuration

## Verification

<!-- Exact commands you ran and their results. There is no CI yet,
     so local verification is the gate. Say plainly what you could not run. -->

- [ ] Backend compile: `(cd bank-backend && sh mvnw -DskipTests compile)`
- [ ] Backend tests against a disposable database: `(cd bank-backend && sh mvnw test)`
- [ ] Frontend clean install + production build: `(cd bank-frontend && npm ci && npm run build -- --configuration production)`
- [ ] Frontend tests: `(cd bank-frontend && npm test -- --watch=false)`
- [ ] Manual check (describe below)

## Risk notes

<!-- Schema, API-contract, auth, or money-movement impact. Write "none" if none. -->

## Checklist

- [ ] One issue per PR; no unrelated refactors or formatting sweeps
- [ ] Money stays `BigDecimal` end to end (no `double`/`float` amounts)
- [ ] No tokens, OTPs, passwords, or full account numbers are logged
- [ ] No real secrets or personal data in code, fixtures, or screenshots
- [ ] Documentation updated where behavior, setup, or the API changed
