# Dependency & Security Patching Procedure

How to roll the open Dependabot PRs and Dependabot/govulncheck security findings into a
single, tested patch release. This is the procedure used for v2.0.2, v2.0.3 and v2.0.5.

Dependabot (`.github/dependabot.yml`) opens **monthly** PRs: one grouped PR per ecosystem for
minor/patch bumps (`go-packages`, `javascript-packages`), separate PRs for each major bump, and
one PR per GitHub Action. Rather than merging them one by one, combine them on one branch,
fix whatever they break, close every open security alert, and ship it as a patch release.

> All `gh` commands below assume `gh` is on your `PATH` (on macOS/Homebrew: `/opt/homebrew/bin/gh`).

---

## 1. Inventory

```bash
# Open PRs (Dependabot + anything else)
gh pr list

# Which open PRs fail CI, and why
gh pr checks <number>
gh run view <run-id> --log-failed

# Open Dependabot security alerts: severity, package, patched version
gh api 'repos/{owner}/{repo}/dependabot/alerts?state=open&per_page=100' \
  --jq '.[] | [.number, .security_advisory.severity, .dependency.package.name,
               .dependency.manifest_path,
               (.security_vulnerability.first_patched_version.identifier // "none"),
               .security_advisory.ghsa_id] | @tsv'

# Local equivalents (these are the source of truth once you start changing things)
cd frontend && pnpm audit
cd backend  && go run golang.org/x/vuln/cmd/govulncheck@latest ./...
```

Notes:
- Code scanning and secret scanning are not enabled on this repo, so Dependabot alerts plus
  `govulncheck` (the CI **Security Scan** job) are the complete set of findings.
- A **Security Scan** failure on a Go PR almost always means a Go **standard-library** advisory,
  so the fix is a toolchain bump, not a module bump (see step 3).
- Leave PRs that are not dependency updates (for example old contributor PRs) out of the
  combined branch.

## 2. Combine the PRs on one branch

```bash
git fetch origin
git checkout -b fix/dependabot-security-<n> origin/main

# Merge each Dependabot branch. Keeping the merge commits means GitHub closes the
# Dependabot PRs automatically once this branch lands on main.
git merge --no-edit origin/dependabot/go_modules/backend/<branch>
git merge --no-edit origin/dependabot/npm_and_yarn/frontend/<branch>
...
```

`frontend/pnpm-lock.yaml` **will** conflict once more than one npm PR is merged. Don't
hand-merge it:

1. Resolve `frontend/package.json` by hand, taking the higher version of each package.
2. Take any side of the lockfile (`git checkout --ours frontend/pnpm-lock.yaml`).
3. Commit the merge and continue with the next branch.
4. After all merges, regenerate the lockfile once with `cd frontend && pnpm install`.

The pre-commit hooks run on merge commits too. `check json` / `check for merge conflicts` will
reject a `package.json` that still has conflict markers in it. That's intended, so don't bypass
it with `--no-verify`.

## 3. Go toolchain (stdlib advisories)

Bump to the **latest patch of the current minor** (e.g. 1.26.x → newest 1.26.y). Moving to a
new minor (1.27) is a separate decision. Check the current releases with:

```bash
curl -s 'https://go.dev/dl/?mode=json' | python3 -c "import json,sys;print([r['version'] for r in json.load(sys.stdin)])"
```

The version is pinned in **three places**, and all three must match:

| File | What |
|------|------|
| `backend/go.mod` | `go 1.26.x` directive |
| `backend/Dockerfile` | `FROM golang:1.26.x-alpine AS builder` |
| `.github/workflows/backend-ci.yml` | every `go-version:` (3 jobs) |

```bash
sed -i '' 's/1\.26\.OLD/1.26.NEW/g' backend/go.mod backend/Dockerfile .github/workflows/backend-ci.yml
cd backend && go mod tidy
```

Run `govulncheck` **on the pinned toolchain**. If your local Go is newer, a plain run scans
your local stdlib and can report "No vulnerabilities found" even when the pinned version is
still vulnerable:

```bash
make govulncheck   # pins GOTOOLCHAIN to the go.mod version automatically
# or by hand:
cd backend && GOTOOLCHAIN=go1.26.NEW go run golang.org/x/vuln/cmd/govulncheck@latest ./...
```

## 4. Frontend transitive advisories (pnpm overrides)

After `pnpm install`, run `pnpm audit`. Anything still flagged is usually a transitive
dependency. Fix those with `pnpm.overrides` in `frontend/package.json`:

```json
"pnpm": {
  "overrides": {
    "some-transitive-pkg": "^<first patched version>"
  }
}
```

