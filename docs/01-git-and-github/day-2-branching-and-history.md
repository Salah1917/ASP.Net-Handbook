# 01. Git & GitHub — Day 2: Branching & History

> **Topic 01** is split into three study days:
> [Day 1: Git Basics](day-1-git-basics.md) → [Day 2: Branching & History](day-2-branching-and-history.md) → [Day 3: GitHub & Collaboration](day-3-github-collaboration.md)
>
> Today: branches, merging, rebasing — and how to undo almost anything safely.

Yesterday you learned to save snapshots with commits. Today you learn Git's real superpower: **branching** — running multiple lines of work in parallel — plus how to move, rewrite, and recover history.

---

## Why Branching Exists

Without branches, your `main` branch is where *everything* happens — every experiment, every half-finished feature, every risky change. One mistake and the whole project is broken.

A branch is a **movable pointer to a commit** — a separate line of development. You can:

- Build a new feature in its own branch while `main` stays safe and deployable.
- Fix a production bug without dragging in half-finished work.
- Let a team of people work on different things simultaneously without stepping on each other.

## Branches in Practice

```bash
# list branches (* marks the current one)
git branch

# create a new branch and switch to it
git switch -c feature/login

# switch between branches
git switch main

# rename a branch
git branch -m feature/login feature/auth
```

> Newer Git versions use `git switch` (and `git switch -c`) instead of the older `git checkout` / `git checkout -b`. Both work; `switch` is clearer about its purpose. The default branch is `main` (or `master` on older setups).

Commits you make on a branch belong only to that branch — `main` doesn't see them until you **merge**.

## Merging

Bring a branch back into another with `git merge`:

```bash
git switch main
git merge feature/login
```

Three outcomes:

- **Fast-forward merge** — `main` hasn't moved since the branch started; Git just slides the pointer forward. No extra commit, perfectly linear.
- **Merge commit** — both branches advanced separately; Git combines them with a new commit that has two parents. History shows the branch point and the join.
- **Merge conflict** — when the *same lines* were changed differently on both branches, Git can't decide and pauses. It marks the conflicting sections right in the file:

```
<<<<<<< HEAD
var price = order.Total * 1.14;
=======
var price = order.Total * 1.2;
>>>>>>> feature/tax
```

You edit the file to the correct result, delete the markers, then:

```bash
git add <file>          # mark the conflict resolved
git commit              # complete the merge
```

> **Conflicts aren't a failure** — they're a normal part of collaboration. Solve them carefully by understanding *both* sides of the change, not just yours.

## Rebasing (and When Not to)

Rebasing rewrites a branch's commits onto a new base:

```bash
git switch feature/login
git rebase main     # reapply your commits on top of the latest main
```

- **Why use it:** a clean, **linear** history — no merge commits, easy to read and bisect.
- **Interactive rebase** (`git rebase -i HEAD~3`) opens an editor where you can **squash** commits together, **reword** messages, and **reorder** commits — perfect for tidying a feature branch before merging:

```bash
git rebase -i HEAD~3        # interact with the last 3 commits
git rebase -i main          # rework everything since main
```

- **The golden rule: never rebase shared branches.** Rewriting history that others have already pulled breaks their local copies. Rebase your own **unpushed** work; merge everyone else's. When in doubt: merge.

> **Merge vs rebase in one line:** merging preserves how the work actually happened (branch + join); rebasing rewrites it into a straight line. Both are valid — agree with your team on one convention and stay consistent.

## Undoing Work Safely

Almost nothing in Git is unrecoverable. Know the difference between these four tools:

| Situation | Command | What happens |
|-----------|---------|--------------|
| Discard changes to a file (unstaged) | `git restore <file>` | File goes back to the last commit. Changes are gone |
| Unstage a file | `git reset HEAD <file>` | Keeps your edits, removes the file from staging |
| Undo the last commit, keep the work | `git reset --soft HEAD~1` | Commit disappears, changes stay staged |
| Undo a commit *that others may have* | `git revert <commit>` | Adds a **new** commit that reverses the old one — history stays intact |

Rules of thumb:

- **Local, unpushed work** → `reset` / `restore` freely.
- **Shared, pushed work** → never rewrite it; use `revert`.
- **Lost a commit entirely?** `git reflog` shows every move of your HEAD — find the commit hash, then `git switch -c rescue <hash>` or `git cherry-pick <hash>` to bring it back.

```bash
git reflog     # your safety net — shows where HEAD has been
```

> **Beginner tip:** before you panic about a "deleted" commit or a botched rebase, run `git reflog`. It has saved countless developers from real disasters.

## Exploring History

| What you want | Command |
|---------------|---------|
| Compact history with branch graph | `git log --oneline --graph --all` |
| What changed in a commit | `git show <commit>` |
| Uncommitted changes | `git diff` |
| Who changed this line last, and why | `git blame <file>` |
| Find a commit by message | `git log --oneline --grep "login"` |

## Local Git Cheat Sheet

| What you want | Command |
|---------------|---------|
| Check project state | `git status` |
| Stage everything | `git add .` |
| Unstage a file | `git reset HEAD <file>` |
| Commit | `git commit -m "message"` |
| Undo the last commit (keep changes) | `git reset --soft HEAD~1` |
| Discard uncommitted changes | `git restore <file>` |
| Create + switch branch | `git switch -c <name>` |
| Merge a branch | `git merge <branch>` |
| Rebase onto another branch | `git rebase <branch>` |
| Recover lost work | `git reflog` |
| View history graph | `git log --oneline --graph --all` |

## Best Practices

1. **Commit early, commit often** — small logical commits, clear messages.
2. **Keep `main` always deployable** — do your work on branches.
3. **Never rebase shared branches** — rewrite only your own unpushed history.
4. **Resolve conflicts carefully** — understand both sides before you pick.
5. **Use `revert` on anything pushed** — never rewrite public history.
6. **Practice recovery** — intentionally create a mess in a throwaway repo and fix it with `reflog`. It's the best confidence builder there is.

---

## What Comes Next

Tomorrow your local skills go online: **GitHub** — remotes, pushing, pull requests, and how professional teams collaborate around a shared repository.

[→ Day 3: GitHub & Collaboration](day-3-github-collaboration.md)
