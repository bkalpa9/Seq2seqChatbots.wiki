## Cross-entropy loss
A general encoder-decoder architecture is trained one input-output pair at a time. First the encoder
encodes the input, then the decoder starts generating the output. At each step the decoder is conditioned
on the generated word (word embedding) in the previous step. During training the generated
word at each step is replaced by the word in the target sequence.  
  
An example target could be the sequence I love apples, with a vocabulary consisting of only
these words. Firstly, the decoder’s softmax layer generates probabilities over the vocabulary for
the first word, and the loss function is the cross-entropy between the predicted probabilities and the
one-hot vector of target probabilities:  
  
L(**y**,**t**) = -**y**&middot;log(**t**)  
  
Where y is the vector containing the predicted probabilities from the softmax, and t is the target
one-hot vector, which is 1 for the current target word, and 0 for any other word in the vocabulary.
This loss is backpropagated, and then the token I is fed into the next step of the decoder, and
the whole process repeats itself.

## Proposed method
I define a new loss function, where instead of the one-hot vector a distribution over all words is
used, according to the training set. Suppose that we have a training set, where for the same input
there are 3 different targets (all padded to the same length):
* Thanks <pad><pad>
* Thanks and you
* Not so good  
  
Thus, there are in total 7 words in our vocabulary. The training procedure is as follows. The
decoder predicts probabilities over the vocabulary the same way as before in the first step. However,
instead of the one-hot vector, the following vector is used for the cross entropy loss: t =
[1/3, 2/3, 0, 0, 0, 0, 0] corresponding to the words: [Not, Thanks, <pad>, and, you, so, good].  
  
The cross-entropy loss is calculated in the same way. After backpropagation, before getting to
the second step, we have to choose a word which will be fed into the decoder at the next step. I
propose, to use roulette-wheel selection over the target probabilities. Thus, there is a 1/3 chance
to select Not, and a 2/3 chance to select Thanks. After this the selected word’s embedding is fed
into the next state of the decoder. If the word Not was chosen then the following target vector is
used to calculate the loss in the second step: t = [0, 0, 0, 0, 0, 1, 0], since according to the training
set, if the first word was Not, the only possible next word is so. If the word Thanks was chosen
then the target vector is: t = [0, 0, 1/2, 1/2, 0, 0, 0], similarly. The loss is backpropagated and
again a word is chosen based on the target probabilities to feed into the next state of the decoder.
The process continues until we get to the end of the sequence. A visualization is given below.
<a><img src="https://github.com/ricsinaruto/Seq2seqChatbots/blob/dev/wiki_images/distribution_loss_tree.png" align="left" height="300" ></a>