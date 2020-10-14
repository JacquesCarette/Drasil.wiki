# Tips to get started

1. You will be working mainly in the code folder.
2. There are several sub-packages that you will require to create your software in drasil. 
3. Many scientific theories, concepts, quantities and units commonly used in scientific problems are already coded in Drasil, you can reuse them as required. E.g Newton’s law of motion theory, units like meters, seconds, and so on. Concepts like gravitational acceleration, kinetic energy, velocity, and so on.
4. You will be using branches and pull requests during your project. See https://github.com/JacquesCarette/Drasil/wiki/Contributor's-Guide for more details
5. ### We want to improve this user guide based on your feedback. Please create issue(s) on github with what you think is missing or not clear or needs to be included as you use this guide. You can assign issues to @oluowoj


## Instructions on how to: 

- build a virtual machine (optional)
- fork the Drasil repo and enable continuous integration, can be in this link: https://gitlab.cas.mcmaster.ca/smiths/cas741/-/tree/master/Tools/VM_Instructions - This is required to create your project in Drasil.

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

After all installation tasks and forking is completed and you are able to run existing example projects in Drasil, you are ready to create your own. You can use visual studio code or sublime or any other editor that you are familiar with.

**visual studio makes it easier to search folders and sub-folders.

** sublime creates links to occurrences of parameters or functions used within your package and other example packages (it only create links to files open files on your machine when you point with your cursor).

## Let’s get started


## Adding a new user and creating project sub-folder from template folder

1. If you are a new user, add your information Peoples.hs in \code\drasil-data\Data\Drasil\People.hs". Create a new row and follow the same format to add your name.

2. Create a new sub-folder for your project - Navigate to \code\drasil-example\Drasil.

3. Make a copy of template folder in the same folder and rename to your project name. Make sure you give your project an intuitive name. Double Pendulum can use DblPendulum, Projectile = Projectile, solar Water Heating System = SWHS etc. (note – project name should be one word, no spaces).

4. Import module Data.Drasil.People into Body.hs. This is the file where you added your name. This will be used to include your name as an author on your generated SRS document. E.g import Data.Drasil.People (Brenda)

5. Decide a name for your software system e.g gamePhysics and define in Concepts.hs

6. Create a new file in your project folder Concepts.hs and define your software system. E.g.
![image](https://user-images.githubusercontent.com/43192745/93569122-23706800-f95f-11ea-971b-6dde1d76fadc.png)

7. In body.hs add any terms used into SymbMap

8. Now you are ready to start constructing your SRS

## Creating a blank SRS template for your project, follow the steps below:

1. In your project folder, open Body.hs in \code\drasil-example\Drasil in your new project folder. Modify the file to reflect your project name by replacing all instances of the word 'Template' with your project name.(You can perform a find and replace operation)

2. Go to the si(system information)section of the code in body.hs, and populate the following fields: 
_sys = (name of your software system e.g dblpendulum)
	_authors     = [XXXX]<Add you have added your name to People.hs). The si data is used to hold global information about a system. 

