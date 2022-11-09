This page documents the Stanford CoreNLP steps, components, and methods that have been explored and confirmed to be usable in the project.

## Setting up the pipeline
### Method 1: Set current application environment directory to the entire models folder
Although this is much simpler, I wouldn't recommend this method when testing because the application takes over 1GB of memory to load all the models.
```
// Root directory of the models folder
var jarRoot = @"..\..\..\stanford-corenlp-4.5.0-models"; /// only need to change the front part of the file path

// Set up pipeline properties
Properties props = new Properties();
// Set the list of annotators to run
props.setProperty("annotators", "tokenize, pos, parse, lemma, ner, sentiment");
// Customize the annotator options
props.setProperty("tokenize.options", "splitHyphenated=false,americanize=false");
props.setProperty("ner.useSUTime", "0");

// Build pipeline
var curDir = Environment.CurrentDirectory;
Directory.SetCurrentDirectory(jarRoot);
var pipeline = new StanfordCoreNLP(props);
Directory.SetCurrentDirectory(curDir);
```

### Method 2: Get the file paths of the specific models we need, then set the paths for the annotators' model
This is a little harder to set up because we need to know what combinations of annotators are required (certain annotators depend on others, e.g. NER depends on Lemma) and which models to load. Still, I recommend this method as we only load the specific models we need.

```
// Root directory & models directory
var jarRoot = "../../.."; /// only need to change this line
var modelsDirectory = jarRoot + "/stanford-corenlp-4.5.0-models/edu/stanford/nlp";

// Model file paths
var postaggerModel = modelsDirectory + "/models/pos-tagger/english-left3words-distsim.tagger";

// Set up pipeline properties
Properties props = new Properties();
// Set the list of annotators to run
props.setProperty("annotators", "tokenize, pos");
// Customize the annotator options
props.setProperty("tokenize.options", "splitHyphenated=false,americanize=false");
props.setProperty("pos.model", postaggerModel);

// Build pipeline
var pipeline = new StanfordCoreNLP(props);
```

## Annotators tested
So far, the annotators that work include `"tokenize, pos, parse, lemma, ner, sentiment"`.

As of now we mainly need `tokenize` and `pos`. The tokenization seems to have inaccuracies in determining sentence breakpoints (e.g. xxx xxx .NET xxx, .NET is determined to be the start of a new sentence), but I guess it's better than what we can do with our own code.

For sentiment analysis, we would also need `parse` and `sentiment`.

The code section below includes testing code for `tokenize, pos, sentiment`. I referred to the [official CoreNLP documentation (the one that uses Java)](https://stanfordnlp.github.io/CoreNLP/index.html) instead of [Stanford.NLP.NET](https://sergey-tihon.github.io/Stanford.NLP.NET/#/) because:
- the official documentation has cleaner code and it seems like we can access more specific methods to use different components of tokens/sentences/annotators (e.g. `token.word()`, `token.tag()` instead of `tokenizeSentence()`)
- the Stanford.NLP.NET samples look messy, have insufficient documentation of all the methods, and seem not as customizable

**This code assumes Method 1 of setting up pipeline is used:**
```
// Change this string to test different inputs
string text = $@"Stanford.NLP.NET is built on top of IKVM.NET (Java VM that runs on top of .NET VM).
                    It supports full .NET framework and .NET Core.
                    You should always start from the main CoreNLP package, which provides the full range of features. Other, related packages exist only for historical / compatibility reasons.
                    Use the official CoreNLP site for the latest docs, samples and demos. This site is maintained by the library's authors.
                    Use StackOverflow to ask all ""how to"" NLP - related questions.";
Debug.WriteLine($"\nOriginal text: {text}\n");

// Create a document object
CoreDocument doc = pipeline.processToCoreDocument(text);
// Annotate document object
pipeline.annotate(doc);

// Get sentences
var sentenceList = doc.sentences();
for (int i = 0; i < sentenceList.size(); i++)
{
    CoreSentence sentence = sentenceList.get(i) as CoreSentence;
    Debug.WriteLine($@"Sentence {i + 1}: {sentence.text()}");

    // For every sentence, get its tokens
    var tokenList = sentence.tokens();
    // Print every token
    Debug.Write("Tokens: ");
    for (int j = 0; j < tokenList.size(); j++)
    {
        CoreLabel token = tokenList.get(j) as CoreLabel;

        Debug.Write($"[{token}] ");
    }
    // Print every token's word
    Debug.Write("\nWords: ");
    for (int j = 0; j < tokenList.size(); j++)
    {
        CoreLabel token = tokenList.get(j) as CoreLabel;

        Debug.Write($"[{token.word()}] ");
    }
    // POS Tagging
    Debug.Write("\nWords+POS: ");
    for (int j = 0; j < tokenList.size(); j++)
    {
        CoreLabel token = tokenList.get(j) as CoreLabel;

        Debug.Write($@"[{token.word()}\{token.tag()}] ");
    }

    // For every sentence, get the Named Entities
    var namedEntities = sentence.entityMentions();
    Debug.Write("\nNamed Entities: ");
    for (int j = 0; j < namedEntities.size(); j++)
    {
        CoreEntityMention entity = namedEntities.get(j) as CoreEntityMention;

        Debug.Write($@"[{entity.text()}: {entity.entityType()}] ");
    }

    // Sentiment Analysis
    var sentenceTree = sentence.sentimentTree();
    var sentiment = RNNCoreAnnotations.getPredictedClass(sentenceTree);
    var predictions = RNNCoreAnnotations.getPredictions(sentenceTree);

    Debug.WriteLine($"\nSentiment: {sentiment} - {GetSentimentMeaning(sentiment)}");
    Debug.WriteLine($@"Predictions: {predictions}");

    for (int j = 0; j <= 4; j++)
    {
        var probability = predictions.get(j);
        Debug.WriteLine($@"Probability: {probability}");
    }

    Debug.WriteLine("\n");
}
```

**Helper method for getting sentiment value:**
```
        protected string GetSentimentMeaning(int sentimentValue)
        {
            switch (sentimentValue)
            {
                case 0:
                    return "Negative";
                case 1:
                    return "Somewhat negative";
                case 2:
                    return "Neutral";
                case 3:
                    return "Somewhat positve";
                case 4:
                    return "Positive";
                default:
                    return "Unknown";
            }
        }
```