# Introduction
Welcome to the Contributor's Guide. This wiki lays out some guidelines and advice for contributing to Drasil. Take a look at these pages to get a feel for how Drasil's contributions should work. This page specifically is meant to be a gentle introduction to working with Drasil. For more information, check out the rest of the articles under the Getting Started tab. If you have any questions, feel free to reach out to either [Dr. Carette](https://github.com/JacquesCarette) or [Dr. Smith](https://github.com/smiths), the supervisors.

We're looking to expand this page to be a useful guide for all contributors. If you have any requests or suggestions, please contact us.

If you are new to GitHub, a summer student, or want more in-depth instructions, please read the [articles](#in-depth-guide-to-drasil) listed below in addition to the contributor's guide.

## Table of Contents
- [Contributor's Guide](#contributors-guide)
  - [Getting Started](#getting-started)
  - [Setting Up Your Workspace](#setting-up-your-workspace)
  - [Issue Tracking](#issue-tracking)
  - [Coding Style](#coding-style)
  - [Workflow](#workflow)
  - [Important Notes (Windows Users read this!)](#important-notes-windows-users-read-this)
- In-Depth Guide to Drasil
  - [Learn About Git and GitHub](Git2Know)
  - [Compiling Drasil](Makefile)
  - [Desired Workflow](Workflow)
  - [Issues/Errors and Debugging](Debugging-in-Drasil)
  - [Workspace Setup](New-Workspace-Setup)
  - [Drasil Papers and Documents](Drasil-Papers-and-Documents)
    - A Wiki page with a list of texts and conceptual information related to the background of the Drasil framework.

# Contributor's Guide

## Getting Started
- Follow the README's [Quick Start](https://github.com/JacquesCarette/Drasil#quick-start) instructions to see what Drasil can do.
- Once you've looked at all of the contents of the Contributor's Guide, take this [Contributor's Test](https://github.com/JacquesCarette/Drasil/blob/master/doc/Contributor's%20Test/ContributorTest.pdf) to gauge your understanding of git and other Drasil-related topics (**highly recommended** for future contributors). Use this to learn the skills and knowledge needed for working with the software development infrastructure around Drasil.

## Setting Up Your Workspace
- View our [New Workspace Setup](New-Workspace-Setup) for all the steps and dependencies required to run Drasil. To get all of the features of Drasil, you will need Git to get this repository locally, Haskell (stack) to compile Drasil's code, LaTeX to compile some generated artifacts, VSCode (or any IDE) for working on Drasil, Inkscape for traceability graphs, and Graphviz also for generating traceability graphs.

## Issue Tracking
- Please include enough information in your issue so that the reader can respond to the issue without having to track down multiple sources. Some tips on how to do that include the following: 
    - Include excerpts of PDF/HTML documentation, especially annotated excerpts, when referring to output (desired or generated).
    - Highlighting specific portions of such screenshots helps text/discrepancies stand out to the reader.
    - Linking to related issues, pull requests, comments, and commit hashes is also really helpful for easy navigation through related and significant content and discussion in the repo.
    - If there are certain code segments you want to link to an issue, instead of copy-pasting it, permalink is another option. Please see [Creating a Permanent Link to a Code Snippet](https://help.github.com/articles/creating-a-permanent-link-to-a-code-snippet/) for more information.
    - Familiarizing yourself with working with markdown will be useful in allowing text in your issues to be easier to read. For instance, when recommending a solution (or otherwise inserting multiline code), mentioning the language of the code allows for syntax highlighting. Click on `Edit` to see the source code for this Haskell excerpt below:
    ``` Haskell
    var :: String
    var = "Hello"
    ```
- When **closing** an issue, please provide rationale and relevant links to other issues, PRs, or specific commit hashes. For instance, when something is considered fixed, please give a pointer to the fix, so that others can inspect your fixes.
- In GitHub, Markdown can be used to annotate Issues, Pull Requests, Comments, Wiki pages, and any other documents. Here is a useful [Markdown Cheatsheet](https://github.com/adam-p/markdown-here/wiki/Markdown-Cheatsheet).

## Coding Style
- Try to not make 'long' lines (i.e. lines should not be more than 80 characters wide)
- Please don't add too many blank lines, 1 to 2 are enough!
- Bumping up version numbers in the `package.yaml` files:
    - The version number should be bumped up only by +0.0.1 in most circumstances.
    - It should be bumped up whenever a major change is (or multiple minor changes are) made to interfaces, such as any change to `Language/Drasil.hs`, or a change to the signature of any function that is exported there.
    - Please then also bump up the dependencies of the other packages, so that they will pick up the new version.

## Workflow
This section will serve as a roadmap for the [Workflow](Workflow) article. Please view it for more details and specifics regarding the workflow of Drasil. The below paragraph will detail the sections of that article for easy reference. This information is also included on the self-examined [Contributor's Test](https://github.com/JacquesCarette/Drasil/blob/master/doc/Contributor's%20Test/ContributorTest.pdf) to check all the required skills and knowledge for working with Drasil.

In the [Workflow](Workflow) article, there is a section detailing the [GitHub Workflow](https://github.com/JacquesCarette/Drasil/wiki/Workflow#github-workflow) including branches, pull requests, and merging to `master`. There are also some notes about [Continuous Integration (CI)](https://github.com/JacquesCarette/Drasil/wiki/Workflow#continuous-integration-ci---github-actions--builds--tests) as a system for automating checks on GitHub to make sure Drasil compiles after any changes. In addition, the article details the process of [making changes](https://github.com/JacquesCarette/Drasil/wiki/Workflow#making-changes) to the Drasil repo, and [updating the stable folder](https://github.com/JacquesCarette/Drasil/wiki/Workflow#updating-stable-folder) to reflect any changes in generated artifacts.

## Important Notes (Windows Users read this!)
- if you are using the Git Bash App (on Windows), remember to **always** run the command `chcp.com 65001` or `chcp 65001` each time you open an instance of git bash. This will set the encoding of the terminal to UTF-8. This is required because unicode symbols are in the Drasil source code. This is how Drasil handles Greek letters.

# In-Depth Guide to Drasil
- An excellent introductory text for Haskell is available [here](http://learnyouahaskell.com/)
