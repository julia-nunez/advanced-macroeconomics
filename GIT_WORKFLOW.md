# Team Git & GitHub Workflow Guide

A visual, step-by-step guide for working together on **Advanced Macroeconomics** without overwriting each other's work.

---

## 1. How Our Repository Is Organized

Think of **`main`** as the **shared final notebook** everyone trusts, and each **personal branch** as your **own desk** where you work safely before sharing.

| Team Member | GitHub Username | Personal Branch | Role of Branch |
| :--- | :--- | :--- | :--- |
| **Julia** | `julia-nunez` | `merge-J` | Julia's workspace |
| **Paola** | `paolagalher` | `merge-p` | Paola's workspace |
| **Thea** | `theabrt` | `merge_T` | Thea's workspace |
| **Everyone** | *(shared)* | **`main`** | Official combined project (updated via **Pull Requests** only) |

### The Big Picture

```mermaid
flowchart TB
    MAIN["main<br/>(Shared official version on GitHub)"]

    subgraph DESKS["Personal Branches (Where You Edit Code)"]
        direction LR
        J["merge-J<br/>(Julia)"]
        P["merge-p<br/>(Paola)"]
        T["merge_T<br/>(Thea)"]
    end

    MAIN -- "1. Update from main<br/>(get teammates' latest work)" --> J
    MAIN -- "1. Update from main" --> P
    MAIN -- "1. Update from main" --> T

    J -- "2. Push + Pull Request<br/>(share your finished work)" --> MAIN
    P -- "2. Push + Pull Request" --> MAIN
    T -- "2. Push + Pull Request" --> MAIN
```

> **Golden Rule #1:** Never upload files directly on GitHub.com to `main` or commit directly to `main`. Always work on **your own branch**, push it, and open a **Pull Request** to merge into `main`.

---

## 2. One-Time Sync Today (For Paola & Thea)

`main` and `merge-J` are already synced with all 5 datasets, `.gitignore`, `advanced_macroeconometrics_project.qmd`, and this guide.

Because `merge-p` and `merge_T` were created at the initial commit, **Paola and Thea should do this once** so everyone starts from the exact same clean slate:

### Option A: Using GitHub Desktop (Recommended)
1. Open **GitHub Desktop** and select the `advanced-macroeconomics` repository.
2. Click **Fetch origin** (top bar).
3. Switch **Current Branch** to your branch (`merge-p` for Paola, `merge_T` for Thea).
4. In the top menu bar, click **Branch → Update from main** (if asked, confirm the merge).
5. Click **Push origin** so your branch on GitHub is also up to date.

### Option B: Using the Terminal
Replace `<your-branch>` with `merge-p` (Paola) or `merge_T` (Thea):

```bash
git fetch origin
git checkout <your-branch>
git merge origin/main
git push origin <your-branch>
```

---

## 3. Your Daily 4-Step Routine

Follow this loop every time you sit down to work:

```mermaid
flowchart LR
    S1["1. SYNC<br/>Fetch & update<br/>your branch from main"] --> S2["2. WORK<br/>Edit .qmd / code<br/>and save files"]
    S2 --> S3["3. SAVE & PUSH<br/>Commit to YOUR branch<br/>& Push to GitHub"]
    S3 --> S4["4. SHARE<br/>Open Pull Request<br/>into main & Merge"]
    S4 -. "Next session" .-> S1
```

### Step 1: Sync Before You Start
Always pull the latest `main` into your branch **before editing**, so you have your teammates' newest work.

* **GitHub Desktop:**
  1. Check **Current Branch** is yours (`merge-J`, `merge-p`, or `merge_T`).
  2. Click **Fetch origin**.
  3. Click **Branch → Update from main** (if `main` has new commits).
* **Terminal:**
  ```bash
  git checkout <your-branch>
  git fetch origin
  git merge origin/main
  ```

### Step 2: Edit Your Files Locally
* Edit `advanced_macroeconometrics_project.qmd` (or R/Python scripts / data files).
* You can render Quarto to HTML/PDF locally whenever you want — `.gitignore` automatically ignores rendered outputs (`*.html`, `*.pdf`, `*_files/`, `.quarto/`) so they never clutter Git or create merge conflicts.

### Step 3: Commit & Push to Your Branch
Save a snapshot of your progress and back it up to GitHub.

* **GitHub Desktop:**
  1. Review your changed files on the left panel.
  2. Write a short, clear **Summary** (e.g., `Add unit root tests for GDP series`).
  3. Click **Commit to `<your-branch>`**.
  4. Click **Push origin**.
* **Terminal:**
  ```bash
  git status
  git add .
  git commit -m "Add unit root tests for GDP series"
  git push origin <your-branch>
  ```

### Step 4: Merge Into `main` via Pull Request (PR)
When your section/task is ready for everyone else to use:

