# Claude Code Instructions

## Development Tools

**This project uses Go for the backend and pnpm for Node.js package management.**

### Backend Development
- Backend code is in `backend/` with `go.mod` at `backend/go.mod`
- Run from repo root using Make targets, or `cd backend` for direct Go commands
- Examples:
  ```bash
  make run           # Run backend with version injection
  make test          # Run all tests with race detector
  make test-short    # Run tests skipping slow tests
  make lint          # Run golangci-lint
  make coverage      # Run tests with coverage summary
  make ci-local      # Run full CI pipeline locally
  ```
- Direct Go commands (from `backend/`):
  ```bash
  cd backend
  go test -race ./...
  go build ./cmd/server/main.go
  golangci-lint run --timeout=5m
  ```

### Frontend Development
- Use `pnpm` instead of `npm` for all frontend commands
- Examples:
  ```bash
  cd frontend
  pnpm install
  pnpm run build
  pnpm run test:ci
  pnpm run start
  ```

### Docker
```bash
make docker-build   # Build images
make docker-up      # Start containers
make docker-down    # Stop containers
make docker-logs    # Follow logs
```

## Dependency Updates & Security Patching

Combining open Dependabot PRs and security alerts into one patch release follows
[`docs/DEPENDENCY_UPDATES.md`](docs/DEPENDENCY_UPDATES.md). The short version:
- Merge every Dependabot branch onto one `fix/dependabot-security-*` branch, resolve
  `package.json` by hand, then regenerate `pnpm-lock.yaml` with `pnpm install`. Don't hand-merge the lockfile.
- Go stdlib advisories: bump to the latest patch of the current Go minor in **all three** pins
  (`backend/go.mod`, `backend/Dockerfile`, `.github/workflows/backend-ci.yml`).
- Re-check every `pnpm.overrides` entry with `pnpm why` / `pnpm view`. Stale overrides have
  forced old majors onto packages that require newer ones (jsdom→undici, webpack-dev-server→http-proxy-middleware).
- Major bumps of runtime UI libraries (e.g. apexcharts) need a real-browser check with seeded
  data. E2E runs on an empty DB and never renders a chart.
- Ship as a patch release: bump `backend/VERSION`, `frontend/package.json`, `todo/TODO.md`, `CHANGELOG.md`.
- The Biome pre-commit hook runs `frontend/node_modules/.bin/biome`. Keep it that way; a separately pinned hook version drifts from CI.
- Use `/opt/homebrew/bin/gh` if `gh` isn't on PATH. Never use `--no-verify`.

## Library Documentation

Always use Context7 MCP tools to resolve library IDs and get current library docs when generating code, doing setup/configuration, or referencing library/API documentation.
