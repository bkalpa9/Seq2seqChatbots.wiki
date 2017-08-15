
<a href="url"><img src="https://github.com/ricsinaruto/Seq2seqChatbots/blob/master/wiki_images/1406.png" align="left" height="48" width="150" ></a>
  
1406, generative adversarial networks (has tf github code) 
Generator and discriminator nets 
Generator tries to mimic data distribution as closely as possible, so that the discriminator can't decide which sample is from the data and which by the generator 
This is analogous to a 2 player minimax game 
Both can be trained together with backpropagation 
Alternate between k steps of optimizing D and on step of optimizing G 
This whole function is for optimizing D, the second term is for optimizing G 
[[https://github.com/ricsinaruto/Seq2seqChatbots/tree/master/wiki_images/1406.png]]
