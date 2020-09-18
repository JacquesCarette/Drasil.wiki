# Tips to get started

1. You will be working mainly in the code folder.
2. There are several sub-packages that you will require to create your software in drasil. 
3. Many scientific theories, concepts, quantities and units commonly used in scientific problems are already coded in Drasil, you can reuse them as required. E.g Newton’s law of motion theory, units like meters, seconds, and so on. Concepts like gravitational acceleration, kinetic energy, velocity, and so on.
4. You will be using branches and pull requests in the course of your project. See https://github.com/JacquesCarette/Drasil/wiki/Contributor's-Guide for more details

## Sub-packages in Drasil:
-drasil-lang contains language primitives focused on mathematical
knowledge capture. drasil-lang includes a language for symbols (Symbol) and a language for mathematical expressions embedding symbols (Expr),it describes the layout of a document and many more.

-drasil-data contains common (reusable) knowledge such as mathematical constants and documentation concepts. You can add new concepts here

-drasil-utils contains common utilities used by non-drasil-lang sub-packages.

-drasil-database contains SystemInformation and a chunk database
structure (ChunkDB)

-drasil-docLang contains a DSL describing the Software Requirement Specification(SRS) template. It includes a translation routine for converting to a Document DSL from drasil-lang

-drasil-Theory contains chunk types for describing refinements of mathematical theories and instantiation of definitions.

-drasil-code contains a DSL for describing (and generating) object-oriented code. 

-drasil-printers contains set of routines to translate drasil-lang Documents to a common markup language such as HTML or LATEX.

-drasil-gen defines the entry point for artefact generation.

-drasil-example contains a set of examples maintained in Drasil to demonstrate the capabilities of the language. For consistency, you can create a sub-folder for your project here. You will be working mostly in your new subfolder.

## Creating your project in Drasil

After all installation task is completed and you are able to run existing example projects in Drasil, you are ready to create your own. You can use visual studio code or sublime or any other editor that you are familiar with.
**visual studio makes it easier to search folders and sub-folders
** sublime creates links to multiple occurrences of information when you point with your cursor.

## Let’s get started


## Adding new user and creating project sub-folder from template folder

1. If you are a new user, add your information Peoples.hs in \code\drasil-data\Data\Drasil\People.hs". Create a new row and follow the same format to add your name.

2. Create a new sub-folder for your project - Navigate to \code\drasil-example\Drasil.

3. Make a copy of template folder in the same folder and rename to your project name. Make sure you give your project an intuitive name. Double Pendulum can use DblPendulum, Projectile = Projectile, solar Water Heating System = SWHS etc. (note – project name should be one word, no spaces).

4. Import module Data.Drasil.People into Body.hs. This is the file where you added your name. This will be used to include your name as an author on your generated SRS document. E.g import Data.Drasil.People (Brenda)

5. Decide a name for your software system e.g gamePhysics and define in Concepts.hs

6. Create a new file in your project folder Concepts.hs and define your software system. E.g.
![image](https://user-images.githubusercontent.com/43192745/93569122-23706800-f95f-11ea-971b-6dde1d76fadc.png)

7. In you body.hs add any terms used in SymbMap

8. Now you are ready to start constructing your SRS

## Creating a blank SRS template for your project, follow the steps below:

1. In your project folder, open Body.hs in \code\drasil-example\Drasil in your new project folder. Modify the file to reflect your project name by replacing all instances of the word 'Template' with your project name.(You can perform a find and replace operation)

2. Go to the si(system information)section of the code in body.hs, and populate the following fields: 
_sys = (name of your software system e.g dblpendulum)
	_authors     = [XXXX]<Add you have added your name to People.hs). The si data is used to hold global information about a system. 

