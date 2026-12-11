# Shared workflows

Reusable workflows for GhentCDH repositories. Reference them by tag (`@v1` follows the latest 1.x release).

| Workflow            | Publishes to      | Secrets                                 |
| ------------------- | ----------------- | --------------------------------------- |
| `ghcr-publish.yaml` | `ghcr.io/<image>` | none (uses the caller's `GITHUB_TOKEN`) |

Every published image gets:

- **SLSA provenance** (`mode=max`): the exact base image and digest, the Dockerfile, and the commit. Read it with `docker buildx imagetools inspect <image> --format '{{json .Provenance}}'`.
- **An SPDX SBOM** attestation: `docker buildx imagetools inspect <image> --format '{{json .SBOM}}'`.
- **A Grype report** in the job summary: the vulnerabilities that have a fix, one row per CVE, highest risk first, with a mark for known exploited ones. It never fails the build. Grype, not Trivy, because it also sees runtimes that the base image compiles from source (PHP, Python, Node in the official images).
- **The label `org.ghentcdh.image.workflow`** with the calling workflow, so Auto can show the rebuild command for an image.
- **A build revision tag** `X.Y.Z-rN` for release builds, see [Build revisions](#build-revisions).

The provenance contains the build arguments, so never pass secrets as `build-args`.

## Usage

```yaml
on:
  push:
    tags: ["v*"]
  schedule:
    - cron: "0 4 * * 1" # optional: weekly rebuild of the latest release

jobs:
  publish:
    permissions:
      contents: read
      packages: write # a called workflow cannot raise its own permissions
    uses: GhentCDH/.github/.github/workflows/ghcr-publish.yaml@v1
    with:
      image: ghentcdh/my-app
```

Packages published from a private repository are private. To pull them, a server needs `docker login ghcr.io` with a classic personal access token with the `read:packages` scope (GHCR does not accept fine-grained tokens).

There is no build cache: every build starts from scratch. Rebuilds then always install current OS packages, and no cache artifacts show up next to the image.

## Inputs

| Input        | Default                |                                                              |
| ------------ | ---------------------- | ------------------------------------------------------------ |
| `image`      | (required)             | Image name without registry, lowercase                       |
| `context`    | `.`                    | Build context                                                |
| `file`       | `<context>/Dockerfile` | Dockerfile path                                              |
| `target`     |                        | Multi-stage build target                                     |
| `build-args` |                        | `NAME=value`, one per line                                   |
| `platforms`  | `linux/amd64`          | e.g. `linux/amd64,linux/arm64`                               |
| `push`       | `true`                 | `false` = build only                                         |
| `tags`       | branch, pr, semver     | `docker/metadata-action` tag rules                           |
| `flavor`     | `latest=auto`          | `docker/metadata-action` flavor                              |
| `rebuild`    | `false`                | Rebuild the latest release (always on for `schedule` events) |

Outputs: `tags`, `digest`.

## Resulting tags

| Trigger                      | Tags                                                                    |
| ---------------------------- | ----------------------------------------------------------------------- |
| tag `v1.2.3`                 | `1.2.3-r1`, `1.2.3`, `1.2`, `1`, `latest`                               |
| tag `v1.2.3-rc.1`            | `1.2.3-rc.1` (no `latest`, no revision)                                 |
| branch push                  | `<branch>`                                                              |
| pull request                 | `pr-<number>`                                                           |
| schedule, or `rebuild: true` | the latest release again: `1.2.3-r<N+1>`, `1.2.3`, `1.2`, `1`, `latest` |

Build check on PRs without publishing: `push: ${{ github.event_name != 'pull_request' }}`.

## Claude Code

This repository is also a Claude Code plugin marketplace (`ghentcdh`). Its
`workflows` plugin (`agent/plugin/`) has a `docker-publish` skill, so Claude
Code uses these shared workflows when someone asks it for a build or publish
workflow. It is enabled for the whole organization through the Claude Code
managed settings in the claude.ai admin console:

```json
"extraKnownMarketplaces": {
  "ghentcdh": { "autoUpdate": true, "source": { "source": "github", "repo": "GhentCDH/.github" } }
},
"enabledPlugins": { "workflows@ghentcdh": true }
```

The plugin also has a `hetzner-dns` skill to create, change or delete DNS
records in GhentCDH's Hetzner DNS zones (ghentcdh.be and the project domains).
It needs the `HETZNER_DOMAIN_GHENTCDH_API_TOKEN` environment variable; the
token is in Vault (https://vault.ghentcdh.ugent.be).

Manual install: `/plugin marketplace add GhentCDH/.github`, then
`/plugin install workflows@ghentcdh`.

When you change a workflow's inputs or behaviour, update
`agent/plugin/skills/docker-publish/SKILL.md` too, and run the evals:

```sh
claude plugin eval agent/plugin --scaffold --allow-tools Write Bash
```

## Build revisions

A rebuild changes the image but not the code, so it keeps the version `X.Y.Z` and only increments a build revision, like the `pkgrel` of a pacman package or the `-rN` of an Alpine package.

- The first build of `v1.2.3` is `1.2.3-r1`. Each rebuild pushes `1.2.3-r2`, `1.2.3-r3`, and so on.
- `-rN` tags never move, so you can pin or roll back to one exact build. `1.2.3`, `1.2`, `1` and `latest` always follow the newest build.
- N comes from the tags already in the registry. Git only holds the `vX.Y.Z` tags.
- SemVer writes a build as `1.2.3+2`, but Docker tags cannot contain `+`. The image label `org.opencontainers.image.version` holds the SemVer form.
- Release builds and rebuilds of the same image run one at a time, so two runs never get the same N.
- A `flavor` with a `prefix` or `suffix` also applies to the revision tag on a release build, but not on a rebuild (rebuilds ignore `flavor`). Do not combine the two.

## Scheduled rebuilds

A release image gets old even when its code does not change: the base image and the OS packages get security fixes after the build. A `schedule` trigger rebuilds the latest release tag `vX.Y.Z` from scratch with a fresh base image, so `RUN apt-get install` gets the current packages, and pushes it as the next build revision. The code is the same; the digest is new.

- Pre-release tags (`v1.2.3-rc.1`) are never rebuilt.
- Custom `tags` and `flavor` inputs are ignored in rebuild mode.
- Servers get the rebuilt image on their next pull of the tag.
- GitHub disables scheduled workflows in public repositories after 60 days without activity.

App dependencies (lockfiles like `uv.lock`, `composer.lock`, `package-lock.json`) do not change in a rebuild. Update those in the repository and release.

### Rebuild on request

Add a `workflow_dispatch` trigger with a `rebuild` input. The shared workflow picks it up by itself, so no `with:` change is needed:

```yaml
on:
  push:
    tags: ["v*"]
  workflow_dispatch:
    inputs:
      rebuild:
        description: Rebuild the latest release with fresh base image and packages
        type: boolean
        default: false
```

Run it from the Actions tab, or with `gh workflow run <file> -R GhentCDH/<repo> -f rebuild=true`. Auto shows this command, with the right file and repository, on the page of each image built with this workflow (it reads them from the `org.ghentcdh.image.workflow` label).
