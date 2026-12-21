# Git & GitHub Quick Notes

## Basic Open-Source Workflow

### 1. Fork the Repository
Create a copy of the original repository in your GitHub account.

### 2. Clone Your Fork
```bash
git clone https://github.com/praveenrp23/<repo-name>.git
cd <repo-name>
```

### 3. Create a New Branch
```bash
git checkout -b fix/<short-description>
```

### 4. Check Changes
```bash
git status
git diff
```

### 5. Stage and Commit Changes
```bash
git add <file-name>
git commit -s -m "fix(scope): short clear message"
```

The `-s` flag adds a sign-off to the commit.

### 6. Push Your Branch
```bash
git push --set-upstream origin fix/<short-description>
```

### 7. Create a Pull Request
Open a pull request on GitHub and respond to maintainer feedback.

## Important Git Concepts

- **Origin:** The remote pointing to your fork in this workflow.
- **Upstream:** The remote pointing to the original repository.
- **Branch:** An independent line of development.
- **Commit:** A recorded snapshot of changes.
- **Pull Request:** A request to merge changes into another branch.

## After a PR Is Merged

- Delete the temporary feature branch if it is no longer needed.
- Sync your fork with the original repository.
- Update your local main branch.

```bash
git checkout main
git pull origin main
```

## Lessons from My First Contribution

- PR: [#2158](https://github.com/S3DFX-CYBER/FindMyGSoC/pull/2158)
- Fixed HTML validation and accessibility issues.
- Ran `npm run lint` and `npm test`.
- Addressed maintainer review feedback.
- Learned to understand changes before committing.
- Avoided unnecessary changes outside the issue scope.

## Next Topics to Learn

- [ ] Syncing a fork with upstream
- [ ] Resolving merge conflicts
- [ ] Using git stash
- [ ] Using git commit --amend
- [ ] Interactive rebase and squashing commits
