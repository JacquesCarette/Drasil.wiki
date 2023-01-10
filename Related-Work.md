There is a lot of work that's related, for various versions of 'related'. Right now, this page will be unclassified, but that also really ought to be done.

Table of Contents:
- [[Draco|Related-Work#draco]]
- [[DMS|Related-Work#dms]]
- [[Literate Programming|Related-Work#literate]]
## Draco

### Description

Jim Neighbors' [Draco](www.semanticdesigns.com/Company/Publications/Draco_Approach_to_Software_1983.pdf) is an early 80s project that had very similar goals to Drasil (see also the later [Draco: A Method for Engineering Reusable Software Systems](https://homepages.cwi.nl/~storm/teaching/reader/Neighbors89.pdf). The abstract says "In particular, we are concerned with the reuse of analysis and design information in addition to programming language code", and "The goal of the work on Draco has been to increase the productivity of software specialists in the construction of *similar* systems" (where the emphasis was in the original).

Informative is the whole section: **What does Draco Do?**, reproduced here in its entirety:
1. Draso accepts a definition of a problem domain as a high-level domain-specific language which we call a *domain language*. Both the syntax and semantics of the domain language must be described.
2. Once a domain language has been described, Draco can accept a description of a software system to be constructed as a statement or a program in the domain language.
3. Once a complete domain language has been given then Draco can refine the statement into an executable statement under human guidance.

To detail some of the items above:
- a domain description is composed of a *parser*, a *pretty-printer*, *transformations*, *components* and *procedures*,
- the point of these is to help focus the refinement activity
- a lot of the work is around domain specific source-to-source program transformations and how to specify these

Some of the items form the conclusions are also worth repeating here:
- "We have found that the reuse of analysis and design is much more powerful than the reuse of code. [...] Code is very tricky to reuse. Many of the analysis, design and implementation decisions which went into its construction are absent from the code itself. Our experience of refinement histories more than 10 times the size of the final code speaks for a large amount of information missing in just the code itself."

More information and papers are listed on [Bayfront Technologies' web page about Draco](http://www.bayfronttechnologies.com/l02draco.htm) where Bayfront is Neighbor's consulting company and on his [DBLP page](https://dblp.org/pid/35/6560.html).

### Analysis

This has been quite influential in some circles (cited 688 times, with a related paper cited 234 times).

Pros:
- Domain Analysis
- Good degree of automation

Cons:
- still much too focused on code
- does not include documentation
- adding knowledge (a whole domain) is much too high a bar
- adding a domain requires way too much information/work

Context forces:
- long time ago, lots of generative technologies did not exist
- understanding that this kind of transformation-based system is easiest (by a lot) done in a host language that is functional was not yet pervasive
- system not open source, so could not be leveraged by others (instead, consulting company, which made sense at the time)

Fundamentally Draco **aims too high** by trying to **automate the hard / creative work**. By looking at **all** artifacts and only aiming to automate the **straightforward** parts (using modern technology), Drasil is different.

### Interesting factoids

- Jim Neighbors coined the term **domain analysis**.

## DMS

## Literate Programming