Welcome to the mlh-final-project wiki!

Git workflow:
1. Create issue on GH
2. Create branch with name `<issue#>-<description>`
3. Checkout to branch, make changes, commit
4. Push to remote branch with same name (`git push -u origin [branch]`)
5. Merge branch on GH, closing issue, and delete branch on GH after
6. Update local copy with `git pull origin main:main`
7. Checkout to `main` and delete local branch (optional)