![image](https://user-images.githubusercontent.com/43192745/93566683-68929b00-f95b-11ea-8dd1-cfec2648bf80.png)
3. Remember to import your software system name from Concepts.hs into body.hs as well as all other relevant modules.

## Modifying Main.hs for your software
		       
1. Update your Main.hs: Your main module will load all the other modules in your project to generate your SRS.
2. Open Main.hs file in the current folder and replace all instances of 'template' with your project name, save and close.
3. At this point run “make” to build your project.
4. Fix any errors.

## Creating sections in your SRS template

1. Build SymbMap function – Add ‘nw program’ in the second argument of SymbMap.While you add program to SymbMap, import the module where program is defined i.e import Data.Drasil.Concepts.Software (program)

   
## Update cabal
The. cabal file contains some information about your project, including all the modules used in your project. The information in. cabal is needed to actually build your project and connect all the packages included.

1. Navigate to …\code\drasil-example\drasil-example.cabal"
2. Add all the modules you currently have in your project folder (use existing projects in the file as a guideline). As you add more modules in you project folder, you will need to update .cabal.

## Initial Build of your Project
1. Open GitBash or your command prompt used for running GHCI
2. Make sure you are in the code folder
3. Type ‘run make’to build your project 
4. Navigate to your project folder in build to see your output
5. By now your .html SRS file should show a blank SRS document with your name on it.
6. When you build your project, a .tex version of your SRS document will be auto-generated in your SRS folder and the .html format will be auto-generated on the Website folder.
7. Each time you build your project, you can check the output of your SRS on the .html format. A cascading style sheet is also autogenerated in the same folder as your .html. 

## Updating Stable folder
1. Make a copy of your project folder in C:\Drasil\code\build and paste in 
C:\Drasil\code\stable
2. Rename you folder with your _sys from SI constructor in Body.hs  
3. Each time there is a build and there is a difference between build and stable, then the files here need to be updated. Makefile is rarely updated except in the case of a change. You only need to update .html and .tex files (copy and replace)
4. When you build your project, and it says “- GENERATED OUTPUT MATCHES STABLE VERSION ”, then stable is up to date, no need to update. Otherwie, you need to update.


  
## Logging

A log file will be auto-generated for your project:

- Log file e.g "C:\Drasil\code\logs\Example.log"

## Adding Sections to SRS Body
The sections will be displayed in sequence based on the code in Body.hs

1. After creating a blank SRS, you will be able to add sections to it.
2. Add sections to your SRS template from Body.hs module of your project.
3. Use the function mkSRS :: SRSDecl to create sections for your SRS
4. You will find all the sections that exist in ..\code\drasil-docLang\Drasil\DocLang\SRS
5. Begin adding sections e.g
6. mkSRS = [RefSec $     #Adds the reference material section
              RefProg intro #Add the introduction blob
             [ TUnits       #Adds table of units subsection
      , tsymb [TSPurpose, TypogConvention [Vector Bold], SymbOrder, VectorUnits] – #Adds table of symbols with contents and specified      		    rules e.g ordering content of table, bolden vectors   	          symbols, adds purpose 
      , TAandA – #Adds table of abbreviation and acronym subsection
],
7. Check to ensure that your import list contains the section in mkSRS constructor in pt #6 above.
8. Potential imports required for adding sections:

import Drasil.DocLang (AuxConstntSec(AuxConsProg),DerivationDisplay(ShowDerivation),
   DocSection(AuxConstntSec, Bibliography, IntroSec, RefSec, ReqrmntSec,    SSDSec, TraceabilitySec),Emphasis(Bold), Field(..), Fields, InclUnits(IncludeUnits),IntroSec(..), IntroSub(IScope), ProblemDescription(PDProg), PDSub(..),RefSec(..), RefTab(..), ReqrmntSec(..), ReqsSub(..), SCSSub(..), SRSDecl, SSDSec(..), SSDSub(SSDProblem, SSDSolChSpec), SolChSpec(SCSProg), TConvention(..), TSIntro(..), TraceabilitySec(TraceabilityProg), Verbosity(Verbose), intro, mkDoc, traceMatStandard, tsymb, purpDoc)

9. At this point build your code and see what you got. You should see the sections above displayed.

## Adding more sections in SRS Body - Introduction
The next sections to be added is the ‘Introduction’ section and related sub-sections.
1. Start a new section after the block in pt 6. SRS sections are defined in ...\code\drasil-docLang\Drasil\DocLang\SRS
2. Add introduction section to your project e.g 
IntroSec $
    IntroProg #justification (phrase dblpendulum) – This introduces the system you want to build. justification is a variable that needs to be defined in body.hs to hold the content of introduction preamble.
      [IScope scope], # This line adds the ‘scope of requirements’ section to SRS. You will need to define a function for scope in Body.hs with type ‘Sentence’. See next point below for mock up sample.
3. scope :: Sentence
scope = foldlSent [S "dblpendulum is the subject" +:+. S "dblpendulum is the focus", phrase dblpendulum]
4. Other sub sections like pt 3 can also be included e.g ‘Purpose’, just make sure that you add to import and SymbMap as required.
5. Since we added a scope section, you will need to include its function in symbMap constructor. ‘scope’ is defined in ‘doccon’ constructor in …\drasil-data\Data\Drasil\Concepts\Documentation. So:
6. In the 3rd argument of symbMap add ‘doccon’ e.g 
(nw dblpendulum : [nw program] ++ map nw doccon)


## Adding more sections – Add ‘Specific System Description’(SSD)Section
  
1. To add the SSD section, you will need to define the following constructors in body.hs:

a) prob: to define the problem to be solved by the system

b) terms: This is used to define the terms to be defined in the terminology section

