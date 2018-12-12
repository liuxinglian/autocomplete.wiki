```python
def prepare_input_for_nn(model, sentences, stars, reverse=False)
```
input parameters: \
model: the trained word2Vec model for converting words to embedded vectors.

sentences: a list of list of tokens, where each list consists of tokens from one review.

stars: a list of integer from 1 to 5, representing the user rating for each review.

reverse: a boolean parameter indicating the direction of the decrease of weight for calculating weight sum. If 
         true, the furthest word has the largest weight; if false, the closest word has the largest weight.