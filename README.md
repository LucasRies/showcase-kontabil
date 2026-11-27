# Kontabil — Case Study

> A management platform for accounting and condominium firms. The source code lives in a private repository; this page covers the problem, architecture, decisions, quality process and evidence.

![Guided tour — clients](docs/tour-desktop.png)

## Summary

| | |
|---|---|
| **Role** | Full stack developer, from specification to deployment |
| **Timeline** | 2024–2026 · 148 commits · last update 2026-11-26 |
| **Backend** | Laravel 13, Fortify (auth), Wayfinder, Sentry |
| **Frontend** | Inertia v3, React 19, TypeScript, Tailwind v4, shadcn/ui, Recharts |
| **Data** | SQLite for development, MySQL 8 in production, Redis in production |
| **Testing** | Pest + RefreshDatabase, Playwright, axe-core, responsive and performance-budget checks |
| **Delivery** | CI via `composer ci:check`, native deployment with cache warm-up |

## The problem

Accounting and condominium offices juggle many related routines — client records, documents, deadlines, communication, billing and reports — usually spread across spreadsheets, email threads and disconnected tools. The platform brings those routines into a single product with role-based access and an auditable history.

## What was delivered

- **Client management** with filters by name, document, trade name, type, tax regime and status.
- **Financial modules:** billing, reports and dashboard KPIs.
- **Deadlines, tasks, documents, messages and announcements** in one workflow.
- **"First steps" guide and official glossary** built into the app, with desktop and mobile tours.
- **Accessibility and light/dark themes** treated as requirements, not a final polish pass.
- **Native production deployment** with caches warmed after the symlink swap.

## Architecture

| Layer | Decision | Why |
|---|---|---|
| Backend | Laravel 13 + Fortify + Inertia 3 | Well-structured monolith, ready-made auth, no separate API boundary |
| Routes | Wayfinder (generated helpers) | Typed backend/frontend contracts without duplicating route signatures |
| UI | React 19 + Tailwind 4 + shadcn/ui | Consistent components, single theme system, fast interface iteration |
| Quality | Pest + Playwright + axe + Pint + ESLint | Fast feedback on every PR, including accessibility and performance |
| Deployment | Native, symlink + warm caches | Atomic release with caches already populated, no cold-start window |

## Quality as a requirement

`composer ci:check` runs the following in a single pipeline:

```
composer audit          # dependency vulnerabilities
pint --test             # PHP style
pnpm lint:check         # ESLint
pnpm format:check       # Prettier
pnpm build              # production bundle
pnpm types:check        # TypeScript
tsc -p tsconfig.playwright.json --noEmit
guides:audit --strict   # documentation guide consistency
php artisan test        # Pest suite
```

In addition:

- **Browser E2E suite** with Playwright covers the in-app guide and dashboard flows.
- **Accessibility audit with axe** runs in both light and dark themes.
- **Viewport matrix** and performance budget are validated in CI.
- A canonical QA baseline is restorable with `php artisan qa:reset`, so every issue starts from a known state.

## Decisions worth highlighting

1. **Dashboard lists stream through a deferred prop** with geometry-preserving skeletons — the layout does not jump when data arrives.
2. **Automated accessibility:** axe runs in CI, so contrast and structure regressions fail the build before review.
3. **Documentation as code:** SRS, SDS, implementation plans and handoffs are versioned and checked by `guides:audit --strict`.
4. **Deployment with cache warm-up** after the symlink swap — fixed in `fix: warm deployment caches after symlink swap (#15)`.

## Evidence

<table>
  <tr>
    <td><img src="docs/tour-desktop.png" width="100%" alt="Guided client tour"></td>
    <td><img src="docs/central-desktop.png" width="100%" alt="Help center and guide"></td>
  </tr>
  <tr>
    <td><img src="docs/wireframe.png" width="100%" alt="Dashboard wireframe"></td>
    <td></td>
  </tr>
</table>

## Numbers

| Metric | Value |
|---|---|
| Commits | 148 |
| Last delivery | 2026-11-26 |
| Recent PRs | #11–#15 (guide, QA, deployment, CI fixes) |
| Product docs | SRS, SDS, implementation plan, handoffs and ADRs |

## About the code

The original repository stays private because it contains business rules for a live product. This case study shares only what can be shared safely: architecture, decisions, tests, documentation and outcomes.

**Author:** Lucas Ries · [LinkedIn](https://www.linkedin.com/in/lucas-ries/) · [GitHub](https://github.com/LucasRies)
