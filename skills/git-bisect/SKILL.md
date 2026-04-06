---
name: git-bisect
description: >
  Automated git bisect for hunting regressions. Use this skill when the user mentions git bisect,
  finding which commit broke something, regression hunting, or when debugging reveals a regression
  that needs to be traced to a specific commit. Also trigger when the user says "this used to work",
  "when did this break", or wants to understand what changed between two points in history.
  Use proactively when a bug appears to be a regression.
---

# Git Bisect — Regression Hunting

Automated bisect workflow to find the exact commit that introduced a regression.

**Prerequisite**: Verify `gh` CLI is installed and authenticated (needed for PR lookups):
```bash
gh auth status 2>/dev/null
if [ $? -ne 0 ]; then
  if ! command -v gh &>/dev/null; then
    echo "gh CLI is not installed."
    echo ""
    echo "Install it with one of:"
    echo "  macOS:   brew install gh"
    echo "  Ubuntu:  sudo apt install gh"
    echo "  Windows: winget install GitHub.cli"
    echo "  Other:   https://cli.github.com/manual/installation"
    echo ""
    echo "Then authenticate: gh auth login"
  else
    echo "gh CLI is installed but not authenticated."
    echo "Run: gh auth login"
  fi
fi
```
If not installed, walk the user through installation for their platform, then `gh auth login`.

---

## Scope Control

If the user already knows the bad commit or just wants a specific step:

- "What did commit X break?" → Skip bisect, jump to Step 4 (Analyze the Culprit)
- "Bisect between X and Y" → Skip boundary questions in Step 1, go straight to Step 3
- "Revert the commit that broke Z" → Run bisect, then jump to fix suggestion (Step 6)

---

## Step 1: Establish Boundaries

Ask the user (or infer from context):
1. **Bad commit**: Where the bug exists (default: `HEAD`)
2. **Good commit**: Last known working state (a tag, commit SHA, or relative ref like `HEAD~20`)
3. **Reproduction command**: A command that exits 0 for good and non-zero for bad

If the user doesn't have a reproduction command, help them create one:
- For test failures: `npm test -- --grep "test name"` or `pytest path/to/test.py::test_name`
- For build failures: `npm run build` or `make`
- For runtime behavior: help write a small script that asserts the expected behavior

## Step 2: Preserve Working State

Before starting bisect, save any uncommitted work:
```bash
# Stash uncommitted changes (including untracked files)
if [ -n "$(git status --porcelain)" ]; then
  git stash push -u -m "auto-stash before bisect $(date +%s)"
  echo "Stashed uncommitted changes. Will restore after bisect."
fi
```

## Step 3: Automated Bisect

```bash
# Start bisect
git bisect start

# Mark boundaries
git bisect bad <bad-commit>
git bisect good <good-commit>

# If we have a repro command, automate it
git bisect run <reproduction-command>
```

If automated bisect isn't possible (manual testing needed):
```bash
git bisect start
git bisect bad <bad-commit>
git bisect good <good-commit>
# Then for each step:
# 1. Run the test / check behavior
# 2. Report: git bisect good OR git bisect bad
# 3. Repeat until bisect identifies the commit
```

## Step 4: Analyze the Culprit

Once bisect identifies the first bad commit:

```bash
# Show the breaking commit
git show <culprit-sha> --stat
git show <culprit-sha>

# Show context: what was the commit part of?
git log --oneline --graph <culprit-sha>~3..<culprit-sha>~-3

# Check if it was part of a PR
gh pr list --search "<culprit-sha>" --state merged
```

Present findings:
- **Commit**: SHA, author, date, message
- **Files changed**: List with +/- line counts
- **Root cause analysis**: Read the diff and explain what likely caused the regression
- **Associated PR**: Link if found

## Step 5: Clean Up & Restore

```bash
git bisect reset

# Restore stashed changes if we stashed in Step 2
if git stash list | grep -q "auto-stash before bisect"; then
  git stash pop
  echo "Restored uncommitted changes."
fi
```

## Step 6: Suggest Fix

Based on the analysis:
- If the commit is a clear mistake → suggest a revert: `git revert <sha>`
- If the commit is correct but incomplete → suggest what's missing
- If the commit exposed a pre-existing issue → explain the deeper problem

If a fix is needed, offer the full cycle:

1. **Create fix branch**: `git checkout -b fix/<issue-description>`
2. **Apply fix** (revert or targeted fix)
3. **Push and create PR**: `gh pr create --title "Fix: <description>" --body "<bisect findings and fix explanation>"`
4. **Review the PR** using the `pr-review` skill
5. **Ask user** to confirm and merge

---

## Safety Rules

- **NEVER force-push** to main/master/develop
- Preserve the user's git state: stash uncommitted changes before bisect, restore after
- If unsure about a merge conflict resolution, ask the user
