Author: Felix Nützel, Emanuel Erben  
Date: Mai 2023

For translation, we use the DeepL API. With this, one can send any text to the service and specify what language the text should be translated to. 

``` python
self.translator.translate_text(text, target_lang="EN-US")
```

In the above case, the text gets translated into American-English.

As a result, the service sends back an object with different information.
The most important for us are:

``` python
result.text
```
This will give us the translated text. Further information is e.g. recognized source language.

For evaluating the translation service we used larger texts and multiple datasets and ran them through the service and back. We then compare the original text with the fourth- and back-translated text. We then took a closer look at some different metrics which are explained in the following.

# Response Time
````
Maximum: 0.935199
Minimum: 0.183621
Average: 0.3653383324022346
Median: 0.33430950000000004
````
Response time is pretty self-explanatory. For this, the time was measured till the translation was finished. We always stayed below one second for the translation and had on average only 0.3 seconds of translation time. For our project, this is acceptable, as we will take much more time when using the LLM-Models.

# Bleu-Score
````
Maximum: 1.0
Minimum: 0.0
Average: 0.48242593280450413
Median: 0.5030570804423239
Variance: 0.1130454832977345
````
BLEU (bilingual evaluation understudy) is an algorithm for evaluating the quality of text which has been machine-translated from one natural language to another. Quality is considered to be the correspondence between a machine's output and that of a human. 
BLEU's output is always a number between 0 and 1. This value indicates how similar the candidate text is to the reference texts, with values closer to 1 representing more similar texts. Few human translations will attain a score of 1, since this would indicate that the candidate is identical to one of the reference translations. For this reason, it is not necessary to attain a score of 1. 
Since in our tests there was only one reference and the sentences were very short, even a median of 0.5 can be considered very good, due to the way the score is calculated.

# Levenshtein-Score
````
Maximum: 1.0
Minimum: 0.21739130434782605
Average: 0.7892049304624832
Median: 0.8328516377649327
Variance: 0.0353739202871406
````
The Levenshtein-Score is used to evaluate the similarity of two strings. In this case the string before translation and after back translation into the original language are compared. Easy explained, as soon as a word is not the same as in the original text, the score gets decreased. Therefore the best Value would be a 1.0, meaning, the strings are identical, while 0 means, that the text is completely different. It doesn't say anything about the meaning of the text. With an average of around 80% string equality, We are already in a very good position. Also, we have a very low variance, which means, that the quality of the translations, in general, doesn't change a lot.

# Reviewing the translations
Sometimes just looking at these values doesn't print the full picture. Therefore we also saved all the texts in a file, when their respective scores in the above explained were lower than expected. When comparing these, what became clear was, that the differences in the text are actually more because of the usage of different words, that still have the same meaning.

# Conclusion
From the different scores and reviewing the translations manually it becomes clear, that translation quality won't be an issue for our project. When reviewing the Response time, with an average response time of 0,3 seconds, this also won't be of any concern for our application. Therefore the usage of DeepL as a translation service won't be a problem.