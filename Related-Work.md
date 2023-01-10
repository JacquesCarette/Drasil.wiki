There is a lot of work that's related, for various versions of 'related'. Right now, this page will be unclassified, but that also really ought to be done.

Table of Contents:
- [[Draco|Related-Work#draco]]
- [[DMS|Related-Work#dms]]
- [[Literate Programming|Related-Work#literate-programming]]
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

### Description

Semantic Design's [DMS page](http://www.semdesigns.com/Products/DMS/index.html) provides a good high-level (marketing-oriented) summary. While DMS was [widely presented in 1992](https://dl.acm.org/doi/pdf/10.1145/129852.129859), based on a 1990 PhD of the author, Ira Baxter, it continued to evolve for a number of years (eg [paper at IWPSE 2002](https://dl.acm.org/doi/pdf/10.1145/512035.512047?casa_token=eBlPfmJ6YNsAAAAA:q4Uw_jSAJptobAdYMK7r-ws4dQjcK7D5qGJnx_6A_htXROF9YTbGtj5xx0lgIw9Zk2WeMfuoBGDsuQ)) but has not been talked about much since.

The general vision is centered around the concept of **design maintenance**. In its own words *for large software systems, the design information that rationalizes its implementation given its specification is the fundamental artifact to capture and modify*.

DMS fundamentally assumes a fairly high level of formality, i..e that a specification exists, that there might be multiple implementation in multiple languages, that the implementation(s) are derived from the specification *in a justified manner*. DMS follows the Draco model.

### Analysis

While the DMS description assumes high levels of formality, it seems that the infrastructure has been used for a variety of tasks (see the IWPSE paper) that are not so well specified. In some sense, it appears that the author's expertise in program transformation and program analysis is what is being leveraged, rather than DMS *the system*.

DMS does have *domains*, but all its implemented domains appear to be programming languages. 

DMS, as originally envisioned, aims for even more automation, and more formality, than Draco. It also focuses very hard on code, even though it 'encodes' it differently, because it tries to deal with 'design maintenance' at its core. So it is very much a transformational system. Details are a little hard to see, as it is closed source.

## Literate Programming