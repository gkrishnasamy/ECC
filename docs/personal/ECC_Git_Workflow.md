# ECC — Git setup and workflow guide

## 1. Repository architecture

| Remote / branch | Purpose |
|---|---|
| `upstream/main` | Original project: https://github.com/affaan-m/ECC |
| `origin/main` | Clean upstream copy in https://github.com/gkrishnasamy/ECC |
| `origin/custom/main` | Remote branch containing personal customizations |
| Local `main` | Tracks `origin/main`; never develop here |
| Local `custom/main` | Tracks `origin/custom/main`; everyday development |

```text
Original ECC (upstream/main)
          | fetch + fast-forward
          v
Your fork (main)
          | merge into custom/main
          v
Your custom branch (origin/custom/main)
          ^ push / pull
          |
Local custom/main
```

On November 27, 2026, all three remote branches were verified at commit `4adeee67`. Local branch tracking was also confirmed. Your fork is public and the upstream project is MIT-licensed.

## 2. One-time setup (already completed, except optional push guard)

The original project was forked on GitHub, and `custom/main` was created from `main` on the fork. GitHub CLI was configured for HTTPS authentication.

For a new Mac or fresh clone, use:

```bash
# Install GitHub CLI if needed (requires Homebrew)
brew install gh
# Select GitHub.com, HTTPS, authenticate Git, browser login
gh auth login
gh auth setup-git
gh auth status

# Clone your fork
git clone https://github.com/gkrishnasamy/ECC.git
cd ECC

# Add the original repository
git remote add upstream https://github.com/affaan-m/ECC.git
git fetch upstream

# Check out the existing remote customization branch
git switch --track origin/custom/main
```

If `custom/main` does not yet exist on a new fork, create it instead with `git switch -c custom/main main` followed by `git push -u origin custom/main`. Do not recreate the existing ECC branch.

If the local branch already exists but lacks tracking, fix it with:

```bash
git branch --set-upstream-to=origin/custom/main custom/main
```

### Optional but recommended: prevent accidental upstream pushes

```bash
git remote set-url --push upstream DISABLED
git remote -v
```

This changes only the local push URL; fetching still works. This guard was recommended but its execution has not been confirmed.

### Verify the setup

```bash
pwd                    # Confirm you are inside ECC
gh auth status
git remote -v
git branch -vv
git status
```

Expected remote configuration after enabling the push guard:

```text
origin    https://github.com/gkrishnasamy/ECC.git (fetch)
origin    https://github.com/gkrishnasamy/ECC.git (push)
upstream  https://github.com/affaan-m/ECC.git (fetch)
upstream  DISABLED (push)
```

Expected tracking: `main` → `origin/main`; `custom/main` → `origin/custom/main`. The active branch should be `custom/main`.

## 3. Everyday development

Run commands from the local ECC directory. Start with a clean working tree.

```bash
git status
git switch custom/main
git pull --ff-only

# Make your changes, then inspect them
git status
git diff

# Stage only intended files (replace the example path)
git add path/to/changed-file
git diff --cached
git commit -m "Describe my changes"
git push
```

Run relevant tests before pushing. If `git pull --ff-only` fails, inspect the divergence instead of forcing it. For larger changes, create a feature branch from `custom/main`, test it, then merge it back into `custom/main`.

## 4. Check for upstream updates (non-destructive)

```bash
git fetch upstream

# Incoming commits
git log main..upstream/main --oneline

# Count commits unique to each side: local main, then upstream main
git rev-list --left-right --count main...upstream/main

# Review changed files and content
git diff --stat main...upstream/main
git diff main...upstream/main
```

Fetching updates remote-tracking references without modifying your checked-out files. No output from the incoming commit log means there are no upstream commits missing from local `main`.

## 5. Incorporate upstream updates

Commit or stash unfinished work first. Stop if any command fails; do not blindly continue.

```bash
git status
git fetch upstream

# Update the clean mirror
git switch main
git pull --ff-only origin main
git merge --ff-only upstream/main
git push origin main

# Update your customized branch
git switch custom/main
git pull --ff-only origin custom/main

# Optional recovery checkpoint (unique timestamp)
git branch "backup/pre-sync-$(date +%Y%m%d-%H%M%S)"

git merge main
```

Review the merged changes, especially executable hooks, installation scripts, permissions and agent configurations. Run relevant ECC tests according to the repository documentation. Only after successful validation:

```bash
git status
git push origin custom/main
```

A merge preserves the existing committed customization history. Conflicts and behavioral incompatibilities still require human review. If the fast-forward of `main` fails, investigate divergence or an upstream history rewrite; do not reset or force-push automatically.

## 6. Resolve merge conflicts

```bash
git status
# Edit conflicting files and remove conflict markers after reconciling logic
git add path/to/resolved-file
git diff --cached
git merge --continue
# Run tests, then push
```

To abandon an in-progress merge instead:

```bash
git merge --abort
```

This returns to the pre-merge state when starting from a clean working tree. If a merge has already completed, use the backup branch to inspect the previous state; do not blindly reset or rewrite shared history.

Optional: remember conflict resolutions for future merges (local repository only):

```bash
git config rerere.enabled true
```

## 7. Rules to follow

- Never develop directly on `main`; keep it aligned with upstream.
- Do everyday development on `custom/main` or feature branches based on it.
- Commit or stash unfinished changes before switching branches or merging.
- Review staged files before committing; avoid indiscriminate `git add .`.
- Use merge rather than rebase for the long-lived, published customization branch.
- Avoid force pushes, destructive resets and blind conflict resolutions.
- Fetch from `upstream`; push your changes to `origin`.
- Keep custom code isolated through supported extensions, adapters and configuration overrides where practical.
- Test upstream changes before installing or activating them. Git synchronization is not deployment.
- Review ECC hooks, scripts, agent instructions and permission changes before execution.
- Never commit secrets, tokens, internal prompts, employer code or proprietary data to this public fork. Use an approved private repository for confidential work and follow employer open-source policies.
- Preserve applicable MIT license and copyright notices.

## 8. Quick reference

| Goal | Command |
|---|---|
| Current branch and working tree | `git status` |
| Remotes | `git remote -v` |
| Branch tracking | `git branch -vv` |
| Download upstream changes | `git fetch upstream` |
| Inspect incoming commits | `git log main..upstream/main --oneline` |
| Inspect custom commits | `git log main..custom/main --oneline` |
| Inspect history graph | `git log --graph --oneline --decorate --all -30` |
| Cancel an in-progress merge | `git merge --abort` |
| Push current tracked branch | `git push` |

**Operating principle:** keep the original code synchronized, your customizations separately committed, and upstream integration deliberate and tested.
