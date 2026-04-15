---
name: commit
description: "Analyze diffs, stage files, and generate descriptive commit messages using Conventional Commits format. Use when ready to commit staged or unstaged changes, write a commit message, save changes, or check in code."
allowed-tools: Bash(git add:*), Bash(git status:*), Bash(git commit:*), Bash(git branch:*), Bash(git diff:*), Bash(git log:*)
---
# Commit Changes

This skill creates git commits for changes made during the current session. Commits are authored solely by the user with no AI attribution, co-author lines, or "Generated with Claude" messages.

## Process:

1. **Assess changes:**
   - Review the conversation history to understand what was accomplished
   - Run `git status` to see current changes
   - Run `git diff` to understand the modifications
   - Determine whether changes should be one commit or multiple logical commits

2. **Plan commits:**
   - Identify which files belong together in logical, atomic groups
   - Draft clear, descriptive commit messages focused on why the changes were made, not just what

3. **Stage files:**
   - Add files using: `git add "<file-path>"` (always quote the exact file path)
   - Confirm staging with `git status`

4. **Compose the commit message:**
   - Get current branch name: `git branch --show-current`
   - Extract issue number from branch name (first part before the dash)
   - Detect issue tracker:
     - If branch starts with `hey-` → Linear issue (format: `HEY-123`)
     - Otherwise → GitHub issue (format: `#123`)
   - Format: `<type>[optional scope]: <description> <issue-ref>`
   - Types: `feat`, `fix`, `docs`, `style`, `refactor`, `perf`, `test`, `build`, `ci`, `chore`
   - Description: lowercase, imperative mood ("add" not "added"), no period at end
   - Examples:
     - Linear: `feat(dashboard): add user dashboard with profile management HEY-123`
     - GitHub: `fix(media): handle multiple file types in upload validation #45`
     - Linear: `refactor(auth): simplify token validation logic HEY-78`
     - GitHub: `docs(api): update authentication endpoint documentation #92`

5. **Execute commit:**
   - Run: `git commit -m "FORMATTED_MESSAGE"`
   - Confirm success with `git status`

6. **Multiple commits:**
   - Repeat steps 3-5 for each additional logical commit
   - Confirm no uncommitted changes remain with `git status`
   - If nothing remains, exit with `echo "No changes to commit"`
