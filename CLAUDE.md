# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

```bash
# Development
npm run dev          # Start dev server with HMR

# Build
npm run build        # Type-check + production build
npm run build-only   # Production build only (skip type-check)
npm run preview      # Preview production build

# Type checking
npm run type-check   # Run vue-tsc type checking

# Linting & formatting
npm run lint         # Run all linters (oxlint + eslint) with auto-fix
npm run format       # Format src/ with oxfmt
```

**Node version requirement:** `^20.19.0 || >=22.12.0`

## Architecture

This is a Vue 3 + TypeScript + Vite starter project using:
- **Pinia** for state management (composition API stores)
- **Vue Router** with web history mode
- **Oxlint** (Rust-based, fast) + **ESLint** as dual linting setup
- Path alias: `@` → `src/`

### Key patterns

**Components** use `<script setup>` syntax (composition API). Scoped styles are the norm.

**Router** (`src/router/index.ts`): Two routes — home (eager) and about (lazy-loaded). Extend here for new views.

**Stores** (`src/stores/`): Pinia setup stores using `ref()`, `computed()`, and exported functions. Register new stores by importing the composable where needed — no global registration required.

**Linting pipeline**: `lint:oxlint` runs first (Rust-based, handles correctness), then `lint:eslint`. Both auto-fix. Oxlint config is in `.oxlintrc.json`; ESLint config in `eslint.config.ts`.

**TypeScript**: Two tsconfig files — `tsconfig.app.json` (browser/Vue code) and `tsconfig.node.json` (Vite/ESLint config files). `noUncheckedIndexedAccess` is enabled.
