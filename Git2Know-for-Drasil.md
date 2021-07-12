Last Updated: July 12th, 2021

# Contents
- [Working with `git`](#working-with-git)
    - [Cloning A Repository](#cloning-a-repository)
    - [Commits](#commits)
    - [Undo Commits]
    - [Pull Requests](#pull-requests)

# Working with `git`
## Cloning A Repository

You can create a “local” version of a remote repository to work in by cloning it:
```
git clone <http link to repo>
```
This will create a new folder (a “clone” of the repo) in the directory you are working in. The newly cloned repository will become the place where you can modify and run code.


## Commits

Commits are different versions of the repository. They are basically “screen grabs of different stages of the code as you progress”. A new commit updates a repository with changes made that differ from the last commit.

Making a commit to a repository
1. Stage commit. This will set up your files so that they may be committed to the repository. Any files that are unstaged (even if they have changes) will not be included in the commit. To stage a file, use:
    ```
    git add <relative path to file>
    ```
    To stage all modified files: 
    ```
    git add -u
    ```

2. Creating a commit. This step will actually apply your changes to your local repository. Use the following function to commit your changes (after they have been staged):
    ```bash
    git commit -m "meaningful message to communicate changes made"
    ```
3. Pushing commits to a remote repository. This will create or update an identical branch to the repository you initially `cloned` from. For others to see the changes you made, push them to remote repository by using:
    ```
    git push
    ```
    If it is your first time pushing a new branch to the remote repository, you may have to use the following command instead:
   ```
   git push -u origin yourBranchName
   ```
4. Pulling from the remote repository. When others make changes, `git pull` syncs your local version with any changes made to the remote repository. 


## Oops, how do I undo a commit?!? 
One of the following commands may help if you find you made some changes to a commit that you want to revert.
- `git log <branchName> --oneline` (view log of all commits made and their hashes) 
- `git checkout <#commitHash>` (view specific commit in detail) 
- `git checkout <branchName>` (back to branch to undo commit) 
 ### It’s on my local repo! 
- `git reset –hard <#commitHash>` (reset commit history) 
 ### I pushed it to the remote repo! 
- `git revert <#commitHash>` (creates inverse commit to commit #commitHash)  


## Pull Requests 

- make sure your master branch is up to date by switching to it and using `git pull` 
- from there, create a new branch: `git checkout -b <branch-name>` 
- make the needed changes in that branch. 
- create commit as previously explained. 
- push branch to master: `git push -u origin <branch-name>` 
- if the branch has already been pushed to master, using `git push` will work as well 
- Go to the home page of the repo you’re working on and click “create pull request” for the branch you just pushed.  
- Add a title and appropriate description. 
- If your changes were made in response to an issue, add to the comments one of the following: 
  - `Closes Issue #IssueNumber` (this option will close the issue when your changes are merged) 
  - `Contributes to #IssueNumber` (this option will not close the issue, but will still link it to the PR) 


## How to fix merge Conflicts 

- perform `git pull` on master 
- use `git switch` to get into the desired branch 
- call `git merge master` to merge any new changes from master into your current branch 
- your terminal should now tell you if there are any merge conflicts 
- if so, see the conflicts were found 
- follow the link to the file with conflicts. 
- you will see a block of code with: 

```
<<<<<<< 
current changes (new changes from master)
(If you’re in VSCode this will be highlighted green.) 
======= 
incoming changes (changes you just made on your branch)
(If you’re in VSCode this will be highlighted blue.) 
>>>>>>>
```

- At this point you can now look through and edit the code by hand to combine the current changes and the changes you made to resolve the conflict. After editing, you can chose to accept either “incoming changes” or “current changes”. 
- `git add . or git add *` 
- `git commit -m “hand merge”` 
- `git push`


## MacOS terminal need2know

`pwd` - "print working directory": prints the file path you're working in.
cd -
- `cd` or `cd~` : to home directory
- `cd <folder name>` : to given folder 
- `cd ..` : move down once to parent folder 
- `cd ../..` : move down twice (`cd../../..` moves thrice, and so on.) 
- `ls`- shows everything in folder you’re in 
- `clear`- clears terminal 
- `mkdir- mkdir <folder name>` makes directory 
- `open`- opens a given file 
- `history`- show commands run in terminal session 
- `cat`- shows contents of particular file cat /Desktop/new-folder/new-file 
- `git init`- initializes an empty git repository in selected file 

### example code for opening a new project: 

`cd ~/ Desktop` 
`mkdir myproject` 
`cd myproject/`
`git init`


## Windows/git bash terminal need2know 

Most of the commands using git bash are similar to that of Unix style operating systems (Mac OS and Linux). Git bash is a different terminal than the default PowerShell command line from Windows and will need to be downloaded from the web. However, not all Unix commands work in the Windows git bash shell. It is only meant as a light wrapper to interact using git. For example, open and rev do not work. If a certain command does not work, it may not be available for Windows OS. 


## Additional (git)

Add file `.gitignore` to tell git what file patterns to ignore. 

(macOS might have to unhide files beginning with a “.”) 

`git status` : displays paths with differences between the current repo and last commit. 

(shows all files with changes made after last commit/push)  

`git branch` : shows a list of all the current branches in your local repo 

`git cherry-pick` : <commit-hash> move a specific commit to the new branch 

`git pull` : updates your local branch with any changes made in the remote branch 

To start a new branch: 
- git checkout master
- git pull 
- git checkout -b (your new branch name) 

`git checkout <>` 

`git push --set-upstream origin <new branch name>`: for pushing your local branch if a corresponding branch does not already exist on your upstream repo.  
or git push -u <new branch name> 

git reset -–hard origin/ master : run on master branch to reset to upstream master. 

`make clean` (runs make from scratch by stack clean in all directions) 

`git clone <link to repo>` 

`git branch -d <local-branch>` to delete a branch. 

`git add <file-name extension>` adds specific modified file 

`git add .` add all modified files 

`git add -u` looks at all the already tracked files and stages the changes to those files if they are different or if they have been removed

`grep "item" -r * --include *.hs` or `grep "item" -rw * --include *.hs` helps find all instances in Drasil of the item you’re looking for. The second one will search for occurrences of only the full word. You can also add a --color flag before the first * to make finding even easier. 
- put `*.hs` in `“”` if you’re using mac OS.


## Renaming a branch you already pushed to master

`git branch -m new-name` (must currently be on that branch) -> alternatively:
`git branch -m old-name new-name` (if you’re not on that branch) 
`git push origin :old-name new-name` 
`git push origin -u new-name`
 

## [General Helpful VSCode Shortcuts](https://github.com/JacquesCarette/Drasil/wiki/New-Workspace-Setup#general-helpful-vscode-shortcuts) 


## DONT'S 

- don’t write lines more than 80 characters long. 
- don’t add too many blank lines (no more than 1 or 2) 

## Avoidable Issues 
I’ve made changes to the code, but the program says there’s nothing to commit? 
- might seem obvious but don’t forget to save your changes! CTRL+S