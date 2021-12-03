# Development Wiki

## prot-scriber terminology

### Candidate description

This is a `String` taken from a Blast Hit's `stitle`, which has been parsed so that uninformative parts are cut away and it must have successfully passed the blacklist filtering. For example `alcohol dehydrogenase`. A candidate description can also be interpreted as mathematical set of words. The filtered `stitle` is split using a regular expression and the resulting words represent the candidate description. 

### Phrase

A phrase is `Vec<String>` of words. It is a subset of a candidate description, created by building power-set of a candidate description. A power set is the set of all subsets of a source, including the source set itself. A phrase can also be referred to in the context of a `String`, i.e. its words concatonated and separated by ` ` into a single string.  

## User stories

### Implement annotation module

The module should expose a single annotation function. This function receives a vector of Strings and from these produces a short human readable description (HRD). For details on the algorithm see the existing implementation in _R_ in [this branch](https://github.com/usadellab/prot-scriber/tree/evaluation_R) and [this presentation](https://docs.google.com/presentation/d/1FhH7TcLSickgcDg82Wvi7VVLdsRLsF6EbNqP_41LLPE/edit?usp=sharing).

#### Main annotation function `generateHumanReadableDescription( candidateHRDs: Vec<String> )` specification

The input, i.e. the `candidateHRDs` vector will already be the result of having filtered out blacklisted candidate descriptions. Also the input vector will already be filtered descriptions, so not needed parts (sub-strings) will have been removed. Thus, the input vector consists of "worthy" candidate descriptions only and are already pre-processed descriptions taken from sequence similarity search results (Blast Hits). So the pre-processing actually implements (i) removing (blacklisting) candidate descriptions and (ii) the stripping of uninformative parts, like species information.

The annotation function should implement the following steps. Ideally each of these steps is implemented in a separate function, so we adhere to common software design principles like "separation of concern" and we can make each function a single issue to be implemented by one of our team members.

1. Chop candidate descriptions into word-sets
2. Filter the word-sets (step 1) using an input vector of regular expressions and flag words that should be scored and those that should not be scored. Have as a result a dictionary of all words, where the values are boolean; true means should be scored.
3. Process all words in the candidate word-sets (from step 1) and build a dictionary where key is _lowercase_ word, only those that should be scored, and value is this word's frequency, in terms of number of occurrences. 
4. Normalize frequencies to range from `(0,1]`, by division with highest frequency.
5. Build power-sets of these candidate HRDs, i.e. all subsets of the candidate word-set, including the candidate set itself. Make sure that each candidate word set only appears once! (Set, not Vector of Word-Sets)
6. Score the word sets from step 4 based on their to be scored words. Scoring should be done using the sum of _centered_ inverse information content (see R implementation and above presentation for details on the formula).
7. Select the highest scoring candidate word-set. If several have the same score, select the longest one, including _not_ scored words.

Step 7 is the output.

Some remarks:

* The above word-sets should actually be vectors, that retain the order of the words as they appear in the original candidate description this subset was built from. 
* The above power-set would be power-vectors and let's call them **phrases**
* Splitting into word-sets and a function for regular expression filtering already exist in the Rust implementation. Make sure the wheel is _not_ reinvented.
* Each of the above steps should be a separate function. Preferably pass by reference not by value, avoid copying values in memory. 
* In contrast to a scripting language, where your code can be tested interactively in a shell or the browser, in Rust you do that with tests. See existing tests in the Rust implementation for guidance. 

Some tips:

* look at `./src/default.rs` to see how to define global constants
* Use Visual Studio Code with the Rust language server `Rust Analyzer` and the respective VSCode plugin.

## First test run

On our institute's cluster go to directory:

`/mnt/data/asis/prot-scriber/Faba_Gene_Families`

You will find a gene family file there:
`pSONIC.txt`

Also you find two Blast output tables there:
* `input_queries_vs_Swissprot_blastout.txt`
* `input_queries_vs_trembl_blastout.txt`

As soon as prot-scriber is ready, please run it on these gene families.