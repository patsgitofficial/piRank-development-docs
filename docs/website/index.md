# WEBSITE Module Overview

**Date:** 2026-12-01
**Scope:** APIs used by the **WEBSITE** navigation section in `apps/web/src/app/nav.ts`.

> **Status:** All APIs across **Pages** and **Site audit** are **working properly** against their contracts and unit/integration tests (309 backend + frontend tests passed across both submodules). Playwright E2E specs exist for both but weren't runnable in this sandbox (no local dev server/backend stack) — see each submodule's API Testing page for how to run them locally.

## Modules

- **Pages** (`/w/:wid/b/:bid/pages`)
    - [APIs](pages/apis.md)
    - [API Testing](pages/testing.md)
    - [Improvements](pages/improvements.md)
- **Site audit** (`/w/:wid/b/:bid/site-audit`)
    - [APIs](site-audit/apis.md)
    - [API Testing](site-audit/testing.md)
    - [Improvements](site-audit/improvements.md)
