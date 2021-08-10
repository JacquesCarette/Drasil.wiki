This page will document the results of following issue [#2776](https://github.com/JacquesCarette/Drasil/issues/2776).

When discussing Drasil, we make claims that it is easier and more productive to use compared to lower level programs such as LaTeX or even Word. But proving such a claim is another matter. Results are not as easily measured as something like counting lines of code or time spent typing, as these types of measurements require some context to be meaningful. We cannot simply say that if we write 100 lines of code and generate 10,000 lines, our generative solution is better than someone who wrote 1000 lines to generate 2000 lines. If that were a case, one could simply write a small for-loop that outputs the numbers from 1 to 1,000,000 and claim that to be the ultimate solution. No, we cannot just rely on lines of code generated or hours sitting at a computer, because we also care about the quality of generated artifacts. Therefore our goal should not be to just generate as many lines of code as possible, but rather we should have another tool or method that can measure our progress comparatively to other programs. Unfortunately, finding one or creating one is not easy. We have created this page to start keeping track of the progress of quantifying meaningful productivity and ease of use. We will begin by examining various aspects of Drasil on a use-case basis, recording feedback on all parts of the process.

# Examples
By looking at some examples of using Drasil to complete various tasks, we might be able to get a better idea of exactly what we want to quantify.
## Creating the Drasil Website
## Creating the Chunk Log Generator
The [Chunk](#chunks) Log generator is a method of debugging some common problems found in the examples. Specifically, it aims to make solving problems regarding traceability between chunks, conflicting data between chunks with the same UID, and checking that all chunks are actually used much easier (see [#2759](https://github.com/JacquesCarette/Drasil/issues/2759) and [#1541](#1541) for more details). Creating a large list of all the available chunks in a given project is very unwieldly and for too time-consuming for a human to do by hand. But because of the generative and [information-gathering](#information-encoding) nature of Drasil, this idea starts to become plausible. It is only a matter of finding the right information, collecting it, and then giving the program some instructions to output the required information. Thankfully, Drasil's tendency to favour the use of [recipes](#recipes) also contributes to this goal by completing the first two steps for us. The real meat of this solution comes from writing a printer that can take the gathered information and print it in an easy-to-read format.

The procedure for creating such a printer was as follows:
1. Gather all the information within the examples package.
2. Extract the database from that information.
3. Extract the necessary fields from that database. These are often in the form of `Maps` and can be accessed through an `assocs` function.
4. Decide what information is useful from the chunk types, and extract it from the list of that chunk type given from the `Maps` found in step 3.
5. Now that you have all your information organized, we can start on the actual printer. For this, I used the HughesPJ PrettyPrint package since the rest of the Drasil printers use it.
6. Here, decide on what values or pieces of information you want your printer functions to take. They should match up with the same values that you decided upon in step 4. Then create a function that converts those pieces of information into what you want. For this specific example, I created a table that outputs the chunk UID, term, and anything else that was worth printing (like definitions, titles, shortnames, reference addresses, etc.).
7. Then map the above functions onto the fields you organized from step for.
8. Once everything is formatted nicely in the `Doc` type, just render it.

This seems to be quite a complicated and in-depth process, but it really only took a few days of learning what all the pretty print functions could do, then creating functions to use them. Compared to searching an SRS file for every piece of little information and documenting it in a log file, I would choose the above method any time. In total, I only ended up writing about 270 lines of code and received over 15,000 lines of logs in return. Not only that, but the log files carry enough meaning that two unnoticed issues were found and resolved only days after finishing this chunk log generator (for reference, [#2778](https://github.com/JacquesCarette/Drasil/issues/2778) and [#2779](https://github.com/JacquesCarette/Drasil/issues/2779) were the two solutions in question). And the creation of errors has a much smaller chance of happening with a much higher chance of appearing throughout the generated files, especially compared to doing all of this by hand.

Breaking down the specifics in terms of lines of code written versus lines of code generated is as follows:
Written lines of code:
| `drasil-` package | Lines of code written |
| --- | --- |
| printers | 240 lines |
| generator function | 10 lines |
| examples | 20 lines (10 for importing generator function, 10 for calling generator function) |

Generated lines:
| Example | Log file length (in terms of lines) | Number of unique chunks in each example |
| --- | --- | --- |
| dblpendulum | 1399 | 523 |
| gamephysics | 1796 | 592 |
| glassbr | 1689 | 578 |
| hghc | 922 | 363 |
| nopcm | 1890 | 707 |
| pdcontroller | 1500 | 547 |
| projectile | 1385 | 472 |
| sglpendulum | 1399 | 523 |
| ssp | 2213 | 697 |
| swhs | 2087 | 699 |

The log files can be checked by running `make` and viewing the `code/debug` folder.




 to a printer that will format it nicely and give you the expected results.