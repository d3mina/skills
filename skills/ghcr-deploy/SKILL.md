---
name: ghcr-deploy
description: >-
  Set up GitHub Container Registry (ghcr.io) Docker image publishing from main,
  optional PR preview images (:pr<number>) triggered manually with a preview
  label, one-time GitHub repository setup guidance, and Linux plus Windows
  docker run commands. Use whenever the user asks to deploy or publish a
  project to GHCR, add a docker-publish workflow, enable PR preview Docker
  images, or write Docker deployment commands for a GHCR-hosted app.
---

# GHCR Deployment and PR Preview Images

Use this skill to set up container image publishing to `ghcr.io` on any project.

The primary path builds and publishes `ghcr.io/<owner>/<image>:latest` from `main` (and version tags `v*`).
The secondary path builds `ghcr.io/<owner>/<image>:pr<number>` when a maintainer manually adds the `preview` label to a PR.

## 1. Inspect the Project First

Check these items before you write a workflow or command:

1. Find the `Dockerfile` and build context (repository root `.` or a subfolder such as `./App` or `./server`).
2. Check if `.dockerignore` exists so build contexts do not upload `.git`, local databases, or build artifacts.
3. Read the `Dockerfile` and any `docker-compose.yml` to find exact container ports, data volumes, non-root user ownership, and required environment variables.
4. Check `git remote -v` to find the target GitHub repository (`upstream` if the repo uses a fork workflow, otherwise `origin`), the default branch (`main` vs `master`), and whether the repository is public or private.
5. Check whether the container image name matches `${{ github.repository }}` or uses a custom name under `ghcr.io/${{ github.repository_owner }}/<name>`. Always lowercase the image name in `docker run` and `docker pull` commands, even if the repository name uses uppercase letters.

## 2. Add the GHCR Publishing Workflow

Start from the reference template in [references/docker-publish.yml](./references/docker-publish.yml) and place it at `.github/workflows/docker-publish.yml`.

### Core Path (`main`, `v*` tags, and manual runs)

- Trigger on `push` to the default branch (`main`), `push` on `tags: ['v*']`, and `workflow_dispatch`.
- Authenticate to `ghcr.io` with `${{ github.actor }}` and `${{ secrets.GITHUB_TOKEN }}` (no PAT required).
- Keep job permissions minimal: `contents: read` and `packages: write`.
- Use Node 24 major action tags: `actions/checkout@v7`, `docker/login-action@v4`, `docker/metadata-action@v6`, and `docker/build-push-action@v7`.
- Set `DOCKER_BUILD_RECORD_UPLOAD: false` on `docker/build-push-action@v7` so builds do not store unused build-record artifacts.
- Set `pull: true` so builds pull fresh base image security patches.
- Let `docker/metadata-action@v6` emit `org.opencontainers.image.source` automatically so GHCR links the package to the repository on the first push.
- If the project needs multi-arch builds (`linux/amd64,linux/arm64`), add `docker/setup-buildx-action@v4` before login and optionally set `provenance: false` to avoid `unknown/unknown` rows on the GHCR package page.

### Secondary Path (PR Preview Images via Manual `preview` Label)

Keep PR preview builds strictly manual and safe for both same-repo PRs and fork PRs:

1. Trigger on `pull_request_target` with `types: [labeled]` only. Never add `opened`, `reopened`, or `synchronize`.
2. Never add automation that attaches the `preview` label to PRs. The maintainer always adds the `preview` label manually to request a preview image.
3. Gate the job on `github.event_name != 'pull_request_target' || github.event.label.name == 'preview'`.
4. Resolve `is_pr`, `pr`, `ref` (`refs/pull/$PR/head`), and `expected_sha` through step `env:` variables. Never interpolate untrusted event expressions directly inside a `run:` script.
5. Support manual rebuilds via `workflow_dispatch` with an optional numeric `pr` input (empty input builds `main`).
6. On `actions/checkout@v7`, set `ref: ${{ steps.target.outputs.ref }}`, `allow-unsafe-pr-checkout: true`, and `persist-credentials: false`.
7. Verify `git rev-parse HEAD == expected_sha` immediately after checkout so a new fork commit stops the build.
8. Gate `:latest`, semver, and SHA tags on `is_pr != 'true'`. Under `pull_request_target` and `workflow_dispatch`, `github.ref` is `refs/heads/main`, so removing that gate overwrites `:latest`.
9. If the workflow uses GitHub Actions build cache (`cache-to: type=gha`), disable `cache-to` when `is_pr == 'true'` so fork PRs do not write to the default-branch cache.
10. Write a `GITHUB_STEP_SUMMARY` with the built commit SHA and the `docker pull` command for PR preview runs.

## 3. Prepare Linux and Windows `docker run` Examples

Always provide ready-to-copy `docker run` commands for **both Linux and Windows** (in `README.md` when appropriate, and in the final reply).

Use the templates and shell rules in [references/docker-run-examples.md](./references/docker-run-examples.md):

- Replace every placeholder with the project's actual image (`ghcr.io/<owner>/<image>:latest`), container name, port mapping, bind mounts, and environment variables.
- Include first run, update to the newest `:latest`, and test a PR preview (`:pr<number>`) plus switch back to `:latest`.
- For Linux (`bash`), use `\` line continuation and `./folder` bind mounts.
- For Windows (`PowerShell`), use backtick `` ` `` line continuation (with no trailing space), `"${PWD}\folder"` bind mounts, and `;` or separate lines so commands work in both Windows PowerShell 5.1 and PowerShell 7+.

## 4. Guide the User Through One-Time GitHub Setup

Do not assume GitHub allows `pull_request_target` or public image pulls by default. Read [references/github-setup.md](./references/github-setup.md) and include only the steps that still apply to the target repository in your final handoff:

1. **Merge to `main` first:** GitHub runs `pull_request_target` workflows from the default branch only after merge.
2. **Allow `pull_request_target` (public repos only, one time per repo):** Since December 2, 2026, GitHub blocks `pull_request_target` by default on public repositories (`startup_failure` with zero jobs). Private repos do not need this step. Give the user the `Settings -> Actions -> Policies` steps (or `gh api` command for repo admins).
3. **Create the `preview` label (one time per repo):** Create the `preview` label in GitHub Labels on first use (never attach it to a PR automatically).
4. **Make the GHCR package Public (new repos only, for anonymous `docker pull`):** New personal-account GHCR packages start Private. You must change visibility in the GitHub UI (`Package settings -> Change visibility -> Public`).

## 5. Verify Before Delivery

Run these local checks before you finish:

1. Validate `.github/workflows/docker-publish.yml` YAML syntax (for example with `uv run --with pyyaml python3 -c "import yaml; yaml.safe_load(open('.github/workflows/docker-publish.yml'))"` or `yq`).
2. Run the target-resolution shell logic locally against all five cases (`push`, `pull_request_target` with `preview`, `workflow_dispatch` empty `pr`, `workflow_dispatch` numeric `pr`, and `workflow_dispatch` invalid non-numeric `pr`).
3. Confirm that the `context:`, ports, volumes, and image tag in the workflow and both Linux and Windows `docker run` commands match the project's `Dockerfile`.
4. State clearly what you verified locally and list the remaining one-time GitHub steps for the user.
