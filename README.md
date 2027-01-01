# Shared GitHub Actions and CI/CD

[![Workflow inventory](https://github.com/DoubtfulTurnip/.github/actions/workflows/workflow-sbom.yml/badge.svg?branch=main)](https://github.com/DoubtfulTurnip/.github/actions/workflows/workflow-sbom.yml) [![Source](https://img.shields.io/badge/source-main-blue)](https://github.com/DoubtfulTurnip/.github/tree/main)

Reusable GitHub Actions workflows and Renovate presets for consistent builds, dependency inventories, and security checks across repositories.

**[Workflows](#workflows) · [Quick start](#quick-start) · [Dependency updates](#dependency-updates) · [New repo checklist](#new-repo-checklist) · [Security](#security)**

## Workflows

| Workflow | Purpose |
| --- | --- |
| [trufflehog-scan.yml](.github/workflows/trufflehog-scan.yml) | TruffleHog secret scan; fails on verified secrets by default. |
| [dependency-track-sbom.yml](.github/workflows/dependency-track-sbom.yml) | Generates and validates a CycloneDX SBOM, uploads it to Dependency-Track and checks processing. |
| [reachability.yml](.github/workflows/reachability.yml) | Reachability and exposure evidence for dependency findings. |
| [code-scan.yml](.github/workflows/code-scan.yml) | Advisory code scan with Opengrep (default) or Semgrep, both running Semgrep-format rules. The Opengrep binary is checked with Cosign before use. Findings do not fail the job, but scanner failures do by default. |
| [docker-build-ghcr.yml](.github/workflows/docker-build-ghcr.yml) | Build a container image for GHCR; pull requests build without publishing. |
| [workflow-sbom.yml](.github/workflows/workflow-sbom.yml) | Inventory of the actions in this repository; not a reusable caller workflow. |

Ready-made caller templates are in [templates/callers](templates/callers/). Each workflow declares supported inputs and required permissions in its YAML.

## Quick start

Call a reusable workflow from a file under the caller repository's `.github/workflows/`. Both public and private callers can reference this public repository. Pin references to a **reviewed full commit SHA on main**, not a mutable branch.

### Secret scanning

```yaml
name: Secret scan
on:
  push:
    branches: [main]
  pull_request:
jobs:
  trufflehog:
    uses: DoubtfulTurnip/.github/.github/workflows/trufflehog-scan.yml@REVIEWED_COMMIT_SHA # main
    permissions:
      contents: read
```

Replace `REVIEWED_COMMIT_SHA` before saving. TruffleHog scans verified secrets by default; a leaked credential remains a risk even if removed from a later commit. Revoke or rotate it.

### Container builds

```yaml
name: Build and publish
on:
  push:
    branches: [main]
    tags: ["v*.*.*"]
  pull_request:
    branches: [main]
jobs:
  build:
    uses: DoubtfulTurnip/.github/.github/workflows/docker-build-ghcr.yml@REVIEWED_COMMIT_SHA # main
    permissions:
      contents: read
      packages: write
```

The caller controls when the build runs. Pull requests are build-only; other invoked events publish to GHCR. Tags include branch, semver and short SHA as applicable, with a mutable `latest` tag for the default branch. For multi-image repositories, call once per image and set `context`, `dockerfile` and `image-suffix`. Optional inputs support build platforms, PR platforms, timeout and disk space recovery.

### Dependency inventory

```yaml
name: Dependency-Track SBOM
on:
  push:
    branches: [main]
jobs:
  sbom:
    uses: DoubtfulTurnip/.github/.github/workflows/dependency-track-sbom.yml@REVIEWED_COMMIT_SHA # main
    with:
      dependency-track-url: https://dependency-track.example.invalid
    secrets:
      dependencytrack-api-key: ${{ secrets.DEPENDENCYTRACK_API_KEY }}
```

The runner follows the calling repository's visibility. Public repositories run on GitHub-hosted runners: the SBOM is generated, validated and saved as the `cyclonedx-sbom` artifact (seven days) for an importer to load into Dependency-Track, and no API key is needed. Private repositories run on a trusted runner with the `self-hosted` and `dependency-track` labels and upload directly to your Dependency-Track API base URL with a key scoped to `BOM_UPLOAD`. Pull requests generate and validate only. The reachability workflow follows the same runner rule. Do not execute untrusted public PR code on self-hosted runners.

## Dependency updates

The shared Renovate preset can be used in a caller's `renovate.json`:

```json
{ "extends": ["github>DoubtfulTurnip/.github:renovate-config"] }
```

The preset groups non-major dependencies, limits routine PRs and uses a release-age gate (three days for non-major updates, fourteen days for majors; pins skip the gate). Updates to the reusable workflow pins are separately grouped and skip the age gate. The opt-in [CI cost controls](renovate-ci-cost.json) reduce unnecessary rebases and batch routine GitHub Actions updates, while allowing vulnerability alerts outside the normal schedule. Caller-specific settings and branch protection still apply.

## New repo checklist

1. Select relevant [caller templates](templates/callers/) and pin the reusable workflows.
2. Configure required checks, minimum permissions and any required caller secrets. Include the build workflow only for container projects.
3. If using Dependency-Track, configure a trusted runner and API access without exposing private infrastructure.
4. Extend the shared Renovate preset and choose cost controls where appropriate.
5. Verify checks and outputs before enabling automated merges.

## Security

Workflow revisions are source-based, not application releases; use full commit SHA pins that remain reachable from the default branch. Keep credentials out of workflow files and public issues. GitHub-hosted jobs use temporary runner environments; self-hosted jobs require explicit trust boundaries. The container workflow uses the caller's `GITHUB_TOKEN` for package publishing.

See [GitHub reusable workflows](https://docs.github.com/en/actions/using-workflows/reusing-workflows) and [Renovate documentation](https://docs.renovatebot.com/) for configuration details.

## Licence

The repository's original workflows, configuration, templates and documentation are licensed under the [MIT License](LICENSE). Referenced third-party actions, tools and dependencies retain their own licences.

## Maintainer note

I build and maintain this primarily for my own use, with substantial help from AI. I share it in the hope it may be useful to others; feedback is welcome.