Prefer bumping a **direct** dependency when that's possible (e.g. `vitest` itself rather than
overriding `@vitest/mocker`). Stay within the current major unless you deliberately want the
major upgrade.

### Overrides go stale, so audit them every time

Every override pins **every** copy of a package to the given range, including copies required by
a parent that has since moved to a new major. This has bitten us twice:

- `undici: ^7.x` forced undici 7 onto jsdom 30, which requires undici `^8`.
- `http-proxy-middleware: ^2.x` forced hpm 2 onto webpack-dev-server 6, which requires hpm
  `^4`. hpm 2 ignores the path filter that wds 6 passes, so **every** dev-server request,
  including SPA routes like `/portfolio/<id>`, was proxied to the backend and returned
  `404 page not found` from Go. Unit tests, the build and `pnpm audit` all still passed.

For each existing override, compare what the parents actually ask for with what you're forcing:

```bash
cd frontend
pnpm why <pkg>                                     # who pulls it in, and which version resolved
pnpm view <parent>@<version> dependencies.<pkg>    # the range the parent actually wants
```

Drop an override once every parent requires a patched range by itself. Raise an override's
floor to the latest advisory's patched version so the lockfile can't regress.

## 5. Fix what the bumps break

Typical breakages and where they surface:

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| `Frontend Test` CI job fails but tests pass | `pnpm run check` (Biome) after a Biome minor bump adds new recommended rules | Fix the code; don't disable the rule just to get green |
| Biome warns the config schema doesn't match the CLI | Biome upgraded | `cd frontend && pnpm exec biome migrate --write`. **Review the diff**: the migration added `"root": false` to our root `biome.json`, which is wrong and must be removed |
| Pre-commit `biome check` rejects config keys that the CLI accepts | A separately pinned hook Biome lagging behind `frontend/package.json` | Fixed in 2.0.5: the hook now runs `frontend/node_modules/.bin/biome`. Don't reintroduce a pinned `biomejs/pre-commit` rev |
| `Security Scan` fails | Go stdlib advisory | Step 3 |
| Deep links 404 under `pnpm start` | Stale proxy override | Step 4 |
| Playwright can't find a browser | `@playwright/test` bump | `pnpm exec playwright install chromium` |

## 6. Test

```bash
make ci-local                 # backend lint + race tests + coverage threshold + govulncheck
cd frontend
pnpm run test:ci              # vitest + coverage
pnpm run check                # biome (what CI runs)
pnpm run build                # production webpack build
pnpm audit                    # expect: No known vulnerabilities found
```

The frontend pre-commit hook also runs the Docker integration + Playwright E2E suite. It uses
port 80, so stop any other local container bound to port 80 first.

### Major bumps of runtime UI libraries need a real-browser check

The E2E suite runs against an **empty database**, so it never renders a chart, and unit tests
mock ApexCharts. For a major bump of `apexcharts`, `react`, `react-router-dom` and similar
libraries, check the running app:

1. Start the backend on a throwaway database:
   `DB_PATH=/tmp/ipm-check/test.db ./server` (built from `backend/cmd/server`).
2. Seed it through the API: `POST /api/portfolio/`, `POST /api/fund/`,
   `POST /api/portfolio/funds`, ~60 × `POST /api/developer/fund-price`, `POST /api/transaction/`.
3. Run `cd frontend && pnpm start` and open `/`, `/portfolio/<id>` and `/fund/<id>`.
   Confirm that each chart draws its lines (`.apexcharts-series path.apexcharts-line`) and that
   the console shows no errors. A short headless Playwright script works well for this.
4. Stop the servers and delete the temp DB.

Also check the library's migration notes for anything the app uses. For ApexCharts 8, the
default `import ApexCharts from 'apexcharts'` still includes line charts, toolbar, legend,
annotations and tooltip; only waterfall, streamgraph, dumbbell and drilldown moved to opt-in
imports.

## 7. Release

Ship it as a patch release in the same PR (v2.0.3 and v2.0.5 were done this way). Bump these
together:

- `backend/VERSION`
- `frontend/package.json` → `"version"`
- `todo/TODO.md` → `**Last Updated**` and `**Current Version**` at the bottom
- `CHANGELOG.md` → new `## [X.Y.Z] - YYYY-MM-DD` section with **Security** / **Fixed** /
  **Changed** / **Dependency Updates**, listing GHSA / GO IDs and the superseded PR numbers

Then open the PR, list the superseded Dependabot PRs in the description, and let CI run. GitHub
closes the Dependabot PRs once the merge commits reach `main`. Close any that remain open by hand.

---

**Last Updated**: 2026-12-08 (Version 2.0.5)
**Maintained By**: @ndewijer
