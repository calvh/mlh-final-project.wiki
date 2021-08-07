Welcome to the mlh-final-project wiki!

Git workflow:
1. Create issue on GH
2. Create branch with name `<issue#>-<description>` and switch to it e.g., `git checkout -b 456-my-new-branch`
3. Make changes, commit e.g., `git add newfile.js && git commit -m "Add newfile.js to fix stuff"`
4. (optional) If branch is outdated, rebase/merge with `main` e.g., `git rebase origin/main` OR `git merge origin/main`
5. Push to remote branch with same name (`git push -u origin [branch]`)
6. Merge branch on GH, closing issue, and delete branch on GH after
7. Update local copy with `git pull origin main:main`
8. (optional) Checkout to `main` and delete local branch e.g., `git checkout main && git branch -d 456-my-new-branch`