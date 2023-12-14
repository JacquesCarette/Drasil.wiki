# Refined Theories Version of Drasil

The traceability and dependence between knowledge currently in Drasil is not always explicit.  This makes it difficult to systematically analyze and reuse the existing information.  We don't currently explicitly know if an existing theory can be reused in another problem.  For instance, the equations for projectile motion only mention the translation of the body, not its orientation.  The fact that orientation is out of scope is not currently explicit, so someone could naively use the existing theories inappropriately.

## Theories

Potential components of a theory ...

Refinement.  Rationale for constraints.  Inherit or justify assumptions.

### Context Theories

In science and engineering the theories that are used to solve practical problems are built on a foundation of mathematical and physical knowledge. For practical reasons, it is not usually feasible to define all of the details down to the most fundamental level. For instance, the audience reading the requirements will typically know the concepts of real arithmetic, differentiation, trigonometry, etc.  Nevertheless it is helpful to make the dependence on fundamental theories explicit, even if those theories themselves are not explicitly defined. These theories form the context in which the higher level theories exist.

Examples: 

### Background Theories

Examples: 

### Helper Theories

Examples:

### Generic Theories

Not specialized to a specific problem.  Likely reusable across many problems.

Examples:

### Problem Specific Theories

Examples:

### Final Theories

step before refinement to code.  Mentioned explicitly by requirements.

Examples: