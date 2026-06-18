# GitHub and Git Workflow

This document records common GitHub repository and Git operations for EnerLink repositories.

## 1. Install Git

Download and install Git for Windows:

```powershell
https://git-scm.com/download/win
```

Verify installation:

```powershell
git --version
```

## 2. Install GitHub CLI

Download the Windows installer from:

```powershell
https://github.com/cli/cli/releases/latest
```

Choose the `gh_*_windows_amd64.msi` installer.

After installation, reopen PowerShell and verify:

```powershell
gh --version
```

## 3. Login to GitHub

Recommended login flow:

```powershell
gh auth login
```

Choose:

```text
GitHub.com
HTTPS
Authenticate Git with your GitHub credentials: Yes
Login with a web browser
```

Check login status:

```powershell
gh auth status
```

If GitHub cannot be reached directly, configure your proxy before login:

```powershell
$env:HTTPS_PROXY="http://127.0.0.1:7890"
$env:HTTP_PROXY="http://127.0.0.1:7890"
gh auth login
```

Adjust the proxy port to match your local environment.

## 4. Clone Repositories

Clone with GitHub CLI:

```powershell
cd D:\Project\Mine\EnerLink
gh repo clone GlennLiu06/enerlink-docs
```

Clone with Git HTTPS:

```powershell
git clone https://github.com/GlennLiu06/enerlink-docs.git
```

Clone with SSH:

```powershell
git clone git@github.com:GlennLiu06/enerlink-docs.git
```

For private repositories, make sure the current GitHub account has access permission.

## 5. Check Repository Status

```powershell
git status
```

Short format:

```powershell
git status --short
```

Show changed files:

```powershell
git diff --stat
```

Show detailed changes:

```powershell
git diff
```

## 6. Configure User Identity

```powershell
git config --global user.name "Glenn Liu"
git config --global user.email "glennliu0607@gmail.com"
```

Check configuration:

```powershell
git config --global --list
```

## 7. Create and Switch Branches

Create and switch to a new branch:

```powershell
git switch -c feature/update-docs
```

Switch to an existing branch:

```powershell
git switch main
```

List branches:

```powershell
git branch
```

Fetch remote branches:

```powershell
git fetch --all
```

## 8. Add, Commit, and Push

Add all changes:

```powershell
git add .
```

Commit:

```powershell
git commit -m "docs: update repository documentation"
```

Push current branch:

```powershell
git push
```

Push a new branch and set upstream:

```powershell
git push -u origin feature/update-docs
```

## 9. Pull Latest Changes

```powershell
git pull
```

If local changes exist, check them before pulling:

```powershell
git status --short
```

## 10. Create a GitHub Repository

Create a public repository:

```powershell
gh repo create GlennLiu06/enerlink-docs --public
```

Create a private repository:

```powershell
gh repo create GlennLiu06/enerlink-enterprise --private
```

Create a repository from the current local directory:

```powershell
gh repo create GlennLiu06/enerlink-docs --public --source=. --remote=origin
```

## 11. Connect an Existing Local Repository

```powershell
git remote add origin https://github.com/GlennLiu06/enerlink-docs.git
git branch -M main
git push -u origin main
```

Check remote:

```powershell
git remote -v
```

## 12. Common Private Repository Problems

If cloning a private repository returns:

```text
Repository not found
```

Check:

- The repository name is correct.
- The current GitHub account has permission.
- `gh auth status` shows a logged-in account.
- GitHub network access is working.
- HTTPS credentials or SSH keys are configured.

Test GitHub connectivity:

```powershell
Test-NetConnection github.com -Port 443
```

## 13. Recommended Branch Naming

- `feature/...` for new features or documents.
- `fix/...` for bug fixes.
- `docs/...` for documentation-only changes.
- `release/...` for release preparation.

Examples:

```text
feature/sdk-license-check
fix/studio-serial-timeout
docs/git-github-workflow
release/v0.1.0
```

## 14. Recommended Commit Prefixes

- `feat:` new feature.
- `fix:` bug fix.
- `docs:` documentation.
- `refactor:` code refactor.
- `test:` tests.
- `chore:` maintenance.

Examples:

```text
docs: add GitHub workflow guide
feat: add Modbus TCP client demo
fix: handle serial reconnect timeout
```

