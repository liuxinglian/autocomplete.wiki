```python
def get_esaved(model, true_words, pred_words, topn=1, cons=20)
```

This function evaluates the model by calculating the eSaved as defined in checkpoint2.
    
**Inputs**:
        
    model: the word2vec model precalculated
        
    true_words: the true words in the original text
        
    pred_words: the word vecs produced by the model
        
    topn: the number of nearest neighbours to be evaluated as correct, default to 1
        
    cons: the number of nearest neighbours to be considered, default to 20
    
**Output**:
    The average eSaved.

```python
def pred_dict_filter(model, inputs, pred_word_vec, topn=1, cons=20)
```

This function gives a dict filter to our predictions.
    
**Inputs**:
        
    model: the word2vec model precalculated
               
    inputs: the input word
        
    pred_word_vec: the word vec produced by the model
               
    topn: the number of nearest neighbours to be evaluated as correct, default to 1
        
    cons: the number of nearest neighbours to be considered, default to 20
    
**Output**:
        The predicted words as a list.