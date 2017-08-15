##### I gathered here a good number of useful papers related to chatbot models in chronological order spanning about 3 years from 2014. There are a couple of papers in deep learning that are not related to conversational agents at all, but I deemed them useful as they may provide insights into creating new and different conversation models. Some papers are concerned with neural machine translation, but I added these because the techniques described can usually be adapted to chatbot models. The rest of the papers are either focused on chatbots or more generally on the seq2seq model. 
##### For each paper I provided a link, the names of the authors, and a github implementation of the paper if I happened to find one. Since I tried to make these notes as concise as possible they are in no way summarizing the papers, but are merely a starting point to get a hang of what the paper is about, and to mention main concepts with the help of pictures. At the end of the paper list I provided another list with github repositories that were not implementing any paper but are related to chatbot models.
##### I also divided the papers into 3 categories described earlier, placing them after the paper title. 
* [n-c] means this is a paper that is neither related to chatbots nor to nmt
* [s2s] means that this paper is not specifically about chatbots but it is related to the seq2seq architecture
* [chat] means that this paper is concerned with some aspect of chatbots
# Enjoy!
## [Generative Adversarial Nets](https://arxiv.org/pdf/1406.2661.pdf) [n-c]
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
* <a><img src="https://github.com/ricsinaruto/Seq2seqChatbots/blob/master/wiki_images/1406.png" align="left" height="45" ></a>
## [Learning Phrase Representations using RNN Encoder–Decoder for Statistical Machine Translation](https://arxiv.org/pdf/1406.1078.pdf) [s2s]
##### Kyunghyun Cho, Dzmitry Bahdanau, Fethi Bougares, Holger Schwenk, Yoshua Bengio
##### [Non-tf implementation](https://github.com/lisa-groundhog/GroundHog/tree/master/experiments/nmt)
##### 2014.06
* Two RNNs for encoding and decoding of sequences, jointly trained
* Equations in the paper using gated recurrent unit
* They only looked at rescoring translation phrases, not generating
* <a><img src="https://github.com/ricsinaruto/Seq2seqChatbots/blob/master/wiki_images/1406_2.png" align="left" height="100" ></a>