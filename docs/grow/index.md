# GROW Module Overview

**Date:** 2026-12-01
**Scope:** APIs used by the **GROW** navigation section in `apps/web/src/app/nav.ts`.

> **Status:** All APIs across **Authority** and **Local** are **working properly** against their contracts and integration tests (5 test files, 38/38 backend integration tests; 5 test files, 35/35 frontend component tests; typecheck clean). Two concrete gaps were found and are tracked in each submodule's Improvements page — a cache-key bug on `link-gap` that can double-charge credits, and missing optimistic-locking on four `PATCH` routes.

## Modules

- **Authority** (`/w/:wid/b/:bid/authority`)
    - [APIs](authority/apis.md)
    - [API Testing](authority/testing.md)
    - [Improvements](authority/improvements.md)
- **Local** (`/w/:wid/b/:bid/local`)
    - [APIs](local/apis.md)
    - [API Testing](local/testing.md)
    - [Improvements](local/improvements.md)
