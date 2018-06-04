This wiki lays out guidelines and advice for contributing to Drasil. 
As a (grad/undergrad) student, it would be helpful if you please start by reading these pages to get a feel for how Drasil's contributions should work. 
If you have any questions, feel free to reach out to either [Dan](https://github.com/szymczdm), [Dr. Carette](https://github.com/JacquesCarette) or [Dr. Smith](https://github.com/smiths), the supervisors.

We're looking to expand this page to be a useful guide for all contributors.
If you have any requests or suggestions, please contact the maintainer at niazim3@mcmaster.ca.

### Getting started
- follow the Quick Start instructions given in the [Readme.md file](https://github.com/JacquesCarette/Drasil/blob/master/README.md)
- brief outline of what's available in this wiki

### Haskell
- If you haven't already done so, you should install the latest version of the Haskell Platform from https://www.haskell.org/platform/.
- An excellent introductory text for Haskell is available at http://learnyouahaskell.com/
- Lensing is used throughout Drasil, and since it is a very new and complex, the following link provides a great summary of subject making them challenging to learn [basic Lensing](https://www.schoolofhaskell.com/school/to-infinity-and-beyond/pick-of-the-week/basic-lensing)

### GitHub
- INSERT BRIEF DESCRIPTION, SOME LINKS
- [Cherry-picking](https://stackoverflow.com/questions/34027850/how-to-pull-request-a-specific-commit)
    - Make sure you are on the branch you want to apply the commit to using `git checkout` and execute `git cherry-pick <commit-hash>`, where `commit-hash` is the commit you'd like to move to the new branch.
- Merging Pull Requests:
    - **(Who should do it)** Please allow one of the supervisors to do the actual merge.
    - **(Theory vs practice)** If you want to work on a new branch, but require the changes made to a branch that has not been merged into `master` yet, in theory, you don't need to wait, as doing `git merge oldBranchName` while on the new branch will ensutre that when it comes time to merge back into master, there should be no conflict. In practice, if the branch is merged into `master` and a branch has already been created, you'll still want to merge master into your branch, to make sure there are indeed no conflicts.
- [Using Markdown Cheatsheet](https://github.com/adam-p/markdown-here/wiki/Markdown-Cheatsheet)

### Desired Workflow
- Wait until something is "complete" in a branch before making a pull request (PR). It's fine to have lots of work that is incomplete in a branch (even multiple branches), but PRs should be done when it is expected that they can be incorporated "right away" into master.
- Keep PRs as small as possible.
- Always make sure you're up to date with `master` when starting a new branch.

### LaTeX
- [Install LaTex](https://www.latex-project.org/get/)
- Like most technology, it is best learnt by using it, [these tutorials for using LaTeX are great for this](https://www.latex-tutorial.com/tutorials/)
- [Table Generator](https://www.tablesgenerator.com/#)

### Papers and Other Reads
- [Paper describing the Drasil framework](https://github.com/JacquesCarette/Drasil/blob/master/Dan/ICSE%20Workshop%20-%20SE4Science/ICSE_LiterateFrameworkForSCSoftware_LSS.pdf) INSERT RATIONALE?
- [Overview of rational documentation for scientific software](https://gitlab.cas.mcmaster.ca/SEforSC/se4sc/blob/git-svn/Writing/SoftEngForScienceBook/SoftEngForScienceBook.pdf) INSERT RATIONALE?
- [Learn You a Physics for Great Good!](https://dslsofmath.github.io/BScProj2018/index.html)