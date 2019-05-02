This wiki page consists of a breakdown of what changed after the split of Drasil into subpackages and act as an FAQ section. Questions can be asked by creating issues and assigning them to @samm82.


NOTE: Since Gabe's work on how Drasil is built, this is most likely obsolete:
> If while working, you encounter an error that should be fixed, is based on nonexistent code, or seems to propagate from changes made in another branch (including master), run `make stackArgs=--force-dirty`, forcing your machine to recompile from scratch. Read the FAQ for more information.

# Changes
## File Structure
The biggest and most obvious change is the file structure. The old code/ directory looked like:
<details>
<summary>Click to show old file structure</summary>

```
code
└───Data
│   └───Drasil
│   
└───Example
|   └───Drasil
|
└───Language
|   |   Drasil.hs -> re-exports Language.Drasil
|   |
|   └───Drasil
```
</details>

And the new file structure is:
<details>
<summary>Click to show current file structure</summary>

```
code
└───drasil-build
│   └───Build
|       └───Drasil
|           |   Drasil.hs
|           |
|           └───Make
|               |   ...
|
└───drasil-code
│   └───Language
|       └───Drasil
|           |   Code.hs -> re-exports drasil-code
|           |   CodeSpec.hs
|           |
|           └───Chunk
|           |   |   Code.hs
|           |
|           └───Code
|               |   ...
|
└───drasil-data
|   └───Data
|       └───Drasil
|           |   ...
|
└───drasil-docLang
|   └───Drasil
|       |   DocLang.hs -> re-exports drasil-docLang
|       |   DocumentLanguage.hs
|       |   ExtractDocDesc.hs
|       |   TraceTable.hs
|       |
|       └───DocLang
|       |   |   SRS.hs -> another module in drasil-docLang
|       |
|       └───DocumentLanguage
|       |   |   ...
|       |
|       └───Sections
|           |   ...
|
└───drasil-example
|   └───Drasil
|       |   ...
|
└───drasil-gen
|   └───Language
|       └───Drasil
|           |   Generate.hs -> the only file in drasil-gen
|
└───drasil-lang
│   └───Language
|       |   Drasil.hs -> re-exports drasil-lang
|       |
|       └───Drasil
|           |   Development.hs -> re-exports Language.Drasil.Development
|           |
|           └───Development
|           |   |   Unit.hs
|           |   |   UnitLang.hs
|           |
|           |   ...
|
└───drasil-printers
│   └───Language
|       └───Drasil
|           |   Format.hs
|           |   Printers.hs -> re-exports drasil-printers
|           |
|           └───HTML
|           |   |   ...
|           |
|           └───Output
|           |   |   ...
|           |
|           └───Printing
|           |   |   ...
|           |
|           └───TeX
|               |   ...       
```
</details>

Effectively, Language.Drasil got split, mostly into `drasil-lang` and some into `drasil-code`. This means that anything not in `drasil-lang` that needs even just a part of it, must `import Language.Drasil`, and likewise for `Language.Drasil.Code`. The following splits were made for the smaller packages:

| This package ... | ... which is responsible for ... | ... was split from this one. |
|---|---|---|
| `drasil-lang` | representation language for two levels (basic information and chunks) | (present in old structure) |
| `drasil-code` | code generation | `drasil-lang` |
| `drasil-gen`  | generation of all artifacts | `drasil-code` |
| `drasil-printers` | document generation | `drasil-lang`|
| `drasil-build` | building system languages and renderers | `drasil-printers` |
| `drasil-data` | fundamental knowledge that is shareable amongst many pieces of software | (present in old structure) |
| `drasil-example` | examples of Drasil use | (present in old structure) |
| `drasil-docLang` | document language routines | `drasil-example` |

`drasil-lang` involves a "submodule" (if you will) called Language.Drasil.Development. This includes some developer tools, and has the potential to be expanded upon/pulled into its own subpackage in the future. `drasil-docLang` also has a "submodule" called Drasil.SRS - this allows for the needed qualified imports and consists of only the one file.

## Dependencies

Before, Drasil could be built all at once, starting with the "smallest" part and building up via imports. Now, specific packages need to be built before others. These dependencies are enforced in the following sub-changes. The following is a dependency tree of the subpackages, with those at the top being the most basic and arrows pointing from the dependency to what is dependent on it.

<img src="https://user-images.githubusercontent.com/35857611/57091650-abf15880-6cd7-11e9-90f3-7d8fc69d799c.png" alt="dependency_tree" width="500">

<!-- Source code:
digraph Drasil {
  "lang"     -> "code"
  "lang"     -> "data"
  "lang"     -> "docLang"
  "lang"     -> "example"
  "lang"     -> "gen"
  "lang"     -> "printers"
  "lang"     -> "build"
  "code"     -> "example"
  "code"     -> "gen"
  "data"     -> "docLang"
  "data"     -> "example"
  "docLang"  -> "example"
  "gen"      -> "example"
  "printers" -> "example"
  "printers" -> "gen"
  "build"    -> "code"
  "build"    -> "gen"
  "build"    -> "printers"
}
-->

### Cabal Files

As part of this reorganization, the one drasil.cabal file in code/ got split into multiple .cabal files, one for each package with the same name as the package itself, and moved into their corresponding directories. Each file has a list of dependencies, which includes the Drasil subpackages, following the above hierarchy. Thus, a change to `drasil-lang` might require the version number to be bumped up (both in drasil-lang.cabal's header and in its superpackages' dependency lists) in order for changes to be recompiled.

### Makefile

The Makefile used to build the Drasil framework all at once, but again, that process has changed. It now builds them following the order of dependencies described above.

`make clean` has also been updated to (in addition to deleting build and logs) run `stack clean` in every directory required, which will help with some compilation issues.

# FAQ

**Q:** My code is there but an example isn't building properly/ I'm getting an import error when everything should work. 

**A:** First try running `make clean`, then running `make` again. If this doesn't work, run `make stackArgs=--force-dirty`. This forces your machine to recompile, using the packages on your local branch. Worst case, you might need to bump up the version number in the cabal file of whatever package you are working on, and in its corresponding dependencies. This achieves the same effect as running `make stackArgs=--force-dirty` by telling stack that the package has been updated.

**Q:** The Travis CI build of `master` passes, but my local machine has errors.

**A:** What's probably happening is that your local machine is still generated code based on whatever branch you were working on. Run `make stackArgs=--force-dirty`. This forces your machine to recompile, using the packages on your local branch.