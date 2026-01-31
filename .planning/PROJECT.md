# Circle App Template

## What This Is

A reusable starter template for building apps embedded in Circle.so communities. Provides authentication (Circle.so iframe integration, PIN system), admin dashboard, support ticket system, and user management out of the box. Developers clone this template and build their custom app logic on top.

## Core Value

**Ready-to-deploy Circle.so app infrastructure** — auth, admin, and support systems work immediately so developers can focus on their unique app features instead of boilerplate.

## Requirements

### Validated

<!-- v1.0 - shipped 2026-01-31 -->
- ✓ AUTH: Circle.so iframe authentication with origin validation — v1.0
- ✓ AUTH: PIN-based secondary authentication with bcrypt hashing — v1.0
- ✓ AUTH: JWT session management with 60-min expiry — v1.0
- ✓ AUTH: Rate limiting on PIN attempts (5 per 15 minutes) — v1.0
- ✓ ADMIN: Admin login with separate credentials — v1.0
- ✓ ADMIN: User management (view, search users) — v1.0
- ✓ ADMIN: Support ticket management with statuses — v1.0
- ✓ ADMIN: App configuration (feature flags) — v1.0
- ✓ ADMIN: Analytics/stats dashboard — v1.0
- ✓ SUPPORT: Ticket creation from user side — v1.0
- ✓ SUPPORT: Ticket status tracking — v1.0
- ✓ INFRA: Express API with modular routes — v1.0
- ✓ INFRA: PostgreSQL via Neon serverless — v1.0
- ✓ INFRA: Railway deployment configuration — v1.0
- ✓ INFRA: CORS configured for Circle.so domains — v1.0
- ✓ INFRA: Webhook endpoint for Circle.so events — v1.0
- ✓ TEMPLATE: Remove all Duo-Connecte specific pages — v1.0
- ✓ TEMPLATE: Remove SessionContext participant/step logic — v1.0
- ✓ TEMPLATE: Rename app branding to "Circle App Template" — v1.0
- ✓ DOCS: Developer documentation (README, comments) — v1.0
- ✓ DOCS: Extension guide for new pages — v1.0
- ✓ DOCS: Environment variables documented — v1.0
- ✓ DATA: Database reset scripts for clean slate — v1.0

### Active

<!-- No active requirements - all v1 requirements shipped -->

(None — start next milestone with `/gsd:new-milestone`)

### Out of Scope

- New features beyond template structure — this is about stripping down, not adding
- Mobile app version — web-first, embedded in Circle.so
- OAuth providers (Google, GitHub) — Circle.so auth is sufficient
- Real-time features (WebSocket chat) — template is request/response based
- Multi-language support — English only for v1
- Multiple template variants — deferred to v2
- CLI scaffolding tool — deferred to v2
- Automated testing setup — deferred to v2
- CI/CD pipeline templates — deferred to v2

## Context

**Shipped:** v1.0 Circle App Template (2026-01-31)

**Current state:**
- 13,266 lines of TypeScript
- 7 core pages (/, /welcome, /admin-login, /admin, /support, /support-request, /admin/*)
- 138 files changed during v1 milestone
- Comprehensive documentation (README.md, ARCHITECTURE.md, extension guide)
- Database reset tooling ready

**Tech stack:**
- Frontend: React 18 + Vite + Tailwind CSS + Radix UI
- Backend: Express.js + TypeScript
- Database: PostgreSQL via Neon serverless + Drizzle ORM
- Deployment: Railway with nixpacks
- Integration: Circle.so iframe embedding with postMessage communication

**Known tech debt:**
- French text remnants in 4 UI locations (minor, non-blocking)

**Target users:** Developers who want to build Circle.so embedded apps without setting up auth/admin from scratch.

## Constraints

- **Tech stack**: Keep existing stack (React, Express, Drizzle, Neon) — no migrations
- **Styling**: Keep current Tailwind + Radix UI design system
- **Deployment**: Must remain Railway-compatible
- **Circle.so**: Must maintain iframe embedding compatibility
- **Database**: Keep all existing tables, just clear data

## Key Decisions

| Decision | Rationale | Outcome |
|----------|-----------|---------|
| Keep full admin dashboard | Users need user/ticket/config management from day one | ✓ Good |
| Keep current styling | Avoid scope creep, style is already functional | ✓ Good |
| Clear data, keep schema | Clean template but preserves working structure | ✓ Good |
| Remove preview mode sidebar | Simplifies codebase, not needed for template | ✓ Good |
| ARCHITECTURE.md in French | Specified in requirements, AI-readable | ✓ Good |
| README.md in English | International developer audience | ✓ Good |
| JSDoc only, no code changes | Stability over extensive documentation | ✓ Good |
| Accept French text tech debt | Minor polish, doesn't block functionality | — Pending review |

---
*Last updated: 2026-01-31 after v1.0 milestone*
