On this page, some little helpers are documented which helped us during the course of the project:

### Refreshing .gitignore updates, if not automatically done
After committing and pushing the updated .gitignore file, the repository is not updated accordingly.

    `git rm -r --cached .`

    `git add .`

    `git commit -m "fixed untracked files"`

    `git push --set-upstream origin master`
