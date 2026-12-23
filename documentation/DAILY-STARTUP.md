# DevSecOps Bootcamp: Daily Startup Procedure

This checklist is for Corey's 60-day DevSecOps Engineering Bootcamp. **Laptop** is the Windows 11 workstation running VS Code; **Lab** (`COREYDESK`) is the separate Windows 11 Docker Desktop host; **Dev Container** is Ubuntu running as `devsecops` inside `devsecops-dev`.

Normal startup should not require rebuilding the image, recreating the container, or reconfiguring SSH.

## 1. Start Lab

**Location:** Lab (`COREYDESK`), Windows 11, interactive Corey account.

1. Power on Lab if needed and sign in to Windows.
2. Wait for Docker Desktop to start automatically.
3. Confirm Docker Desktop reports the Linux engine is running.
4. Keep the Windows session signed in. Locking the screen is fine.

Docker Desktop is configured to start **after sign-in**, not before it.

## 2. Start Laptop and select the Docker context

**Location:** Laptop, local Windows PowerShell. Expected prompt: `PS C:\Users\corey>`.

```powershell
docker context show
```

Expected: `devsecops-lab`.

If another context is selected:

```powershell
docker context use devsecops-lab
```

## 3. Verify the development container

**Location:** Laptop, local Windows PowerShell. Expected prompt: `PS C:\Users\corey>`.

```powershell
docker ps
```

Expected: `devsecops-dev` with status `Up`.

If it is absent, inspect stopped containers:

```powershell
docker ps -a
```

If `devsecops-dev` exists but is stopped:

```powershell
docker start devsecops-dev
```

If Docker itself is unreachable, return to Lab and check Docker Desktop and the signed-in Windows session before troubleshooting VS Code.

## 4. Attach VS Code to Ubuntu

**Location:** Laptop, VS Code **local** window (not a Remote SSH window).

1. Open VS Code.
2. Press **Ctrl+Shift+P**.
3. Select **Dev Containers: Attach to Running Container**.
4. Select `devsecops-dev`.
5. Wait for the attached window. The bottom-left status indicator should identify the container, not `SSH: devsecops-lab`.

## 5. Open the coursework repository

**Location:** Laptop, VS Code attached to `devsecops-dev`, integrated Ubuntu Bash terminal.

Initial prompt may be `devsecops@devsecops-dev:~$`.

```bash
cd /workspace/bootcamp/devsecops-60-day-bootcamp
pwd
```

Expected path: `/workspace/bootcamp/devsecops-60-day-bootcamp`.

In VS Code, use **File > Open Folder** and enter that path to show the repository in Explorer.

The `/workspace` bind mount persists on Lab under `C:\DevSecOps\projects`.

## 6. Check Git and GitHub

**Location:** Laptop, attached Ubuntu Bash terminal. Expected prompt: `devsecops@devsecops-dev:/workspace/bootcamp/devsecops-60-day-bootcamp$`.

```bash
git status
gh auth status
```

Expected: Git reports branch `main` (possibly with unfinished local changes); GitHub CLI identifies `CoreyJenrich-DevSecOps`.

If GitHub authentication is missing after a container recreation:

```bash
gh auth login
```

Use browser authentication and 2FA. Do not share tokens or recovery codes. The container's home directory is not currently persistent, so GitHub credentials and global Git author settings may be lost when the container is recreated.

If Git reports an author-identity error when making a future commit, restore it in the container:

```bash
git config --global user.name "Corey Jenrich"
git config --global user.email "corey@jenrich.us"
git config --global init.defaultBranch main
```

## 7. Check for remote changes before exercises

**Location:** Laptop, attached Ubuntu Bash terminal, inside the repository.

```bash
git fetch origin
git status -sb
```

If the working tree is clean and local `main` is behind `origin/main`, fast-forward it:

```bash
git pull --ff-only
```

If local changes are unfinished or branches have diverged, review them before pulling. Do not discard work.

## Ready-to-work checklist

- [ ] Lab is signed in and Docker Desktop engine is running.
- [ ] Laptop is connected to the network.
- [ ] Docker context is `devsecops-lab`.
- [ ] `devsecops-dev` is running.
- [ ] VS Code is attached directly to the container.
- [ ] Repository is open at `/workspace/bootcamp/devsecops-60-day-bootcamp`.
- [ ] `git status` works.
- [ ] `gh auth status` shows the correct account.
- [ ] Remote changes have been checked.

## End-of-session procedure

**Location:** Laptop, VS Code attached to the container, Ubuntu Bash in the repository.

1. Save your files.
2. Review changes:

   ```bash
   git status
   git diff
   ```

3. Stage only intended files, review the staged diff, and commit completed work.
4. Push completed commits when ready:

   ```bash
   git push
   ```

5. Close VS Code when finished. Docker Desktop and the container may remain running.

## Normal startup: what not to repeat

Do not routinely rebuild the Docker image, recreate the container, reinstall GitHub CLI, reinitialize the repository, or reconfigure SSH. Those are maintenance tasks, not daily startup steps.

## Known follow-up maintenance

Make GitHub CLI authentication and Git author settings persistent across container recreations using an appropriately protected storage strategy. Do not place tokens in the Git repository.
