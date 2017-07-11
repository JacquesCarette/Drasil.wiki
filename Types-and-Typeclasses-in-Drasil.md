## How to Read This Document
Headers in bold denote typeclasses. The symbol associated with this typeclass precedes the header. Functions listed after the header represent the typeclasses defining fields. Types are listed under a typeclass with a (\-).

## Typeclasses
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
### Concept: defn, cdom
All `Unit`s are `Concept`s in addition to;
- ConceptChunk
- CWrapper
- ConVar
- ModualChunk
- RelationConcept
- UnitalChunk
- CQSWrapper
- UCWrapper
- ConstrConcept
- UncertQ
