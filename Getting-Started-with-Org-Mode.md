# Org Mode

Given that we may expand Drasil in the future so that it can generate org mode files for emaccs, we will paste some relevant "getting started" links and information here.  With org mode we can write our documentation using a "markdown notation like" notation and we can mix the documentation with code as a literate document.  The org mode document (mixing documentation and code) can be exported to multiple formats, including html, LaTeX and code.

[Org Mode Beginning At the Basics](https://orgmode.org/worg/org-tutorials/org4beginners.html)

[Use Emacs Org mode to easily create LaTeX documents](https://github.com/JacquesCarette/Drasil/wiki/Getting-Started-with-Org-Mode/_edit)

[Org Mode Cheat Sheet](https://devhints.io/org-mode)

[Emacs Cheat Sheet](https://www.gnu.org/software/emacs/refcards/pdf/refcard.pdf)

[Images in LaTeX export](https://orgmode.org/manual/Images-in-LaTeX-export.html)

[Footnotes in Org Mode](https://orgmode.org/manual/Creating-Footnotes.html)

[Org Mode With Babel to Include Code Blocks](https://orgmode.org/worg/org-contrib/babel/intro.html)

[Literate Programming with Org Mode](http://howardism.org/Technical/Emacs/literate-programming-tutorial.html)

## Projectile example

The Jupyter notebook version has been converted into an [org mode version](https://github.com/smiths/caseStudies/blob/master/CaseStudies/projectile/projectileLesson/orgModeVersion/projMotLesson.org).

## Notes

- I've had good success using [GNU Emacs](https://www.gnu.org/software/emacs/) on my Mac.  The configuration files in this case is: `~/.emacs.d/init.el`.
- Emacs is sensitive to file extensions, so make sure that the name of your document ends in `.org.`  Alternatively, to make Emacs understand that this is an Org document, add the following to the top of your document: `MY PROJECT -*- mode: org -*-`.
- Footnotes are ended by two consecutive empty lines.
- The shell for a GUI application on a Mac in non-interactive mode may have different environment variables from the interactive shell.  You may need to set the environment variables again for the non-interactive shell.