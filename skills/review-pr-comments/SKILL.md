---
name: review-pr-comments
description: "Review pull request code review comments and address feedback on PR #$ARGUMENT$. The agent resolves review comments, applies suggested code changes, dismisses or acknowledges feedback, and documents decisions for the specified pull request."
allowed-tools: Bash(gh pr:*), Bash(gh api:*), Bash(git checkout:*), Bash(git pull:*), Read, Edit, MultiEdit, Write
---

# Review PR Comments for PR #$ARGUMENT$

## Primary Task
The agent retrieves the latest review comments from PR #$ARGUMENT$, categorizes each feedback item, and guides the user through triaging and implementing changes.

## Step-by-Step Instructions

### 1. Fetch PR Review Comments

The agent fetches all review comments and organizes them by category.

```bash
# Get all review comments with full context
gh api repos/{owner}/{repo}/pulls/$ARGUMENT$/reviews --jq '.[].body'

# Get inline review comments
gh api repos/{owner}/{repo}/pulls/$ARGUMENT$/comments --jq '.[] | {path: .path, line: .diff_hunk, body: .body}'

# View PR details and all comments
gh pr view $ARGUMENT$ --comments
```

**Validation**: Confirm the API calls returned valid JSON and at least one review exists. If no reviews are found, notify the user and stop.

### 2. Check Out the PR Branch

The agent checks out the PR branch directly:

```bash
gh pr checkout $ARGUMENT$
```

**Validation**: Confirm the checkout succeeded by verifying the current branch matches the PR branch name (`git branch --show-current`).

### 3. Categorize and Present Feedback

The agent organizes each feedback item into one of these categories:

- **Critical**: Security vulnerabilities, bugs, or breaking changes requiring immediate action
- **Code Quality**: Performance improvements, maintainability, or best-practice violations
- **Style/Convention**: Formatting, naming, or documentation issues
- **Suggestions**: Optional improvements or alternative approaches

For each item, the agent presents: the category, the file and line affected, the reviewer's comment, and a recommended action.

### 4. Plan and Implement Accepted Changes

For feedback the user accepts, the agent:

1. Prioritizes changes by impact (critical first) and groups related changes
2. Identifies dependencies between changes to determine safe ordering
3. Applies each change using Edit/MultiEdit, verifying the modification compiles or passes lint where applicable
4. Stages and commits changes with clear messages referencing the review feedback

### 5. Document Decisions in the PR

The agent posts a summary comment on PR #$ARGUMENT$ covering:

- Each feedback item and whether it was accepted, declined, or deferred
- Rationale for declined items
- List of commits implementing accepted changes

```bash
# Post the decision summary as a PR comment
gh pr comment $ARGUMENT$ --body-file decisions.md
```

## GitHub CLI Reference

### Responding to Reviews
```bash
# Reply to a specific review comment thread
gh api repos/{owner}/{repo}/pulls/$ARGUMENT$/comments/{comment_id}/replies \
  --method POST \
  --field body="Response text"

# Post a general PR comment
gh pr comment $ARGUMENT$ --body "Comment text"

# Post a comment from a file
gh pr comment $ARGUMENT$ --body-file comment.md
```

### Inspecting the PR
```bash
# View PR details and status
gh pr view $ARGUMENT$

# View the PR diff
gh pr diff $ARGUMENT$

# Check PR status and CI checks
gh pr checks $ARGUMENT$
```
