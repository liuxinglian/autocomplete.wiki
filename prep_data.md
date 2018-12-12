```python
def get_review_data(filename, start, end)
```

description: This function extracts review text from the original Yelp dataset json file.

input:

1. filename

2. start: the starting index to extract reviews.

3. end: the ending index.

Output:

1. sentences: a list of list of tokens, where each list of tokens is from one review.

2. stars: a list of integer from 1 to 5 representing the user rating.

***



```python
def get_word_embedding(filename, start_train, end_train)
```

description:
This functions get the trained word2Vec model.

input:

1. filename

2. start_train: the starting index to extract reviews.

3. the ending index.

Output:

1.  model: the word2Vec model.

2. sentences: a list of list of tokens, where each list of tokens is from one review.

3. stars: a list of integer from 1 to 5 representing the user rating.