![image](https://user-images.githubusercontent.com/43192745/93566683-68929b00-f95b-11ea-8dd1-cfec2648bf80.png)
3. Remember to import your software system name from Concepts.hs into body.hs as well as all other relevant modules.

## Modifying Main.hs for your software
		       
1. Update your Main.hs file: Your main module will load all the other modules in your project to build and generate your SRS.
2. Open Main.hs file in the current folder and replace all instances of 'template' with your project name, save and close.


## Creating sections in your SRS template within Body.hs

1. Build SymbMap function – As you build sections of your SRS, you will be required to build the symbMap constructor. 
2. Add ‘nw program’ in the second argument of SymbMap, and import the module where the combinator ‘program’ is defined i.e Data.Drasil.Concepts.Software (program)

   
## Update cabal
The. cabal file contains some information about your project, including all the modules used in your project. The information in. cabal is needed to actually build your project and connect all the packages included. As you add more modules to you project folder, you will need to update .cabal.

1. Navigate to …\code\drasil-example\drasil-example.cabal"
2. Add Concept.hs file (use the same format as existing records as a guideline). 


## Build your Project – run ‘make’
1. Navigate to the code folder
2. Type ‘run make’ to build your project.
3. Navigate to your project folder in ‘build’ to view your output files
4. By now your .html SRS file should show a blank SRS document.
5. When you build your project, a .tex version of your SRS document will be auto-generated in your SRS folder and the .html format will be auto-generated in the website folder.
6. After the build operation is completed, check the output of your SRS in the .html file. A cascading style sheet is also autogenerated in the same folder. 

## Updating Stable folder in \code\Stable\
1. Make a copy of your project folder from \Drasil\code\build\”xxxx”
 Paste in Drasil\code\stable to create a folder for your project. Ensure that the versions in stable matches build when pushing your project to your remote repository.

C:\Drasil\code\stable
2. Rename you folder with your _sys from SI constructor in Body.hs  
3. Update .html and .tex files (copy and replace) only.
4. When you build your project, and it says “- GENERATED OUTPUT MATCHES STABLE VERSION ”, then stable is up to date, no need to update. 
![image](https://user-images.githubusercontent.com/43192745/93874822-f0e9a680-fca1-11ea-88ca-3e723d652634.png)
  
## Logging

A log file will be auto-generated for your project after every build:

- Log file e.g \code\logs\yourproject.log"

## Adding Sections to SRS Body

1. After creating a blank SRS, you will be able to add sections to it and populate with information.
2. Body.hs module of your project will be used to add sections to your SRS.
3. Use the function mkSRS :: SRSDecl, the value of mkSRS will include all the sections required in your SRS document.
4. You will find all the sections that can be created in  ..\code\drasil-docLang\Drasil\DocLang\SRS
5. Begin adding sections using the excerpt in pt. 6 below:

6. mkSRS = 
             [RefSec $       #Adds the reference material section

              RefProg intro #Add the introduction blob

             [ TUnits       #Adds table of units subsection

      , tsymb [TSPurpose, TypogConvention [Vector Bold], SymbOrder, VectorUnits] – #Adds table of symbols with contents and specified      		    rules e.g ordering content of table, bolden vectors   	          symbols, adds purpose 

      , TAandA – #Adds table of abbreviation and acronym subsection
],
The sample screenshoot to add the above section
![image](https://user-images.githubusercontent.com/43192745/95074164-13d17d00-06dc-11eb-959b-69b092ef2e94.png)

7. Check to ensure that your import list contains the functions used in mkSRS constructor in pt. #6 above.
8. Potential imports required for adding sections, this is not an exhaustive list, but you will need pretty much all on this list and probably more depending on the sections on your SRS. Please note, if you add a module to the import list without using the import, you will get a warning while building your project.
Example:
import Drasil.DocLang (AuxConstntSec(AuxConsProg),DerivationDisplay(ShowDerivation),
   DocSection(AuxConstntSec, Bibliography, IntroSec, RefSec, ReqrmntSec,    SSDSec, TraceabilitySec),Emphasis(Bold), Field(..), Fields, InclUnits(IncludeUnits),IntroSec(..), IntroSub(IScope), ProblemDescription(PDProg), PDSub(..),RefSec(..), RefTab(..), ReqrmntSec(..), ReqsSub(..), SCSSub(..), SRSDecl, SSDSec(..), SSDSub(SSDProblem, SSDSolChSpec), SolChSpec(SCSProg), TConvention(..), TSIntro(..), TraceabilitySec(TraceabilityProg), Verbosity(Verbose), intro, mkDoc, traceMatStandard, tsymb, purpDoc)

9. At this point build your code and see what you got. You should see the sections in point 6 above displayed in your SRS.

## Adding more sections in SRS Body - Introduction
You can add the ‘Introduction’ section and related sub-sections into Body.hs. The SRS section builder is defined in this module: 

\code\drasil-docLang\Drasil\DocLang\SRS.hs"

1. Start a new section after the block in pt 6. 
2. Add introduction section to your project e.g for Introduction section add:
IntroSec $
    IntroProg #justification (phrase dblpendulum) – This line introduces the system you want to build. ‘justification’ is a constructor that needs to be defined in body.hs to hold the content of introduction preamble.
      [IScope scope], # This line adds the ‘scope of requirements’ section to SRS. You will need to define a constructor for scope in Body.hs with type ‘Sentence’. 
3. scope :: Sentence
scope = foldlSent [S "dblpendulum is the subject" +:+. S "dblpendulum is the focus", phrase dblpendulum]
4. Other sub-sections similar to scope in pt 3 can also be included e.g ‘Purpose’, just make sure that you add to import and SymbMap as required.
Sample section added for Projectile project:
![image](https://user-images.githubusercontent.com/43192745/94777309-45bbaa00-0391-11eb-8db4-7783dc95cc92.png)
5. Since we added a scope section, you will need to include the constructor name in symbMap. ‘scope’ is defined in ‘doccon’ constructor in …\drasil-data\Data\Drasil\Concepts\Documentation. 

![image](https://user-images.githubusercontent.com/43192745/94777925-4acd2900-0392-11eb-8dbe-85caf641fd05.png)
6. In the 3rd argument of symbMap add ‘doccon’ 
(nw “your software package name” : [nw program] ++ map nw doccon)


## Adding more sections – Add ‘Specific System Description’(SSD)Section
  
1. Before you add the SSD section, you will need to define the following parameters in body.hs using ‘Sentence’ types:

a) prob: to define the problem to be solved by the system

b) terms: This is used to define the terms to be defined in the terminology section

c) physSystParts: This is used to describe the physical parts of the system you intend to build.

d) goalsInput: Define this intro. Sentence for the goals statement section

2. Create a module figures.hs of your physical system diagram and define a function for your figure. 
- Add a folder for your project in ..\Drasil\code\datafiles

- Save your image in your project folder

- Add your image to your function defined in Figures.hs

- Add Figures.hs to your import list in Body.hs

3. Add SSD section and subsections to Body.hs – see excerpt from a sample project below
![image](https://user-images.githubusercontent.com/43192745/92657507-f66ae800-f2c2-11ea-8e51-916451be0e62.png)


## Adding Goal Statements section.

1. Add a new subsection to mkSRS:
![image](https://user-images.githubusercontent.com/43192745/96009587-d2914980-0e0e-11eb-8efa-58ce51a10dda.png)
2. The goalsInput function defines the preamble of your goal statement.
3. You can define goalsInput function in body.hs or in your Goals module.
4. Create a new module Goals.hs in your working folder.
5. You will require ‘goalStmtDom’ concept from Data.Drasil.Concepts.Documentation to be added to your import list in your Goals.hs module. You will use this function in defining your actual goal statement. E.g. 

![image](https://user-images.githubusercontent.com/43192745/96008019-1e42f380-0e0d-11eb-8e1a-000bdd3d077e.png)

6. Define your goal statement using ‘ConceptInstance’ type
7. Add your module to the import list in Body.hs to display your Goal statement section and update SymbMap as required.
8. Add goals to your symbMap or to ConcInc in point # 10 of the next section (Assumptions section)
9. Add all other required parameters to your import list.
10. Add your module to example.cabal

## Adding Assumptions Section

1. Declare assumption section – Add “Assumption” section to makeSRS function in Body.hs.
2. Create a new module “Assumptions.hs” and define the functions for your assumptions.
3. Determine and define your assumption functions in your assumption module e.g.

![image](https://user-images.githubusercontent.com/43192745/95663720-7d53f000-0b0f-11eb-9709-f2fa50be0341.png)

4. Define ‘Assumption’ with ConceptInstance type.
5. Use assumpDom keyword and the definition of your assumptions.
6. ‘assumpDom’ gives a UID to all the assumptions defined.
7. Plug your module into code\drasil-example\drasil-example.cabal
8. Remember to import the required modules into Assumptions.hs including:
  ** import Data.Drasil.Concepts.Documentation (assumpDom)
9. Import Assumption module into Body.hs. 
10. To create a section for assumption in body.hs, add assumption to SymbMap. (An efficient way to do this is to create a function that will hold the assumption and other sections of the SRS).Add concIns to SymbMap ‘section’ constructor in Body.hs

![image](https://user-images.githubusercontent.com/43192745/95671244-74403e80-0b62-11eb-9c03-168497ec0bfb.png)

Note: As you continue to build your srs, you will add more arguements to concIns
11. Run “make” to build your program.


## Adding Theoretical Models section.

1. Declare the TM section in SRSDecl 
2. Define the components to be used in construction of TM (e.g Symbol, Units, DefiningEquation) by adding an argument to define these variables. See screen shot below. Use Type ‘Fields’

![image](https://user-images.githubusercontent.com/43192745/95670996-f8dd8d80-0b5f-11eb-8a36-9961e48e0376.png)

3. Define the stdFields function in Body.hs as shown below. These functions will be used in building your Theoretical model and other models.

![image](https://user-images.githubusercontent.com/43192745/96004090-f782be00-0e08-11eb-9543-2711d61fae18.png)

4. Create a new TMods.hs in your project folder. 
5. Where applicable, reuse theories from module Data.Drasil.Theories.
6. You can also define your ‘Theories’ specific to your project following the same format in \code\drasil-data\Data\Drasil\Theories\Physics.hs" 
7. Import the necessary modules
8. Plug your file into example.cabal

## Adding General Definitions.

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

This is in body symbMap field
I added second here 
![image](https://user-images.githubusercontent.com/43192745/93263171-6372f780-f773-11ea-9e1c-d4321f50faab.png) and to import list
Check Drasil\Theories to see if any of your theorirs can be imported

-------------------------------------Sept 16 work
GDs,
Add GDs to si: in body
Then add GenDefs to SymbMAp
Add to import list
Create Gendefs.hs file
Connect to Cabal
Define genDefn List all the imports
Add genDefn import to body
You can define and empty gendefns for now populate your general definition file later
Actually, you need to define all your gendefs first.

Run your project with the executable name in cabal e.g make diff_dblpendulum
------------Sept 17-18
Add instance model section to body
Create instance model file and add to cabal
Add to symbmap
Error on sthing not found in SymbolMap, I added it to symbol in unitals

Create a RelationConcept from a given id, term, defn, and relation.
makeRC :: String -> NP -> Sentence -> Relation -> RelationConcept
makeRC rID rTerm rDefn = RC (dccWDS rID rTerm rDefn)

helper function to build unitals is found here:
Drasil-lang/language/Drasil/chunk/unitals.hs

I defined pendulum in Drasil-data concepts/physics.hs\\\


Sept 22
Add instance model and other subsections

Add required import i.e iMods
Add info to symbMap – iMods


Defining your constraints
Add inputConstraints to systeminformation(si) in body
Add input constraints and outputConstraints to unitals and define them in unitals
----------------------

---earlier: I added srsDomains to SymbMap of Body.hs

------- I added this to concepChunk of SymbMap of Body.hs
