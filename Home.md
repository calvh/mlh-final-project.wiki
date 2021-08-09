Welcome to the mlh-final-project wiki!

## Git workflow for new branch
1. Create issue on GH
2. Update local `main` branch to latest `git checkout main && git pull`
3. Create branch with name `issue_number-description` and switch to it e.g., `git checkout -b 42-my-new-branch`
4. Make changes and stage them e.g., `git add newfile.js`
5. Check that the appropriate files are staged `git status`
6. Commit the changes e.g., `git commit -m "Fix bug with login"`
7. (optional) If branch is outdated, rebase OR merge with `origin/main` `git rebase origin/main` OR `git merge origin/main`
8. Push to remote branch with same name e.g., `git push -u origin 42-my-new-branch`
9. Merge branch on GH, closing issue, and delete branch on GH after
10. Update local copy with `git pull origin main:main`
11. (optional) Checkout to `main` and delete local branch e.g., `git checkout main && git branch -d 42-my-new-branch`

## Updating your branch while it is still in progress

If you are currently working on a branch but would like to update your `main` branch to the latest:

1. Commit or stash your changes e.g., `git commit` OR `git stash`
2. Checkout to `main` e.g., `git checkout main`
3. Fetch and merge latest changes e.g., `git fetch && git merge` OR `git pull`
4. Go back to your branch e.g., `git checkout 42-my-branch`
5. Do a rebase or merge to update your branch with the latest `main` e.g., `git rebase main` or `git merge main`
6. (optional) If you stashed your changes, apply them e.g., `git stash apply`

For steps 5 and 6 you might have to resolve some conflicts. Usually you want to keep your own changes since they are the latest changes. If you are confused, please discuss with your group on which changes to keep.