c) physSystParts

d) goalsInput: Tentative, to be moved later

2. Create a module figures.hs of your physical system and define a function for your figure. 
- Add a folder for your project in ..\Drasil\code\datafiles

- Save your image in your project folder

- Add your image to your function defined in Figures.hs

- Add Figures.hs to your import list in Body.hs

3. Add SSD section and subsections to Body.hs – see excerpt from a sample project below
![image](https://user-images.githubusercontent.com/43192745/92657507-f66ae800-f2c2-11ea-8e51-916451be0e62.png)


## More notes from 10th Sept 2020 eod

After unveiling the assumption section in body, 
--I needed to define stdfields, now symbmap is shouting

I displayed assumptions by adding assumptions to the section list

Create 2 new files Assumptions.hs and Concepts.hs
Ignore dblpendulum.concepts.hs at the moment

No sorry we need concepts.hs too for dblpendulum

Plug both files into cabal
After creating Assumptions.hs for your project, add it to the imports list in Body.hs

Create a file called concept. Should be one of the first few steps
Add dblPendulum to concept.

---Add this to concepts.hs
Create pendulumTitle constructor in concepts and use it in body and assumption.

Now I added import Drasil.Projectile.Goals (goals) to body.hs but 1st I need to create goals file.

I added initial angle to math.hs cos I need it in 
Plug goals into cabal
I added nw mass to term map

Added conc Inc to display assumptions


Add data definition section from mkSRS
You need to add a new data defn file
Add to plug to cabal
Import to body
Add to symbMap in body 
Add datadefs = datadefs in SI in body

In adding data definition, you need unitals in place
Add ixPos to symbMap in body because you used it in Datadefs
Add this because of ixpos

Add symbols to unital cos u r using it in your data definition and then add to body.
Add stdfields when you open up TM and co
Add all the stuff in unitals file and link to body
Connect to Cabal
Add nw symbol to SynmbMap

This was added to (map unitWrapper [metre]) due to metre not found unitMap error

If you have used acronyms then you need to add it to your symbMap and unitals

Add inputs and outputs to SI information in body.hs
Define inputs and outputs in unitals


Now I added theoretical modelfrom body
I need a theorticalmodel.hs file
Add tMods to symbMap – 
Connect the file in cabal
Add TMods import to body
I used reference from projectiles, so I had to add it to import list
I am getting this error:
![image](https://user-images.githubusercontent.com/43192745/93262907-fe1f0680-f772-11ea-902c-10c40269cd8a.png)

This is in body symbMap fuield
I added second here 
![image](https://user-images.githubusercontent.com/43192745/93263171-6372f780-f773-11ea-9e1c-d4321f50faab.png) and to import list

-------------------------------------Sept 16 work
GDs,
Add GDs to si: in body
Then add GenDefs to SymbMAp
Add to import list
Create Gendefs.hs file
Connect to Cabal








