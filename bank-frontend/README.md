# Banking Application Frontend

![Angular](https://img.shields.io/badge/Angular-21-red)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-4.x-blue)
![TypeScript](https://img.shields.io/badge/TypeScript-5.x-blue)
![RxJS](https://img.shields.io/badge/RxJS-7.x-purple)
![License](https://img.shields.io/badge/License-MIT-yellow)

Angular client for the [banking application](../README.md). Use synthetic data with a local [Spring Boot API](../bank-backend/README.md). The dashboard mixes account responses with sample activity, and transfer forms have known selection issues.

## Getting started

Use a Node.js version supported by the [locked Angular CLI](package-lock.json) (`^20.19.0`, `^22.12.0` or `>=24.0.0`) and npm `10.9.3` as declared in [package.json](package.json). The npm scripts use the local CLI.

From the repository root, check the locked installation first.

```bash
cd bank-frontend
npm ci
```

After dependencies install, run `npm start` from `bank-frontend/` and open `http://localhost:4200/`. For the container setup, follow the [root Compose instructions](../README.md). The [frontend Dockerfile](Dockerfile) uses `npm ci` and an explicit production build, so its build is a separate check.

## Screens and limitations

The [application routes](src/app/app.routes.ts) load standalone feature areas under [`src/app/features/`](src/app/features/). Use the route table to distinguish what the UI exposes from what the API supports.

| Screen | Current behavior |
| --- | --- |
| `/auth/login`, `/auth/register`, `/auth/verify-otp` | Sign-in, registration and verification screens exist. OTP resend has no matching API route ([#52](https://github.com/mhnuk2007/bankingapp/issues/52)). |
| `/dashboard` | Account balances come from the summary API. Monthly income, expenses and recent activity use sample data. The savings rate uses those sample figures ([#50](https://github.com/mhnuk2007/bankingapp/issues/50)). |
| `/accounts`, `/accounts/new`, `/accounts/:id` | List, create and inspect accounts. Deposit and withdrawal client methods exist without routed forms. The intended channel for each remains undecided ([#63](https://github.com/mhnuk2007/bankingapp/issues/63)). |
| `/transactions` | A paginated list with page-size controls. Search, filters and exports have no controls on this screen. Failed status styling, empty results and narrow screens need work ([#62](https://github.com/mhnuk2007/bankingapp/issues/62)). |
| `/transfers/create` | Internal, external, scheduled and recurring forms. External mode includes a saved beneficiary selector. Scheduled and recurring forms can supply both an account ID and a number ([#59](https://github.com/mhnuk2007/bankingapp/issues/59)). |
| `/transfers`, `/transfers/:id/receipt` | Transfer list and receipts. The list can default a missing status to completed and omit cancellation for scheduled transfers. Stored schedules have no execution worker ([#20](https://github.com/mhnuk2007/bankingapp/issues/20)). |
| `/payments/make-payment` | Utility, bill and merchant forms. The selected source account is the one submitted, with masked account labels. Amount validation and confirmation are tracked in [#46](https://github.com/mhnuk2007/bankingapp/issues/46). |
| `/payments/scheduled` | List, create and cancel handlers are placeholders ([#51](https://github.com/mhnuk2007/bankingapp/issues/51)). A form submission here does not establish a saved schedule. |
| `/cards`, `/cards/request`, `/cards/:id` | List, request and detail screens. A rejected request can leave the button disabled. Activation, detail shortcuts and saved settings are incomplete ([#61](https://github.com/mhnuk2007/bankingapp/issues/61)). |
| `/user/profile`, `/user/settings`, `/user/activity`, `/user/notifications` | Use these routes directly. The header profile link, bell action, unread badge and heading are tracked in [#64](https://github.com/mhnuk2007/bankingapp/issues/64). |

### Checking changes to financial forms

Use a mock HTTP response and synthetic accounts when verifying a form. Compare the selected source, recipient, currency and exact amount with the outgoing request before returning a test response.

- **Payments** — Open `/payments/make-payment?fromAccount=101`, choose test account `102` and inspect `accountId` on each payment request. The query parameter and form control are named `fromAccount`. The HTTP field is `accountId`.
- **Transfers** — Test direct entry and a switch from internal to scheduled. Check the preview and request for exactly one destination. Preserve leading zeroes in an account number.
- **Accessibility** — Check the beneficiary dialog with the keyboard, including focus on open, Escape and return to the trigger. Verify form labels and contrast ([#65](https://github.com/mhnuk2007/bankingapp/issues/65)). At 320px and 390px, check that history and payment controls remain reachable without scrolling the whole page sideways ([#62](https://github.com/mhnuk2007/bankingapp/issues/62)).

## Scripts and tests

Run from `bank-frontend/` after installation. [Angular configuration](angular.json) defines build, serve and test targets.

| Command | Purpose |
| --- | --- |
| `npm start` | Serve the development build on port 4200. |
| `npm run build` | Build the production configuration. Nginx serves the output from `dist/bank-frontend/browser/` in the image. |
| `npm run watch` | Rebuild the development configuration as files change. |
| `npm test -- --watch=false` | Run the Angular unit test target once with Vitest and jsdom. |

The [root component spec](src/app/app.spec.ts) contains two tests. Creation passed in the recorded run. The starter-title test failed because [App](src/app/app.ts) renders a router outlet ([#57](https://github.com/mhnuk2007/bankingapp/issues/57)). The [production build](angular.json) bundles Inter from `@fontsource-variable/inter`. Once `npm ci` has installed the dependencies, the build can run offline and the browser loads the fonts from the app. No lint script or Angular lint target is configured.

## API configuration

The [HTTP client](src/app/core/services/api.service.ts) reads `apiUrl` from [environment.ts](src/environments/environment.ts). The default absolute base is `http://localhost:8080/api/v1`. Absolute requests go directly to that origin and bypass the [development proxy](proxy.conf.json).

The production build replaces the environment file (see `fileReplacements` in [angular.json](angular.json)), so [environment.production.ts](src/environments/environment.production.ts) applies and `apiUrl` is the relative `/api/v1`. The [Nginx configuration](nginx.conf) proxies relative `/api/` requests to the backend, so the built client works behind any host without a hard-coded API origin.

## Project layout

- [`core/`](src/app/core/) contains HTTP services, interceptors, guards and shared models.
- [`layout/`](src/app/layout/) contains the shared shell, sidebar and header.
- Feature components use Angular reactive forms, NgRx Signals and RxJS. Styling uses [Tailwind CSS](src/styles.css) and component styles. The project also includes Angular CDK.

## 🤝 Contributing

See the root [CONTRIBUTING.md](../CONTRIBUTING.md) for setup, ground rules, and verification commands. Participation is governed by the [Code of Conduct](../CODE_OF_CONDUCT.md); report security problems privately per [SECURITY.md](../SECURITY.md).

## 📄 License

This project is licensed under the [MIT License](../LICENSE).

## 👨‍💻 Author

**Mohan Lal**

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/mhnuk2007/)
[![GitHub](https://img.shields.io/badge/GitHub-100000?style=for-the-badge&logo=github&logoColor=white)](https://github.com/mhnuk2007)
[![Portfolio](https://img.shields.io/badge/Portfolio-FF5722?style=for-the-badge&logo=html5&logoColor=white)](https://mhnuk2007.tech/)
