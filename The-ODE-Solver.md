### Workflow

start with genCode
```haskell
genCode :: Choices -> CodeSpec -> IO ()
```

#### Choices 
Choices are global design choices, the following is a chart show properties in Choices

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

##### SystemInformation
the giant system information collects a multitude of pieces of information, whenever we need it, we extract the information from the system information.

##### Mod
It holds module information. if their program requires modules that Drasil can not yet generate automatically, the user can specify those modules themselves. For example,
    - ReadTable Module: Reads glass ASTM data from a file with the given filename
    - Interpolation Module: provides functions for linear interpolation on three-dimensional data