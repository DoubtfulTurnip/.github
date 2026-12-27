# .github

Shared, reusable GitHub Actions workflows for DoubtfulTurnip repos. This is a
public repo so any repo, public or private, can call these workflows with no
extra access configuration. The workflows themselves hold no secrets, callers
provide their own via `secrets:`.

## Workflows

| Workflow | Purpose |
|---|---|
| `trufflehog-scan.yml` | TruffleHog secret scan, verified secrets only. Fails on a live secret. |
| `dependency-track-sbom.yml` | CycloneDX SBOM with cdxgen, uploaded to Dependency-Track. |
| `reachability.yml` | Reachability and exposure evidence for dependency findings. |
| `code-scan.yml` | Semgrep code scan, advisory only. Fails only if the scanner breaks. |
| `docker-build-ghcr.yml` | Build an image and push it to GHCR. |
| `workflow-sbom.yml` | Inventory of the actions this repository uses. Runs here only. |

Every job has a timeout, read-only default permissions and no persisted
checkout credentials. Ready-made caller files are in `templates/callers/`.

### Pin by commit, not by branch

Callers reference these workflows by full commit SHA with a `# main`
comment, for example
`uses: DoubtfulTurnip/.github/.github/workflows/trufflehog-scan.yml@<sha> # main`.
Renovate keeps the SHA current through the `shared workflows` rule in the
preset, which merges as soon as the caller's checks pass. A SHA must be a
commit on `main`: GitHub will not start a reusable workflow from a commit
that is no longer on any branch, and the run fails at startup with no jobs.
The `@main` examples below are for reading only.

### docker-build-ghcr.yml

Builds a Docker image and pushes it to GHCR (`ghcr.io/<owner>/<repo>`) on
pushes to the default branch and version tags. Skips the push on pull
requests (build-only, to catch breakages before merge). Tags follow:
`latest` (default branch only), branch name, PR number, semver, short SHA.

Usage in a caller repo, e.g. `.github/workflows/build.yml`:

```yaml
name: Build and push

on:
  push:
    branches: [main]
    tags: ["v*.*.*"]
  pull_request:
    branches: [main]

jobs:
  build:
    uses: DoubtfulTurnip/.github/.github/workflows/docker-build-ghcr.yml@main
    permissions:
      contents: read
      packages: write
```

For a multi-image repo (e.g. backend + frontend), call it once per image with
`image-suffix` and `context`/`dockerfile`:

```yaml
jobs:
  build-backend:
    uses: DoubtfulTurnip/.github/.github/workflows/docker-build-ghcr.yml@main
    with:
      context: ./backend
      dockerfile: ./backend/Dockerfile
      image-suffix: "-backend"
    permissions:
      contents: read
      packages: write

  build-frontend:
    uses: DoubtfulTurnip/.github/.github/workflows/docker-build-ghcr.yml@main
    with:
      context: ./frontend
      dockerfile: ./frontend/Dockerfile
      image-suffix: "-frontend"
    permissions:
      contents: read
      packages: write
```

### dependency-track-sbom.yml

Generates a CycloneDX SBOM with `cdxgen` and uploads it to the self-hosted
Dependency-Track instance. Runs on the `[self-hosted, dependency-track]`
runner, so the calling repo needs its own runner registered on Docker01
(see `docker-compose.runners.yml` there, one `github-runner-<repo>` service
per repo, all labelled `dependency-track`). Dependency-Track's own Trivy
analyzer (configured separately in DT's admin panel, talking to the
`trivy-server` container) handles vulnerability scanning against every SBOM
uploaded this way, so no separate Trivy step is needed in CI.

Usage:

```yaml
name: Dependency-Track SBOM

on:
  push:
    branches: [main]

jobs:
  sbom:
    uses: DoubtfulTurnip/.github/.github/workflows/dependency-track-sbom.yml@main
    secrets:
      dependencytrack-api-key: ${{ secrets.DEPENDENCYTRACK_API_KEY }}
```

The caller repo needs a `DEPENDENCYTRACK_API_KEY` repo secret with
`BOM_UPLOAD` permission in Dependency-Track.

### trufflehog-scan.yml

Scans with
[TruffleHog OSS](https://github.com/trufflesecurity/trufflehog) and fails the run if it finds a **verified** (live,
checked-against-the-provider) secret. `--only-verified` is deliberate — it
keeps the signal high and avoids failing builds on high-entropy strings that
aren't actually live credentials. Note: even if a later commit removes the
secret, it's still reachable in git history and this will keep failing until
the credential itself is rotated/revoked, not just deleted from the file.

Usage:

```yaml
name: Secret scan

on:
  push:
    branches: [main]
  pull_request:

jobs:
  trufflehog:
    uses: DoubtfulTurnip/.github/.github/workflows/trufflehog-scan.yml@main
    permissions:
      contents: read
```

No secrets or repo settings required — this one just works out of the box.

## Dependency updates

Renovate (Mend hosted) manages updates in every active repo. Repos extend the
shared preset:

```json
{ "extends": ["github>DoubtfulTurnip/.github:renovate-config"] }
```

Patch and minor updates merge after 3 days when checks pass, majors after 14
days, pins straight away. Updates to the shared workflow pins skip the age
gate, run at any time and merge once checks pass, even in repos that set
`"automerge": false`.

## New repo checklist

1. Create the repo, add a `Dockerfile` if it builds a container.
2. Copy the two `uses:` blocks above into `.github/workflows/`.
3. Add a `DEPENDENCYTRACK_API_KEY` secret (same value works across repos,
   it's scoped to BOM_UPLOAD only).
4. Add a `github-runner-<repo>` service to `docker-compose.runners.yml` on
   Docker01, following the existing pattern, then
   `docker compose -f docker-compose.yml -f docker-compose.runners.yml up -d
   github-runner-<repo>`. Always pass both `-f` flags for this project, a
   single-file invocation will cause Compose to see it as a different
   project state and can recreate unrelated containers.
5. Add a `renovate.json` that extends the shared preset, and require the
   build check on public repos.

## Design choices

- **Public repo**: any caller can use these workflows with zero extra
  Actions access configuration, and there's nothing sensitive in workflow
  logic itself.
- **Trivy runs inside Dependency-Track, not CI**: scanning centrally against
  the SBOM avoids re-running Trivy per repo, keeps GitHub-hosted runner disk
  usage down, and gives one dashboard (DT's Vulnerability Audit view) instead
  of scattered per-repo results.
- **GHCR only, GITHUB_TOKEN auth**: no registry secrets to manage, scoped
  automatically to the calling repo's packages.
