---
name: git-commit
description: Commits changed and untracked files one file per commit using Conventional Commits 1.0.0. If a datetime argument is passed (YYYY-MM-DD HH:MM), commits are backdated starting at that time with random 10–20 min gaps. If no argument is passed, commits normally with no date modification.
argument-hint: "[YYYY-MM-DD HH:MM]"
disable-model-invocation: false
---

Commit all changed and untracked files in the repository — one file per commit — following the rules below.

## Commit message format (Conventional Commits 1.0.0)

```
<type>[optional scope]: <description>:

[optional body]

[optional footer(s)]
```

**Types:** `feat`, `fix`, `refactor`, `style`, `chore`, `docs`, `test`, `ci`, `build`, `perf`

**Scope:** the area of the codebase affected, e.g. `(autocomplete-select)`, `(pay-merchant)`, `(auth)`, `(navigation)`. Infer it from the file path.

**Description:** imperative, lowercase, no period at the end.

**Every line in the commit message must be under 72 characters.**

**Examples — single change:**
```
feat(autocomplete-select): add favorites strip component
fix(autocomplete-select): correct theming in dropdown styles
refactor(pay-merchant): extract schema into separate file
chore(push-and-pull): add favorites hook
```

**Example — multiple changes in one file (use bullet body):**
```
refactor(bulk-withdraw): Math.floor savingsAvailable amount:
  - fix 'Successs' typo, rename it to 'success'
  - rename translation param 'count' to 'size'
```

When a file has several distinct changes, list each as a `-` bullet
in the body. Keep the subject line (first line) under 72 characters
and each bullet line under 72 characters too.

Breaking changes go in the footer: `BREAKING CHANGE: <description>`

---

## Commit rules

1. **One file per commit** — stage and commit exactly one file at a time.
2. **Backdating (optional)** — if a `YYYY-MM-DD HH:MM` argument is
   provided, use it as the timestamp for the first commit (randomize
   seconds). Increment by a random 10–20 minutes (random seconds too)
   for each subsequent commit. Use the provided time as-is regardless
   of working hours — do not clamp or adjust it.
   If no argument is passed, commit normally — do not set
   `GIT_COMMITTER_DATE` or `--date`.
3. **Backdated commit command format:**
   ```bash
   GIT_COMMITTER_DATE="2026-03-20T09:14:37+02:00" \
     git commit --date="2026-03-20T09:14:37+02:00" \
     -m "feat(autocomplete-select): add favorites strip"
   ```
4. **Normal commit command format (no argument):**
   ```bash
   git commit -m "feat(autocomplete-select): add favorites strip"
   ```
5. **No Co-Authored-By trailer** — do not add any trailers to the
   commit message.
6. **Skip scratch files** — do not commit files like `ANALYSIS.md`,
   `IMPROVEMENT.md`, `*.tmp`, or anything inside `docs/` that are
   clearly exploratory notes.
7. **Stage untracked files first** — run `git add <file>` before
   committing untracked files.
8. **Deep-read the diff before writing the message** — you MUST
   run `git diff HEAD -- <file>` and read the **full output**
   before crafting the commit message. For untracked/new files,
   read the **entire file content** instead. Base the commit type,
   scope, and description on the **actual lines changed**, not the
   filename alone. If the diff contains multiple distinct changes,
   use a bullet body instead of a one-liner subject.

---

## Steps

1. Run `git status` to get the full list of modified (`M`) and
   untracked (`??`) files.
2. Filter out files that match the skip list above.
3. If an argument was passed, parse it as the first commit timestamp
   (randomize the seconds). Use it as-is — do not adjust for working
   hours. Otherwise, no timestamp manipulation.
4. For each file in order:
   a. Stage it: `git add <file>`
   b. Run `git diff HEAD -- <file>` and read the **full diff
      output**. For new/untracked files, read the **entire file**.
      Analyze the actual lines added, removed, or changed to craft
      an accurate commit message.
   c. Build the commit command — backdated if argument was provided,
      normal otherwise.
   d. Run the commit.
   e. If backdating, add a random 10–20 min gap (random seconds) to
      the timestamp for the next commit.
5. After all commits, run `git log --oneline -20` to show the result.
