# Contributing

Thanks for your interest in contributing. This is a **learning project** — a
Spring Boot 4 / Java 17 backend (`bank-backend/`) and an Angular 21 frontend
(`bank-frontend/`) backed by PostgreSQL 16. It is **not production-ready** and
must never be used with real banking data, real credentials, or real money.

By participating you agree to the [Code of Conduct](CODE_OF_CONDUCT.md). For
security problems, follow [SECURITY.md](SECURITY.md) instead of opening a
public issue.

## Before you start

- Check the [open issues](https://github.com/mhnuk2007/bankingapp/issues)
  first. Work is sequenced in waves (foundations before auth, auth before the
  money-posting core), so prefer an issue whose dependencies are already done.
- For anything larger than a small fix, comment on the issue (or open one)
  before writing code, so the approach can be agreed first.
- One issue per pull request. Small, focused PRs get reviewed fastest.

## Local setup

You need JDK 17, PostgreSQL 16, Node.js (see
[`bank-frontend/README.md`](bank-frontend/README.md#getting-started) for
compatible versions), and optionally Docker with Compose.

### Docker (quickest)

```bash
cp .env.example .env   # set local values; keep .env private, never commit it
docker compose up -d --build
```

Frontend: <http://localhost:4200> · Backend API:
<http://localhost:8080/api/v1> · MailHog: <http://localhost:8025>

> **Data-loss warning:** `docker compose down -v` permanently deletes the
> PostgreSQL volume. Use it only to reset a disposable local database.

### Manual

Backend (with PostgreSQL and MailHog running, and the variables from
`.env.example` set in your shell):

```bash
export DB_URL=jdbc:postgresql://localhost:5432/bankappdb
cd bank-backend
sh mvnw spring-boot:run
```

Frontend:

```bash
cd bank-frontend
npm ci
npm start
```

Generate your own `JWT_SECRET` (for example `openssl rand -base64 48`). Never
commit a real secret, a real password, or any personal data — in code, tests,
fixtures, screenshots, or issues.

## Making changes

1. Fork the repository and branch from `main`
   (for example `fix/payment-account-selection` or `docs/contributing`).
2. Keep money handling in `BigDecimal` end to end — never `double`/`float`
   for amounts or balances.
3. Do not log tokens, OTPs, passwords, or full account numbers, in the
   frontend or the backend.
4. Match the existing module layout (`account`, `card`, `payment`, `transfer`,
   `transaction`, `user`, `security`) and code style of the file you touch.
5. Update documentation when behavior, setup, or the API changes. The README
   capability matrix must stay honest about what is implemented, simulated,
   or planned.

## Verifying your change

Run the checks that cover your change and say in the PR what you ran:

```bash
# Backend compile (no database needed)
(cd bank-backend && sh mvnw -DskipTests compile)

# Backend tests — they write to the configured database,
# so point DB_URL at a disposable test database first
(cd bank-backend && sh mvnw test)

# Frontend: clean install and production build
(cd bank-frontend && npm ci && npm run build -- --configuration production)

# Frontend tests
(cd bank-frontend && npm test -- --watch=false)
```

There is no CI yet, so local verification is the gate. A PR that claims tests
passed should name the exact commands.

## Pull requests

- Describe **what** changed and **why**, and link the issue
  (`Closes #123`).
- List the verification you actually ran, including anything you could not run.
- Call out schema, API-contract, or security-sensitive changes explicitly.
- Keep unrelated refactors, formatting sweeps, and dependency bumps out of
  feature/fix PRs.
- Expect review comments; address them with new commits rather than
  force-pushing over the discussion, unless asked.

## Reporting bugs

Open an issue with: what you expected, what happened, exact steps to
reproduce, and your environment (OS, JDK/Node versions, Docker or manual).
Use synthetic data only — no real account numbers, tokens, or screenshots
containing personal information.

## License

By contributing, you agree that your contributions are licensed under the
[MIT License](LICENSE).
