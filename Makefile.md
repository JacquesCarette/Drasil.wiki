To get started with Drasil, try running `make`. You can also run `make help` in `Drasil/code` to get a list of available commands, as well as some starting instructions. For convenience, we will list more Makefile information below, however it may not be as up-to-date as `make help`.

# Make and Drasil Packages
The most commonly used targets are listed here:
- `make help` will show you a list of available commands. Alternatively, if your terminal shell supports tab-complete, you should also be able to type a few characters towards a target and hit TAB to see a list of available targets that start with what you wrote.
- `make` runs `make test`. Generates each example and tests against a stable version of the generated artifacts.
- `make hlint`/`make hot_hlint` tests the linter against your codebase, checking for code that can be cleaned up.
- `make pr_ready` runs `make all` and `make hot_hlint`, testing your artifact diffs and checking lint tests. If it runs successfully, then your should be a bit closer to being "Pull Request Ready" (up to your judgment).
- `make clean` allows for make to be run from scratch (by running `stack clean` in all the directories)
- `make cleanArtifacts` (or `make clean_artifacts`) will clean your workspace, deleting all generated artifacts
- `make stabilize` lets you rapidly copy over any stable-breaking changes from the `build/` folder (`make <example>_stabilize` will allow you to do this for a specific example too). See this [Wiki article](https://github.com/JacquesCarette/Drasil/wiki/Workflow#updating-stable-folder-files) for more details.
- `make docs` builds the Haddock documentation for the full Drasil suite. Notably, it creates 2 folders `code/docs` and `code/docs/full`, respectively containing the [external Haddock documentation](https://jacquescarette.github.io/Drasil/docs/index.html) and [internal Haddock documentation](https://jacquescarette.github.io/Drasil/docs/full/index.html) (with all modules fully exposed). If you would like to preview what your documentation changes look like, you should open up the related `code/docs/index.html` or `code/docs/full/index.html` file in your web browser and navigate to the areas you're interested in.

## Organized Makefile Documentation (Updated August 2021)
This section will document all targets available in the Makefile and is the same information received from running `make help`.
### General Targets
```
Analysis:
  graphs              Generate all module dependency graphs.
  analysis            Generate a table and some graphs to analyze Drasil's class, datatype, and instance structures.

Checks:
  check_stack         Check that we are using the right stack version.
  check_dot           Download the most recent version of graphviz.
  graphmod            Check that we can generate dot graphs.

Cleaning:
  clean               Fully clean all generated builds, artifacts, & folders.

Deploy:
  website             First builds all Drasil packages, and then executes the drasil-website.
  deploy_lite         Deploy the Drasil website without regenerating artifacts. For local development.
  deploy              Generates all artifacts and the Drasil website locally.

Documentation:
  docs                Create Haddock documentation of all Drasil modules.

Examples:
  code                Build all Drasil packages.
  examples            Run all examples (no traceability graphs).
  tracegraphs         Run examples with traceability graphs.
  test                Run all examples and compare against the stable folder examples.
  stabilize           Overwrites the stable folder with up-to-date artifacts.
  tex                 Generate all example pdfs. Needs Graphviz to work.


options:
  all                 Run examples and test against stable.
  debug               Run test target with better debugging tools.

GOOL:
  gool                Generate code from examples and test each one.
  doxygen             Generate doxygen documentation for all examples.
  deploy_code_path    Find all code file paths for all examples.

Help:
  help                Show this help.
  help_examples       Lists all examples.
  help_packages       Lists all packages.

HLint:
  hlint               Run HLint through the drasil packages. Uses a local HLint installation.
  hot_hlint           Run HLint through the drasil packages. Uses the latest HLint version, downloading the binary each time.
```
### Single Package or Example Targets
```
Build-specific targets where X is a drasil package name. Run "make help_packages" to see a list of possible packages:
  X_build             Builds a given "drasil-" package.
  X_doc               Currently unused.
  X_graph             Creates a package dependency graph.

Example-specific targets where X is the example. Run "make help_examples" to see a list of possible examples:
  X_gen               Generate individual example in HTML and LaTeX format.
  X_diff              Generate individual example and create a comparison against stable in the log folder.
  X_stabilize         Generate individual example and overwrite the contents of stable with the new version.
  X_tex               Generate individual example as a PDF (from LaTeX files).
  X_trace_graph       Generate individual example in HTML and LaTeX format with traceability graphs filled in.
  X_build_clean       Remove specific example from the build folder.
  X_gool              Generate individual example code.
  X_deploy_code_path  Get all generated code file paths in the example.
```