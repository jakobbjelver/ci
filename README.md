# ci

Reusable GitHub Actions workflows for the Messer estate and its sites. Nothing here runs on
its own: every file is `workflow_call` only, and each app repo keeps a ten-line caller so the
run still shows up under that repo's Actions tab.

## The two policies

**Architecture is a property of who runs it.**

| Who runs it | Images | Why |
|---|---|---|
| A public app (swipe, paste, transcode) | `linux/amd64,linux/arm64` | other people run it |
| A private app (one household, one M4) | `linux/arm64` | nothing else will ever pull it |

arm64-only builds use the native `ubuntu-24.04-arm` runner: no emulation, and the cheaper
minute. Multi-arch builds cross-compile Go from `$BUILDPLATFORM` with `ARG TARGETARCH` — see
the Dockerfiles in messer-paste and messer-transcode.

**One job, not three.** A job has a one-minute billing floor, so splitting web / test / lint
into separate jobs costs extra billed minutes and buys nothing. The frontend build has to
precede `go vet` anyway (the binary embeds the dist), which is a straight line in one job and
an artifact dance across three.

## Workflows

### `go-app.yml` — the CI gate

```yaml
name: ci

on:
  push:
    branches: [main]
  pull_request:

permissions:
  contents: read

concurrency:
  group: ci-${{ github.ref }}
  cancel-in-progress: true

jobs:
  check:
    uses: jakobbjelver/ci/.github/workflows/go-app.yml@main
    with:
      app: messer-warden
```

Runs, in order, in one job: frontend install → tests → build → `setup-go` → gofmt → vet →
`go test -race` → build → optional golangci-lint → messer-ui static conformance.

| Input | Default | Note |
|---|---|---|
| `app` | — | required, documentation only |
| `runner` | `ubuntu-latest` | |
| `timeout` | `20` | without this a hung job bills 360 minutes |
| `node` | `26` | |
| `web` | `web/app` | empty = no frontend; `web` for a repo laid out that way |
| `npm-test` | `npm test --if-present` | empty skips |
| `npm-build` | `npm run build` | empty skips |
| `go` | `true` | `false` for a frontend-only repo |
| `go-test` | `go test -race ./...` | `make check` where the repo has a gate target |
| `go-build` | `CGO_ENABLED=0 go build ./...` | |
| `lint` | `false` | golangci-lint, in the same job |
| `conformance` | `true` | messer-ui source pass |

### `go-image.yml` — the container

```yaml
jobs:
  publish:
    permissions:
      contents: read
      packages: write
    uses: jakobbjelver/ci/.github/workflows/go-image.yml@main
```

The caller owns the trigger (push / tag / dispatch) and the concurrency group; the callee
owns the build. `platforms` defaults to `linux/arm64`; a public app passes
`linux/amd64,linux/arm64`.

`permissions:` must be declared on the calling job — a called workflow can only narrow the
caller's token, so asking for `packages: write` without granting it is a workflow error.

| Input | Default |
|---|---|
| `image` | empty = the caller's repository |
| `dockerfile` | `Dockerfile` |
| `platforms` | `linux/arm64` |
| `timeout` | `30` |

### `conformance.yml` — the drift canary

```yaml
on:
  schedule: [{ cron: "0 4 * * 1" }]
  workflow_dispatch:

jobs:
  conformance:
    uses: jakobbjelver/ci/.github/workflows/conformance.yml@main
```

Compares installed blocks and marks against the messer-ui registry. Weekly, not per push:
a commit does not change whether a copy has drifted. Stagger the cron per repo so fifteen
canaries do not all start at the same minute.

| Input | Default |
|---|---|
| `node` | `26` |
| `web` | `web/app` |
| `static-pass` | `false` (go-app already ran it) |
| `app` | `.` |

## House rules these workflows encode

- Action versions live here, once: `checkout@v7`, `setup-node@v7`, `setup-go@v7`,
  `golangci-lint-action@v9`, `build-push-action@v7`, `setup-buildx-action@v4`.
- `timeout-minutes` on every job.
- `permissions: contents: read` unless the job publishes or releases.
- `concurrency` with `cancel-in-progress` on anything a follow-up push supersedes.
- `npm ci --no-audit --no-fund`.
- Inputs interpolated into `run:` come from the caller's own workflow file, which is trusted;
  no event payload (titles, bodies, branch names) is ever interpolated.
