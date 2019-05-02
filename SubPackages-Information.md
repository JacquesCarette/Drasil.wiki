As you probably know, the SubPackages branch got merged into master, and a lot of changes took place because of this. This wiki page will consist of a breakdown of what changed and act as an FAQ section. Feel free to email the creator of this page at sam.crawford82@gmail.com with specific or general questions about this merge.

If while working, you encounter an error that should be fixed, is based on nonexistent code, or seems to propagate from changes made in another branch (including master), run `make stackArgs=--force-dirty`, forcing your machine to recompile from scratch. Read the FAQ for more information.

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
└───drasil-code
│   └───Language
|       └───Drasil
|           |   Code.hs -> re-exports drasil-code
|           |   CodeSpec.hs
|           |   Generate.hs
|           |
|           └───Chunk
|           |   |   Code.hs
|           |
|           └───Code
|               |   AST.hs
|               |   Code.hs
|               |   CodeGeneration.hs
|               |   CodeTest.hs
|               |   DataDesc.hs
|               |
|               └───Imperative
|                   |   ...
|
└───drasil-data
|   └───Data
|       └───Drasil
|
└───drasil-docLang
|   └───Drasil
|       |   DocLang.hs -> re-exports drasil-docLang
|       |   DocumentLanguage.hs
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
|
└───drasil-gen
|   └───Language
|       └───Drasil
|           |   Generate.hs -> the only fbornile in drasil-gen
|
└───drasil-language
│   └───Language
|       |   Drasil.hs -> re-exports drasil-lang
|       |
|       └───Drasil
|           |   Development.hs -> re-exports Language.Drasil.Development
|           |
|           └───Development
|               |   Unit.hs
|               |   UnitLang.hs
|
└───drasil-printers
│   └───Language
|       |   Format.hs
|       |   Printers.hs -> re-exports drasil-printers
|       |
|       └───HTML
|       |   |   ...
|       |
|       └───Make
|       |   |   ...
|       |
|       └───Output
|       |   |   ...
|       |
|       └───Printing
|       |   |   ...
|       |
|       └───TeX
|           |   ...       
```
</details>

Effectively, Language.Drasil got split, mostly into `drasil-lang` and some into `drasil-code`. This means that anything not in `drasil-lang` that needs even just a part of it, must `import Language.Drasil`, and likewise for `Language.Drasil.Code`. The following splits were made for the smaller packages:

| This package... | ... was split from this one. |
|---|---|
| `drasil-gen` | `drasil-code` |
| `drasil-docLang` | `drasil-example` |
| `drasil-printers` | `drasil-lang`|
| `drasil-build` | `drasil-printers` |

`drasil-lang` involves a "submodule" (if you will) called Language.Drasil.Development. This includes some developer tools, and has the potential to be expanded upon/pulled into its own subpackage in the future. `drasil-docLang` also has a "submodule" called Drasil.SRS - this allows for the needed qualified imports and consists of only the one file.

## Dependencies

Before, Drasil could be built all at once, starting with the "smallest" part and building up via imports. Now, specific packages need to be built before others. These dependencies are enforced in the following sub-changes. The following is a dependency tree of the subpackages, with those at the top being the most basic and arrows pointing from the dependency to what is dependent on it.

![dependency_tree](https://user-images.githubusercontent.com/35857611/43009664-43528e54-8c0c-11e8-9831-de278d01e08b.png)

<!-- Source code:
digraph Drasil {
  "drasil-lang"     -> "drasil-code"
  "drasil-lang"     -> "drasil-data"
  "drasil-lang"     -> "drasil-docLang"
  "drasil-lang"     -> "drasil-example"
  "drasil-lang"     -> "drasil-gen"
  "drasil-lang"     -> "drasil-printers"
  "drasil-code"     -> "drasil-example"
  "drasil-code"     -> "drasil-gen"
  "drasil-data"     -> "drasil-docLang"
  "drasil-data"     -> "drasil-example"
  "drasil-docLang"  -> "drasil-example"
  "drasil-gen"      -> "drasil-example"
  "drasil-printers" -> "drasil-example"
  "drasil-printers" -> "drasil-gen"
}
-->

### Cabal Files

As part of this reorganization, the one drasil.cabal file in code/ got split into six .cabal files, one for each package with the same name as the package itself, and moved into their corresponding directories. Each file has a list of dependencies, which includes the Drasil subpackages, following the above hierarchy. Thus, a change to `drasil-lang` might require the version number to be bumped up (both in drasil-lang.cabal's header and in its superpackages' dependency lists) in order for changes to be recompiled.

### Makefile

The Makefile used to build the Drasil framework all at once, but again, that process has changed. It now builds them following the order of dependencies described above.

`make clean` has also been updated to (in addition to deleting build and logs) run `stack clean` in every directory required, which will help with some compilation issues.

# FAQ

**Q:** My code is there but an example isn't building properly/ I'm getting an import error when everything should work. 

**A:** First try running `make clean`, then running `make` again. If this doesn't work, run `make stackArgs=--force-dirty`. This forces your machine to recompile, using the packages on your local branch. Worst case, you might need to bump up the version number in the cabal file of whatever package you are working on, and in its corresponding dependencies. This achieves the same effect as running `make stackArgs=--force-dirty` by telling stack that the package has been updated.

**Q:** The Travis CI build of `master` passes, but my local machine has errors.

**A:** What's probably happening is that your local machine is still generated code based on whatever branch you were working on. Run `make stackArgs=--force-dirty`. This forces your machine to recompile, using the packages on your local branch.