# FitCore

FitCore is a full-stack gym management app. The multi-tenant portfolio version lives on [`master`](https://github.com/Roshan17431/FitCore/tree/master). Each account belongs to one gym. Owners manage their gym's people and catalogs, while members manage memberships, book trainers, and track their fitness.

[Run the portfolio preview](#run-the-portfolio-preview) · [Verify the full stack](#verify-the-full-stack) · [Release status](#release-status)

![FitCore portfolio preview showing Atlas Strength's team, active membership, upcoming booking, and exercise catalog](docs/portfolio-preview.webp)

## What FitCore does

| For | Workflows |
| --- | --- |
| Gym owners and admins | Review gym dashboards, manage members and trainers, and maintain gym-specific exercise, workout, and nutrition catalogs. Owners can set up their gym and invite members or trainers. |
| Members | View and renew memberships, book trainer sessions, check in and out, log workouts and meals, and track progress over time. |

## Run the portfolio preview

The read-only preview uses fictional data for **Atlas Strength** and **Harbor Movement**. Use the gym selector to explore each gym's people, membership, booking, and exercise catalog. It runs entirely in the browser.

From a checkout of `master`, run these commands in the repository root with **Node.js 22** and npm.

```bash
npm ci --prefix gym-frontend
(
  cd gym-frontend
  ./node_modules/.bin/vite build --config portfolio/vite.config.js
  ./node_modules/.bin/vite preview --config portfolio/vite.config.js --host 127.0.0.1 --port 4180 --strictPort
)
```

Open [http://127.0.0.1:4180](http://127.0.0.1:4180). The static build is written to `output/portfolio/site/`. Press **Ctrl+C** to stop the preview server.

## Architecture

```text
React browser app → Node.js gateway at /api → Spring Boot API → PostgreSQL
```

- **Frontend** uses React 19, Vite 8, and Tailwind CSS 4. The Node.js gateway serves the app and keeps browser API requests on the same origin in cookie mode.
- **Backend** uses Java 17, Spring Boot, Spring Security, and Spring Data JPA. The API derives the gym from the authenticated account, enforces gym-scoped authorization, and computes dashboard totals on the server.
- **Data** lives in shared PostgreSQL with Flyway migrations and database constraints on same-gym relationships.
- **Account security** uses Secure, HttpOnly cookies and CSRF protection in cookie mode. The local verification harness exercises email verification, invitations, and password recovery using synthetic delivery.

| Path | Contents |
| --- | --- |
| [gym-frontend/](https://github.com/Roshan17431/FitCore/tree/master/gym-frontend) | React app, Node.js gateway, and static preview |
| [gym-backend/](https://github.com/Roshan17431/FitCore/tree/master/gym-backend) | Spring Boot API, Flyway migrations, and integration tests |
| [scripts/](https://github.com/Roshan17431/FitCore/tree/master/scripts) | Release verifier and test report checks |
| [deploy/portfolio/](https://github.com/Roshan17431/FitCore/tree/master/deploy/portfolio) | Caddy and Docker Compose configuration for the static preview |

## Verify the full stack

From a checkout of `master`, use JDK 17, Node.js 22, npm, Python 3, OpenSSL, and a running Docker engine. Install the pinned Playwright CLI and Chrome, Firefox, and WebKit as shown in the [GitHub Actions workflow](https://github.com/Roshan17431/FitCore/blob/master/.github/workflows/verify.yml).

```bash
npm ci --prefix gym-frontend
./scripts/verify-release.sh
```

The verifier creates and cleans up its own disposable PostgreSQL databases and local application processes. It checks migrations and recovery, cross-gym access, cookie sessions, onboarding, gym workflows, lint, and builds. Use this harness for full-stack testing with synthetic data. Browser and release reports are written under `output/`.

## Release status

The AWS Lightsail static preview is prepared for owner-approved deployment. Full-stack startup is currently restricted to disposable environments. See the [portfolio deployment plan](https://github.com/Roshan17431/FitCore/blob/master/docs/aws-portfolio-deployment.md) and [release checklist](https://github.com/Roshan17431/FitCore/blob/master/docs/multi-tenant-release-checklist.md).
