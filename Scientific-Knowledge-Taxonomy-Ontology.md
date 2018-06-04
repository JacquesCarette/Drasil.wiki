To assist with progress on Drasil, we need to know the best practices for capturing and documenting scientific and computing knowledge.  We should also take advantage of any previous classifications and organizations of scientific knowledge.  This page collects and summarizes this information.

# Glossary, Dictionary, Taxonomy and Ontology
Define, compare and contrast glossary, dictionary, taxonomy and ontology.  This discussion should get things started:

http://thedatamaven.net/2017/04/whats-the-difference-glossary-dictionary-taxonomy-ontology/

# Literature Review

Start by finding as many resources as possible.  Ideally, someone will give an actual taxonomy or ontology that we can point to.  Any examples from science would be helpful.  Particular areas that Drasil already overlaps with are physics, computational mechanics, thermodynamics, heat transfer, and solid mechanics.  We also have knowledge of computer science, including data structures and algorithms.  As resources are identified, we should add them to the papers repo in se4sc.  It would be good to start a separate bib file that stores the scientific knowledge classification resources.

There may be useful resources found using the search terms expert systems and decision support systems, in combination with the domain areas that we are interested in.

## Possibly Relevant 
1. https://pdfs.semanticscholar.org/ecd5/fd6495da16f6b09a063c16029877151c9466.pdf
2. https://ieeexplore.ieee.org/stamp/stamp.jsp?tp=&arnumber=6832486
3. https://ai.ia.agh.edu.pl/wiki/_media/pl:miw:2009:brankevaluationsikdd2005.pdf
4. https://pdfs.semanticscholar.org/7753/2e4ecc6ab2f0ff38922d5dc39413a370ad13.pdf
5. Natalya F Noy and Deborah L McGuinness.  Ontology development 101: A guide to creating your first
ontology, 2001
6. http://citeseerx.ist.psu.edu/viewdoc/download?doi=10.1.1.41.7834&rep=rep1&type=pdf

## Research (Work In Progress)
### [VanRess2008](https://pdfs.semanticscholar.org/ecd5/fd6495da16f6b09a063c16029877151c9466.pdf) (Supplement to the link provided above)

Defines, compares, and discusses the three terms Taxonomy, Ontology, and Classification within the context of a formal paper. 

_**Classification**_
* Arrangement in groups or categories

_**Taxonomy**_
* Core property is that it possesses a hierarchical structure.

_**Ontology**_
* Provides a set of concepts from a certain domain that is well specified.
* [Gruber 1993] provides the definition “a specification of a conceptualization”

### [WupperAndMeijer1997](http://citeseerx.ist.psu.edu/viewdoc/download?doi=10.1.1.41.7834&rep=rep1&type=pdf)

Attempts to establish a set of fundamental definitions and notions to the fields of computer science and information technology. This is, in general, an attempt to clarify the relation of computer science and information technology with other scientific fields/disciplines. 

This is done with three separate frameworks: a formula, a diagram, and the tetrachotomy (_theory_, _method_, _language_, and _tool_)

### _**Formula**_

- Two fundamental notions which refer to the real world.

**Definition.** A _machine_ is a physical object which has been made to fulfill a well-defined purpose.

**Definition.** A _property_ is a physical phenomenon which can be ascribed to a physical object.

- Two supplementary notions which refer to the fundamental notions.

**Definition.** A _specification_ is a statement of properties, in some suitable language. It is said to _state_ a property to be obeyed or fulfilled.

**Definition.** A _schema_ is a description of the composition of part of which specifications are given. (i.e. to develop a solution)

- Problems accociated with the notions provided.

1. _adequacy_ is the problem of whether a machine has all desired properties.
2. _meaning_ is the problem of whether a specification states certain properties.
3. _acceptance_ is the problem of whether a machine fulfills a specification. 
4. _structure_ is the problem of whether a machine is an appropriate relisation of the schema.
5. _correctness_ is the problem of whether a schema satisfies a specification

### _**Diagram**_
Refer to the top of page 6 of http://citeseerx.ist.psu.edu/viewdoc/download?doi=10.1.1.41.7834&rep=rep1&type=pdf

**Definition.** _To formalize_ to write specification that states the exact desired properties.

**Definition.** _To validate_ to establish that a specification states the desired properties
* Methods to ensure validation:
1. _insight_, when the specification is clear
2. _prototyping_, where the prototype is tested or measured
3. _reasoning_, where properties are mathematically proven

**Definition.** _To implement_ the creation of a machine which fulfills the given specification.

**Definition.** _To verify a machine against a specification_ to ensure that a machine fulfills its given specification.

**Definition.** _To realize_ the creation of a machine which is the realization of a given schema.

**Definition.** _To verify a machine against a schema_ to ensure that a machine is the realization of its given schema.

**Definition.** _To design_ finding a suitable schema which satisfies a given specification.

**Definition.** _To verify a schema against a specification_ to prove that a schema satisfies its given specification. 

### _**Tetrachotomy: a computer scientist's principal task**_

Separates complex results into the following classes:

**Definition.** A _theory_, is a collection of scientific laws/theorems.

**Definition.** A _method_, is a collection of notions, rules, and procedures which help to systematically find a solution for a given problem.

**Definition.** A _language_ or _formalism_, is a collection of terms with well-defined syntax and semantics.

**Definition.** A _tool_, is a computer system by which parts of the activities can be automated.