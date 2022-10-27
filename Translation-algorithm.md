This page explains the translation algorithm developed by Zhe Yuan. Similarly to word by word translation, it just allows the translator to parse phrases and return a translation if there is a match. 

The translator undergoes:
1. Get input 
1. **Input sanitization**
1. **Tokenization & POS tagging**
1. **Morphological analyzing & translation**
1. **Sentence composer**
1. Output result

Processes will be divided into sections so process change can be illustrated. We will be using the following example as input:
> "   !@Hello, World. It's your fabulous homie, Jack. !"

## Input sanitization
In this process, inputs are simply sanitized before moving on to the next process. Symbols and whitespaces are trimmed:

**Before**
> "   !@Hello, World. It's your fabulous homie, Jack! ."

**After**
> "Hello, World. It's your fabulous homie, Jack!"

## Tokenization & POS tagging
In this process, Stanford NLP will be used to tokenize and POS tag the input sentence. Tokenization basically means separating words from the input, and POS tagging identifies and labels a word's part of speech (noun? verb? adjective?).

Tokenization is accomplished simply by using the provided `tokenizeText()` function, and the returned result will be a multidimensional array: an array of sentences consisting of arrays of words dubbed as **tokens**. Note: IIRC, they are actually ArrayList, but for the sake of visualization I'll call them as arrays here.

**Before**
> "Hello, World. It's your fabulous homie, Jack!"

**After**
> `[["Hello", ",", "World", "."], ["It", "'s", "your", "fabulous", "homie", ",", "Jack", "!"]]`

Immediately after that, the POS tagging process uses another method, `tagSentence()` to append each word's part of speech at the end of their strings, separated by '\':
> `[["Hello\UH", ",\,", "World\NN", ".\."], ["It\TAG", "'s\TAG", "your\TAG", "fabulous\TAG", "homie\TAG", ",\,", "Jack\TAG", "!\."]]`

This entire sequence is documented here on the official Stanford NET NLP page: [POS Tagging using Stanford NLP](http://sergey-tihon.github.io/Stanford.NLP.NET/#/other/POSTagger)

Available tags can be referred from here: [POS Tag Cheatsheet](https://www.guru99.com/pos-tagging-chunking-nltk.html)

The original tokenization require some fixes however, as it separates some characters dependent on other words like hyphens `part-of-speech` and apostrophes `Let's`. Therefore, it is required to check each token's content and perform the necessary fixes. A new array is needed to contain the new fixes. For each token content, if it:
* **Is just a normal word**: Push it to the new array
* **Is a hyphen (-)**: Ignore it and check the next token
* **Contains apostrophe(')**: Append it to the previous token, remove the previous token added to the new array, and push the combined string to the new array

Results would look like this:

**Before**
> `[["Hello\UH", ",\,", "World\NN", ".\."], ["It\TAG1", "'s\TAG2", "your\TAG", .....]`

**After**
> `[["Hello\UH", ",\,", "World\NN", ".\."], ["It's\TAG1", "your\TAG", .....]`

## Morphological analyzing & translation
In this process, Stanford NLP will be used to tokenize and POS tag the input sentence. Tokenization basically means separating words from the input, and POS tagging identifies and labels a word's part of speech (noun? verb? adjective?).

Tokenization is accomplished simply by using the provided `tokenizeText()` function, and the returned result will be a multidimensional array: an array of sentences consisting of arrays of words dubbed as **tokens**. Note: IIRC, they are actually ArrayList, but for the sake of visualization I'll call them as arrays here.

## Sentence composer
 