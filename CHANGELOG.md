# Changelog

All notable changes to the Investment Portfolio Manager project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [2.0.5] - 2026-12-08

Security patch release that consolidates all open Dependabot PRs and resolves all open Dependabot and `govulncheck` findings (backend and frontend).

### Security
- **Backend: Go toolchain 1.26.6 → 1.26.11** — Patches 10 Go standard-library advisories flagged by `govulncheck`: GO-2026-6809 (compromised intermediate certificates in `crypto/x509`), GO-2026-6617 (HTTP/2 HPACK encoder race crash), GO-2026-6603 / 6610 / 6611 / 6612 (HTTP/2 memory exhaustion, malformed framing headers, CPU exhaustion, flow-control refund), GO-2026-6605 / 6613 (HTTP/1 CONNECT desynchronization), GO-2026-6607 (malformed ECH extensions in `crypto/tls`), GO-2026-6608 (MIME header memory-limit bypass). Bumped in `go.mod`, the builder Dockerfile, and the CI `setup-go` steps
- **Backend: `github.com/go-chi/chi/v5` 5.3.1 → 5.5.0** — Fixes client-IP spoofing in `ClientIPFromXFF` ([GHSA-j6qf-3m9c-vwj3](https://github.com/advisories/GHSA-j6qf-3m9c-vwj3)). The app does not call it; patched anyway ([#229](https://github.com/ndewijer/Investment-Portfolio-Manager/pull/229))
- **Frontend: resolved all 36 open Dependabot advisories** — Mostly in dev/build tooling. Fixed by the dependency bumps below plus `pnpm.overrides`: `undici` → 8.14.0 (via jsdom 30; 16 advisories incl. TLS certificate validation bypasses and cache poisoning), `vite` 8.3.8 (`server.fs` bypasses, bundled `launch-editor` command injection), `vitest`/`@vitest/mocker` 4.1.12 (path traversal, [GHSA-82fw-gwwq-j7x9](https://github.com/advisories/GHSA-82fw-gwwq-j7x9)), `follow-redirects` 1.16.3 (credential header leaks on redirect), `fast-uri` 3.1.9, `body-parser` 2.4.0, `source-map-js` 1.2.4, `http-proxy-middleware` 4.2.2, and `terser` 5.51.4. `cross-spawn` is no longer in the dependency tree. An extra `pnpm audit` finding, `serialize-javascript` → 7.1.4, is also patched. `pnpm audit` reports no known vulnerabilities

### Fixed
- **Dev server: every non-root route returned `404 page not found`** — A stale `http-proxy-middleware: ^2.x` pnpm override (added in 2.0.3 for webpack-dev-server 5) forced hpm 2 onto webpack-dev-server 6, which requires hpm 4. hpm 2 ignores the path filter, so `pnpm start` proxied SPA routes such as `/portfolio/<id>` to the backend. The override was removed. Production (nginx) was not affected
- **jsdom ran on an unsupported undici major** — The `undici: ^7.x` override forced undici 7 onto jsdom 30, which requires `^8`. The override was removed
- **Lint: new Biome 2.6 `noComponentHookFactories` errors** — Moved two test-only components in `FormatContext.test.js` to module scope ([#234](https://github.com/ndewijer/Investment-Portfolio-Manager/pull/234) failed CI on this)

### Changed
- **Biome config migrated to the 2.6 schema** (`"recommended": true` → `"preset": "recommended"`)
- **Pre-commit `biome check` now uses the project's Biome** — The hook pinned its own Biome 2.4.4, which had drifted from `frontend/package.json` and rejected the 2.6 config. It now runs `frontend/node_modules/.bin/biome`, so it always matches CI
- **`make govulncheck` now scans against the Go version pinned in `go.mod`** — Previously it used whatever Go was installed locally, and could miss stdlib advisories when the local toolchain was newer
- **Documented the dependency & security patching procedure** in [`docs/DEPENDENCY_UPDATES.md`](docs/DEPENDENCY_UPDATES.md), with a summary in `CLAUDE.md`

### Dependency Updates
- **Backend `go-packages` group** — `go-chi/chi/v5` 5.3.1 → 5.5.0, `pressly/goose/v3` 3.27.3 → 3.29.0, `golang.org/x/sync` 0.22.0 → 0.24.0, `modernc.org/sqlite` 1.54.0 → 1.60.1 ([#229](https://github.com/ndewijer/Investment-Portfolio-Manager/pull/229))
- **Frontend `javascript-packages` group (12 updates)** — `axios` 1.21.1, `react`/`react-dom` 19.3.1, `react-router-dom` 7.18.7, `vite` 8.3.8, `webpack` 5.113.0, `webpack-cli` 7.3.1, `@biomejs/biome` 2.6.9, `@playwright/test` 1.65.1, `@vitejs/plugin-react` 6.3.0, `webpack-bundle-analyzer` 5.4.3, `webpack-dev-server` 6.1.0 ([#234](https://github.com/ndewijer/Investment-Portfolio-Manager/pull/234))
- **Frontend majors** — `apexcharts` 5.10.4 → 8.5.0 ([#231](https://github.com/ndewijer/Investment-Portfolio-Manager/pull/231); verified in a real browser on the overview, portfolio and fund charts), `jsdom` 29.1.1 → 30.1.3 ([#232](https://github.com/ndewijer/Investment-Portfolio-Manager/pull/232)), `dotenv` 17.4.2 → 18.0.10 ([#233](https://github.com/ndewijer/Investment-Portfolio-Manager/pull/233))
- **Frontend `vitest` / `@vitest/coverage-v8`** 4.1.2 → 4.1.12

## [2.0.4] - 2026-07-15

Patch release fixing the fund detail chart in Safari/Firefox, the empty Portfolio field on IBKR transaction allocations, and a Go standard-library security advisory.

### Security
- **Backend: Go toolchain 1.26.4 → 1.26.5** — Patches GO-2026-5856 (Encrypted Client Hello privacy leak in `crypto/tls`), flagged by `govulncheck`. Bumped everywhere the toolchain is pinned: `go.mod`, the builder Dockerfile, and the `setup-go` steps in CI ([#218](https://github.com/ndewijer/Investment-Portfolio-Manager/pull/218))

### Fixed
- **Fund detail chart rendered no lines in Safari/Firefox** — `FundDetail` formatted each price date with `toLocaleDateString()` before the chart re-parsed it with `new Date()`. In non-US locales (e.g. nl-NL) this produced strings like `"10-7-2026"` that Safari/Firefox cannot parse, yielding `NaN` timestamps and a blank chart. The raw ISO date is now passed through, which parses consistently across browsers ([#218](https://github.com/ndewijer/Investment-Portfolio-Manager/pull/218))
- **IBKR transaction allocations showed an empty Portfolio field** — The allocation response serialized the field as `PortfolioName` (capital P) while the frontend read `portfolioName`; the JSON tag now matches the camelCase convention used elsewhere ([#218](https://github.com/ndewijer/Investment-Portfolio-Manager/pull/218))

### Changed
- **Pinned backend Docker builder to `golang:1.26.5-alpine`** — Kept in lockstep with the `go` directive in `go.mod` ([#218](https://github.com/ndewijer/Investment-Portfolio-Manager/pull/218))

## [2.0.3] - 2026-07-07

Security patch release resolving all 10 open frontend Dependabot advisories, plus consolidated backend and CI dependency bumps from the open Dependabot PRs.

### Security
- **Frontend: resolved 10 Dependabot advisories** — Bumped `webpack-dev-server` to 5.2.5 (HMR WebSocket interception via permissive user proxies, [GHSA-mx8g-39q3-5c79](https://github.com/advisories/GHSA-mx8g-39q3-5c79)), and added pnpm `overrides` to patch transitive deps: `undici` 7.28.0 (resolves 6 advisories — SOCKS5 TLS cert validation bypass [GHSA-vmh5-mc38-953g] and cross-origin routing [GHSA-hm92-r4w5-c3mj] (both high), Set-Cookie header injection [GHSA-p88m-4jfj-68fv], cache whitespace bypass [GHSA-pr7r-676h-xcf6], SameSite downgrade [GHSA-g8m3-5g58-fq7m], response queue poisoning [GHSA-35p6-xmwp-9g52]), `form-data` 4.0.6 (CRLF injection via unescaped multipart field names, high, [GHSA-hmw2-7cc7-3qxx]), `http-proxy-middleware` 2.0.10 (Host-header-driven backend routing bypass, [GHSA-64mm-vxmg-q3vj]), and `launch-editor` 2.14.1 (NTLMv2 hash disclosure via UNC path handling on Windows, [GHSA-v6wh-96g9-6wx3])
- **Backend: `github.com/pressly/goose/v3` 3.27.1 → 3.27.2** — Upgrades bundled `golang.org/x/crypto` and `golang.org/x/net` to address upstream security advisories ([#216](https://github.com/ndewijer/Investment-Portfolio-Manager/pull/216))

### Fixed
- **Funds & Stocks: type accent color now consistent** — On the Funds & Stocks page, the card hover border and the "Fund"/"Stock" badge were always blue regardless of investment type. Both now match the type accent used by the thick left border and the Add buttons — yellow for funds, blue for stocks — in light and dark mode

### Dependency Updates
- **Backend `go-packages` group** — `modernc.org/sqlite` 1.52.0 → 1.53.0 ([#216](https://github.com/ndewijer/Investment-Portfolio-Manager/pull/216))
- **CI: `actions/checkout` 6 → 7** ([#214](https://github.com/ndewijer/Investment-Portfolio-Manager/pull/214)) and **`golangci/golangci-lint-action` 9.2.1 → 9.3.0** ([#215](https://github.com/ndewijer/Investment-Portfolio-Manager/pull/215))

## [2.0.2] - 2026-06-16

Security patch release resolving all open Dependabot advisories across the frontend and backend.

### Security
- **Frontend: resolved 20 Dependabot advisories** — Bumped `axios` to 1.17.0 (full MITM via prototype pollution, NO_PROXY/Proxy-Authorization leaks, ReDoS), `react-router`/`react-router-dom` to 7.17.0 (unauth RCE via turbo-stream deserialization, DoS, open redirect), and `webpack-dev-server` to 5.2.4 (cross-origin source exposure). Added pnpm `overrides` to patch transitive deps: `shell-quote` 1.8.4 (critical), `ws` 8.21.0, `qs` 6.15.2, `uuid` 11.1.1, `fast-uri` 3.1.2, and `@babel/plugin-transform-modules-systemjs` 7.29.7 ([#209](https://github.com/ndewijer/Investment-Portfolio-Manager/pull/209))
- **Backend: Go toolchain 1.26.2 → 1.26.4** — Patches 4 Go standard-library advisories: GO-2026-4918 (`net/http`), GO-2026-4971 (`net`), GO-2026-5037 (`crypto/x509`), GO-2026-5039 (`net/textproto`) ([#210](https://github.com/ndewijer/Investment-Portfolio-Manager/pull/210))
- **Backend: removed deprecated `chi/middleware.RealIP`** — It rewrote `RemoteAddr` from spoofable `X-Forwarded-For` / `X-Real-IP` headers ([GHSA-3fxj-6jh8-hvhx](https://github.com/advisories/GHSA-3fxj-6jh8-hvhx)); the request logger already derives the client IP directly from those headers, so logging is unchanged and `RemoteAddr` now reflects the real TCP peer ([#210](https://github.com/ndewijer/Investment-Portfolio-Manager/pull/210))
- **Backend dependency bumps** — `go-chi/chi/v5` 5.2.5 → 5.3.0, `modernc.org/sqlite` 1.50.0 → 1.52.0, `golang.org/x/sync` 0.20.0 → 0.21.0 ([#211](https://github.com/ndewijer/Investment-Portfolio-Manager/pull/211)), and `golangci/golangci-lint-action` 9.2.0 → 9.2.1 ([#206](https://github.com/ndewijer/Investment-Portfolio-Manager/pull/206))

### Fixed
- **CI: `docker-integration-test` 20-minute hang** — The E2E phase now runs Playwright inside its official prebaked Docker image (`mcr.microsoft.com/playwright`) instead of installing browsers on the host, which reproducibly hung the runner during browser provisioning until the job timeout ([#212](https://github.com/ndewijer/Investment-Portfolio-Manager/pull/212))

### Changed
- **Pinned backend Docker builder to `golang:1.26.4-alpine`** — The floating `golang:1.26-alpine` tag could lag the `go` directive in `go.mod` and break `go mod download` ([#210](https://github.com/ndewijer/Investment-Portfolio-Manager/pull/210))
- **`Docker Integration Tests` workflow now triggers on changes to its own test script** ([#212](https://github.com/ndewijer/Investment-Portfolio-Manager/pull/212))

### Dependency Updates
- **Frontend `javascript-packages` group (14 updates)** — `react`/`react-dom` 19.2.4 → 19.2.7, `vite` 8.0.10 → 8.0.16, `webpack` 5.105.4 → 5.107.2, `webpack-cli` 7.0.2 → 7.0.3, `@babel/core`/`preset-env`/`preset-react` → 7.29.7, `@vitejs/plugin-react` 6.0.1 → 6.0.2, `date-fns` 4.1.0 → 4.4.0, `jsdom` 29.0.1 → 29.1.1, `html-webpack-plugin` 5.6.6 → 5.6.7, `@fortawesome/react-fontawesome` 3.3.0 → 3.3.1, `dotenv` 17.4.0 → 17.4.2 ([#213](https://github.com/ndewijer/Investment-Portfolio-Manager/pull/213))

## [2.0.1] - 2026-04-14

### Fixed
- **Transaction fund name missing after create/edit** — Create and update transaction endpoints now return enriched `TransactionResponse` (with `fundName`) instead of bare `Transaction` model, so the frontend table renders correctly without a page refresh ([#203](https://github.com/ndewijer/Investment-Portfolio-Manager/pull/203))
- **Flaky CI proxy health check** — Added retry loop for the frontend proxy health check in the Docker custom-hostname CI test, preventing spurious curl exit code 56 failures ([#203](https://github.com/ndewijer/Investment-Portfolio-Manager/pull/203))

### Changed
- **Removed `.claudememory/` system** — Migrated persistent context to Claude Code's built-in memory system; removed `.claudememory/` references from `CLAUDE.md`

## [2.0.0] - 2026-04-13

### Frontend: "Financial Precision" Design System ([#175](https://github.com/ndewijer/Investment-Portfolio-Manager/pull/175), [#177](https://github.com/ndewijer/Investment-Portfolio-Manager/pull/177))
- **Complete frontend redesign** — New "Financial Precision" design system with Archivo/Inter/JetBrains Mono typography, refined color palette via CSS custom properties, glass-morphism effects
- **Dark mode** — Always available (feature flag removed), auto-detects system preference, inverted neutral color scale so CSS tokens auto-adapt (removed ~440 lines of redundant dark overrides)
- **All pages modernized** — Overview, Portfolios, Portfolio Detail, Funds, Fund Detail, Config, IBKR Inbox, Log Viewer
- **Accessibility** — `aria-modal`/`aria-labelledby` on modals, `type="button"` on all buttons, keyboard handlers on interactive elements
- **Tables** — Compact financial columns (shrink-to-fit), proper column spacing, consistent header styling
- **Mobile** — Permanent card accent borders, responsive button grids, proper dark mode text contrast

### Frontend: ApexCharts Migration ([#183](https://github.com/ndewijer/Investment-Portfolio-Manager/pull/183))
- **Replaced Recharts v3.7.0 with ApexCharts v5** — Built-in zoom/pan/pinch, no custom touch code needed
- **ValueChart.js reduced from 1,455 to ~320 lines** by removing all manual zoom/pan/touch/drag logic
- **React 19 Strict Mode fix** — Uses vanilla ApexCharts with manual lifecycle instead of `react-apexcharts`
- **Dark mode** — Reads `useTheme()` and passes `theme.mode` to ApexCharts for readable axis labels, legend, and tooltip
- **Mobile fullscreen** — CSS-based expansion preserving zoom state when entering/exiting fullscreen

### Frontend: LogViewer Improvements ([#176](https://github.com/ndewijer/Investment-Portfolio-Manager/pull/176), [#180](https://github.com/ndewijer/Investment-Portfolio-Manager/pull/180))
- **Log filter options API** — `GET /api/developer/logs/filter-options` returns distinct values for filter picklists
- **Mobile filter panel** — Toggleable panel with Level, Category, Source, Message multiselect dropdowns
- **Exclude filters** — Category and Message support "Exclude selected" mode
- **Server-side page skip** — `skip` parameter (SQL OFFSET) for jumping ahead in logs
- **Sticky pagination** — Bar sticks to bottom of screen on mobile

### Backend: Complete Rewrite to Go ([#201](https://github.com/ndewijer/Investment-Portfolio-Manager/pull/201))
- **Python/Flask replaced with Go** — Go/Chi router, pure Go SQLite (modernc.org/sqlite), Goose migrations. All 70+ API endpoints maintained with the same contracts.
- **Database migrations** — Switched from Alembic to Goose. Migrations run automatically on startup.
- **Scheduled tasks** — Replaced APScheduler with robfig/cron. Same schedules: daily fund price updates (weekdays 00:55 UTC), IBKR imports (Tue-Sat 05:30-07:30 UTC).
- **Testing** — Real SQLite databases per test (no mocks). 80% coverage threshold. Race detector enabled.
- **Code quality** — golangci-lint replaces Ruff. govulncheck security scanning in CI.
- **Docker** — Backend image reduced from Python 3.13-slim (~150MB) to Alpine + Go binary (~30MB).
- **CI/CD** — Go test/lint/coverage/security-scan/build pipeline with binary artifact upload.

### Backend: Go-specific Features
- **Auto-allocate IBKR imports** ([Go #80](https://github.com/ndewijer/Investment-Portfolio-Manager-Backend/pull/80)) — IBKR transactions with default allocation configs are automatically allocated on import
- **Write-behind logging queue** ([Go #72](https://github.com/ndewijer/Investment-Portfolio-Manager-Backend/pull/72)) — Async log writes to reduce request latency
- **Yahoo retry logic** ([Go #73](https://github.com/ndewijer/Investment-Portfolio-Manager-Backend/pull/73)) — Retry with backoff for Yahoo Finance API calls
- **DSN with PRAGMA parameters** ([Go #76](https://github.com/ndewijer/Investment-Portfolio-Manager-Backend/pull/76)) — SQLite connection string includes all PRAGMA settings
- **Golden schema validation** — CI and pre-commit check that migration changes are accompanied by golden schema updates

### Fixed
- **Mobile fullscreen chart overlap and button interaction** ([#198](https://github.com/ndewijer/Investment-Portfolio-Manager/pull/198))
- **Realized gain/loss percentage** — Use `totalOriginalCost` for correct percentage calculation ([#182](https://github.com/ndewijer/Investment-Portfolio-Manager/pull/182))
- **Microsecond-precision timestamps** for log entries ([#185](https://github.com/ndewijer/Investment-Portfolio-Manager/pull/185))
- **Log pagination skip overshoot** ([#184](https://github.com/ndewijer/Investment-Portfolio-Manager/pull/184))
- **Duplicate fund price records** from Yahoo Finance duplicate dates ([Go #65](https://github.com/ndewijer/Investment-Portfolio-Manager-Backend/pull/65))
- **7 dependabot security vulnerabilities** resolved ([#199](https://github.com/ndewijer/Investment-Portfolio-Manager/pull/199))

### Changed
- **Frontend package manager** — Migrated from npm to pnpm ([#197](https://github.com/ndewijer/Investment-Portfolio-Manager/pull/197), [#200](https://github.com/ndewijer/Investment-Portfolio-Manager/pull/200))
- **Fresh installations start with an empty database** — The `flask seed-db` command has been removed
- **Configuration documentation** — New `docs/CONFIGURATION.md` with all environment variables and their resolution order

### Dependency Updates
- lodash 4.17.23 → 4.18.1, webpack-cli 6.0.1 → 7.0.2, jsdom 28.1.0 → 29.0.1
- @vitejs/plugin-react 5.1.4 → 6.0.1, docker/setup-buildx-action 3 → 4
- Various npm and Go module security patches

### Removed
- Python backend (`backend/app/`, `backend/tests/`, `backend/migrations/`)
- Python tooling (`pyproject.toml`, `uv.lock`, Ruff, pytest)
- Recharts charting library (replaced by ApexCharts)
- `docs/DISABLED_ENDPOINTS.md` (Python-specific)

### Migration
- For users upgrading from v1.x, see [Migration Guide](docs/MIGRATION_GUIDE.md)
- The Python backend code is preserved at the `v1.7.0-python-final` tag
- Database is compatible — same SQLite schema, Goose picks up where Alembic left off

## [1.7.0] - 2026-03-13

### Fixed
- **Critical: Fully sold funds disappear from history** — When a fund was sold completely (shares=0), it vanished from portfolio and fund history, losing realized gains, sale proceeds, dividends, and original cost basis for that fund
  - Root cause: `if shares > 0` guard in `get_portfolio_fund_history()` dropped all zero-share entries unconditionally
  - Fixed with 6-field check: only skip when shares, realized gain, dividends, sale proceeds, and original cost are ALL zero
  - Dates after a full sell now show the fund with `shares: 0` and correct cumulative financial data

### Added
- **`sale_proceeds` and `original_cost` columns in materialized view** — Cumulative sale proceeds and cost basis now stored directly in `fund_history_materialized`, eliminating expensive correlated subqueries against the `RealizedGainLoss` table on every read
  - Database migration `1.7.0` adds the columns and truncates the table for fresh regeneration
  - Write path stores values from the on-demand calculation
  - Read path uses `SUM()` aggregation directly from materialized data
- **Optimized portfolio summary query** — New `get_latest_materialized_summary()` reads only the latest date from the materialized view instead of scanning the full date range, used by `get_portfolio_summary()` when materialized data is available
- **`saleProceeds` and `originalCost` in fund history API response** — `GET /api/fund/history/<portfolio_id>` now includes per-fund sale proceeds and original cost from the materialized table
- **Feature flag `materialized_sale_proceeds`** (v1.7.0+) — Exposed via `/api/system/version` so the frontend knows when the new columns are available
- **Defensive pre-migration handling** — `getattr` defaults and `try/except` fallbacks ensure the app works during the window between code update and migration run

### Technical Details
- **Migration**: `1.7.0_add_sale_proceeds_original_cost_to_materialized_view.py`
  - Adds `sale_proceeds` and `original_cost` (Float, NOT NULL, server_default=0.0)
  - Truncates materialized table — run `flask materialize-history --force` after upgrade
  - Idempotent column checks before adding
- **Tests**: 766 backend tests passing
  - New `test_zero_shares_guard.py` (4 tests): sold fund visibility, inactive fund exclusion, dividends+sold, sale proceeds in output
  - Updated `test_fund_history_auto_materialization.py`: sold-out fund auto-materialization test
  - Updated `test_portfolio_history_materialized_service.py`: new column assertions
  - Updated `test_system_service.py`: feature flag assertions
- **Post-upgrade**: Run `flask db upgrade` then `flask materialize-history --force` to regenerate with new columns

### Breaking Changes
None — all API contracts are backward compatible. New fields (`saleProceeds`, `originalCost`) are additive.

## [1.6.3] - 2026-03-13

### Improved
- **Symbol field UX** — Clarified that the symbol field uses Yahoo Finance symbols
  - Renamed label from "Symbol (optional)" to "Yahoo Symbol" with tooltip explaining it's optional but required for price updates
  - Added placeholder examples (AAPL, WEBN.DE, VWRL.AS) to show the expected format
  - Added 500ms debounce to symbol lookup to avoid unnecessary API calls on every keystroke

## [1.6.2] - 2026-03-06

### Fixed
- **IBKR auto-allocation silently failing on nightly import** — Default allocations stored with camelCase `portfolioId` key but validated against snake_case `portfolio_id`, causing `process_transaction_allocation` to return `success=False` with no log output
  - Convert `defaultAllocations` from camelCase to snake_case before persisting to DB in the config save endpoint
  - Normalize keys when loading allocations in the automated import task, so existing configs with camelCase data work without a re-save
  - Add `WARNING` log when auto-allocation returns `success=False` (previously silent — only exceptions were logged)

## [1.6.1] - 2026-03-03

### Fixed
- **Apple device favicon support** — Safari/iOS doesn't support SVG favicons, causing the icon to not display on Apple devices
  - Added `apple-touch-icon.png` (180x180) for iOS home screen and tabs
  - Added PNG fallback favicon for browsers without SVG support
  - Updated `manifest.json` with 192x192 and 512x512 PNG icon entries
  - Added `copy-webpack-plugin` to copy `public/` assets to build output

## [1.6.0] - 2026-03-02

### Changed
- **Replaced ESLint + Prettier with Biome** — Single Rust-based tool for linting and formatting
  - Removed 11 packages: eslint, @eslint/js, @eslint/eslintrc, @eslint/compat, eslint-plugin-react, eslint-plugin-react-hooks, eslint-plugin-jsdoc, eslint-plugin-jsx-a11y, eslint-config-prettier, globals, prettier
  - Added 1 package: @biomejs/biome
  - Eliminates all 3 remaining minimatch@3 high-severity vulnerabilities
  - Removes need for `legacy-peer-deps` workaround and `.npmrc`
  - Pre-commit hooks simplified from eslint + prettier to single biome-check hook
  - CI workflow simplified: `npm run check` replaces separate lint + format steps
  - JSDoc enforcement moved to standalone `jsdoc-coverage.sh` with threshold gating
  - Webpack JSX transform set to `automatic` runtime (aligns with `.babelrc`)

## [1.5.7] - 2026-02-26

### Added
- **IBKR Transaction Schema Extension** - ([PR #160](https://github.com/ndewijer/Investment-Portfolio-Manager/pull/160)) Extended `IBKRTransaction` model with 2 new fields from IBKR Flex report:
  - `report_date`: Settlement/reporting date (separate from trade date, useful for reconciliation). Backfilled from `transaction_date` for existing rows.
  - `notes`: Semicolon-separated IBKR transaction classification codes (e.g. `RI;P`). Whole-token matching — `RI` (Recurring Investment) is distinct from `R`+`I`. Backfilled as `""` for existing rows.
- **`buySell` field parsing**: Transaction type now determined from the `buySell` XML attribute (`BUY`/`B` or `SELL`/`S`) instead of inferring from quantity sign. Falls back to quantity sign when `buySell` is absent.
- **Database migration** `1.5.7` adds the new columns to `ibkr_transaction` (nullable → backfill → NOT NULL)
- **Documentation**: Added Transaction Fields section with Notes Codes reference table to `docs/IBKR_FEATURES.md`
- **Fixed fresh-install migration**: `db.create_all()` in app factory now stamps the Alembic revision to HEAD, preventing "duplicate column" errors when migrations run against a schema already created by `create_all`

### Changed
- **Import response separation** - ([PR #159](https://github.com/ndewijer/Investment-Portfolio-Manager/pull/159)) `import-transactions` and `import-fund-prices` endpoints now return `{"imported": N}` instead of a pre-formatted message string; frontend constructs the user-facing message

## [1.5.6] - 2026-02-22

### Security
- **Dependency Updates** - ([PR #157](https://github.com/ndewijer/Investment-Portfolio-Manager/pull/157))
  - Flask 3.1.2 → 3.1.3 (CVE: missing `Vary: Cookie` header)
  - Werkzeug 3.1.4 → 3.1.6 (safe_join Windows device name bypass)
  - cryptography 46.0.3 → 46.0.5 (SECT curve subgroup attack)
  - urllib3 2.5.0 → 2.6.0 (decompression bomb / redirect bypass)
  - protobuf 6.33.1 → 6.33.5 (JSON recursion depth bypass)
  - axios ^1.13.4 → ^1.13.5 (prototype pollution via `__proto__`)

- **Jest → Vitest Migration** - ([PR #158](https://github.com/ndewijer/Investment-Portfolio-Manager/pull/158))
  - Replaced Jest with Vitest as the frontend test runner
  - Eliminates 18 high-severity npm vulnerabilities caused by `minimatch@3` in the `babel-jest → babel-plugin-istanbul → test-exclude` chain
  - Removed unused `@babel/cli` dependency
  - Node.js CI updated from 23 → 24 (vitest@4 requires `^20 || ^22 || >=24`)
  - Remaining 6 high-severity vulnerabilities in ESLint's minimatch@3 chain are blocked on upstream package updates (`eslint-plugin-react` and `eslint-plugin-jsx-a11y` do not yet support eslint@10)

## [1.5.5] - 2026-02-20

### Fixed
- **IBKR Allocation Percentage Updates** - ([PR #153](https://github.com/ndewijer/Investment-Portfolio-Manager/pull/153))
  - Fixed critical bug where modifying IBKR allocation percentages appeared to succeed but changes were silently ignored
  - Root cause: each portfolio has two allocation records (stock + fee); dict comprehension was overwriting the first with the second, so only one record was ever updated
  - Fixed by switching from a dict keyed by `portfolio_id` to a list-per-portfolio, ensuring both records are updated

- **Dividend Form Blank Fund and Reinvestment Logic** - ([PR #155](https://github.com/ndewijer/Investment-Portfolio-Manager/pull/155))
  - Fixed Fund field showing blank in the dividend Add and Edit modals
  - Root cause: form bindings used `snake_case` keys but hook state stores `camelCase` (e.g. `portfolio_fund_id` vs `portfolioFundId`)
  - All form field bindings corrected to use camelCase consistently across both modals
  - Reinvestment details are now conditionally required based on ex-dividend date: optional if ex-date is in the future (dividend not yet processed), required if ex-date has passed

- **Dividend Reinvestment FK: CASCADE → RESTRICT** - ([PR #156](https://github.com/ndewijer/Investment-Portfolio-Manager/pull/156))
  - Changed `ON DELETE CASCADE` to `ON DELETE RESTRICT` on `dividend.reinvestment_transaction_id`
  - Previously, deleting a reinvestment transaction directly would silently cascade-delete the parent dividend — wrong direction for the relationship
  - With RESTRICT, direct deletion of a transaction linked to a dividend is blocked at the database level
  - `delete_dividend()` now handles both deletions explicitly in sequence: clear FK → flush → delete transaction → delete dividend → commit

### Refactored
- **Transaction PUT Request Cleanup** - ([PR #154](https://github.com/ndewijer/Investment-Portfolio-Manager/pull/154))
  - Frontend now only sends editable fields in the transaction update request: `{date, type, shares, costPerShare}`
  - Previously sent the full transaction object including `portfolioFundId`, which is immutable and derivable from the transaction UUID in the URL

### Changed
- **Materialized View Full Invalidation Strategy** - ([PR #152](https://github.com/ndewijer/Investment-Portfolio-Manager/pull/152))
  - Changed from partial invalidation (delete records from a date forward) to full invalidation (delete all records for the portfolio)
  - Eliminates UNIQUE constraint errors that occurred when auto-materializing after partial invalidation
  - Import endpoints now properly invalidate the materialized view after price or transaction imports
  - Chart loading: added spinner to prevent rendering an empty chart during auto-materialization delay
  - Price update responses now include `newPrices` boolean to trigger frontend auto-refresh

### Technical Details
- **Migration**: `1.5.5_dividend_reinvestment_restrict_fk.py`
  - SQLite table recreation pattern (create new → copy → drop old → rename)
  - Idempotent: skips if FK constraint is already RESTRICT
  - Explicit `DROP INDEX IF EXISTS` before table drop; `CREATE INDEX IF NOT EXISTS` after rename
- **Tests**: Updated frontend tests for new validation logic and trimmed PUT request body

### Breaking Changes
None — all API contracts unchanged

## [1.5.4] - 2026-02-10

### Added
- **Fund Price Unique Constraint** - Database-level data integrity
  - Added unique constraint on `(fund_id, date)` in `fund_price` table
  - Prevents duplicate price records for the same fund on the same date
  - Matches pattern already established in `exchange_rate` table
  - Enforces "one price per fund per day" business rule at database level

### Changed
- **Price Update Services - Upsert Logic**
  - `TodayPriceService` now uses proper upsert (update if exists, insert if not)
  - `HistoricalPriceService` now uses proper upsert for safety
  - Only invalidates materialized view when price actually changes
  - Previous behavior: skip if exists or blindly insert (could create duplicates)

### Fixed
- **Standardized API to camelCase**
  - Fixed `check_fund_usage` endpoint: `in_use` → `inUse`, `transaction_count` → `transactionCount`
  - Fixed `create_fund` to accept `dividendType` from request (was hardcoded to NONE)
  - Added case-insensitive input for `investmentType` and `dividendType` (accepts lowercase, normalizes to uppercase)
  - Fixed ISIN field: Now always required with red asterisk for both funds and stocks
  - Fixed Symbol field: Now always optional for both funds and stocks
  - Fixed dividend type display: Properly shows Cash/Stock/None instead of showing "Stock" for everything

### Technical Details
- **Migration**: `1.5.4_add_fund_price_unique_constraint.py`
  - SQLite table recreation with unique constraint
  - Automatic duplicate cleanup (keeps most recent record per fund/date)
  - Rollback support included
- **Documentation**: `docs/FUND_PRICE_UNIQUE_CONSTRAINT.md` with cleanup SQL queries
- **Tests**: All 762 backend tests passing, including new case-insensitive input tests

### Breaking Changes
None - all changes are backward compatible with proper upsert logic

## [1.5.3] - 2026-02-06

### Fixed
- **Stale Data Detection for Prices and Dividends** - See [PR #149](https://github.com/ndewijer/Investment-Portfolio-Manager/pull/149)
  - Fixed the nightly edge case where price updates invalidate records but don't trigger recalculation
  - Enhanced stale detection to check **all three data sources**: transactions, prices, and dividends
  - **Impact**: After nightly price updates, graphs would show yesterday's prices until next transaction
  - **Root cause**: Stale detection only checked transactions, missing price and dividend updates

### Added
- **Comprehensive Edge Case Documentation**
  - Added "Edge Cases & Gotchas" section documenting all 7 discovered edge cases
  - Complete coverage matrix showing invalidation + stale detection for every data change
  - Each edge case includes problem, example, solution, and version that fixed it
  - Ensures NO MORE GOTCHAS - every staleness scenario is now covered

### Enhanced
- **Stale Detection Logging**
  - Now logs which data sources triggered re-materialization
  - Shows `stale_sources: ["prices"]` or `["transactions", "prices", "dividends"]`
  - Includes days behind for each stale source

### Technical Details
- Enhanced stale detection checks:
  - Latest transaction date (existing, v1.5.2)
  - Latest price date (NEW, v1.5.3)
  - Latest dividend ex-date (NEW, v1.5.3)
- If ANY source is newer than latest materialized date: auto-materializes
- All 762 backend tests passing

## [1.5.2] - 2026-02-06

### Fixed
- **Critical: IBKR Transaction Allocation API Mismatch** - See [PR #148](https://github.com/ndewijer/Investment-Portfolio-Manager/pull/148)
  - Fixed frontend sending `portfolio_id` (snake_case) when backend expects `portfolioId` (camelCase)
  - Affected operations: Single allocation, bulk allocation, and modify allocations
  - Also fixed `transaction_ids` → `transactionIds` in bulk allocate endpoint
  - **Impact**: IBKR transactions could not be allocated after v1.5.0 release
  - **Root cause**: Incomplete camelCase migration in v1.5.0 - frontend IBKRInbox.js missed in the conversion

- **Critical: Stale Materialized View Data** - See [PR #148](https://github.com/ndewijer/Investment-Portfolio-Manager/pull/148)
  - Fixed graphs showing outdated data when transactions exist but materialized view wasn't recalculated
  - Added stale data detection: auto-materializes when latest transaction is newer than latest materialized date
  - **Impact**: After allocation/unallocation, graphs could show incomplete data
  - **Root cause**: Invalidation deleted 0 records (none existed for new transaction dates), no recalculation triggered

### Added
- **Comprehensive Materialized View Logging**
  - Added logging to `invalidate_materialized_history()`: Shows records deleted, portfolios affected
  - Added logging to IBKR allocation: Shows per-portfolio invalidation results
  - Added logging to auto-materialization: Shows reason (no_data vs stale_data) and records created
  - All invalidation operations now visible in logs for debugging

### Technical Details
- **Frontend Fix** - `frontend/src/pages/IBKRInbox.js`:
  - Line 372: Bulk allocate - `portfolio_id` → `portfolioId`, `transaction_ids` → `transactionIds`
  - Line 397: Modify allocations - `portfolio_id` → `portfolioId`
  - Line 417: Single allocation - `portfolio_id` → `portfolioId`

- **Backend Fixes**:
  - `fund_service.py`: Enhanced auto-materialization with stale data detection
  - `portfolio_history_materialized_service.py`: Added logging to invalidation operations
  - `ibkr_transaction_service.py`: Enhanced logging with per-portfolio invalidation results

- All 762 backend tests passing
- All 575 frontend tests passing

## [1.5.1] - 2026-02-06

### Fixed
- **Complete Materialized View Invalidation Coverage** - See [PR #146](https://github.com/ndewijer/Investment-Portfolio-Manager/pull/146)
  - Fixed stale graph data caused by missing materialized view invalidation
  - Added invalidation for dividend CRUD operations (create, update, delete)
  - Added invalidation for price updates (today's price and historical backfill)
  - Added invalidation for sell transactions with realized gains
  - Added invalidation for IBKR dividend matching
  - Date change handling: ex_dividend_date changes now invalidate from both old and new dates
  - All invalidation calls follow established pattern: after commit, try/except wrapped, lazy imports
  - Invalidation failures never break primary operations

### Added
- **Auto-Materialization** for fund history endpoint
  - Automatically materializes portfolio history when view is empty
  - Handles cases after upgrade or full invalidation
  - Self-healing behavior prevents empty graph issues
- **Comprehensive Test Coverage** - 28 new integration tests
  - `test_dividend_materialized_view_invalidation.py` (6 tests)
  - `test_price_update_materialized_view_invalidation.py` (5 tests)
  - `test_transaction_materialized_view_invalidation.py` (6 tests)
  - `test_ibkr_materialized_view_invalidation.py` (5 tests)
  - `test_fund_history_auto_materialization.py` (6 tests)
  - All tests verify invalidation triggers and failure resilience

### Documentation
- Updated `MATERIALIZED_VIEW_IMPLEMENTATION.md` with complete invalidation trigger list
- Added auto-materialization documentation
- Created 3 new test documentation files with cross-references
- Standardized version stamps to v1.5.1 across all documentation (8 files)

### Technical Details
- Helper methods in `portfolio_history_materialized_service.py` now properly called from all mutation operations
- Materialized view invalidation now covers all data changes: transactions, dividends, prices, IBKR operations
- Total test suite: 762 tests passing (745 existing + 17 new)

## [1.5.0] - 2026-02-04

### Changed
- **Fund-Level Materialized View Architecture** - See [PR #137](https://github.com/ndewijer/Investment-Portfolio-Manager/pull/137)
  - Migrated from portfolio-level to fund-level materialized view storage
  - New table: `fund_history_materialized` with daily snapshots (replaces `portfolio_history_materialized`)
  - Single source of truth per fund, eliminates data duplication
  - Enables atomic fund queries with reduced storage overhead
  - New endpoint: `GET /api/fund/history/<portfolio_id>`
  - **BREAKING CHANGE:** Fund history moved from `/portfolio/{id}/fund-history` to `/fund/history/{id}`
  - Feature flag: `fund_level_materialized_view` (v1.5.0+)

- **Complete camelCase API Migration**
  - Comprehensive standardization across all endpoints
  - External API: camelCase (`fundId`, `portfolioId`, `isArchived`)
  - Service layer: snake_case internally (`fund_id`, `portfolio_id`)
  - Database models: Unchanged
  - Converted: portfolio, transaction, dividend, IBKR, and developer namespace endpoints
  - **BREAKING CHANGE:** All API responses now use camelCase field names

- **Cursor-Based Pagination for Log Viewer**
  - Replaced offset-based pagination to eliminate drift issues
  - Uses composite key `(timestamp, id)` for deterministic ordering
  - Handles concurrent log updates without page drift
  - **BREAKING CHANGE:** Log pagination response format changed

### Added
- **Enhanced Filter Bar** in log viewer
  - Always-visible filter bar to prevent empty state lockout
  - ISO 8601 timestamp format for consistency

### Fixed
- **CASCADE DELETE Constraints** - Fixed missing constraints preventing orphaned records
- **Portfolio Operations** - Corrected `/api/funds` endpoint and refetch logic
- **Log Viewer** - Enhanced filter bar visibility and timestamp standardization

### Dependencies
- **Python Packages** - 4 package updates
- **JavaScript Packages** - 17 package updates
- **ESLint** - Upgraded eslint-plugin-jsdoc

### Technical Details
- Database migration: Creates new table, migrates data, drops old table
- Idempotent migration: Safe to run multiple times
- Backend: 722+ tests passing
- Frontend: 575+ tests passing
- E2E: 45+ tests passing
- Overall coverage: 90%+
- **Recommendation:** Database backup advised before upgrading due to breaking changes

## [1.4.0] - 2026-01-11

### Added
- **Materialized View for Portfolio History** - See [PR #133](https://github.com/ndewijer/Investment-Portfolio-Manager/pull/133)
  - SQLite materialized view for portfolio history calculations
  - Performance improvement: 6-9x faster for 1 year of data (real-world benchmarks)
  - CLI management tools: `flask materialize-history`, `flask invalidate-materialized-history`, `flask materialized-stats`
  - Benchmark command: `flask benchmark-materialized` for performance testing
  - Automatic refresh on transaction/price changes
  - Feature flag: `materialized_view_performance` (version 1.4.0+)
  - Comprehensive architecture documentation in `docs/MATERIALIZED_VIEW_IMPLEMENTATION.md`
  - Idempotent migrations for safe upgrades
  - Includes hidden portfolios in calculations
  - Real-world benchmarks: 0.014s vs 0.129s for 1 year (366 days) of portfolio history

- **Optional Flask Response Time Logging** - See [PR #131](https://github.com/ndewijer/Investment-Portfolio-Manager/pull/131)
  - Configurable via `FLASK_LOG_RESPONSE_TIME` environment variable
  - Logs format: `IP - - [timestamp] "METHOD path PROTOCOL" STATUS - XXms`
  - Useful for development and debugging performance issues
  - Documentation in `docs/DEVELOPMENT.md`

### Changed
- **Refactored Portfolio Services** - See [PR #132](https://github.com/ndewijer/Investment-Portfolio-Manager/pull/132)
  - Consolidated `get_portfolio_summary()` and `get_portfolio_history()` logic
  - Eliminated ~120 lines of duplicate code
  - Single source of truth for portfolio calculations
  - Enhanced history endpoint with additional fields:
    - `total_dividends` - Total dividend amounts received
    - `total_sale_proceeds` - Total proceeds from sales
    - `total_original_cost` - Total original cost basis of sold positions
    - `total_gain_loss` - Combined realized + unrealized gains/losses
    - `is_archived` - Portfolio archive status
  - Summary endpoint now delegates to history for consistency
  - All values rounded to 6 decimal places

- **API Naming Improvements** - See [PR #129](https://github.com/ndewijer/Investment-Portfolio-Manager/pull/129)
  - Removed plurality from API endpoints for clarity
  - Better API naming conventions

### Fixed
- **Fee Processing** - See [PR #130](https://github.com/ndewijer/Investment-Portfolio-Manager/pull/130)
  - Fixed fee processing in transactions
  - Standardized rounding to 6 decimal places across all financial calculations

- **CORS Headers** - See [PR #128](https://github.com/ndewijer/Investment-Portfolio-Manager/pull/128)
  - Corrected CORS request and response headers configuration

### Dependencies
- **Python Dependencies** - See [PR #123](https://github.com/ndewijer/Investment-Portfolio-Manager/pull/123)
  - Updated python-packages group with 3 package updates
  - Updated yfinance from 0.2.66 to 1.0 - See [PR #124](https://github.com/ndewijer/Investment-Portfolio-Manager/pull/124)

- **GitHub Actions** - See [PR #121](https://github.com/ndewijer/Investment-Portfolio-Manager/pull/121) and [PR #122](https://github.com/ndewijer/Investment-Portfolio-Manager/pull/122)
  - Bumped astral-sh/setup-uv from 6 to 7
  - Bumped actions/upload-artifact from 4 to 6

## [1.3.6] - 2026-01-06

### Fixed
- **IBKR Flex API Integration** - Fixed error 1020 "Invalid request or unable to validate request"
  - Added required `User-Agent` header to all IBKR API requests (per IBKR documentation requirement)
  - Fixed token encryption/decryption to strip whitespace, preventing authentication failures
  - Enhanced debug logging for troubleshooting IBKR connection issues
  - Added VSCode debug configuration for IBKR import testing

### Improved
- **Frontend Build Optimization** - Dramatically reduced bundle sizes
  - Disabled source maps in production builds (was adding ~14 MiB to bundles)
  - Improved webpack code splitting with proper cache groups
  - Separated vendor and datepicker bundles for better caching
  - Total bundle size reduced from ~17 MiB to 1.3 MiB (-92.4%)
  - Main bundle: 3.16 MiB → 396 KiB (-87.5%)
  - Vendor bundle: 14.2 MiB → 760 KiB (-94.6%)
  - Suppressed harmless react-datepicker locale warning

### Changed
- Updated frontend icon from ICO to SVG format for better scalability

## [1.3.5] - 2025-12-18

### Added
- **Default Allocation on Import** - See [PR #117](https://github.com/ndewijer/Investment-Portfolio-Manager/pull/117)
  - Configure default portfolio allocation preset in IBKR Setup
  - Automatically allocate imported transactions matching the preset
  - UI shows "Current preset" vs "Updated preset" with pending save indicator
  - Comprehensive documentation in `docs/IBKR_FEATURES.md`
  - Only allocates when fund exists in ALL configured portfolios
  - Failed allocations remain pending for manual processing
  - Detailed logging and error handling

- **Comprehensive Frontend Testing** - 93.11% coverage achieved
  - **Week 2**: Utilities and Basic Hooks - See [PR #114](https://github.com/ndewijer/Investment-Portfolio-Manager/pull/114)
    - Jest and React Testing Library integration
    - 160 tests for utilities and basic hooks (currency, numberFormat, useApiState, useNumericInput)
    - 100% coverage on utility functions
    - Automated testing in CI/CD pipeline
  - **Week 3**: Components and Context - See [PR #118](https://github.com/ndewijer/Investment-Portfolio-Manager/pull/118)
    - 172 tests for shared/portfolio components and context providers
    - Tests for Modal, DataTable, FormModal, PortfolioSummary, FundsTable, etc.
    - FormatContext and AppContext comprehensive testing
    - 79% shared components, 87% context providers coverage
  - **Week 4**: Advanced Hooks and Documentation - See [PR #120](https://github.com/ndewijer/Investment-Portfolio-Manager/pull/120)
    - 143 tests for advanced hooks (useChartData, useDividendManagement, useFundPricing, etc.)
    - API client and date helper utility tests
    - 89-94% hooks coverage
    - **584 total unit tests** (575 passing, 9 skipped)
    - Organized test documentation in `frontend/tests/docs/`
    - Mandatory coverage thresholds: 90% lines, 90% statements, 84% branches, 80% functions

- **End-to-End Testing Framework** - See [PR #119](https://github.com/ndewijer/Investment-Portfolio-Manager/pull/119)
  - Playwright E2E testing setup
  - 18 smoke tests for critical user journeys
  - Navigation, health check, and UI flow validation
  - 40+ total E2E tests including portfolio, transaction, and dividend workflows
  - Automated E2E tests in CI/CD pipeline

- **Docker Integration Testing** - See [PR #113](https://github.com/ndewijer/Investment-Portfolio-Manager/pull/113)
  - Full Docker Compose environment tests
  - Health check validation for frontend and backend
  - Version endpoint verification
  - API connectivity tests
  - Database migration verification
  - GitHub Actions CI integration

- **Health Check and Status Pages** - See [PR #115](https://github.com/ndewijer/Investment-Portfolio-Manager/pull/115)
  - System status page showing application and database versions
  - Feature availability based on database schema version
  - Health check error page for backend connection failures
  - Graceful error handling for network issues
  - Status page moved to first tab in Configuration

### Changed
- **IBKR Setup UI Improvements**
  - Grouped form fields into visual sections (Connection, Import, Allocation)
  - Section titles with borders for clear hierarchy
  - Improved spacing and layout
  - Centered allocation preset displays
  - Better visual distinction between saved and pending changes

- **Test Infrastructure** - See [PR #116](https://github.com/ndewijer/Investment-Portfolio-Manager/pull/116)
  - Removed frontend build args from Docker
  - Modernized seed data for testing
  - Dynamic version detection in system service tests
  - Tests automatically adapt to version bumps

### Fixed
- **UX Clarity**: Default allocation modal now clearly indicates changes aren't saved until form submission
  - Button renamed: "Save Preset" → "Apply Preset"
  - Close button: "Close" → "Cancel"
  - Added prominent note about needing to save configuration
  - Success message explicitly mentions "Update Configuration" button

- **Bug Fixes**:
  - Default allocation summary now displays correctly after page refresh
  - Portfolios loaded on component mount for proper summary display
  - Network errors suppressed to prevent uncaught runtime errors
  - Version endpoint checks updated to use `app_version` field

### Documentation
- Added comprehensive "Default Allocation on Import" section to `IBKR_FEATURES.md`
- Created `frontend/tests/docs/` structure mirroring backend pattern
  - Complete test documentation with navigation index
  - Coverage monitoring and alerting guide
  - Testing patterns and best practices
- Updated `docs/TESTING.md` with evergreen documentation standards
- Docker integration testing documentation

## [1.3.4.1] - 2025-12-02

### Fixed
- **Critical Docker runtime issues** - See [PR #111](https://github.com/ndewijer/Investment-Portfolio-Manager/pull/111)
  - Fixed backend ModuleNotFoundError on container startup
  - Excluded local `.venv` from Docker build context
  - Added gunicorn via uv in builder stage (Docker-only dependency)
  - Made frontend nginx backend hostname configurable via `BACKEND_HOST`
  - Frontend now uses nginx templates for runtime configuration
  - Works with custom container names (e.g., Unraid deployments)

### Changed
- Updated root `.dockerignore` to exclude Python virtual environments and artifacts
- Simplified backend Docker entrypoint script

### Added
- `BACKEND_HOST` environment variable for frontend (defaults to `investment-portfolio-backend`)
- Documentation for custom container name configuration in `docs/DOCKER.md`

## [1.3.4] - 2025-12-02

### Changed
- **Migrated from pip to uv package manager**
  - 10-100x faster dependency installation
  - Modern pyproject.toml-based dependency management
  - Production dependencies pinned for stability
  - Development dependencies with flexible version ranges
  - Universal lockfile (uv.lock) for reproducible builds
  - CI/CD migration with dependency caching
  - Multi-stage Docker builds with uv
  - Complete documentation updates

### Added
- Created `docs/MIGRATION_GUIDE.md` for developers transitioning to uv
- Added performance marker to pytest configuration
- Moved performance tests to `backend/tests/performance/` directory

### Deprecated
- `backend/requirements.txt` and `backend/dev-requirements.txt` (will be removed in v1.4.0)
  - All dependencies now managed in `pyproject.toml`

## [1.3.3.1] - 2025-11-25

### Fixed
- **Critical**: IBKR manual import functionality
  - Fixed 500 error when clicking "Import Now" in IBKR configuration
  - Corrected API endpoint to use `trigger_manual_import()` method
  - Updated tests to match new implementation

## [1.3.3] - 2025-11-24

### Added
- **Complete Swagger/OpenAPI API Documentation** - See [PR #99](https://github.com/ndewijer/Investment-Portfolio-Manager/pull/99)
  - Interactive Swagger UI at `/api/docs`
  - 68 documented endpoints across 7 namespaces
  - Type-safe request/response validation
  - 100% backward compatibility with legacy routes
- **Comprehensive Backend Testing** - See [PR #102](https://github.com/ndewijer/Investment-Portfolio-Manager/pull/102)
  - 682 total tests (668 passed, 14 skipped)
  - 94% average service coverage
  - Performance test suite with query count validation
- **Frontend Component Documentation** - See [PR #103](https://github.com/ndewijer/Investment-Portfolio-Manager/pull/103)
  - Complete JSDoc coverage for all components
  - JSDoc validation enforced as errors
  - Component usage examples and prop documentation

### Changed
- Migrated all Flask Blueprint routes to Flask-RESTX namespaces
- Service layer architecture with thin controllers
- Standardized error handling across all endpoints

## [1.3.2] - 2025-11-12

### Added
- Phase 1: Batch processing for historical calculations
  - Eliminated day-by-day database iteration
  - Reduced 16,425 queries to 16 queries (99.9% reduction)
  - Overview page: 5-10s → 0.2s (96-98% faster)
  - Portfolio detail: 3-5s → 0.08s (97-98% faster)
- Phase 2: Eager loading and N+1 query elimination
  - Portfolio summary eager loading (50+ queries → 9 queries)
  - Transaction batch loading (231 queries → 4 queries)
  - Explicit `batch_mode` parameter for clarity
- Mobile chart experience redesign
  - Minimalist normal view with fullscreen mode
  - Toggleable controls (metrics and zoom)
  - Mobile responsive optimizations
- Enhanced modal system
  - Click outside to close, Escape key support
  - Scrollable content, better sizing
- Testing framework foundation
  - Pytest fixtures and configuration
  - 12 performance tests (8 Phase 1 + 4 Phase 2)
  - Query count and execution time validation

### Changed
- Performance improvements across all data-heavy pages
  - Overview page: 16,460 queries → 16 queries
  - Portfolio detail: 7,900 queries → 10 queries
  - Portfolio summary: 50+ queries → 9 queries
  - Transactions: 231 queries → 4 queries

### Documentation
- Comprehensive performance optimization documentation
- GitHub PR [#81](https://github.com/ndewijer/Investment-Portfolio-Manager/pull/81) - Modal Component Improvements
- GitHub PR [#82](https://github.com/ndewijer/Investment-Portfolio-Manager/pull/82) - UX Improvements - Frontend Cleanup & Mobile Responsive
- GitHub PR [#83](https://github.com/ndewijer/Investment-Portfolio-Manager/pull/83) - Phase 1 Batch Processing
- GitHub PR [#84](https://github.com/ndewijer/Investment-Portfolio-Manager/pull/84) - Phase 2 Eager Loading
- Updated [TESTING.md](./docs/TESTING.md) with testing framework guide

## [1.3.1] - 2024-11-07

### Added
- IBKR integration enable/disable toggle with smart configuration UI
- Bulk transaction processing with multi-select checkboxes
- Eligibility validation for bulk operations
- Common portfolio filtering for bulk allocations
- Allocation presets (equal distribution, distribute remaining)
- Real-time amount display showing currency and share calculations
- Compact transaction details UI
- Mobile UI improvements for IBKR Inbox

### Fixed
- Mobile checkbox sizing issues in IBKR Inbox
- Bulk action buttons now stack vertically on mobile
- Chart styling consistency across Overview and Portfolio Detail pages
- Date format ambiguity (now uses YYYY-MM-DD format)
- Drag-to-zoom date selection accuracy in charts
- Portfolio fund identification bug using stable `portfolio_fund_id`

### Changed
- Bulk actions section responsive layout for mobile devices
- Chart date display format for clarity
- Improved drag-to-zoom accuracy with empirically calibrated padding

## [1.3.0] - 2024-11

### Added
- IBKR Flex Query integration for automated transaction imports
- IBKR Inbox for processing imported transactions
- Individual transaction allocation to portfolios
- Fund matching by ISIN and symbol
- Portfolio eligibility filtering based on fund matching
- Dividend transaction handling from IBKR
- Automated daily imports via cron job
- IBKR configuration management (token, query ID, expiration)
- Transaction status tracking (pending, processed, ignored, error)

### Changed
- Enhanced navigation with IBKR Inbox menu item
- Extended data models for IBKR integration

## [1.2.0] - 2024-11

### Added
- Enhanced portfolio management features
- Improved transaction tracking

## [1.1.6] - 2024-11

### Fixed
- Various bug fixes and improvements

## [1.1.5] - 2024-11

### Fixed
- Performance optimizations

## [1.1.4] - 2024-11

### Fixed
- Bug fixes and stability improvements

## [1.1.3] - 2024-11

### Fixed
- Minor fixes and enhancements

## [1.1.2] - 2024-11

### Added
- Performance indexes for improved query efficiency

## [1.1.1] - 2024-11

### Added
- Realized gain/loss tracking for sold positions
- Automatic calculation of gains when selling shares

### Changed
- Enhanced portfolio performance metrics

## [1.1.0] - 2024-11

### Added
- `exclude_from_overview` flag for portfolios
- Ability to hide specific portfolios from overview page

### Changed
- Portfolio filtering logic in overview

## [1.0.4] - 2024-10

### Fixed
- Bug fixes and improvements

## [1.0.3] - 2024-10

### Fixed
- Stability improvements

## [1.0.2] - 2024-10

### Fixed
- Minor bug fixes

## [1.0.1] - 2024-10

### Fixed
- Initial bug fixes

## [1.0.0] - 2024-10

### Added
- Initial release
- Core portfolio management functionality
- Transaction tracking (buy, sell)
- Dividend management (cash and stock dividends)
- Historical price tracking
- CSV data import
- Portfolio performance visualization
- European number formatting support
- Multi-fund portfolio support

---

## Legend

- **Added**: New features
- **Changed**: Changes to existing functionality
- **Deprecated**: Features that will be removed in future versions
- **Removed**: Removed features
- **Fixed**: Bug fixes
- **Security**: Security fixes

## Links

- [Versioning Guide](./docs/VERSIONING_AND_FEATURES.md) - Version management documentation
- [GitHub Releases](https://github.com/ndewijer/investment-portfolio-manager/releases) - Detailed release notes
