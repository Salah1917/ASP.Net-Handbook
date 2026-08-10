# 01. Git & GitHub — Day 3: GitHub & Collaboration

> **Topic 01** is split into three study days:
> [Day 1: Git Basics](git-basics.md) → [Day 2: Branching & History](branching-and-history.md) → [Day 3: GitHub & Collaboration](github-collaboration.md)
>
> Today: taking your Git skills online — remotes, pull requests, code review, and the workflow teams actually use.

For the first two days, Git lived on your machine. Today you connect to **GitHub** — the cloud service where repositories are backed up, shared, and developed in teams. This is the workflow you'll use at work and in open source.

---

## Remotes: Git Meets the Cloud

A **remote** is a copy of your repository hosted on another machine — usually GitHub. Git itself is the engine; GitHub is the shared workspace the whole team pushes to.

```bash
# link your local repo to GitHub (after creating an empty repo there)
git remote add origin https://github.com/yourname/project.git

# see your remotes
git remote -v

# download a repo to your machine
git clone https://github.com/someone/project.git
```

## Push, Pull, Fetch

| Command | Direction | What it does |
|---------|-----------|--------------|
| `git push` | local → remote | Uploads your new commits |
| `git pull` | remote → local | Downloads others' commits **and merges** them into your current branch |
| `git fetch` | remote → local | Downloads commits **without** merging — lets you inspect before integrating |

First push of a branch (sets the upstream tracking link):

```bash
git push -u origin main          # -u remembers: "this branch maps to origin/main"
```

Later pushes are just `git push`; later syncs are just `git pull`.

> **The habit that saves pain: pull before you push.** Before uploading your work, `git pull` to integrate others' changes, resolve any conflicts locally, then push. It keeps the shared branch healthy.

## The GitHub Workflow (GitHub Flow)

This is the collaboration pattern used by open-source projects and companies alike:

```
1. Create a branch       →  git switch -c feature/payment
2. Commit your work      →  git commit -m "..."
3. Push the branch       →  git push -u origin feature/payment
4. Open a Pull Request   →  on GitHub: propose merging your branch into main
5. Code review           →  teammates comment; you address feedback in new commits
6. Merge                 →  after approval, the branch is merged (and usually deleted)
```

The key idea: **`main` is always deployable.** No one commits to it directly — every change enters through a reviewed pull request.

## Pull Requests (PRs)

A **pull request** is not a code upload — it's a **proposal for discussion**: "I'd like to merge this branch into `main`, here's what it does, please review it."

A good PR:

- Describes **what** it changes and **why** (link an issue if one exists).
- Is **small and focused** — reviewers do their best work when a PR touches one concern.
- Includes tests where relevant.
- Has a clean history (squash or rebase if needed) before merging.

The PR lifecycle on GitHub:

1. Open it early — even a draft (`Draft PR`) — so the team sees the direction.
2. Address review comments in **new commits** on the same branch (don't rewrite history mid-review).
3. When approved, merge with **Squash and merge** (one tidy commit on `main`) or **Merge commit** (preserves the branch shape) — follow your team's convention.
4. Delete the branch after merging — GitHub's UI makes this one click.

## Code Review

Reviewing others' code is a core developer skill — and so is *being* reviewed.

**As a reviewer:**

- Read for correctness, clarity, and maintainability — not style nitpicks.
- Ask questions rather than dictate ("Would this be clearer as a switch?" beats "Change this").
- Approve only when you're confident; say exactly what's blocking vs nice-to-have.

**As an author:**

- Respond to every comment — implement the fix or explain why not.
- Treat feedback as improving the code, not attacking you.
- Keep the PR moving: review feedback quickly while the context is fresh.

Reviews catch bugs early, spread knowledge across the team, and keep the codebase consistent — they're the cheapest bug-prevention tool a team has.

## Issues: Planning the Work

GitHub **issues** track bugs, features, and tasks. Teams use them to:

- Plan work (a backlog) and discuss requirements before code exists.
- Assign owners and track progress.
- Link code to work: writing "Fixes #42" in a PR description auto-closes issue 42 when the PR merges.

A good issue is specific: a title, a description of the expected vs actual behavior, and (for bugs) steps to reproduce.

## Keeping the Team Safe: Branch Protection

On shared repositories, enable **branch protection rules** for `main`:

- **Require pull request reviews** — at least one approval before merging.
- **Require status checks** — CI builds and tests must pass (you'll learn CI in the CI/CD topic).
- **Require linear history** or **require signed commits** where your team wants them.
- **Prevent direct pushes** to `main` — the rule that makes GitHub Flow real.

These rules enforce quality automatically, so mistakes can't slip in through human forgetfulness.

## Secrets & Security on GitHub

GitHub is public by default. A leak there is a real incident — treat it that way:

- **Never commit secrets.** API keys, passwords, connection strings — even a file deleted later stays in history forever.
- Use **environment variables** or a **secrets manager** (GitHub has built-in repository **Secrets** for CI/CD).
- **Scan before you push:** tools like `gitleaks` or GitHub's own secret scanning catch accidental commits.
- **If a key leaks, rotate it immediately** — revoke and regenerate; don't just delete the commit.
- For code you don't want public: private repositories (free on GitHub) or a self-hosted server.

## Team Best Practices

1. **Pull before you push** — integrate others' work before uploading yours.
2. **One branch per task, one PR per branch** — small, reviewable units.
3. **Never push directly to `main`** — always through review.
4. **Write issues first** — code changes that answer an issue are easier to review and trace.
5. **Keep PRs current** — merge `main` into your feature branch (or rebase your own unpushed work) if it falls behind.
6. **Document conventions** — a `CONTRIBUTING.md` (how to branch, commit, and review) makes every future contribution smoother.

---

## What Comes Next

Git & GitHub is done — version control is now a habit, not a lecture. The real language work begins: **C#**, the language you'll use to build every backend system in this handbook.

[→ 02. C# — Day 1: First Program & Fundamentals](../02-csharp/first-program-and-fundamentals.md)
