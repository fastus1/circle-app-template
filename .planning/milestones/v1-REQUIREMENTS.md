# Requirements Archive: v1.0 Circle App Template

**Archived:** 2026-01-31
**Status:** ✅ SHIPPED

This is the archived requirements specification for v1.0.
For current requirements, see `.planning/REQUIREMENTS.md` (created for next milestone).

---

# Requirements: Circle App Template

**Defined:** 2026-01-31
**Core Value:** Ready-to-deploy Circle.so app infrastructure

## v1 Requirements

Requirements for template transformation. Each maps to roadmap phases.

### Cleanup

- [x] **CLEAN-01**: Remove all Duo workflow pages from `client/src/pages/` (Duo*.tsx files) — *45 files deleted*
- [x] **CLEAN-02**: Remove SessionContext participant/step logic — *Simplified to currentStep/lastUpdated*
- [x] **CLEAN-03**: Remove Duo-specific routes from App.tsx router — *7 core routes remain*
- [x] **CLEAN-04**: Update branding from "Duo-Connecte" to "Circle App Template" — *Complete with minor tech debt*
- [x] **CLEAN-05**: Clean up unused imports and dead code — *Build passes*

### Template Structure

- [x] **ARCH-01**: Create ARCHITECTURE.md for AI comprehension (200-400 lines, French, covers stack/structure/auth/extension points) — *333 lines created*

*Note: Original TMPL-01 to TMPL-05 (UI pages) abandoned per CONTEXT.md - template already has functional pages from cleanup*

### Documentation

- [x] **DOCS-01**: Complete README.md with installation, configuration, deployment instructions — *246 lines*
- [x] **DOCS-02**: Extension guide explaining how to add new pages and features — *256 lines with 24 code examples*
- [x] **DOCS-03**: Inline code comments in key files (contexts, middleware, routes) — *JSDoc in 5 files*
- [x] **DOCS-04**: Code snippets/examples for common patterns (new page, API route, DB query) — *In extension guide*
- [x] **DOCS-05**: Document all environment variables and their purposes — *All 9 vars documented*

### Database

- [x] **DATA-01**: Create database reset script to clear all user data — *87 lines, FK-safe*
- [x] **DATA-02**: Keep schema intact (users, tickets, config, etc.) — *DELETE not DROP*
- [x] **DATA-03**: Document how to run migrations and seed data — *In README.md*

## v2 Requirements

Deferred to future release. Not in current scope.

### Enhancements

- **ENH-01**: Multiple template variants (minimal, full-featured)
- **ENH-02**: CLI tool to scaffold new Circle apps from template
- **ENH-03**: Automated testing setup
- **ENH-04**: CI/CD pipeline templates

## Out of Scope

Explicitly excluded from this transformation.

| Feature | Reason |
|---------|--------|
| New admin features | Focus is stripping down, not adding |
| Mobile responsiveness improvements | Current styling works, defer to future |
| Additional auth providers | Circle.so auth is sufficient |
| Internationalization | English only for v1 template |
| Performance optimization | Current performance is acceptable |

## Traceability

Which phases cover which requirements. Updated during roadmap creation.

| Requirement | Phase | Status |
|-------------|-------|--------|
| CLEAN-01 | Phase 1 | Complete |
| CLEAN-02 | Phase 1 | Complete |
| CLEAN-03 | Phase 1 | Complete |
| CLEAN-04 | Phase 1 | Complete |
| CLEAN-05 | Phase 1 | Complete |
| ARCH-01 | Phase 2 | Complete |
| DOCS-01 | Phase 3 | Complete |
| DOCS-02 | Phase 3 | Complete |
| DOCS-03 | Phase 3 | Complete |
| DOCS-04 | Phase 3 | Complete |
| DOCS-05 | Phase 3 | Complete |
| DATA-01 | Phase 3 | Complete |
| DATA-02 | Phase 3 | Complete |
| DATA-03 | Phase 3 | Complete |

**Coverage:**
- v1 requirements: 14 total (5 CLEAN + 1 ARCH + 5 DOCS + 3 DATA)
- Mapped to phases: 14
- Unmapped: 0

---

## Milestone Summary

**Shipped:** 14 of 14 v1 requirements

**Adjusted:**
- ARCH-01: Original UI requirements (TMPL-01 to TMPL-05) abandoned in favor of ARCHITECTURE.md documentation — template already has functional pages from cleanup

**Dropped:**
- TMPL-01 to TMPL-05 (UI pages): Abandoned per CONTEXT.md — existing admin/support pages sufficient

---
*Archived: 2026-01-31 as part of v1.0 milestone completion*
