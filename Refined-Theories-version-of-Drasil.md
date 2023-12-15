The traceability and dependence between knowledge currently in Drasil is not always explicit.  This makes it difficult to systematically analyze and reuse the existing information.  We don't currently explicitly know if an existing theory can be reused in another problem.  For instance, the equations for projectile motion only mention the translation of the body, not its orientation.  The fact that orientation is out of scope is not explicit in the current version of Projectile, so someone could naively use the existing theories inappropriately. A more formal version of the theories will also help with codifying the knowledge in the Drasil DSLs. 

Part of the problem is that the connection between the theories currently mostly depends on the author writing text to make the connection.  If we made the theories more formal, then the connection between them could be enforced.  For instance, the Drasil compiler could complain if a theory is used in a context where one of the assumptions on which it is based is not valid.  For instance, an equation assuming constant acceleration is not valid when the acceleration varies with time. 

Although more formality is desirable, we still desire the flexibility to use informal arguments when needed for practical purposes.  For instance, the author of a requirements document can usually assume that the reader is familiar with basic mathematical concepts, like real arithmetic, trigonometry, differentiation, vectors etc. Rather than have to define the details of these basic building blocks, the author should be should be able to assume that  (flexiformal [(Iancu, 2017)](https://d-nb.info/1141379643/34)).

Methodology - going through the projectile example (link).  Redoing sections.  Highlight major changes.

# Addition of Types

# Scope Decisions

# Modelling Decisions

# Changes to Theories

## Potential components of a theory ...

Refinement.  Rationale for constraints.  Inherit or justify assumptions.

### Refname

### Label

### Source

### RefBy

### Equation

### Description

### Constraints

### Notes

### Detailed Derivation of This Theory

### Context Theories Used by This Theory

### Initial Theories Used by This Theory

### Preconditions for This Theory

### Units

### Input

### Output

### Input Constraints

### Output Constraints

## Context Theories

In science and engineering the theories that are used to solve practical problems are built on a foundation of mathematical and physical knowledge. For practical reasons, it is not usually feasible to define all of the details down to the most fundamental level. For instance, the audience reading the requirements will typically know the concepts of real arithmetic, differentiation, trigonometry, etc.  Nevertheless it is helpful to make the dependence on fundamental theories explicit, even if those theories themselves are not explicitly defined. These theories form the context in which the higher level theories exist.

Examples: 

## Background Theories

Examples: 

## Helper Theories

Examples:

## Generic Theories

Not specialized to a specific problem.  Likely reusable across many problems.

Examples:

## Problem Specific Theories

Examples:

## Final Theories

step before refinement to code.  Mentioned explicitly by requirements.

Examples: