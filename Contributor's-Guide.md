### Introduction
This wiki lays out guidelines and advice for contributing to Drasil. 
As a (grad/undergrad) student, it would be helpful if you please start by reading these pages to get a feel for how Drasil's contributions should work. If you are going to skim this wiki, **please** read the [Getting Started](https://github.com/JacquesCarette/Drasil/wiki/Contributor's-Guide#getting-started) section, [Important Notes](https://github.com/JacquesCarette/Drasil/wiki/Contributor's-Guide#important-notes-windows-users-read-this) section (a **must** for Windows users) and/or the [Issue/Error Fixes](https://github.com/JacquesCarette/Drasil/wiki/Contributor's-Guide#issueerror-fixes) section at the very least.
If you have any questions, feel free to reach out to either [Dr. Carette](https://github.com/JacquesCarette) or [Dr. Smith](https://github.com/smiths), the supervisors.

We're looking to expand this page to be a useful guide for all contributors.
If you have any requests or suggestions, please contact us.

### Table of Contents
1. [Getting Started](#getting-started)
   - Haskell Installation/Setup Instructions + Tutorial
2. [Haskell](#haskell)
3. [Important Notes (Windows Users read this!)](#important-notes-windows-users-read-this)
   - Information on Git Bash App
4. [GitHub](#github)
   - GitHub Branching and Pull Requests Info
5. [Issue Tracking](#issue-tracking)
   - Issue Tracking Specifics
6. [Coding Style](#coding-style)
   - Preferred Coding Style Specifics for Contributions
7. [Make and Drasil Packages](#make-and-drasil-packages)
   - Make and Drasil Package Specifics
8. [Desired Workflow](#desired-workflow)
   - Desired Workflow Specifics
9. [Issue/Error Fixes](#issueerror-fixes)
    - see this for common error fixes
10. [LaTeX](#latex)
    - Latex Installation/Setup Instructions + Tutorials + Free Online Editor
11. [Papers and Other Reads](#papers-and-other-reads)
    - texts related to the Drasil framework

### Getting Started
- follow the README's [Quick Start](https://github.com/JacquesCarette/Drasil#quick-start) instructions
- take this [Contributor's Test](https://github.com/JacquesCarette/Drasil/blob/master/doc/Contributor's%20Test/ContributorTest.pdf) to gauge your understanding of git and other Drasil-related topics (**highly recommended** for future contributors)
   - use this to help determine your potential areas of improvement in the skills and knowledge needed for working with the software development infrastructure around Drasil

### Haskell
- If you haven't already done so, you should install the latest version of the Haskell Platform from https://www.haskell.org/platform/.
- An excellent introductory text for Haskell is available at http://learnyouahaskell.com/
- Lensing is used throughout Drasil, and since it is a very new and complex, the following link provides a great summary of the subject: [Basic Lensing](https://www.schoolofhaskell.com/school/to-infinity-and-beyond/pick-of-the-week/basic-lensing)

### Important Notes (Windows Users read this!)
- if you are using the Git Bash App (on Windows), remember to **always** run the command `chcp.com 65001` or `chcp 65001` each time you open an instance of git bash. This will set the encoding of the terminal to UTF-8. This is required because unicode symbols are in the Drasil source code. This is how Drasil handles Greek letters.

### GitHub
- [Cherry-picking](https://stackoverflow.com/questions/34027850/how-to-pull-request-a-specific-commit)
    - Make sure you are on the branch you want to apply the commit to using `git checkout` and execute `git cherry-pick <commit-hash>`, where `commit-hash` is the commit you'd like to move to the new branch.
- Branching
   - Creating a new branch: As you will be working with multiple branches, ensure you are on the master branch before creating a new branch. Execute the following commands in sequence: `git checkout master`, `git pull` and `git checkout -b (your new branch name)`. This ensures your new branch is created from an up-to-date master branch.            
    - For changes that are unlikely to break anything, it's ok to have a "long lived" branch (2-3 days) that accumulate commits. Once you're done, you then submit a pull request.
    - For changes that are likely to conflict, make small edits, update stable, commit, then merge master to your branch. Make sure to separate non-cohesive changes in different commits, in order to document what changed where. Constantly keep your branch up to date with master, to minimize conflicts.
- Creating Pull Requests
    - You should avoid submitting a pull request then keep adding commits to it. You should be doing that work locally instead, and submit a pull request when it is ready to be merged.
    - Remember to also link related issues, so that others can know what is motivating the pull request
    - However, **do not** manually link issues to pull requests; rather, in the PR description, write (at minimum, the required keywords, replacing #HASH with the issue hash):
      - "contributes to Issue #HASH" or "contributes to #HASH" -> links issue to PR, but doesn't close issue when PR is merged (required keywords: #HASH)
      - "closes Issue #HASH" or "closes #HASH" -> links issue to PR, and closes issue when PR is merged (required keywords: closes, #HASH)
- Merging Pull Requests:
    - **(Who should do it)** Please allow one of the supervisors to do the actual merge.
    - **(Dependent changes)** If your work requires the changes made to a branch that has not yet been merged into `master` (i.e. when creating multiple pull requests that are dependent on one another), refer to [this comment](https://github.com/JacquesCarette/Drasil/pull/2157#issuecomment-637079762) and [this comment](https://github.com/JacquesCarette/Drasil/pull/2157#issuecomment-637108852) for further clarification regarding how it should be done
    - **(Independent changes)** Independent changes should each get their own branch and pull request.
- In GitHub, Markdown can be used to annotate Issues, Pull Requests, Comments, Wiki pages, and any other documents. Here is a useful [Markdown Cheatsheet](https://github.com/adam-p/markdown-here/wiki/Markdown-Cheatsheet).
- Pruning branches: `git remote prune origin` deletes the refs to the branches that don't exist on the remote; by adding the `--dry-run` flag, one can view all the branches that will be pruned before the action is completed
- Deleting commits: 
    - From local machine: `git reset --hard x` where `x` is the commit id of the commit you want to restore your local repo to (i.e. everything after commit `x` will be removed).
- Commonly used GitHub commands: Below are some of the github commands you will often use while working on Drasil
  - `git push --set-upstream origin <new branch name>` : This is used to push your local branch if a corresponding branch does not already exist on the upstream repo.
  - `git reset --hard origin/master` : If your master branch is out of sync with upstream, run this command on your master branch to reset to upstream master.

#### GitHub Actions / Builds & Tests
We use GitHub Actions as a means of testing PRs to ensure that changes do not break our stable `master` branch.

- When you create a PR, GitHub Actions will automatically create a build for your branch at time of PR creation, and will also create a build/test for each commit you created on your source branch after PR creation.
- Alternatively, you may include `[workflow-trigger]` anywhere in a commit message to your source branch to have the GitHub Actions build & test script run on your source branch without having a PR around to automatically test it. 
- If you would like to manually run or re-run a workflow script, please visit the "Actions" tab's workflow dispatch area.
- Workflow runs are logged under the "Actions" tab. You may view your workflow run logs there for information about why your build succeeded/failed. These workflow runs will also be noted next to your commits in commit histories on GitHub and on related PRs.

### Issue Tracking
- Please include enough information in your issue so that the reader can respond to the issue without having to track down multiple sources. Some tips on how to do that include the following: 
    - Include excerpts of PDF/HTML documentation, especially annotated excerpts, when referring to output (desired or generated).
    - Highlighting specific portions of such screenshots helps text/discrepancies stand out to the reader.
    - Linking to related issues, pull requests, comments, and commit hashes is also really helpful for easy navigation through related and significant content and discussion in the repo.
    - If there are certain code segments you want to link to an issue, instead of copy-pasting it, permalink is another option. Please see [Creating a Permanent Link to a Code Snippet](https://help.github.com/articles/creating-a-permanent-link-to-a-code-snippet/) for more information.
    - Familiarizing yourself with working with markdown will be useful in allowing text in your issues to be easier to read. For instance, when recommending a solution (or otherwise inserting multiline code), mentioning the language of the code allows for syntax highlighting (e.g. in Haskell below:
``` Haskell
var :: String
var = "Hello"
```
)
- When **closing** an issue, please provide rationale and relevant links to other issues, PRs, or specific commit hashes. For instance, when something is considered fixed, please give a pointer to the fix, so that others can inspect your fixes.

### Coding Style
- Try to not make 'long' lines (i.e. lines should not be more than 80 characters wide)
- Please don't add too many blank lines, 1 to 2 are enough!

### Make and Drasil Packages
- `make clean` allows for make to be run from scratch (by running `stack clean` in all the directories)
- `make cleanArtifacts` (or `make clean_artifacts`) will clean your workspace, deleting all generated artifacts
- `make stabilize` lets you rapidly copy over any stable-breaking changes from the `build/` folder (`make <example>_stabilize` will allow you to do this for a specific example too)
- `make docs` builds the Haddock documentation for the full Drasil suite. Notably, it creates 2 folders `code/docs` and `code/docs/full`, respectively containing the external Haddock documentation and internal Haddock documentation (with all modules fully exposed). If you would like to preview what your documentation changes look like, you should open up the related `code/docs/index.html` or `code/docs/full/index.html` file in your web browser and navigate to the areas you're interested in.
- Bumping up version numbers in the `package.yaml` files:
    - The version number should be bumped up only by +0.0.1 in most circumstances.
    - It should be bumped up whenever a major change is (or multiple minor changes are) made to interfaces, such as any change to Language.Drasil.hs, or a change to the signature of any function that is exported there.
    - Please then also bump up the dependencies of the other packages, so that they will pick up the new version.

### Desired Workflow
- Wait until something is "complete" in a branch before making a pull request (PR). It's fine to have lots of work that is incomplete in a branch (even multiple branches), but PRs should be done when it is expected that they can be incorporated "right away" into master.
- Keep PRs as small as possible.
- Always make sure you're up to date with `master` when starting a new branch.
- Continuously keep your branch up to date with master, to keep merge conflicts to a minimum.
- **Making changes**
    - **All** changes made to the files in this repo should be "physics knowledge preserving". We have had issues where the easiest solution to get some particular knowledge into the DSLs for Drasil was to simplify the knowledge by removing assumptions, sources, derivations and links to other definitions (to name a few examples). There is some "filler" information in the manual documentation, but almost everything in there is there for a reason. It might not always be a good reason, but changes that remove physics should not be made unilaterally. A discussion is necessary in all cases, which is best documented in an issue tracker.
- **Renaming functions**
    - When renaming a function, it is best to find all instances of the function in the ```code``` directory and its subdirectories. Rename all instances and make sure that the ```make``` rule compiles.
- **Updating functions**
    - When updating a function's implementation, a good idea is to rename all original instances to something that is easily searchable, such as ```oldFunction```.
    - Then slowly integrate your new function by replacing old instances with new ones.
    - Make a few replacements, and then check to make sure nothing is broken, make any necessary updates to stable (as long as they are correct.)
- When coming up with an implementation of a feature/fix, the implementation details, as much as possible, should be hidden from the user. For example, instead of having a singular constructor that can take a `Nothing` value for an intentionally empty list or a `(Just xs)` for the list `xs`, (which lets the user input `(Just [])` which could be intentionally empty or not), it's a better idea to implement two constructors, one that doesn't take a list (and passes in `[]` behind the scenes), and one that takes a list and throws an error if its empty. This prevents the user from making a low-level mistake, when it should be enforced by Drasil.
- **Updating stable folder files**
    - The 'build' folder contains 'SRS' and 'Website' subfolders for each Drasil example, which contain the generated SRS in .tex and .html formats, respectively. Some examples also have a 'src' subfolder containing the generated source code for the example. After a successful build, the files in each example subfolder are updated to reflect the new changes. Ensure that any changed files are manually copied into the corresponding subfolders in the 'stable' folder to replace the old files. This is to ensure that 'stable' has the latest version of the build files. Here's how to go about this:
     - You will find any existing problems in the logs:
       1. Run `make` in your terminal.

       2. Look for; `diff --strip-trailing-cr -r -X ../.gitignore -x '*.txt' stable/<FileName> build/<FileName>/ > "logs/FileName"`

       3. View the log files and any non-empty files will show you were there are discrepancies between the stable & build files.

    - Place a copy of a specific build file (the one the logs showed there was a problem with) into the stable folder to replace the file. Commit and push these changes before a PR. This will help avoid Travis build failures or errors.
 
- **Important Tips:**
    - Remember, you can do multiple ```git add``` (staging changed files) before doing a single commit
    - This is especially good for pull requests involving changes to multiple files (e.g. Haskell scripts and stable folder files); this will help avoid Travis build failures or errors (see above Updating stable folder files section)

### Issue/Error Fixes
- Below are some of the commonly encountered issues or errors while coding in Drasil
1. I made changes to a file on my local branch and built, the build was successful but when I checked to see my changes in the .html file, the changes I made were not visible.
     - Try the following:
       - Make sure that your code change is valid and correct
       - run 'make stackArgs=-force-dirty, this command will your machine to recompile, using the packages on your local branch.
2. I made changes to Haskell and stable folder files on my local branch and built, the build was successfully, staged and committed all changed files (in one pull request), but Travis build tests failed
     - Try the following:
       - run the following commands to push possible compilation errors/warnings to make.log file (in /code/ folder):
        ```
       make clean
       make test >& make.log
       ```
       - check for errors/warnings in make.log file; remember that warnings are treated as errors in Travis builds, and must be corrected to pass the Travis build tests
       - refer to [#2151 Comment](https://github.com/JacquesCarette/Drasil/pull/2151#issuecomment-635750650) for further clarification on the types of Travis build errors (and how to address them)
3. I am working on an issue that requires multiple pull requests to complete, some of which are dependent on others. I have created one branch that I intend to use for my multiple pull requests for the same issue
     - this can be done; however, it is problematic, as outlined in [this comment](https://github.com/JacquesCarette/Drasil/pull/2157#issuecomment-637079762); instead, follow the advice given in the [same comment](https://github.com/JacquesCarette/Drasil/pull/2157#issuecomment-637079762)
4. I am working on an issue that has resulted in a long-lived branch with many accumulated commits; now this branch is out-of-date with the master branch. How do I update my branch to be up-to-date with the master branch without losing my commits?
     - Ensure that you are on your out-of-date branch:
       - refer to Item 2 in [Quick Start (in Quick Start Guide)](https://github.com/JacquesCarette/Drasil#quick-start) to change your working directory to ./Drasil/
       - run the command `git branch` to check that you are on the correct branch (current branch should be highlighted)
       - run the command `git switch branchName` (replacing branchName with your out-of-date branch name) to switch onto the correct branch

     - Has the out-of-date branch ever been pushed beforehand?
       - If yes, run the following commands:
       	```
       git fetch
       git merge master
       ```
       - If no, run the following commands:
        ```
       git fetch
       git rebase origin/master
       ```
       - running these commands should make your current branch up-to-date with the master branch

        
### LaTeX
- [Install LaTex](https://www.latex-project.org/get/)
- Like most technology, it is best learnt by using it, [these tutorials for using LaTeX are great for this](https://www.latex-tutorial.com/tutorials/)
- Here is another [LaTeX tutorial (and online Editor)](https://www.overleaf.com/learn/latex/Learn_LaTeX_in_30_minutes) (Note: at least a free account is needed to use the online editor)
- [Table Generator](https://www.tablesgenerator.com/#)

### Papers and Other Reads
- Paper describing the Drasil framework: [Position Paper: A Knowledge-Based Approach to Scientific Software Development](https://github.com/JacquesCarette/Drasil/blob/master/Dan/ICSE%20Workshop%20-%20SE4Science/ICSE_LiterateFrameworkForSCSoftware_LSS.pdf)
- [Overview of rational documentation for scientific software](https://gitlab.cas.mcmaster.ca/SEforSC/se4sc/blob/git-svn/Writing/SoftEngForScienceBook/SoftEngForScienceBook.pdf)
- Cool ongoing project: [Learn You a Physics for Great Good!](https://dslsofmath.github.io/BScProj2018/index.html)
- Paper describing GOOL: [GOOL: A Generic Object-Oriented Language (extended version)](https://arxiv.org/abs/1911.11824)