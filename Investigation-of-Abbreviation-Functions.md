## Introduction

This investigation was started to analyze the uses of the abbreviation functions within Drasil. The functions that were analyzed as a part of this investigation are as follows:
-	`getAcc` -> <hyperlink for `getAcc` section>
-	`getAccStr` -> <hyperlink for `getAccStr` section>
-	getA -> No Change suggested.
-	`abrv` -> <hyperlink for `abrv` section>
-	`prependAbrv` -> <hyperlink for `prependAbrv` section>

NOTE: A much more detailed discussion is present in https://github.com/JacquesCarette/Drasil/issues/3472.

## Methods used:

![Screenshot 2023-08-04 150740](https://github.com/JacquesCarette/Drasil/assets/110783820/3dea7860-baee-4730-bb00-2a1bdd112690)

## Findings:

### `getAcc`

`getAcc` was used in 52 different places.

It is defined as the following:

https://github.com/JacquesCarette/Drasil/blob/d5a8ce9274f0399de0d0e1bbfad69d45d8501c0e/code/drasil-lang/lib/Language/Drasil/Chunk/CommonIdea.hs#L51-L52

This can easily be removed and can be replaced with S . `abrv` in each of its occurrences, however, since it is used in 52 different instances, the suggestion to keep it was made.

### `getAccStr`

`getAccStr` is only used once and is defined as the following:

https://github.com/JacquesCarette/Drasil/blob/d5a8ce9274f0399de0d0e1bbfad69d45d8501c0e/code/drasil-lang/lib/Language/Drasil/Chunk/CommonIdea.hs#L55-L56

This function should be removed and its use must be replaced with `abrv` as it performs the same functionality as `abrv`.

### `abrv`

The `abrv` function was used in 40 different places. 

It is defined as the following:

https://github.com/JacquesCarette/Drasil/blob/d5a8ce9274f0399de0d0e1bbfad69d45d8501c0e/code/drasil-lang/lib/Language/Drasil/Classes.hs#L72-L76

In 19 different instances, the functionality of `abrv` was misused and the function was replaced by `programName` to improve traceability and readability.

A lot of the usage of `abrv` is to obtain the abbreviation of `sys`. `sys` is just referring to the name of the examples. An alternate function that we could use in many of these cases is `programName` which would convert the code from `abrv` sys to `programName`  sys. This would allow us to obtain the original program name of these examples. However, the reason why `abrv` is used as opposed to `programName` is because of the examples of Game Physics and PD Controller. If we use `programName` instead of `abrv`, the names of these examples get converted from `pdcontroller` to `pd_controller` and `gamephysics` to `game_physics`, or `PD Controller` to `PD_Controller` and `Game Physics` to `Game_Physics` depending on the circumstance.

For some of the examples, we may prefer to keep `abrv` because it is used on the main website of Drasil and it may look better to avoid the underscore rather than keeping it. However, for other instances, we should consider moving towards using `programName` instead of `abrv` as I believe that it would be more representative of the function that we are trying to carry out. Alternatively, we could also look into modifying the way the project names are defined and modify those so that for the program name, we do not have any underscores and for the abbreviation, we truly do have an abbreviation. The reason I make this comment is because for all examples other than PD Controller and Game Physics, the `programName` is the exact same as the abbreviation for these examples, which in my opinion defeats the purpose of `programName` and `abrv` for being two separate functions.

For a much more detailed discussion, visit [here](https://github.com/JacquesCarette/Drasil/issues/3472#issuecomment-1638883175)

### `prependAbrv`

`prependAbrv` is used in 12 different instances. It is defined as the following:

https://github.com/JacquesCarette/Drasil/blob/2fa75082389442d317e0c63ad92d9d3879121a33/code/drasil-lang/lib/Language/Drasil/Chunk/CommonIdea.hs#L58-L60

All of the cases of `prependAbrv` occur in the following four files: `DataDefintion.hs`, `GenDefn.hs`, `InstanceModel.hs`, and `Theory.hs`.

In all cases, `prependAbrv` is used to create labels for the Data Definitions, General Definitions, Instance Models, and Theory Models elements. The functions in which they are used to create the said Data Definitions, General Definitions, Instance and Theory Models in the examples. 

An example of a place where `prependAbrv` is used is the following: 

https://github.com/JacquesCarette/Drasil/blob/8d5e8f8088bb87cd351d07f4104faae7fd49111f/code/drasil-theory/lib/Theory/Drasil/GenDefn.hs#L70-L74

Usage of the function in which `prependAbrv` is used in an example is the following:

https://github.com/JacquesCarette/Drasil/blob/8d5e8f8088bb87cd351d07f4104faae7fd49111f/code/drasil-example/dblpend/lib/Drasil/DblPend/GenDefs.hs#L33-L34

`sn_` is just a `String` that takes in the name of the General Definition element. If `sn_` is replaced with any other string, then the output on the SRS documents will reflect that. However, that would only impact `RefName`. It would not impact the `RefBy` sections. This is because we obtain the `RefBy` by obtaining the `UID` from within the `RefBy` table and then obtain the reference from there.

The following image showcases the effect of when I change `sn_` to `"Hello"`. 

![image](https://github.com/JacquesCarette/Drasil/assets/110783820/5a4b0850-769d-4b87-a1f6-097d30d175c6)

The above refers to `GD:velocityX1`.

However, when this appears in `RefBy`, it appears as the following: 

![image](https://github.com/JacquesCarette/Drasil/assets/110783820/c4ef47ca-557c-4b79-a1d0-487732bddfbc)

The following code block showcases how we obtain the references from the `RefBy`:

https://github.com/JacquesCarette/Drasil/blob/8d5e8f8088bb87cd351d07f4104faae7fd49111f/code/drasil-database/lib/Database/Drasil/ChunkDB.hs#L220-L226

The way references are formed is as follows:

https://github.com/JacquesCarette/Drasil/blob/8d5e8f8088bb87cd351d07f4104faae7fd49111f/code/drasil-theory/lib/Theory/Drasil/GenDefn.hs#L51-L61

For forming references, it uses the `getRefAdd` function which first obtains the abbreviation and then uses the `prepend` function to prepend that abbreviation to its name which is obtained by `view ra l`. 

The `prepend` is defined as the following:

https://github.com/JacquesCarette/Drasil/blob/8d5e8f8088bb87cd351d07f4104faae7fd49111f/code/drasil-lang/lib/Language/Drasil/Label/Type.hs#L67-L69

Since the abbreviation of any General Definition element is `GD`, `GD` is prepended to the name. Thus, `RefBy` is not affected by this. `Refname` is affected because it is just a title and not a referable link. 

Similar instances have been defined for Data Definitions, Instance Models and Theory Models as well. Similar to General Definitions, all elements of Data Definitions, Instance Models, and Theory Models have the abbreviation of DD, IM, and TM respectively. 

Another thing that I noticed when investigating `prependAbrv` is that `renderRef` is the same as `getRefAdd`. Maybe we should consider changing `renderRef` to `renderRef = getRefAdd` as is the case in the following instances:

https://github.com/JacquesCarette/Drasil/blob/8d5e8f8088bb87cd351d07f4104faae7fd49111f/code/drasil-lang/lib/Language/Drasil/Document/Core.hs#L103-L121

https://github.com/JacquesCarette/Drasil/blob/8d5e8f8088bb87cd351d07f4104faae7fd49111f/code/drasil-lang/lib/Language/Drasil/Chunk/Concept/Core.hs#L74-L79

@JacquesCarette 's analysis: 
Amusingly, this is all because of "de-embedding gone sideways"! The strings "GD", "DD", etc used to be in many places in the Drasil code base. That was bad. So we removed them all and put them in some 'concepts' and had to code retrieve them from there. Turns out, it was only a partial improvement! 
This seems to be another abuse of "abbreviation". I think the root is that Data Definition (and friends) is not just a mere concept, but a "Drasil-internal concept" for which we require more.

Future Design Decisions for `prependAbrv`
1. create a `DrasilMeta` chunk type, which contains a concept. Its domain should contain at least Drasil itself.
2. create a class `HasPrefix` with a `prefix` method. Make sure `DrasilMeta` implements it.
3. change the chunks for Data Definition (etc) to be `DrasilMeta`
4. delete `prependAbrv` and use `prefix` instead.

`DrasilMeta` should be renamed later, once we figure out which other ones we have / need.

