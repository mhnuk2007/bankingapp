# Security Policy

## Status of this project

This is a **learning project**. It is not production-ready, has not been
audited, and must not be deployed with real banking data, real credentials,
or real money. Known security work is tracked openly in the
[issue tracker](https://github.com/mhnuk2007/bankingapp/issues) (auth,
token handling, and money-posting hardening are sequenced there).

## Supported versions

Only the latest `main` branch is supported. There are no maintained release
branches, and fixes land on `main` only.

| Version | Supported |
| ------- | --------- |
| `main` (latest) | ✅ |
| Anything else | ❌ |

## Reporting a vulnerability

Please report vulnerabilities **privately** — do not open a public issue, and
do not include exploit details, tokens, or personal data in public places.

Use GitHub's private vulnerability reporting for this repository:

**[Report a vulnerability](https://github.com/mhnuk2007/bankingapp/security/advisories/new)**

Include, as far as you can:

- The affected component (backend module, frontend feature, or config)
- Steps to reproduce, using synthetic data only
- The impact you believe it has (for example: auth bypass, money movement,
  data exposure)
- Any suggested fix

You can expect an acknowledgement within a few days. Because this is a
single-maintainer learning project, fixes are best-effort and follow the
existing issue sequencing; critical, easily exploitable issues are
prioritized. Please give the maintainer a reasonable chance to fix an issue
before disclosing it publicly.

## Scope

In scope: the code in this repository (`bank-backend/`, `bank-frontend/`,
Docker and nginx configuration, and example environment files).

Out of scope: third-party dependencies themselves (report those upstream,
though a note here about a vulnerable pinned version is welcome), and any
deployment someone else runs — this project operates no hosted service.

## Handling secrets

- Never commit real secrets. `.env` is private; `.env.example` contains
  placeholders only — generate your own `JWT_SECRET`
  (for example `openssl rand -base64 48`).
- If you find a committed secret anywhere in the repository or its history,
  report it privately as above and treat the value as compromised. Do not
  quote the value in a public issue.
- Demo/seed data must stay synthetic. Never add real account numbers,
  national ID numbers, or personal information to code, fixtures, or docs.
