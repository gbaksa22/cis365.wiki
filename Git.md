## Clone
`git clone <repository-url>`

Copies a remote repository to your local machine.

To find the repository URL in GitHub, follow these steps:

1. Go to the **main page** of your repository on GitHub.
2. At the top of the page, right next to the repository name, you’ll see a **green "Code" button**.
3. Click the **"Code"** button, and a dropdown will appear showing the repository URL.
   - You can choose between **HTTPS**, **SSH**, or **GitHub CLI** formats.
4. Copy the URL from there to use for cloning or other Git operations.

## Pull
`git pull`

Fetches the latest changes from the remote repository and merges them into your current branch.
## Checkout Existing Branch
`git checkout <branch-name>`

Switches to existing branch.
## Checkout New Branch
`git checkout -b <branch-name>`

Creates and switches to a new branch based on the current branch.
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
## Merge
`git checkout main`

First ensure you are on the main branch.

`git merge <branch-name>`

Merge your changes to the main branch.

## Delete
`git branch -d <branch-name>`

Once a branch has been merged to main, it can be deleted.
