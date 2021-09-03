Drasil is based on *information* as the principal 'unit of knowledge' being manipulated. Information needs to be 'encoded', otherwise it's basically just a bunch of binary data, with which little can be done. So we need to tag things so that we know what is being represented. Then we build up a database of such information that can be re-used. In particular, we strive very hard to ensure that information exists only once in our database. As a side-benefit, we obtain traceability, as we can see where various pieces come from.

For example, there are a handful of basic physics laws for rigid body movement. Once these are captured, they can be re-used as often as needed. Thus our examples `Projectile`, `Pendulum` and `GamePhysics` all use some of the same base physics knowledge.

## Encoding 

The tricky part is to come up with an encoding for this information, so that the information is re-usable. If we represent `"F = ma"` as a string, the only thing we can do with that is print it. But if we know about force, mass, acceleration, equality, and multiplication, then this can be stored in ways that are more useful.

There ends up being multiple layers of information, all of which we want to structure. At the bottom, we want words, expressions, formulas and some form of code. These need to be organized, basically adding various tagging of the kinds of information we have. Some of the most important information for research software comes in the form of *theories*, which assemble a lot of disparate information into a coherent unit. Eventually, we want to produce various artifacts (such as specification documents), and so we use the same idea, and we encode the *recipes* for making various documents too.

### `Expr` and `Sentence` and all that

There are different kinds of information. Some is more of a mathematical nature, what are often called *expressions* and *formulas*. These are represented as embedded languages, [Expr](Expr) and [ModelExpr](ModelExpr). `Expr` is for well-understood mathematical expressions that are translatable to both visual representations and code representations. `ModelExpr` are mathematical expressions that do not necessarily end up in code, but occur commonly in specifications. There is also [CodeExpr](CodeExpr) for representing of code.

### Chunks and Classes

At a higher level, we have the kinds of information that is often the subject of things like [Ontologies](https://en.wikipedia.org/wiki/Ontology_(information_science)). We were unsure what information would be needed, so we built our own ``upper ontology'' in an ad hoc way as items arose. For example, things like *concepts*, *named ideas*, *quantities* and *unitals* (quantities with units) all arise naturally when encoding the information contained in research software.

In Drasil, this information occurs in two different guises: concrete representations and abstract interface. 

#### Concrete representation

We call the concrete representation "chunks" (which is a bad name, in retrospect, but we started from ideas from [literate programming](http://www.literateprogramming.com/)) captures *information that we have*. The different [kinds of chunks](Chunks) encode different kinds of information. These form a hierarchy (well, a graph, but it's harmless to think of it as a hierarchy for now), via more or less literal containment. We use Haskell records to implement them.

#### Abstract interface

When we want to use information, frequently we have specific requirements as to what information must be present, and we don't care if the concrete representation turns out to have more information. In other words, we would like to be *polymorphic* over the concrete representation, as long as our needs are fulfilled. Thus we need a set of interfaces to the information. To represent this knowledge, we use the **classy lenses** approach

(to finish)

### Theories

At a higher level still, we have **theories** and **models**.

(todo)

### Recipes

(todo)

## Example
It can be difficult to see the volume of information we are communicating from our encoded databases to our generated artifacts. To help visualize just how much information is repeated in a software project, we took a snippet of each section of generated artifacts from GlassBR and organized them in the figure below. The figure itself is meant to look almost chaotic and disorganized, because that is how software tends to organically grow. Each shape/colour represents a section of information that is pulled from the Drasil source (top left box).

![image](https://user-images.githubusercontent.com/69334555/129775028-56b17d61-1ae2-4487-83c4-d1bb54ba8e80.png)