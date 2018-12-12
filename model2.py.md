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

***


```python
def build_nn(input_ph, out_size=100)
```

description:
This function builds the neural network architecture.

input parameters:

1. input_ph: input placeholder for neural network.

2. out_size: the output dimension size of neural network.

outputs:

1. output: the output vectors from neural network.


***
```python
def get_loss(pred_word, true_word)
```

description:
This function returns the loss between true word vectors and predicted word vectors.

input parameters:

1. pred_word: a list of embedded vectors from our neural network.

2. true_word: a list of ground true word vectors.

output:

1. loss: the loss


***

```python
def get_optimizer(loss, lr=0.005)
```

description:
This function returns the optimizer for our neural network.

input parameters:

1. loss: the loss returned from get_loss function.

2. lr: the learning rate.

output:

1. optimizer: the adam optimizer.


***

```python
def train_nn(model, sess, saver, input_ph, word_ph, loss, train_op, inputs, true_words, batch_size, training, num_epoch, save_path)
```

description:
This function is for training our neural network.

input parameters:

1. model: the trained word2Vec model for converting words to embedded vectors.

2. sess: the tf session.

3. saver: the tf saver for saving the neural network model.

4. input_ph: the placeholder for input for our neural network.

5. word_ph: the predicted word vector placeholder.

6. loss: the loss.

7. train_op: the optimizer operation returned from get_optimizer() function.

8. inputs: the inputs for our neural networks, returned from prepare_input_for_nn() function.

9. true_words: the ground true word vectors.

10. batch_size

11. training: a boolean variable indicating if it's training or not.

12. num_epoch: the number of epoch to train.

13. save_path: the path to save our neural network.

outputs:

void


***

```python
def get_prediction(model, nn_model, test_sentences, test_stars, input_ph, word_ph, training_ph,)
```

description:
This function generates the predicted embedded vector outputted from our neural network.

input parameters:

1. model: word2Vec model.

2. nn_model: our neural network model.

3. test_sentences: a list of list of tokens as the input for our neural network.

4. test_stars: a list of integer from 1 to 5 representing the user rating for each review.

5. input_ph: the input placeholder.

6. word_ph: the output placeholder for our neural network.

7. training_ph: the boolean placeholder.

8. save_path: the path to restore our nn model.

output:

1. test_true_words: the ground true embedded vectors.

2. test_pred_words: the predicted embedded vectors.


***

```python
def get_accuracy(model, true_words, pred_words, topn=10)
```

description:
This function calculates the accuracy.

input parameters:

1. model: word2Vec model.

2. true_words: he ground true embedded vectors.

3. pred_words: the predicted embedded vectors.

4. topn: top n most similar embedded vectors.

outputs:

1. accuracy