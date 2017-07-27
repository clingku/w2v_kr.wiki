# Skip-gram vs. CBOW

-cbow

Skip-gram is said to be preferable over CBOW, the latter being just faster for larger corpora (over 100 mln. Words). [1] Skip-gram predicts context words given target word, CBOW does the reverse. It was noticed that the former tends to model interchangeable words as being similar, while the latter suggests associated or characterizing words.

CBOW could actually be more appropriate for our purpose - as we rely on similarity between target words and their surrounding context words. We need a model that would, rather than top most accurate results, give more or less evenly high scores to associated words that are likely to come up in the context of a target word. 
But then we also want the similarity scores to be significantly high for similar words, and CBOW, compared to Skip-gram, gave overall just moderate similarity scores for most similar words (mean scores were around 0.35-0.5). 

# Vector dimensionality

-size

Recommended dimensionality is 100-1000; usually the longer the vector, the better, due to the capacity to capture more information, but it also has to be proportional to the size of the training corpus. Examples of corpus size to vector dimensionality proportions are 1 bln/300, 33 bln/1000. [2] For our corpus of 20 mln words setting vector dimensionality to 150-200 seems appropriate.  

# Window size 

-window

The recommended window sizes for training are 10 for Skip-gram and 5 for CBOW algorithm. What we have is a morphologically parsed Korean corpus, where the number of units is naturally greater, e.g. 말__01/NNG 하/XSV ᆫ다/EF, which would be roughly equal to 'said'. But then, Korean language is also denser than, say English, so it would make sense to try both recommended and wider window sizes depending on the purpose.
Usually, the smaller the window size, the better it captures structural similarity; bigger windows model semantic similarity, which is what we want. [3]
 
# Subsampling

-sample

Improves speed of training: “sub-sampling of frequent words during training results in a significant speedup (around 2x - 10x), and improves accuracy of the representations of less frequent words”. [2]

2) A needed step if frequent words (stop words like the, a, I, etc.) have not been removed in pre-processing; helps “counter the imbalance between the rare and frequent words” and improves overall quality of word vectors by removing 'noise'. [2]

# Hierarchical Softmax

-hs

A technique of optimizing the objective function. “The training objective of the Skip-gram model is to find word representations that are useful for predicting the surrounding words in a sentence or a document.” [2] More formally, given a sequence of training words w1 , w2 , w3 , . . . , wT (T being the size of corpus), the objective of the Skip-gram model is to maximize the average log probability of context words given the target word. The basic Skip-gram formulation defines this probability (p(wt+j |wt )) using the softmax function. The hierarchical softmax is a computationally efficient approximation of the full softmax. Models uncommon words better.

# Negative sampling

-negative

Conceptually, an alternative to hierarchical softmax, used to help maximize the (normal) softmax function, improves accuracy by “differentiating data from noise by means of logistic regression”. It is said to model more frequent words better. [2]
It aims to distinguish the target word from draws from the noise distribution using logistic regression, where there are k negative samples for each positive data sample (k=5-15). 
Negative sampling outperformed Hierarchical Softmax on the word analogical reasoning task (such as “Germany” : “Berlin” :: “France” : ?), but HS performed better on the phrase similarity task. [2]
Typical threshold is between 10-3 and 10-5.

# Output file format

-bin 

Sets the format of the output file with word vectors. The default is binary, which lets use the distance feature that shows closest neighbors to the query word. In order to get the raw vectors, the parameter -binary should be set to 0, which produces a readable text file.

# Reference
1. Tomas Mikolov, Kai Chen, Greg Corrado, and Jeffrey Dean. 2013a. Efficient Estimation of Word Representations in Vector Space. In ICLR Workshop Papers.
2. Tomas Mikolov, Ilya Sutskever, Kai Chen, Greg Corrado, and Jeffrey Dean. 2013b. Distributed representations of words and phrases and their compositionality. In NIPS, pages 3111–3119.
3. Oded Avraham and Yoav Goldberg. 2017. The Interplay of Semantics and Morphology in Word Embeddings. EACL 2017.

@wiskingdom