1. On **GitHub Desktop**, click **Preview Pull Request → Create Pull Request** (or go to the repo on GitHub.com → **Pull requests → New pull request**).
2. Check the direction at the top of the PR page:
   * **base:** `main` ← **compare:** `<your-branch>`
3. Add a brief title describing what you added, then click **Create pull request**.
4. Once GitHub shows **"This branch has no conflicts with the base branch"**, click **Merge pull request → Confirm merge**.
5. **Do NOT click "Delete branch"** — keep your personal branch so you can reuse it!

---

## 4. How All 3 People Work Together (Example Timeline)

```mermaid
sequenceDiagram
    participant J as Julia (merge-J)
    participant M as main (GitHub)
    participant P as Paola (merge-p)
    participant T as Thea (merge_T)

    M-->>J: Sync latest main
    M-->>P: Sync latest main
    M-->>T: Sync latest main

    Note over J: Writes Section 2 (Data Prep)
    Note over P: Writes Section 3 (Methodology)

    J->>M: Push merge-J & Merge PR #1
    Note over M: main now includes Section 2

    P->>M: Pulls updated main into merge-p
    P->>M: Push merge-p & Merge PR #2
    Note over M: main now includes Sections 2 + 3

    M-->>T: Pulls updated main into merge_T
    Note over T: Has both Julia's & Paola's work!
```

---

## 5. Why You See *"Content on the Remote Repo Has Changed"* (And How to Fix It)

Sometimes GitHub Desktop, VS Code, or Git warns you:

> *"The content on the remote repository has changed"* / *"Newer commits exist on the remote"* / *"rejected — fetch first"*

**Don't panic! Nothing is broken or lost.** Git is simply telling you: *"Someone else (or you on GitHub.com) uploaded new commits to GitHub that your computer doesn't have yet — please download them first before uploading yours."*

```mermaid
flowchart TD
    ERR["Warning: Content on the remote repo has changed"] --> Q{"Do you have unsaved /<br/>uncommitted edits locally?"}
    Q -- "No" --> P1["Click Fetch origin → Pull origin<br/>(or git pull)"]
    Q -- "Yes" --> P2["1. Commit your local changes first<br/>(to YOUR branch)"]
    P2 --> P3["2. Pull origin / Update from main"]
    P3 --> C{"Did Git report a<br/>Merge Conflict?"}
    C -- "No (95% of the time)" --> DONE["3. Click Push origin — Done!"]
    C -- "Yes (same lines edited)" --> FIX["Resolve conflict markers,<br/>save, commit & push<br/>(see Section 6 below)"]
```

### Quick Fix Commands (If Using Terminal)

```bash
# 1. Make sure your current work is saved as a commit on YOUR branch
git add .
git commit -m "Save my work before syncing"

# 2. Download and merge the latest changes from GitHub
git fetch origin
git pull origin <your-branch>
git merge origin/main

# 3. Push your updated branch back to GitHub
git push origin <your-branch>
```

> **Never use `git push --force`** — that overwrites teammates' work on GitHub.

---

## 6. Handling a Merge Conflict (If Two People Edit the Exact Same Lines)

If Git says there is a conflict in `advanced_macroeconometrics_project.qmd`, open the file and look for these markers:

```text
<<<<<<< HEAD
# Your version of the lines
=======
# Your teammate's version of the lines
>>>>>>> origin/main
```

1. Decide what the final text should be (keep yours, keep theirs, or combine both).
2. **Delete the 3 marker lines** (`<<<<<<<`, `=======`, `>>>>>>>`).
3. Save the file.
4. Commit the resolved file (`Resolve merge conflict with main`) and **Push origin**.

### Pro Tip to Almost Never Get Conflicts
* **Divide sections clearly** (e.g., Julia edits Section 2, Paola edits Section 3, Thea edits Section 4), or put separate analyses into separate `.R` files (e.g., `R/data_prep.R`, `R/var_model.R`) and source them inside `advanced_macroeconometrics_project.qmd`.
* **Sync from `main` often** (at the start of every session) and **merge PRs frequently** (small, regular updates beat one giant merge at the deadline!).

---

## 7. Quick Cheat Sheet (Do / Don't)

| Do | Don't |
| :--- | :--- |
| Always check your current branch before editing | Never commit or upload files directly to `main` |
| **Update from `main`** before starting new work | Don't work for days without pulling from `main` |
| Commit often with short, clear messages | Don't commit rendered `.html` / `.pdf` files (already ignored by `.gitignore`) |
| Merge into `main` via **Pull Requests** on GitHub | Never run `git push --force` |
| Keep your personal branch (`merge-J`, `merge-p`, `merge_T`) after merging a PR | Don't delete your personal branch after merging |
