The word "attribute" comes from [Formal Concept Analysis](https://en.wikipedia.org/wiki/Formal_concept_analysis). Our context is different: we don't have what they call "objects" as pre-defined. Rather we are trying to discover our objects, by seeing them as those things that share a similar collection of attributes!

Investigating this, we drew the following diagram:
![diagram](https://user-images.githubusercontent.com/1855141/219480019-bb2d65d7-52f9-41cc-afa0-c39ba7704565.jpg).

It makes sense to summarize the attributes here in plain text too, annotated with their type, along with some commentary:

0. uid                :: UID
1. term               :: NP
2. abbreviation       :: String (always optional)
3. definition         :: Sentence
4. concept domain     :: [ UID ]
5. reference address  :: String
6. short name         :: ShortName
7. space :: Space
8. symbol :: Stage -> Symbol (always paired with a space)
9. unit :: UnitDefn (always optional)
10. constraints :: [ ConstraintE ]
11. reasonable value :: Expr (always optional)
12. uncertainty :: Uncertainty
13. inputs :: [ UID ]
14. expression :: Expr
15. model-expression :: ModelExpr
16. unit definition :: UnitDefn
17. unit symbol :: UnitSymbol
18. contributing units :: [ UID ]
