This page explains the translation algorithm developed by Zhe Yuan. Similarly to word by word translation, it just allows the translator to parse phrases and return a translation if there is a match. 

The translator undergoes:
1. Get input 
1. **Content capturing & sanitization**
1. **Tokenization & POS tagging**
1. **Morphological analyzing & translation**
1. **Sentence composer**
1. Output result

Processes will be divided into sections so process change can be illustrated. We will be using the following example as input:
> "   !@Hello, World. It's your fabulous homie, Jack. !"

## Input sanitization
In this process, inputs are simply sanitized before moving on to the next process. Symbols and whitespaces are trimmed:

**Before**
> "   !@Hello, World. It's your fabulous homie, Jack. !"

**After**
> "Hello, World. It's your fabulous homie, Jack."

## Tokenization & POS tagging
## Morphological analyzing & translation
## Sentence composer
 