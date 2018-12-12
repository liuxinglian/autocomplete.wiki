```python
def prepare_input_for_nn(model, sentences, stars, reverse=False)
```

description:

   This function prepares the inputs for neural network and outputs the ground truth word vectors.

input parameters: 

1. model: the trained word2Vec model for converting words to embedded vectors.

2. sentences: a list of list of tokens, where each list consists of tokens from one review.

3. stars: a list of integer from 1 to 5, representing the user rating for each review.

4. reverse: a boolean parameter indicating the direction of the decrease of weight for calculating weight sum. If 
         true, the furthest word has the largest weight; if false, the closest word has the largest weight.

outputs:

1. inputs: a list of list of float, which is the inputs for our neural network, where each list of float is the normalized weighted sum of embedded vectors of previous words.

2. true_words: a list of list of float, where each list of float is a word embedding vector of the ground true 
               word.