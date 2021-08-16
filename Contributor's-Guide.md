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
8. [Desired Workflow](Workflow)
9. [Issues/Errors and Debugging](Debugging-in-Drasil)
10. [Workspace Setup](New-Workspace-Setup)
11. [Drasil Papers and Documents](Drasil-Papers-and-Documents)
    - A Wiki page with a list of texts and conceptual information related to the background of the Drasil framework.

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
