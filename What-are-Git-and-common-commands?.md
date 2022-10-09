# Git

In simple words, git is a version-control system for tracking changes in computer files and coordinating work on those files among multiple people.

You can find detailed documentation of Git from [here](https://git-scm.com/about).

Common Git Commands## 

* ## git init

This command turns a directory into an empty Git repository. This is the first step in creating a repository. After running git init, adding and committing files/directories is possible.

`$ cd /Users/computer-name/Documents/website`

`$ git init`

* ## git add
Adds files in the to the staging area for Git. Before a file is available to commit to a repository, the file needs to be added to the Git index (staging area). There are a few different ways to use git add, by adding entire directories, specific files, or all unstaged files.

`$ git add <file or directory name>`

* ## git commit

Record the changes made to the files to a local repository. For easy reference, each commit has a unique ID.

It’s best practice to include a message with each commit explaining the changes made in a commit. Adding a commit message helps to find a particular change or understanding the changes.

`$ git commit -m "Commit message in quotes"`

* ## git status

This command returns the current state of the repository.

`$ git status`

* ## git branch

To determine what branch the local repository is on, add a new branch, or delete a branch.

Create a new branch
`$ git branch <branch_name>`

List all remote or local branches
`$ git branch -a`

Delete a branch
`$ git branch -d <branch_name>`

* ## git checkout

To start working in a different branch, use git checkout to switch branches.

Checkout an existing branch
`$ git checkout <branch_name>`

Checkout and create a new branch with that name
`$ git checkout -b <new_branch>`

* ## git merge

Integrate branches together. git merge combines the changes from one branch to another branch.

Merge changes into current branch
`$ git merge <branch_name>`
