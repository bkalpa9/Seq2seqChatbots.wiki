## [Generative Adversarial Nets](https://arxiv.org/pdf/1406.2661.pdf) 
##### Ian J. Goodfellow, Jean Pouget-Abadie, Mehdi Mirza, Bing Xu, David Warde-Farley, Sherjil Ozair, Aaron Courville, Yoshua Bengio
##### [Tensorflow implementation](https://github.com/255BITS/HyperGAN) 
##### 2014.06
* Generator and discriminator networks
* Generator tries to mimic data distribution as closely as possible, so that the discriminator can't decide which sample is from the data and which by the generator
* This is analogous to a 2 player minimax game
* Both can be trained together with backpropagation
* Alternate between k steps of optimizing D and on step of optimizing G
* This whole function is for optimizing D, the second term is for optimizing G
* Optimal: D(x)=0.5 and p_g=p_data
* <a href="url"><img src="https://github.com/ricsinaruto/Seq2seqChatbots/blob/master/wiki_images/1406.png" align="left" height="45" ></a>