---
name: pr-review
description: >
  Structured pull request review with inline commenting, approval, and merge capabilities.
  Use this skill when the user mentions PR review, pull request comments, code review,
  merge a PR, approve a PR, review this PR, add a comment on the PR, merge it, approve and merge,
  or wants feedback on a pull request. Also trigger when the user references a PR number or branch
  and wants to understand, comment on, or act on it.
---

# PR Review — Comment, Approve, Merge

Structured PR review workflow with commenting and merge capabilities.

**Prerequisite**: Verify `gh` CLI is installed and authenticated:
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

If the user asks for a specific action only, skip the full review pipeline:

- "Merge this PR" / "merge it" → Jump to Step 4 (with safety checks)
- "Approve this PR" → Load context (Step 1), post approval (Step 3)
- "Add a comment on PR #X" → Load context (Step 1), post comment (Step 3)
- "What does this PR do?" → Load context (Step 1), provide overview only (Step 2a)
- "Review this PR" / full review → Run all steps

---

## Step 1: Load PR Context

```bash
# Get PR details
gh pr view <pr-number-or-branch> --json title,body,author,state,isDraft,mergeable,reviewDecision,statusCheckRollup,files,reviews,comments

# Get the diff
gh pr diff <pr-number>

# Get CI status
gh pr checks <pr-number>
```

If no PR number given, detect from current branch:
```bash
gh pr view --json number,title,url
```

## Step 2: Structured Review

Analyze the PR across these dimensions:

### 2a. Change Overview
- Summarize what the PR does in 2-3 sentences
- List files changed grouped by category (source, tests, config, docs)
- Flag large files (>300 lines changed) for extra attention

### 2b. Code Quality
For each changed file, check:
- **Logic correctness**: Does the code do what the PR description says?
- **Edge cases**: Null checks, empty arrays, boundary conditions
- **Error handling**: Are errors caught and handled appropriately?
- **Naming**: Are variables/functions named clearly?
- **Duplication**: Does this duplicate existing code that could be reused?

### 2c. Test Coverage
- Are there new/updated tests for the changes?
- Do tests cover happy path AND error cases?
- Are there integration tests if the change crosses boundaries?

### 2d. Security & Performance
- SQL injection, XSS, or other injection risks
- Authentication/authorization changes reviewed carefully
- N+1 queries or expensive operations in loops
- Secrets or credentials in the diff

### 2e. CI Status
- Are all checks passing?
- If checks are failing, diagnose why

### 2f. Draft PR Handling

If the PR is in draft state (`isDraft: true`):
- Skip merge options entirely — drafts cannot be merged
- Adjust review tone to be exploratory ("early feedback") rather than gate-keeping
- Focus on architecture, approach, and design rather than nitpicking style or naming
- Mention if the PR looks ready to mark as "Ready for review": `gh pr ready <pr-number>`

## Step 3: Post Review Comments

### Inline comments on specific lines:
```bash
# Determine the correct side:
# - "RIGHT" for lines added or modified (shown on the right side of the diff)
# - "LEFT" for lines deleted (shown on the left side of the diff)
# Use the diff context to pick the right side.

SIDE="RIGHT"  # default for additions/modifications
# If commenting on a deleted line, set SIDE="LEFT"

gh api repos/{owner}/{repo}/pulls/<pr-number>/comments \
  -f body="<comment>" \
  -f path="<file-path>" \
  -f commit_id="$(gh pr view <pr-number> --json headRefOid -q .headRefOid)" \
  -F line=<line-number> \
  -f side="$SIDE"
```

### General PR comment:
```bash
gh pr comment <pr-number> --body "<comment>"
```

### Submit a formal review:
```bash
# Approve
gh pr review <pr-number> --approve --body "LGTM! <summary>"

# Request changes
gh pr review <pr-number> --request-changes --body "<feedback>"

# Just comment (no approval/rejection)
gh pr review <pr-number> --comment --body "<feedback>"
```

## Step 4: Merge (if requested)

Before merging, verify:
1. All CI checks pass: `gh pr checks <pr-number>`
2. Review status is approved: check `reviewDecision` from Step 1
3. No merge conflicts: check `mergeable` from Step 1

```bash
# Merge with merge commit (preserves history)
gh pr merge <pr-number> --merge --body "Merge PR #<number>: <title>"

# Or squash merge (clean history)
gh pr merge <pr-number> --squash --body "<combined commit message>"

# Or rebase merge (linear history)
gh pr merge <pr-number> --rebase
```

**Always confirm with the user before merging.** Present:
- Merge method recommendation based on repo conventions (check recent merge commits)
- CI status summary
- Any unresolved review comments

If the user says "merge it" without specifying a method:
```bash
# Check repo's default merge method by looking at recent merges
git log --oneline --merges -5
# If mostly merge commits → --merge
# If mostly single-commit merges → --squash
# If linear history → --rebase
```

## Step 5: Post-Merge Cleanup

After successful merge, offer to:
```bash
# Delete the remote branch
gh pr view <pr-number> --json headRefName -q .headRefName | xargs -I {} git push origin --delete {}

# Switch back to main and pull
git checkout main && git pull

# Delete local branch
git branch -d <branch-name>
```

---

## Safety Rules

- **NEVER merge without explicit user confirmation**
- **NEVER force-push** to main/master/develop
- Always check CI status before approving or merging
- If unsure about a merge conflict resolution, ask the user
- When posting review comments, be constructive and specific — suggest fixes, don't just point out problems
