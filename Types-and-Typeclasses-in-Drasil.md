## How to Read This Document
Headers in bold denote typeclasses. The symbol associated with this typeclass precedes the header. Functions listed after the header represent the typeclasses defining fields. Types are listed under a typeclass with a (&bull;).

## Typeclasses
### HasName
- Person
### LayoutObj
- Contents
- Section
### NounPhrase
- NP
- CI
### Chunk: id
Everything that follows is a `chunk`
### CommonIdea
- CI
### NamedIdea: term
All types that are instances of `Concept` and `SymbolForm`* in addition to;
- CI
- LCChunk
- MethodChunk
- ReqChunk
- NamedChunk
- NamedRelation
- NWrapper

\* Note `SF` is not an instance of `NamedIdea`
### UnitEq
- DerUChunk
### Unit
All `UnitEq` have instance `Unit`. This just adds `DerUChunk` currently.
- FundUnit
- UnitDefn
### <sup>C</sup>Concept: defn, cdom
All `Unit`s are `Concept`s in addition to;
- ConceptChunk
- CWrapper
- ConVar&#9734;
- ModualChunk
- UnitalChunk&#9734;&Dagger;
- CQSWrapper&#9734;
- UCWrapper&#9734;&Dagger;

Note `UncertQ` and `ConstrConcept` are also instances of `Concept`.
### &#9734; SymbolForm
All `Constrained` and `UncertaiQuantity` chunks are an instance of `SymbolForm` in addition to;
- QDefinition
- E
- SF
- UnitaryChunk&Dagger;
- VarChunk
- QSWapper
- UWrapper&Dagger;
### &Dagger; Unitary
These are `Chunks` that have a unit.
### Quantity
These are `Chunks` that are a quantity (not necessarily have a unit). All `SymbolForm`s are instances of `Quantity` with the exception of `SF`.
### UncertainQuantity
- UncertQ<sup>C</sup>&#9734;
- UncertainChunk&#9734;
- UncertainWrapper&#9734;
### Constrained
All `UncertainQuantity` are instances of `Constrained` in addition to;
- ConstrainedChunk&#9734;
- ConstrWrapper&#9734;
- ConstrConcept<sup>C</sup>&#9734;
### ExprRelat: relat
All ExprRelat are NamedIdeas
- NamedRelation
- RelationConcept<sup>C</sup>
- QDefinition&#9734;&Dagger;
- GenDefn<sup>C</sup>
### Theory
- TWrapper (not a `Chunk`)
- TheoryChunk
- TheoryModel<sup>C</sup>
### CodeEntity
- CodeDefinition&#9734;&Dagger;<sup>C</sup>
- CodeChunk&#9734;&Dagger;<sup>C</sup>
### CodeIdea
All `CodeEntity`s are `CodeIdea`s in addition to
- CodeName