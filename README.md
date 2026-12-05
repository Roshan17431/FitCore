# FitCore

FitCore is a multi-tenant gym management app. Gym owners can set up a workspace, invite their team, and manage day-to-day operations. Members can manage memberships, book trainer sessions, check in, and track their workouts, meals, and progress.

[Try the local preview](#try-the-portfolio-preview) · [Explore the architecture](#architecture) · [Run the tests](#verification)

## What you can do

| Workflow | What FitCore supports |
| --- | --- |
| Set up a gym | Register an owner, verify their email, and invite members and trainers into that gym. |
| Manage gym operations | Manage members, trainer profiles, membership plans, and exercise, workout, and nutrition catalogs. Owners and admins see attendance and other gym metrics in their dashboard. |
| Train as a member | Renew or upgrade a membership, book trainer sessions, log attendance, follow workout and nutrition plans, and track fitness progress. |
| Recover an account | Reset credentials using an expiring email challenge. Password changes revoke existing sessions. |

## Try the portfolio preview

Use the gym selector to switch between **Atlas Strength** and **Harbor Movement**. Each workspace shows a fictional owner, trainer, member, membership, booking, and exercise. The preview runs entirely in the browser with bundled demo data.

Clone this repository. From its root, run these commands with **Node.js 22** and npm.

```bash
npm ci --prefix gym-frontend
(
  cd gym-frontend
  ./node_modules/.bin/vite build --config portfolio/vite.config.js
  ./node_modules/.bin/vite preview --config portfolio/vite.config.js --host 127.0.0.1 --port 4180 --strictPort
)
```

Open [the local preview](http://127.0.0.1:4180). The static bundle is written to `output/portfolio/site/`. Press **Ctrl+C** to stop the preview.

## Architecture

```mermaid
flowchart LR
    Browser["React app"] -->|"Same-origin /api"| Gateway["Node.js gateway"]
    Gateway -->|"HTTPS"| API["Spring Boot API"]
    API --> Database[("PostgreSQL")]
```

- **Tenant isolation.** Each account belongs to one gym. The API derives the gym from the authenticated account and scopes data access, role checks, and dashboard totals to that gym. Database constraints enforce same-gym relationships across records such as memberships and bookings.
- **Browser sessions.** In cookie mode, the same-origin gateway uses Secure, HttpOnly cookies. The backend validates CSRF and checks current account status and permissions on protected requests.
- **Account emails.** Verification, invitation, and reset challenges are time-limited and single-use. A transactional outbox records delivery requests alongside the relevant account changes. Local verification uses synthetic email delivery.

| Directory | What lives there |
| --- | --- |
| [gym-frontend/](gym-frontend/) | React 19, Vite 8, Tailwind CSS 4, the Node.js gateway, and the portfolio preview |
| [gym-backend/](gym-backend/) | Java 17, Spring Boot, Spring Security, Spring Data JPA, and Flyway migrations |
| [scripts/](scripts/) | Release verification and test report checks |
| [deploy/portfolio/](deploy/portfolio/) | Caddy and Docker Compose configuration for the static preview |

## Verification

Run these checks from the repository root after installing the frontend dependencies.

```bash
node --test gym-frontend/scripts/*.test.mjs
npm --prefix gym-frontend run lint
```

The full suite also requires JDK 17, Python 3, OpenSSL, Docker, and Playwright CLI with Chrome, Firefox, and WebKit. The CI workflow records the version and browser installation commands. [GitHub Actions workflow](.github/workflows/verify.yml)

```bash
./scripts/verify-release.sh
```

The verifier starts and cleans up its own disposable PostgreSQL databases and local servers. It exercises migrations, backup and restore, Gym A and Gym B isolation, cookie sessions, onboarding, and member workflows. Reports are written to `output/`.

## Deployment status

The AWS Lightsail static preview is prepared for owner-approved deployment. The full-stack startup guard permits only disposable database environments. [AWS portfolio deployment plan](docs/aws-portfolio-deployment.md) · [Release checklist](docs/multi-tenant-release-checklist.md)
