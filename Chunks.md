# The Drasil Framework
Much of Drasil's framework is based on the principles of information encoding, reusability, and traceability. Information encoding, in its truest form, is the idea that once we teach Drasil about a piece of semantic information, it should remember the information forever. Another user should not have to teach it again. Thus, we can improve the efficiency and reliability of generating programs that require knowledge from different domains. Drasil has already demonstrated this quality with the domain of physics in particular. For example, much of the information from the `Projectile` example may be found in the `Pendulum` or `GamePhysics` examples. After all, physics theories and facts should not have to be changed or repeated from one use-case to the next. The law of inertia will not change whether the object is a projectile, pendulum, or video game object. And this idea is exactly the principle of information encoding that Drasil is trying to use. The reuse of information itself is almost trivial, so long as it can be understood and is in the proper format. Once Drasil has sufficient and meaningful knowledge of an idea or topic, other programs may be created that can reliably receive those ideas and put them to good use. 

The tricky part to all of this is teaching Drasil the information in the first place. It is not enough to just tell Drasil that `"F = ma"`, especially not if it is given as a `String` without any context. With that, Drasil would be able to regurgitate the given information, but it would not be able to use it with significance. This specific reason is why some people Drasil cannot just pick up a Physics textbook and start reading it. As smart as computers are today, they are not at the point where self-taught information is reliable or efficient. Although there have been great strides in this respect with Grammatical Frameworks and machine learning, this kind of information is near useless because the program cannot understand the semantic meaning.

Hence, our method for teaching Drasil information with semantic meaning is to break up that information into small `Chunks` of data. These `Chunks` may then have rules applied to them that faintly imitate the logic of human interpretation. By defining `Chunks` with a set of rules (recipes), we can enable the transformation and application of knowledge going from a single project to a whole domain. This article will help to define `Chunks`, their uses in `Recipes`, and the way they may be used to transfer information across a whole domain.

# TODO: Fill in Sections
## Chunks
As the basis for all information encoding in Drasil, chunks have become an integral part of allowing us to use and maintain the current database of knowledge. At its core, a chunk is a data type specialized in holding a specific type of information for a specific purpose. For example, `NamedChunks` are often used for objects that have a unique identifier and an associated term. `ConceptChunks` mirror real-world concepts by including the idea, definition, and domain for a particular concept. Something like a `QuantityDict` can have an idea, the space in which it exists, units and a symbol. Many other chunks exist within Drasil that allow the program to hold the required information and its meaning so that knowledge may be used in generated models, definitions, and theories.

### Structure
Chunks are usually made up of lower-level types with different purposes. A chunk whose purpose is to hold all the information needed for a mathematical variable would need a symbol, description/definition, and units (as shown below). This particular example gives a name to the concept which is built from a quantity and its units. The structure of a chunk can be thought of as a wrapper of sorts. It encases only the necessary information to perform its job, but its contents may be unwrapped and used one at a time. The wrapper itself may be wrapped again with more things added to it (like an abbreviation or a domain). This is primarily how one idea can be built upon in Drasil.

![ChunkDiagram](https://user-images.githubusercontent.com/69334555/126186580-4e763924-969e-47b2-aac9-42063efdb7c3.png)

### Implementation

So, how do we represent this in code? Conveniently, we can use Haskell's record-type syntax along with lenses to define set and get the information we need from within the chunk wrapper. This way, we can wrap wrappers without worrying about the "level" of wrapping around one particular identifier. Using this, one UID can be represented in a hierarchy of chunks, with no information loss when upgrading to a larger chunk. A straightforward example of this is the progression from a lower-levelled `NamedChunk` to something much larger like a `TheoryModel`. One of the smallest chunks (`NamedChunk`) is defined as follows:
```Haskell
data NamedChunk = NC {_uu :: UID, _np :: NP}
```
It contains a unique identifier (`UID`) and a term that can be used in creating sentences (as a noun phrase, `NP`). As of now, we don't know what this `NamedChunk` is or what it can do, but we do know that it exists and we can use it in a sentence with proper pluralization and capitalization. Most likely, these chunks will be common nouns that are significant enough to have a name. Two `NamedChunks` may also be combined to produce a new `NamedChunk` that carries both of their terms. We can start to define single words and simple ideas like `table_` and `symbol` and then combine those to make a `tableOfSymbol` `NamedChunk` idea, which is more complex. Using the wrapper analogy, we unwrap the term from `table_` and `symbol`, then rewrap them after placing an "of" between them to get a `tableOfSymbol` chunk.

A `NamedChunk` can either be used as a method for getting a defined term or build upon. The "next step" up from a `NamedChunk` is an `IdeaDict`, which contains a `NamedChunk` and maybe an abbreviation. We can see the direct progress in its type definition:
```Haskell
data IdeaDict = IdeaDict { _nc' :: NamedChunk, mabbr :: Maybe String }
```
As we continue to learn more about what exactly we want this chunk to represent, we can gain more specifics about the idea and directly create a richer type to work with such information. From this point, there are many options available to continue adding information. If the idea should be made into a concept, we can use a `ConceptChunk` to wrap the idea along with a definition and its domain:
```Haskell
data ConceptChunk = ConDict { _idea :: IdeaDict -- ^ Contains the idea of the concept.
                            , _defn' :: Sentence -- ^ The definition of the concept.
                            , cdom' :: [UID] -- ^ UID of the domain of the concept.
                            }
```
If we know the concept is a quantity or can be treated as one, it may become a `QuantityDict` or `DefinedQuantityDict`:
```Haskell
data DefinedQuantityDict = DQD { _con :: ConceptChunk
                               , _symb :: Stage -> Symbol
                               , _spa :: Space
                               , _unit' :: Maybe UnitDefn
                               }
```
By continuously wrapping the information needed, we can successfully encode relevant knowledge in a useful and practical manner.

Eventually, we build up relevant chunks through seeing common patterns in examples and actual documentation. We have various high-level chunks dedicated to units (`UnitDefn`, `UnitaryConceptDict`, `UnitaryChunk`, `UnitalChunk`), relations (`RelationConcept`), quantities (`QuantityDict`, `DefinedQuantityDict`), uncertainties (`UncertainChunk`, `UncertQ`), and much more. Our foundation of knowledge is built upon these chunks, and the strong typing of Haskell really emphasizes the semantic meaning that should be associated to each type. As Drasil grows, more and more chunks will be added with different chunk types, thereby allowing our database of knowledge to grow alongside it.

### Lenses

Perhaps a more programming-oriented way of thinking about chunks is to view them as lenses.

## Recipes
## Information Encoding
### Application of Information

## Other
#### Analyzing Chunks

It can be quite difficult to see the dependencies of each chunk, so making graphs and data tables (by running `make analysis`) can help us to fine-tune which chunks should exist and which chunks need to be modified.

##### Jotting down ideas, not currently used but may be relevant
These are all very important aspects needed to keep programs relevant and usable. This also means that Drasil should be able to adapt to new knowledge while still holding on to older information. As users input knowledge needed to complete their goals or projects, Drasil should be able to absorb information and consistently generate reliable artifacts dependent on that information. Of course, there will be many steps in between giving Drasil information and it giving back meaningful documentation, but the idea of Drasil constantly gaining knowledge should be present any time we choose to work with it.

For example, a concept can be stored in a `ConceptChunk`, which holds the unique identifier, term, maybe an abbreviation, a definition, and a domain for a real-world concept in physics, mathematics, or computer science.