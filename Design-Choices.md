This page documents certain design choices made during the development of Drasil along with their rationales.

## Synonyms

The idea of synonyms came up on a few occasions, most notably issue [#166](https://github.com/JacquesCarette/literate-scientific-software/issues/166). In our discussion (Nov 2, 2017) we came to the conclusion that there are two main points to consider on whether or not to include them:

- Should Drasil help us with knowledge-curation in our artifacts? This would mean restricting the use of synonyms completely.

OR
- Should Drasil embed the meta-knowledge, thereby linking synonymous chunks in the database? We would allow these synonyms to be used in place of each other as desired throughout the artifacts.

Restricting the use of synonyms would thereby reduce ambiguity in the generated artifacts as the readers would not need to be aware of any synonymous terms. This could raise issues with the *flow* of the English language generation, but would otherwise be clear.

Capturing the meta-knowledge of synonyms would be useful for many domains, but without proper care they could be used in very confusing ways (ie. switching back and forth between synonyms in one artifact, giving the appearance of distinct chunks OR using a different synonym for each artifact giving the appearance of inconsistency).

Several of the case study examples have used synonyms, which has already led to confusion (as evidenced in issue [#163 ](https://github.com/JacquesCarette/literate-scientific-software/issues/163), mentioned in #166), ultimately leading to our decision of foregoing synonyms in favour of reducing ambiguity.