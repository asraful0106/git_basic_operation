# 🛠️ Git Workflow Demo — Complete README

> **Repository:** `git-workflow-demo`
> **Author:** Student
> **Task:** Git Branching, Merging, Rebasing, and Commit History Management

---

## 📋 Table of Contents

1. [Task 1 – Repository Initialization](#task-1--repository-initialization)
2. [Task 2 – Branching Workflow](#task-2--branching-workflow)
3. [Task 3 – Commit History Management](#task-3--commit-history-management)
4. [Concepts Explained](#concepts-explained)
5. [Final Branch Graph](#final-branch-graph)

---

## Task 1 — Repository Initialization

### Commands Used

```bash
# 1. Create and enter project directory
mkdir git-workflow-demo
cd git-workflow-demo

# 2. Initialize empty Git repository
git init

# 3. Configure user identity
git config user.email "student@example.com"
git config user.name "Student"

# 4. Create first file and commit on main
echo "# Git Workflow Demo" > README.md
git add README.md
git commit -m "Initial commit on main"

# 5. Create develop branch
git checkout -b develop
echo "develop branch initialized" >> README.md
git add README.md
git commit -m "Initialize develop branch"

# 6. Create feature/login branch
git checkout -b feature/login
echo "Login feature" > login.txt
git add login.txt
git commit -m "Add login feature file"
```

### Branches Created

| Branch | Purpose |
|---|---|
| `main` | Production-ready code |
| `develop` | Integration branch for features |
| `feature/login` | Login functionality |

![Screenshot](images/1.png)
![Screenshot](images/2.png)
![Screenshot](images/3.png)

---

## Task 2 — Branching Workflow

### Step 1 — Create Feature and Bugfix Branches

```bash
# Create feature/payment from develop
git checkout develop
git checkout -b feature/payment
echo "Payment gateway integration" > payment.txt
git add payment.txt
git commit -m "Add payment feature scaffold"

# Create feature/profile from develop
git checkout develop
git checkout -b feature/profile
echo "User profile page" > profile.txt
git add profile.txt
git commit -m "Add user profile page"

# Create bugfix/login-error from develop
git checkout develop
git checkout -b bugfix/login-error
echo "Fix: login error on invalid credentials" > bugfix.txt
git add bugfix.txt
git commit -m "Fix login error on invalid credentials"
```

### Step 2 — Merge Strategy (feature/login → develop)

```bash
git checkout develop
git merge login --no-ff -m "Merge feature/login into develop"
```

The `--no-ff` flag forces a **merge commit** even when a fast-forward is possible. This preserves the history that the branch existed — you can see the full context of what was merged and when.

**Output:**
```
Merge made by the 'ort' strategy.
 login.txt | 1 +
 1 file changed, 1 insertion(+)
```

### Step 3 — Rebase Strategy (feature/profile onto develop)

```bash
git checkout feature/profile
git rebase develop
```

Rebase re-applies the commits from `feature/profile` on top of the latest `develop`, creating a **linear history** without a merge commit.

After rebase, the feature is merged cleanly:
```bash
git checkout develop
git merge feature/profile --no-ff -m "Merge feature/profile into develop (after rebase)"
```

### Step 4 — Merge Bugfix

```bash
git checkout develop
git merge bugfix/login-error --no-ff -m "Merge bugfix/login-error into develop"
```

![Screenshot](images/4.png)
![Screenshot](images/5.png)
![Screenshot](images/6.png)
![Screenshot](images/7.png)
![Screenshot](images/8.png)
![Screenshot](images/9.png)
---

## Task 3 — Commit History Management

### Step 1 — Make 5+ Commits on feature/payment

```bash
git checkout feature/payment

echo "Step 1: Create payment form" >> payment.txt
git add payment.txt
git commit -m "WIP: create payment form"

echo "Step 2: Add validation" >> payment.txt
git add payment.txt
git commit -m "WIP: add form validation"

echo "Step 3: Connect to Stripe" >> payment.txt
git add payment.txt
git commit -m "WIP: connect Stripe API"

echo "Step 4: Handle errors" >> payment.txt
git add payment.txt
git commit -m "WIP: add error handling"

echo "Step 5: Write tests" >> payment.txt
git add payment.txt
git commit -m "WIP: write payment tests"
```

**Log after 5 commits:**
```
7d6d587 WIP: write payment tests
b5ea693 WIP: add error handling
56c2bde WIP: connect Stripe API
260ec20 WIP: add form validation
4c591b8 WIP: create payment form
cb8db14 Add payment feature scaffold
```

### Step 2 — Squash + Reword via Interactive Rebase

The standard interactive rebase command is:

```bash
git rebase -i HEAD~5
```

This opens an editor showing the last 5 commits:

```
pick 4c591b8 WIP: create payment form
pick 260ec20 WIP: add form validation
pick 56c2bde WIP: connect Stripe API
pick b5ea693 WIP: add error handling
pick 7d6d587 WIP: write payment tests
```

To **squash** all into one and **reword** the message, change it to:

```
reword 4c591b8 WIP: create payment form
squash 260ec20 WIP: add form validation
squash 56c2bde WIP: connect Stripe API
squash b5ea693 WIP: add error handling
squash 7d6d587 WIP: write payment tests
```

Git then prompts for a new commit message. Enter:

```
feat: complete payment module with form, validation, Stripe, error handling and tests
```

**Equivalent using soft reset (same result):**
```bash
# Find the commit before the 5 WIP commits
BASE=$(git log --oneline | sed -n '6p' | awk '{print $1}')

# Soft reset: unstage all 5 commits but keep changes
git reset --soft $BASE

# Recommit everything as one clean commit (reword happens here)
git commit -m "feat: complete payment module with form, validation, Stripe, error handling and tests"
```

**Log after squash + reword:**
```
4898bdc feat: complete payment module with form, validation, Stripe, error handling and tests
cb8db14 Add payment feature scaffold
```

![Screenshot](images/10.png)
![Screenshot](images/11.png)
![Screenshot](images/12.png)
![Screenshot](images/13.png)
![Screenshot](images/14.png)
![Screenshot](images/15.png)
---

## Concepts Explained

### 🔀 Merge vs Rebase

#### Git Merge

```
Before:
    A---B---C  (develop)
         \
          D---E  (feature/login)

After merge:
    A---B---C---F  (develop, F = merge commit)
         \     /
          D---E
```

- Creates a **merge commit** (node `F`) that ties both histories together
- The original branch history is **fully preserved**
- Easier to understand what was merged and when
- Preferred when working on shared/public branches

```bash
git checkout develop
git merge feature/login --no-ff
```

#### Git Rebase

```
Before:
    A---B---C  (develop)
         \
          D---E  (feature/profile)

After rebase:
    A---B---C---D'---E'  (feature/profile, then fast-forward merge)
```

- **Replays** your commits on top of the target branch
- Creates a **linear history** — no merge commit
- Commits get new hashes (`D'`, `E'`) — history is rewritten
- Cleaner log, but **do not rebase shared/public branches**

```bash
git checkout feature/profile
git rebase develop
```

| | Merge | Rebase |
|---|---|---|
| History | Non-linear (branching visible) | Linear (cleaner) |
| Merge commit | Yes | No |
| Original commits | Preserved | Rewritten (new hashes) |
| Safe on shared branches | ✅ Yes | ❌ No |
| Use case | Public branches, PRs | Local feature branches |

---

### 🗜️ Squash

**Squash** combines multiple commits into a single one. This is useful when you have many small "WIP" or "fix typo" commits that clutter the history.

```bash
# During interactive rebase:
pick abc1234 First commit (keep this one, will be rewrded)
squash def5678 Second commit  ← folds into the one above
squash ghi9012 Third commit   ← folds into the one above
```

**Before squash:**
```
WIP: write payment tests
WIP: add error handling
WIP: connect Stripe API
WIP: add form validation
WIP: create payment form
```

**After squash:**
```
feat: complete payment module with form, validation, Stripe, error handling and tests
```

Benefits:
- Cleaner project history
- Easier `git bisect` and `git blame`
- One logical unit = one commit

---

### ✏️ Reword

**Reword** changes a commit's message without changing its content. Used during interactive rebase:

```bash
git rebase -i HEAD~3
```

Change `pick` to `reword` for the commit whose message you want to fix:

```
reword abc1234 typo in old message
pick   def5678 other commit
```

Git pauses and opens your editor for you to type the corrected message.

**Use cases:**
- Fix typos in commit messages
- Add ticket/issue numbers (e.g., `[JIRA-123]`)
- Follow conventional commit format (`feat:`, `fix:`, `chore:`)

---

## Final Branch Graph

```
*   cbb70f1 (develop) Merge bugfix/login-error into develop
|\
| * 8066457 (bugfix/login-error) Fix login error on invalid credentials
* |   15838e6 Merge feature/profile into develop (after rebase)
|\ \
| * | f7f647a (feature/profile) Add user profile page
| |/
* |   15385ef Merge login into develop
|\ \
| |/
|/|
| * fe6fa05 (feature/login) Add login feature file
|/
| * 4898bdc (feature/payment) feat: complete payment module [SQUASHED]
| * cb8db14 Add payment feature scaffold
|/
* ea7cfb9 Initialize develop branch
* 0a47c98 (main) Initial commit on main
```

Generated with:
```bash
git log --oneline --graph --all --decorate
```

---

## 📌 Quick Reference — All Commands

```bash
# ── SETUP ──────────────────────────────────────────────
git init
git config user.name "Student"
git config user.email "student@example.com"
git branch -m master main

# ── BRANCHES ───────────────────────────────────────────
git checkout -b develop
git checkout -b feature/login
git checkout -b feature/payment
git checkout -b feature/profile
git checkout -b bugfix/login-error

# ── STAGING & COMMITTING ───────────────────────────────
git add <file>
git add .
git commit -m "message"

# ── MERGE ──────────────────────────────────────────────
git checkout develop
git merge feature/login --no-ff -m "Merge feature/login into develop"

# ── REBASE ─────────────────────────────────────────────
git checkout feature/profile
git rebase develop

# ── SQUASH + REWORD ────────────────────────────────────
git rebase -i HEAD~5
# In editor: change 'pick' → 'reword' (1st), 'squash' (rest 4)
# Save, then type new commit message when prompted

# Alternative soft-reset squash:
git reset --soft <base-commit-hash>
git commit -m "new consolidated message"

# ── HISTORY ────────────────────────────────────────────
git log --oneline
git log --oneline --graph --all --decorate
git branch -a
```
