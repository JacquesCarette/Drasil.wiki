# Generate softifacts
In the Drasil, we call `genCode` to start to generate [softifacts](https://gitlab.cas.mcmaster.ca/SEforSC/se4sc/-/wikis/Advice-and-Checklists-for-Repos-(including-a-list-of-recommended-artifacts)), including executable code, documentation, logging file, and other auxiliary files. The `genCode` takes two parameters `Choices` and `CodeSpec`, and output a Haskell IO type.

start with genCode
```haskell
genCode :: Choices -> CodeSpec -> IO ()
```
## What is Choices? 
In short, Choices is a data type to indicate how the generated program should be written down. It is choices a user needs to make to tell Drasil what features and style the program will be. The word "features and style" may be too broad, because there is numerous way to write a program. This is at least give you some ideas about the role `Choices` serves.

Here is the detail of the `Choices` data type
1. lang: a decision on what language will be generated.
    - Cpp
    - CSharp
    - Java
    - Python
    - Swift
    
2. Architecture
    - modularity: a decision on how to modularize the generated code.
      - Modular: a decision on making generated code in different modules(controller, input, calculations, and output). Currently, we only have choices for the input modular.
        - Combined: all input functions will be combined in one module/file.
        - Separated: all input functions will have their own module/file. eg, InputConstraints.py and InputFormat.py are in their own file.
    - Unmodular - decision on making generated code in one module/file.
        - default the input modular to Combined
        
3. inputStructure: Structure - a decision on input the structure of variables  
    - Unbundled: each input variable was directly passed to the function as its own parameter. 
    - Bundled: all input variables stored in a separated object.
        
4. constStructure: ConstantStructure - a decision on the structure of constants
    - Inline: macro expansion on variables. All constants that are represented by variables will be replaced by their value.
    - WithInputs: constants are stored in variables within the input object 
    - Store Unbundled: constants are stored in variables that were directly passed to the function as its own parameter. 
    - Store Bundled: constants are stored in variables within a separated object
  
5. constRepr: ConstantRepr - the representation of constants
    - Var: all constants represented as regular variables.
    - Const: use selected language's mechanism for defining constants. eg. C# has build-in constant called `const`
        - not all languages have build-in support on constants.
    
6. conceptMatch: ConceptMatchMap (type): 
    - Specifies matches between chunks and `CodeConcept`s, meaning the target language's pre-existing definition of the concept should be used instead of defining a new variable for the concept in the generated code. (directly from code)
    - ```haskell
        -- ConceptMatchMap is the synonym of Map UID [CodeConcept]
        type ConceptMatchMap = Map UID [CodeConcept]
      ```
    
7. spaceMatch: SpaceMatch (type): 
    - specify which mathematical spaces should be matched to which type in the code.
    - ```haskell
        -- SpaceMatch is the synonym of Space -> [CodeType]
        type SpaceMatch = Space -> [CodeType]
      ```

8. impType: ImplementationType
    - Library: no controller component or main function will be generated
    - Program: a controller component or main function will be generated
    
9. odeLib: [ODELibPckg] - the choice of an external library, contains information of the target ODE library.
    - ODELib
        - libName: Name
        - libVers: Version
        - libSpec: ExternalLibrary
        - libCall: ODEInfo -> ExternalLibraryCall
        - libPath: Maybe FilePath
        - compatibleLangs: [Lang]
        
10. odes: [ODEInfo] - describes an ODE that needs to be solved. To solve the ODE, the user has to give enough information about the ODE. That information is stored in the ODEInfo.
    - ODEInfo
        - indepVar: CodeVarChunk
        - depVar: CodeVarChunk
        - otherVars: [CodeVarChunk]
        - tInit: CodeExpr
        - tFinal: CodeExpr
        - initVal: [CodeExpr]
        - odeSyst: [CodeExpr],
        - ODEOptions: ODEOptions
        
11. onSfwrConstraint: ConstraintBehaviour - constraint about the idealized model, once the parameter falls out of constraint, there is no guarantee the result is valid.
    - Warning: print warning (in terminal) when constraint violated.
    - Exception: throw an exception when constraint violated
    
12. onPhysConstraint: ConstraintBehaviour - constraint in the physics world. eg. the mass cannot be negative
    - Warning
    - Exception

#### Optional Features
Features that can be toggled on or off

13. comments: [Comments] - turns Doxygen comments for different code structures on or off
    - CommentFunc: comments in function/method-level
    - CommentClass: comments in class level
    - CommentMod: comments in file/module level
    
14. doxVerbosity: Verbosity - a decision on types of documentation
    - Verbose: full Doxygen documentation
    - Quiet: brief Doxygen documentation (default in GitHub Drasil host)
    
15. dates: Visibility - turns date field on or off in the generated module-level Doxygen comments.
    - Show
    - Hide
    
16. logging: [Logging] - a decision on turning different kinds of log messages in the generated program (most of them about printing messages on the console)
    - LogFunc: log messages for function calls
    - LogVar: log messages for variable assignments

17. logFile: FilePath - the name/path of logging file

18. auxFiles: [AuxFile]
    - SampleInput FilePath: a sample input file compatible with the generated program. SampleInput is parameterized by a FilePath, it is a path of a file that contains the sample data which will be written to the sample input file.
    - ReadME: geneate a ReadME.md file

## Visulaize Choices 
<img width="1200" src="https://user-images.githubusercontent.com/16947266/156951832-4d965584-90ec-4fae-a566-773df404b65e.png">

#### CodeSpec
the codeSpec is “code specification” stores the information needed by the code generator about the scientific problem being solved, in a format that is useful to the generator. 

```haskell
codeSpec :: SystemInformation -> Choices -> [Mod] -> CodeSpec
```

The codeSpec takes SystemInformation, Choices, [Mod] as parameters and returns the CodeSpec type.

##### SystemInformation
the giant system information collects a multitude of pieces of information, whenever we need it, we extract the information from the system information.

##### Mod
It holds module information. if their program requires modules that Drasil can not yet generate automatically, the user can specify those modules themselves. For example,
- ReadTable Module: Reads glass ASTM data from a file with the given filename
- Interpolation Module: provides functions for linear interpolation on three-dimensional data

### Inside genCode method
The return type of genCode is IO () because this is at the top of the generator, where the files get written to the user’s file system. The lines that define time and sampData are related to other design choices and can be ignored for now. genCode creates a src directory to generate the code in, then maps genLangCode over the list of target languages chosen by the user. By matching on the Lang, genLangCode passes the program-level
and package-level un-representation functions to genCall. genCall calls the generator, the function for initializing the generator’s DrasilState object.

#### DrasilState Object
CodeSpec and Choices combine into one structure, it called Drasil State.

- generator: a constructor initializes DrasilState, it takes a CodeSpec as a parameter and assigns it to the codeSpec field of DrasilState. The generator is also parameterized by Choices, and sets many of its fields based on the Choices structure.

- generateCode:  this is still in the IO context. generateCode creates another directory, within src, named according to the target language. generateCode next calls genPackage, passing it the program-level un-representation function. and is where the generation of GOOL code truly begins, where the generator leaves the IO context and enters the State context.

- The following chart explains how the result of genPackage is processed by generateCode to generate files in the user’s system.
    - fix me, ask the question about how to understand this chart
    - <img width="300" src="https://user-images.githubusercontent.com/16947266/150193578-58c2a370-343f-4720-a70d-9f726abc0232.png">

- genPackage
    - fix me, read 7.4.5