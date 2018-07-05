As you probably know, the SubPackages branch got merged into master, and a lot of changes took place because of this. This wiki page will consist of a breakdown of what changed and act as an FAQ section. Feel free to email the creator of this page at sam.crawford82@gmail.com with specific or general questions about this merge.

Long story short - a lot of sub branches are going to break. Sorry, the merge seems to have replaced any changes made - read the FAQ for help.

# Changes
## File Structure
The biggest and most obvious change is the file structure. The old code/ directory looked like:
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

And the new file structure is:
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
|                   |...
|
└───drasil-data
|   └───Data
|       └───Drasil
|
└───drasil-example
|   └───Example
|       └───Drasil
|
└───drasil-language
│   └───Language
|       |   Drasil.hs -> re-exports drasil-lang
|       |
|       └───Drasil
|           |   Development.hs -> re-exports Language.Drasil.Development
|           |
|           └───Development
|               |   Unit
|               |   UnitLang
```
Effectively, Language.Drasil got split, mostly into `drasil-lang` and some into `drasil-code`. This means that anything not in `drasil-lang` that needs even just a part of it, must `import Language.Drasil`, and likewise for `Language.Drasil.Code`.

# FAQ

**Q:** My code is there but an example isn't building properly/ I'm getting an import error when everything should work. 

**A:** First try running `make clean`, as this will run `stack clean` in all directories and delete the logs and the build, then running `make` again. If this doesn't work, bump up the version number in the cabal file of whatever package you are working on, and in its corresponding dependencies. This forces it to re-compile and "find" your changes.