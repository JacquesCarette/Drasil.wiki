# Introduction
The purpose of this page is to help users and contributors easily see the combinators for English that currently exist in Drasil and are available for use. This will also help to keep all of the different combinators organized and to separate them by their English meanings. As brought up in issue [#2399](https://github.com/JacquesCarette/Drasil/issues/2399), we are trying to encapsulate the knowledge associated with common English combinators as a means to generalize Drasil's language while making readability of the code clearer. So far, we have separated these combinators into four levels:
* [Level 1: `Sentence` level](#sentence-level-Combinators). These combinators can only be used to join two `Sentences`, and they do not hold any semantic meaning usable by Drasil. In other words, they are only surface level combinators and are unable to produce a sophisticated idea from two simpler ideas. When joining concepts, these should only be used when the relationship between the phrases is unable to be expressed with any higher-level combinators.
* Level 2: `NounPhrase` level. The combinators listed here are better than `Sentence`-level combinators as they can hold information about pluralization and capitalization rules. As a result, Drasil can utilize these combinators in more powerful ways because it can know the rules that govern how an applied `Sentence` should look. Because of the nature of the `NP` type (having the ability to hold knowledge of singular, plural, capital, and title cases), these combinators can easily replace many `Sentence`-level combinators and give Drasil more knowledge when recording information.
* Level 3: `NamedIdea` or conceptual level. These combinators are similar to the `NounPhrase` combinators, except they are able to hold the semantic meaning of the combinator. These represent a new idea that is built upon multiple simpler ideas, allowing Drasil to grow its knowledge of such ideas. The combinators at this level are ideal and practical for use in Drasil, but they are more difficult to implement. One must be able to see the underlying patterns that are within English, and then apply them using these combinators. For example, something like the `ofThe` combinator will allow us to contain the knowledge that the first idea is a unique attribute of the second idea.
* Level 4: Things above `NamedIdeas` that are amenable to joining. This is ideal and something to aim for, but a little too early to start incorporating consistently.

## Sentence-level Combinators
Many of these combinators act like inserting words into the middle of an English sentence (unless noted otherwise). Please see the [Haddock documentation](https://jacquescarette.github.io/Drasil/docs/drasil-utils-0.1.1.0/Utils-Drasil-Sentence.html) for more details on each combinator.

Combinators with "the":
- `andThe`
- `fromThe`
- `inThe`
- `isThe`
- `toThe`
- `ofThe`
- `the_ofThe` (combines two `Sentences` with "of the" and prepends "the" to them)
- `the_ofThe'` (combines two `Sentences` with "of the" and prepends capitalized "The" to them)

Common combinators (without "the"):
- `sOf`
- `sOfA`
- `sOr`
- `sAnd`
- `sAre`
- `sIn`
- `sIs`
- `sFor`
- `andIts`

Uncommon combinators:
- `isExpctToHv` (prepends "the" before combining with "is expected to have")
- `ofGiv` (prepends "the" before combining with "of a given")
- `ofGiv'` (prepends capitalized "The" before combining with "of a given")
- `sVersus`
- `denotes` (inserts "denotes the")
- `wrt` (inserts "with respect to")
- `defnAs` (inserts "defined as")

Unusual combinators:
- `sFor'` (titleizes and combines two `NamedIdeas` into a `Sentence` using "for")
- `sFor''` (titleizes and takes two functions to apply to `NamedIdeas` before combining into a `Sentence` using "for")
- `forTT` (titleizes and pluralizes first `NamedIdea` before combining into a `Sentence` using "for")
- `forTT'` (titleizes and pluralizes both `NamedIdeas` before combining into a `Sentence` using "for")
