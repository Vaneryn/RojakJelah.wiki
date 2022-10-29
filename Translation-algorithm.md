This page explains the translation algorithm developed by Zhe Yuan. Similarly to word by word translation, it just allows the translator to parse phrases and return a translation if there is a match. 

The translator undergoes:
1. Get input 
1. **Input sanitization**
1. **Tokenization & POS tagging**
1. **Tokenization corrector**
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


Immediately after that, the POS tagging process uses another method, `tagSentence()` to append each word's part of speech at the end of their strings, separated by '\\':
> A/N: POS tagging not used anywhere in the process for now 

> `[["Hello\UH", ",\,", "World\NN", ".\."], ["It\TAG", "'s\TAG", "your\TAG", "fabulous\TAG", "homie\TAG", ",\,", "Jack\TAG", "!\."]]`

This entire sequence is documented here on the official Stanford NET NLP page: [POS Tagging using Stanford NLP](http://sergey-tihon.github.io/Stanford.NLP.NET/#/other/POSTagger)

Available tags can be referred from here: [POS Tag Cheatsheet](https://www.guru99.com/pos-tagging-chunking-nltk.html)

## Tokenization corrector
The original tokenization require some fixes however, as it separates some characters dependent on other words like hyphens `part-of-speech` and apostrophes `Let's`. Therefore, this process checks each token's content and perform the necessary fixes. A new array is needed to contain the new fixes. For each token content, if it:
* **Is just a normal word**: Push it to the new array
* **Is a hyphen (-)**: Ignore it and check the next token
* **Contains apostrophe(')**: Append it to the previous token, remove the previous token added to the new array, and push the combined string to the new array

Word shapes are also not captured and should be done in this section to determine the shape of the translation (ALLCAPS, lowercase, MIXed/Mixed) done later in **Translation**. One way to do it is to use object structure. The object, let's say `Token`, can have fields such as:
* Word
* Tag
* Shape: value either AllCaps (AHHHHHHHH), Proper (Named Entities), or Normal (lowercase)

For each token, if:
* Word is all caps: Set shape to AllCaps
* Word is mixed: Set shape to Proper
* Others (lowercase): Set shape to Normal

Results would look like this:

**Before**
> Original tagged array: `[["Hello\UH", ",\,", "World\NN", ".\."], ["It\TAG1", "'s\TAG2", "your\TAG", .....]`

**After**
> New array: `[[{word: "Hello", "tag": "UH", "shape": "Proper"}, ...], [{word: "It's", "tag": "TAG1", "shape": "Proper"}, .....]`

## Morphological analyzing & translation
In this process, multi-word phrases will be analyzed and matched with translations in the DB.

The max word length that exist inside the database is recorded into a variable, `ngram`, as a counter. Then, the following series of process is done:
1. From the first token, the text of the next `ngram` number of tokens is strung together into a new string. 
```
e.g. ngram = 3

First sentence array: [{word: "Hello", "tag": "UH", "shape": "Proper"}, {word: ",", "tag": ",", "shape": "Normal"}, {word: "World", "tag": "NN", "shape": "Proper"}, ...]

New String: Hello, World (notice it did not include '.' cos it's the 4th token)
```
2. The combined string is toLowerCase'd and check for matches in the DB. 
3. If no match is found from the DB, `ngram` is subtracted by 1 and the the process repeats from 1.
4. If there is a match from the DB, if:
* It has a single match: Use that match
* It has multiple matches: Randomly pick a match
5. Save the matched translation into a new array, along with its shape. If the translation is a phrase, save the first word's shape.
6. Remove `ngram` number of tokens from the source array.
7. Process repeats from 1.

Once the end of the token array is reached, the process restarts using the next sentence array.

Results will look like this:

**Before**
> New tagged array: `[[{word: "Hello", "tag": "UH", "shape": "Proper"}, {word: ",", "tag": ",", "shape": "Normal"}, {word: "World", "tag": "NN", "shape": "Proper"}, ...], [{word: "It's", "tag": "TAG1", "shape": "Proper"}, .....]]`

**After**
> New translation array: `[[{word: "selamat pagi", "tag": "UH", "shape": "Proper", {word: ".", "tag": ".", "shape": "Normal"}], [{word: "It's", "tag": "TAG1", "shape": "Proper"}, .....]]`

## Sentence composer
Lastly, this process composes every token from the final translation array and adds on additional terms to make it sound more Rojak. 

The text of each token is checked before before appending to the new string. If the text is a punctuation (symbols), the text would be appended without a space to the new string, otherwise text would be appended with a space to the new string. The shape of the text will be transformed based on the `shape` field saved beforehand. If the token is the first token of the first token array, the text will not be transformed for the sake of the next process.

**Before**
>[[{word: "selamat pagi", "tag": "UH", "shape": "Proper", {word: ".", "tag": ".", "shape": "Normal"}], [{word: "It's", "tag": "TAG1", "shape": "Proper"}, .....]

**After**
> selamat pagi. It's your fabulous homie, Jack!

Then, the chosen conversation tone from the translator's dropdown will be retrieved and used to find a random entry of prefix and postfix that matches the selected tone. Then, the prefix will be attached to the front of the first sentence and the postfix will be attached to the end of the first sentence before the punctuation.

**Before**
> selamat pagi. It's your fabulous homie, Jack!

**After**
> Eh, selamat pagi oh. It's your fabulous homie, Jack!

If the selected combination from DB does not have a prefix, capitalize the first word.
> Selamat pagi oh. It's your fabulous homie, Jack!
