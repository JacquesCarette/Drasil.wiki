Notes from doing Pendulum example.

This wiki page is for keeping track of progress on the Double Pendulum example, as well as documenting the process of generating artifacts.

After all installation task is completed and you are able to run existing example projects in Drasil, you are ready to create your own project in Drasil

1. Navigate to \code\drasil-example\Drasil
2. Copy and paste the template folder into the same folder (Drasil) and rename to your project name
   e.g DblPendulum
3. Open Body.hs file("C:\Drasil\code\drasil-example\Drasil\DblPendulum\Body.hs"), modify the files to reflect your project name, replace all instances
   of the word 'Template' with your project name, 
         - Populate SystemInformation section
		 - This means user's name needs to be in the system first - This should be one of the first steps
** Add name into "C:\Drasil\code\drasil-data\Data\Drasil\People.hs"
**Import module Data.Drasil.People into Body.hs for author set up

		       - sys = your project name – name should be added to concept file and imported to body.hs for a specific example.
		       - author = update to the name logged in Drasil
		      **How are the rest of the sys information set??
4. Open Main.hs file in the current folder and replace all instances of 'template' with your project name, save and close. 
   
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

4. Finally, I was able to build DblPendulum example

5. The following files will be created for you in the location below: 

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
6. Copy the build folder for your example and add to C:\Drasil\code\stable e.g C:\Drasil\code\stable\dblpendulum
I changed to all lower case i.e the folder name just to match the rest of the examples, content remains unchanged. Each time there is a build and there is a difference between build abd stable, then the files here need to be updated. Makefile is rarely updated except in the case of a change.

When you build your project, and it says “- GENERATED OUTPUT MATCHES STABLE VERSION ”, then stable is up to date, no need to update.

