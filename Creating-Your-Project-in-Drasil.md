Creating Your Project in Drasil


After all installation task is completed and you are able to run existing example projects in Drasil, you are ready to create your own project in Drasil. You can use visual studio code or sublime or any other editor that you are familiar with.

Follow the steps below:

1. Go to "C:\Drasil\code\drasil-data\Data\Drasil\People.hs". Create a new row and follow the same format to add your name.

2. Navigate to \code\drasil-example\Drasil on your local.

3. Copy and paste the template folder into the same location as pt 1 above and rename to your project name e.g DblPendulum. Make sure you give your project a name related to what it is e.g. Double Pendulum can use DblPendulum, Projectile = Projectile, solar Water Heating System = SWHS etc. (note – project name should be one word.

4. Import module Data.Drasil.People into Body.hs. This is the file where you added your name. This will be used to add your name as an author of your project SRS. E.g import Data.Drasil.People (Brenda)

5. To create a blank SRS template for your project, follow the steps below:

6. In your project folder, open Body.hs file("C:\Drasil\code\drasil-example\Drasil\”Your Project folder”\Body.hs"), modify the files to reflect your project name, replace all instances of the word 'Template' with your project name.(You can do a find and replace)

7. Go to the si(system information)constructor and populate the following: 
- sys = your project name – 
Create a constructor for it in body
dblpendulum :: CI
dblpendulum = commonIdeaWithDict "dblpendulum" (pn "Double Pendulum System") "Double Pendulum" []
		       - author = update to the name logged in Drasil
		      **How are the rest of the sys information set??
4. Open Main.hs file in the current folder and replace all instances of 'template' with your project name, save and close. 
5. Add to SymbMap, the program name i.e _sys value e.g nw dblpendulum
6. For new Drasil users, add author name in body
7. Define project tiltle here as well to be moved to Concepts.hs later.
   
----------------------------------------------------
1. Navigate to C:\Drasil\code\build
2. Copy 'Template' folder and paste in the current folder and rename to your project name
3. Modify 'Makefile' in your SRS folder to reflect the output file name of your SRS documenting
   and corresponding .tex file. These would be the file names generated for your SRS
   
-----------------------------------------------------
1. Navigate to "C:\Drasil\code\Makefile" and update with your project executable
   file names and location 
   
---------------------------------------------------------
1. "C:\Drasil\code\drasil-example\drasil-example.cabal" - update script with new example
with only file. How or when does user add other file. The only file i currently have is body.hs
   
     
   Notes:
  1.  C:\Drasil\code\drasil-theory\Theory\Drasil:  contains theory for Drasil language,
   instance model, Gen def etc generic
  2. C:\Drasil\code\drasil-printers - contains printers for Drasil language
  
  
  ------Current status July 22: Running make, getting errors for author and sys, looks like it needs to be added to
DblPendulum package, will check tomorrow.  

23rd July

1. From the error yesterday, I thought I could create a concept file for my project and define the value of sys “dblpendulum” in there, but too many errors, I just defined it in dblpendulum for now
2. author was fixed by adding my name in \drasil-data >> people

3. For _sys = author, simple use the code in Body.hs, we will later move this to Concepts as we gradually build the project.

4. I plugged in dblpendulum in cdb if not it will throw an error that dblpendulum is not found in Term database. 

5. Finally, I was able to build DblPendulum example

6. The following files will be created for you in the location below: 

- Log file e.g "C:\Drasil\code\logs\DblPendulum_log.log"
----------------------------
- "C:\Drasil\code\build\DblPendulum\SRS\DblPendulum_SRS.tex" – This is the latex file generated for you project SRS
-----------------------------
- New folder: C:\Drasil\code\build\DblPendulum
   Subfolder 1: C:\Drasil\code\build\DblPendulum\SRS
     Files: "C:\Drasil\code\build\DblPendulum\SRS\DblPendulum_SRS.tex"
"C:\Drasil\code\build\DblPendulum\SRS\Makefile"
   Subfolder 2: C:\Drasil\code\build\DblPendulum\Website
      Files: 
"C:\Drasil\code\build\DblPendulum\Website\DblPendulum_SRS.css"
"C:\Drasil\code\build\DblPendulum\Website\DblPendulum_SRS.html"
-----------------------------
7. Copy the build folder for your example and add to C:\Drasil\code\stable e.g C:\Drasil\code\stable\dblpendulum
I changed to all lower case i.e the folder name just to match the rest of the examples, content remains unchanged. Each time there is a build and there is a difference between build abd stable, then the files here need to be updated. Makefile is rarely updated except in the case of a change.

When you build your project, and it says “- GENERATED OUTPUT MATCHES STABLE VERSION ”, then stable is up to date, no need to update.


New blank Project has been created.
Part 2:
1. Add sections to your SRS template via Body.hs
2. Use 
mkSRS :: SRSDecl
mkSRS = [RefSec $     #Adds the reference material section
    RefProg intro     #Add the introduction blob
      [ TUnits        #Adds table of units
      , tsymb [TSPurpose, TypogConvention [Vector Bold], SymbOrder, VectorUnits] – #Adds table of symbols with contents and specified      		    rules e.g ordering content of table, bolden vectors   	          symbols, adds purpose 
      , TAandA – #Adds table of abbreviation and acronym
      ]]

The above script add the following sections to your SRS document:
1. Reference Material
2. 
Section 3
1. Create a new file in "C:\Drasil\code\drasil-example\Drasil\DblPendulum\Goals.hs" to add goal statement for your project
2. Add the following to Symb map to generate the Goals Statement Section.

August 24, 2020. Picking up from where I left
Still on body.hs. Trying to create all the sections with the none or minimal amount of information in each section.

Introduction has some dependencies i.e. scope and justification, so they need to be defined in body.hs
----------------------------------------
Still here on Sept 2. I am getting errors that scope in not in term map while I try to add introduction section
Create constructors:

Wait a minute: define IntroProg and Iscope in import list for DocLang.

Run make, still getting error:

Added import Data.Drasil.Concepts.Software (errMsg, program)
And changed [nw dblpendulum to (nw dblpendulum : [nw errMsg, nw program])


I am proceeding with other changes since I am still getting the scope error, I will try and create other sections in the document and see

C:\Drasil\code\datafiles\DblPendulum
![image](https://user-images.githubusercontent.com/43192745/92034710-9f519a00-ed3b-11ea-8e7f-d549d8115ef6.png)

I am creating an introduction section but it has other sub-sections that are dependencies. So I have to add the following dummy info to body.hs hold those terms in the above screen

![image](https://user-images.githubusercontent.com/43192745/92035320-85648700-ed3c-11ea-9907-d03b77266e80.png)


Create a new module called Figures.hs for your images
Add import to body.hs


