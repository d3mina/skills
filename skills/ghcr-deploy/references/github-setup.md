# One-Time GitHub Repository Setup

A workflow file or a fork PR cannot change these GitHub settings. Guide the repository owner through the steps below that apply to their repository.

## 1. Merge the Workflow to `main` First

GitHub runs `pull_request_target` workflows from the repository's default branch (`main`).
Merge the commit or PR that adds `.github/workflows/docker-publish.yml` to `main` before you test the `preview` label on a PR.

The first push to `main` also triggers the initial build and creates the GHCR package.

## 2. Allow `pull_request_target` on Public Repositories

Since December 2, 2026, GitHub blocks `pull_request_target` by default on **public** repositories.
A blocked run fails immediately with `startup_failure` and zero jobs.
Private repositories do not have this block and skip this step.

A repository admin must enable this one time per public repository (or one time at the Organization level if the repository belongs to a GitHub Organization).

### Option A: GitHub Web UI

1. Open the repository on GitHub and go to **Settings**.
2. In the left sidebar, open **Actions** -> **Policies**.
3. Create a new policy and set its status to **Active** (for example, name it `Allow docker-publish preview builds`).
4. Under **Target workflows** (workflow path conditions), target `.github/workflows/docker-publish.yml`.
5. Under **Event rules**, allow all events that the workflow uses:
   - `push`
   - `pull_request_target`
   - `workflow_dispatch`
6. Save the policy.

> **Important:** Event rules act as an allowlist for the targeted workflow. Always include `push` and `workflow_dispatch` together with `pull_request_target`, or pushes to `main` will fail.

### Option B: `gh api` (Repository Admin Only)

Check existing policies first:

```bash
gh api repos/<OWNER>/<REPO>/actions/policies
```

If no policy covers `.github/workflows/docker-publish.yml`, create one:

```bash
gh api --method POST repos/<OWNER>/<REPO>/actions/policies \
  --input - <<'EOF'
{
  "name": "Allow docker-publish preview builds",
  "enforcement": "active",
  "conditions": {
    "workflow_path": {
      "include": [".github/workflows/docker-publish.yml"],
      "exclude": []
    }
  },
  "rules": [
    {
      "type": "restrict_action_events",
      "parameters": {
        "allowed_events": [
          "push",
          "pull_request_target",
          "workflow_dispatch"
        ]
      }
    }
  ]
}
EOF
```

This command requires repository Administration (`write`) permission. GitHub returns `404` if a fork contributor without admin access runs it.

## 3. Create the `preview` Label Definition

Create the `preview` label one time in the repository so you can attach it manually to any PR:

- **GitHub Web UI:** Go to **Pull requests** -> **Labels** -> **New label** -> Name: `preview`, Description: `Build ghcr.io preview image (:pr<number>) from this PR`.
- **GitHub CLI (if you have write access):**
  ```bash
  gh label create preview \
    --repo <OWNER>/<REPO> \
    --color 341f4b \
    --description "Build ghcr.io preview image (:pr<number>) from this PR"
  ```

Do not attach `preview` to PRs automatically. To build a PR preview, add the `preview` label manually on GitHub. To rebuild after new commits land on that PR, remove and re-add the `preview` label, or run **Build and Push Docker Image** manually in the Actions tab with the PR number in the `pr` input.

## 4. Make a New GHCR Package Public (Optional)

On a personal GitHub account, a newly created GHCR package starts as **Private** even when the repository is public.
`docker/metadata-action` sets `org.opencontainers.image.source`, which links the package to the repository on the first push.

If your hosts pull images without `docker login ghcr.io`, switch the package to Public one time after the first successful workflow run:

1. Open your GitHub profile (or repository sidebar under **Packages**) and click the container package.
2. Click **Package settings** in the right sidebar.
3. Scroll to **Danger Zone**, click **Change visibility**, and select **Public**.

GitHub provides no REST API endpoint to change GHCR package visibility. To keep the package private, run `docker login ghcr.io` on each host with a Personal Access Token that has `read:packages` scope.
