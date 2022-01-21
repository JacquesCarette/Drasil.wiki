## Start Point 
To generate code for a project in Drasil, a user must call, in their main function, a function
called genCode, and pass it their Choices structure and CodeSpec structure. 

start with genCode
```haskell
genCode :: Choices -> CodeSpec -> IO ()
```

### Interface
genCode takes Choices and CodeSpec as parameters and returns IO (). Eventually, we want to generate code, so the files get written to the user’s file system.

#### Choices 
In short, Choices is global design choices/specifications, the following is a chart showing properties in Choices

From Brook Thesis, need to be updated
![FeatureDiagram](https://user-images.githubusercontent.com/16947266/149639873-10f76110-a381-451b-b03c-625b4ab9c910.png)

It has **[ODELibPckg]** and **[ODEInfo]**.
- ODELibPckg: is a definition of an external library for solving ODEs. For example,
     - SciPy Library (Python)
     - Oslo Library (C#)
     - Apache Commons (Java)
     - Odeint (C++)
- ODEInfo: contains the information about the specific ODE to solve. For exmaple,
    - Independent variable
    - Dependent variable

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

![generateCode](https://user-images.githubusercontent.com/16947266/150193578-58c2a370-343f-4720-a70d-9f726abc0232.png)

- genPackage
    - fix me, read 7.4.5