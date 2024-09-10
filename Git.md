# Git
## Clone
`git clone <repository-url>`

Copies a remote repository to your local machine.
## Pull
`git pull`

Fetches the latest changes from the remote repository and merges them into your current branch.
## Checkout Development Branch
`git checkout dev`

Switches to the dev branch.
## Checkout Feature Branch
`git checkout -b feature/branch-name`

Creates and switches to a new feature branch based on the current branch.
## Add
`git add .`

Stages all changes in the working directory for the next commit.
## Commit
`git commit -m "Your commit message"`

Saves the staged changes to the local repository with a descriptive message.
## Undo Commit
`git reset --soft HEAD~<n>`

Undoes the last _n_ commits but keeps the changes in the working directory.
## Push
`git push`

Pushes your local commits to the remote repository for the specified branch.

`git push --set-upstream origin <branch-name>`

For first time pushing from a new branch, will need to run this to create and link the local branch to the remote repository.
## Pull Request