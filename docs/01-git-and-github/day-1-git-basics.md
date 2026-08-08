# 01. Git & GitHub — Day 1: Git Basics

> **Topic 01** is split into three study days:
> [Day 1: Git Basics](day-1-git-basics.md) → [Day 2: Branching & History](day-2-branching-and-history.md) → [Day 3: GitHub & Collaboration](day-3-github-collaboration.md)
>
> Today: what version control is, how Git tracks your files, and your first commits.

Every professional developer starts here. Before C#, before databases, before a single API endpoint — you need **version control**. It's the tool that lets you save every version of your code, undo mistakes, and experiment freely.

This day covers Git itself: the three states, the core workflow, and making clean commits. Branching and teamwork come in the next two days.

---

## The Problem Version Control Solves

Without version control, working on code looks like this:

- You overwrite a file and lose hours of work — there's no undo.
- You keep copies: `final.py`, `final_v2.py`, `final_FINAL.py`, `final_REALLY_final.py`.
- Two people edit the same file and someone's changes silently disappear.
- You have no idea *when* a bug was introduced or *what* changed.
- You're afraid to refactor because you can't go back.

Version control solves all of this. It records a complete **history** of your project: every change, who made it, when, and why. At any moment you can:

- **Rewind** to any previous version of any file.
- **Branch off** and experiment without touching your working code.
- **See exactly what changed** between any two points in time.

## What Is Git?

Git is a **version control system** — a tool that runs on your machine and tracks your files. It's:

- **Distributed** — every developer has a full copy of the entire history, not just the latest version.
- **Fast** — designed for large projects and thousands of daily operations.
- **The industry standard** — used by virtually every software company and open-source project on the planet.

> **One clarification for today:** Git is the engine that runs locally. **GitHub** is a separate, cloud-based hosting service built around Git — where teams back up repositories and collaborate. You don't touch GitHub until Day 3; today is purely local.

## How Git Works — The Three States

Git tracks your files through three states. Understanding this is 90% of using Git correctly:

```
Working Directory ──add──▶ Staging Area ──commit──▶ Repository (.git)
   (your files)            (the "next snapshot")     (saved history)
```

1. **Working Directory** — the files you're actively editing. Changes here are *untracked/modified*.
2. **Staging Area** — you `git add` files to tell Git "these belong in the next snapshot". You stage selectively — maybe only one fix out of three changes you made.
3. **Repository** — you `git commit` to permanently save the staged snapshot into history. This is your undo point.

## Installing & First-Time Setup

**Install Git** from [git-scm.com](https://git-scm.com/) (or `winget install Git.Git` on Windows, `brew install git` on macOS, or your package manager on Linux).

Every commit carries your identity, so configure it once:

```bash
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
```

Check your configuration anytime:

```bash
git config --list
```

> **Note:** On Windows, Git for Windows ships with **Git Bash** — a Linux-style terminal that behaves the same as macOS/Linux terminals. If you're new to the command line, Git Bash is the friendliest place to practice.

## The Core Workflow

Create a repository and make your first commits:

```bash
# start tracking a folder
git init

# see the state of your project (always your first command!)
git status

# stage files (the dot stages everything)
git add .
git add src/login.cs          # or specific files

# save a snapshot with a message
git commit -m "Add user login"

# view the history
git log --oneline
```

### Reading `git status` (Learn to Love It)

`git status` tells you which of the three states each file is in:

| Status message | Meaning |
|----------------|---------|
| `untracked` | Git sees the file but has never tracked it (not staged, not committed) |
| `modified` | Tracked, but changed since the last commit |
| `staged` | Added to the staging area, ready for the next commit |
| `nothing to commit` | Clean — working directory matches the last commit |

### What Makes a Good Commit

- **One commit = one logical change.** Don't bundle a bugfix, a refactor, and a new feature into one commit.
- **Write a clear message.** `git commit -m "Fix null reference in checkout"` is helpful; `update stuff` is not.
- **Describe the why**, not just the what — future you (and your team) will thank you.
- **Don't commit junk.** Build outputs, secrets, and local config have no place in history (next section).

## `.gitignore` — Keep Junk Out of History

Not everything belongs in version control. A **`.gitignore`** file tells Git which files to never track:

```gitignore
# build outputs
bin/
obj/
*.dll

# local configuration & secrets
appsettings.Development.json
.env

# OS junk
.DS_Store
Thumbs.db
```

Every .NET project should ignore at least `bin/` and `obj/` (build artifacts — regenerating them is trivial, committing them is noise). GitHub provides ready-made templates for `.gitignore` (search for `dotnet` or `VisualStudio` when creating a repo).

> **Never commit secrets.** API keys, passwords, and connection strings in history are a security leak — even if you delete the file later, it stays in Git history. Use ignore rules, environment variables, or a secrets manager. More on this in Day 3.

## Practice: Your First Repository

Reading is not learning. Spend today's practice time doing this:

1. Create a folder, `git init` it, and add a `README.md`.
2. Make **at least five commits**, each adding a small piece (a heading, a list, a code block).
3. After each commit, run `git status` and `git log --oneline` and *read* the output.
4. Add a `.gitignore` with `bin/` and `obj/` — then create a file inside `obj/` and confirm `git status` stays clean.
5. Edit a file, `git add` only **part** of your changes, and commit — notice how the staging area lets you choose what goes into each snapshot.

Repeat until `init → add → commit → log` feels automatic. You'll use this loop every day for the rest of your career.

## Resources

The roadmap recommends the following for Git & GitHub. **Pick one course now** — they all cover the entire topic (all three days), so choose the instructor whose style you enjoy:

| Source | What it covers | Cost | Link |
|--------|----------------|------|------|
| Metigator (Essam Abdelnabi) | Covers all the Git & GitHub ideas you need. Note: the roadmap lists two Metigator courses — one by Eng. Essam Abdelnabi and one by Eng. Ahmed Samy. They cover nearly the same ideas, so **choose only one**. Ahmed Samy's is longer, heavier on theory, and includes details a beginner may not need yet | Free | [YouTube](https://www.youtube.com/playlist?list=PL4n1Qos4Tb6R4guGC4oX_PZVt8E8XpvqE) |
| بالعربي Big Data | A quick supplementary video in Arabic | Free | [YouTube](https://www.youtube.com/watch?v=Q6G-J54vgKc) |
| Maximilian Schwarzmüller | The most comprehensive course on the list — it will make you genuinely proficient. You can start with it and rely on it entirely, or take one of the free courses above and return to this later | Paid (Udemy) | [Udemy — Git & GitHub: The Practical Guide](https://www.udemy.com/course/git-github-practical-guide/) |

> **Practice is non-negotiable here.** Use Git for *everything* you build from now on — including every project in this handbook. Version control is a habit, not a lecture.

---

## What Comes Next

Today you learned to save snapshots. Tomorrow you learn the real superpower: **branching** — running experiments and parallel lines of work without breaking anything.

[→ Day 2: Branching & History](day-2-branching-and-history.md)
