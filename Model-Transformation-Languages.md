A Model Transformation Language (MTL) provides a language that operates on models to extract information (query), identify errors and inconsistencies (verification), and produce textual artifacts (generation), including code.
With this definition, Drasil can be viewed as an MTL.  We should, therefore, have a better idea of what other MTLs exist and what they are capable of doing.

A list of MTLs is given at:
https://en.wikipedia.org/wiki/Model_transformation_language.
We should look at this list and determine what lessons there are to be learned from others.
The specific question is whether the knowledge in Drasil could be captured in an existing MTL.

# Definition of MTL
* model transformation can be broken down into M2M transformation or M2Text/Code (a.k.a. code generation) (StephanAndStevenson2009)

# Advantages of Using MTLs
* syntax is available to make referencing model elements with more ease (https://en.wikipedia.org/wiki/Model_transformation_language)
* "models are the only elements that change (as the implementing software code is generated and updated automatically)" (StephanAndStevenson2009)

# Review of Existing MTLs
We need some way to compare and contrast the existing tools.
The key question is whether they can capture Drasil style knowledge.
Could we enter an expression in one of these languages and generate documentation and code?

# Research (WIP)

## [StephanAndStevenson2009](https://gitlab.cas.mcmaster.ca/SEforSC/se4sc/blob/2f70a21d01b17288ab6b18f2ae1025d200d58d79/SciCompAndSoftEngPapers/StephanAndStevenson2009.pdf)
Talks about the following 3 popular M2M model transformation languages and compares their work with Ecore models as a foundation for comparison:
- Atlas (ATL) : 
### **_EMF_**
- a graph-transformation based approach
- work with Ecore models (which is widely used in both industry and research)
- "based on the Query/View/Transformation (QVT) standard set by the Object Management Group"
### **_KerMeta_**
- a direct-manipulation approach
- work with Ecore models (which is widely used in both industry and research)
- "based on the Query/View/Transformation (QVT) standard set by the Object Management Group"
### _**ATL**_
- hybrid approach
- work with Ecore models (which is widely used in both industry and research)
- "ease of use and expressive power and still allows for modularity"