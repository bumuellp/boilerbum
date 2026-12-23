# boilerbum

[![CI](https://github.com/bumuellp/boilerbum/actions/workflows/ci.yml/badge.svg)](https://github.com/bumuellp/boilerbum/actions/workflows/ci.yml)
[![Renovate](https://img.shields.io/badge/renovate-enabled-brightgreen.svg)](https://github.com/bumuellp/.github)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

Opinionated starter template for new repositories under `@bumuellp`, featuring centralized Renovate updates, containerized quality gates, single-source reusable CI, and automated template synchronization.

---

## 🚀 Features

- **Single-Source CI**: Invokes the centralized reusable workflow from [`bumuellp/lights-camera-bum-action`](https://github.com/bumuellp/lights-camera-bum-action) pinned by immutable commit SHA.
- **Centralized Renovate**: Extends presets from [`bumuellp/.github:renovate-config`](https://github.com/bumuellp/.github) for vulnerability alerts, cooldown schedules, and grouped updates.
- **Pre-Commit Quality Gates**: Validates formatting, commits, secrets, and security via [`bumuellp/cabumtain-hook`](https://github.com/bumuellp/cabumtain-hook), TruffleHog, and Prettier.
- **Trivy Security Scanning**: Preconfigured [`trivy.yaml`](trivy.yaml) for vulnerability, secret, misconfiguration, and license scans.
- **Renovate-style Template Sync**: Downstream repositories get one self-updating PR per template release. Local changes and Renovate-owned version pins are kept, and only safe updates auto-merge (see [Template sync](#-template-sync)).
- **Environment Consistency**: Normalized line endings (`.gitattributes`) and formatting standards (`.editorconfig`).

---

## 🛠 Usage

### 1. Create a repository from this template

Using the GitHub CLI:

```bash
gh repo create my-new-repo --template bumuellp/boilerbum --public --clone
```

Or click the **Use this template** button on GitHub.

### 2. Configure code owners

Create or update `.github/CODEOWNERS` with your GitHub handle so Renovate automatically assigns and requests reviews on dependency PRs:

```bash
echo "* @<your-github-handle>" > .github/CODEOWNERS
```

### 3. Set up local pre-commit hooks

```bash
pre-commit install --hook-type pre-commit --hook-type commit-msg
```

### 4. Set up template sync

Add a `PAT_TEMPLATE_SYNC` secret (a fine-grained PAT with contents, pull requests and **workflows** write access). Or use a GitHub App with those permissions instead: set the repository variable `TEMPLATE_SYNC_APP_CLIENT_ID` and the secret `TEMPLATE_SYNC_APP_PRIVATE_KEY`, and the sync creates a short-lived token for each run. `GITHUB_TOKEN` cannot change workflow files, and PRs it opens don't trigger CI. Turn on **Allow auto-merge** and require your CI check, so safe sync PRs wait for CI before merging.

---

## 🔄 Template sync

Children get one self-updating PR per boilerbum release from the reusable [`template-sync`](https://github.com/bumuellp/lights-camera-bum-action/tree/main/template-sync) workflow. It runs Mondays at 03:00 UTC (with Renovate), right after each release, or on demand.

- Applies only the template's changes since the version recorded in `.templatesync-version` (3-way), so local edits survive and only real overlaps conflict.
- Keeps each repository's own version pins; Renovate owns those. A release that only moves pins opens no PR.
- `sync:auto` PRs (nothing local touched, no conflicts, small removals) auto-merge once CI is green. Everything else is labeled `sync:needs-review`, with the reasons in the PR body.
- Close a sync PR without merging to skip that version. Opt out of auto-merge with the repository variable `TEMPLATE_SYNC_AUTOMERGE=false`.
- [`.templatesyncignore`](.templatesyncignore): git pathspecs from the repository root. The template's list always applies; add lines to ignore more, or `!<line>` to receive a file the template ignores.

**Releases**: [`template-release.yml`](.github/workflows/template-release.yml) runs on every push to `main`. It tags a release from Conventional Commits (`feat:` minor, `fix:`/`chore:` patch, `!` major) only if a commit since the last release changes a file children receive (not in `.templatesyncignore`). Renovate and `docs:` commits don't count, because children keep their own pins. It then starts the sync in all children. To release anyway, run it by hand with a release level; that releases whenever there are commits since the last release.

Details, local preview and the optional sync dashboard: [lights-camera-bum-action/template-sync](https://github.com/bumuellp/lights-camera-bum-action/blob/main/template-sync/README.md).
