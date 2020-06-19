### Learning To Classify Images Without Labels
* [PDF](https://arxiv.org/abs/2005.12320)
* [My implementation of the core idea](https://github.com/vinsis/math-and-ml-notes/blob/master/notes/classify_without_labels.md)
* __Core idea__: Learn (or use pre-trained model) unsupervised representations. Then use k-means to cluster images. For each image, take nearest `n`(=5ish) neighbors and train a model to classify. You want to maximize dot product of softmax out + entropy of label predictions.

### Rethinking the Truly Unsupervised Image-to-Image Translation
* [PDF](https://arxiv.org/pdf/2006.06500.pdf)
* [Code](https://github.com/clovaai/tunit)

### Implicit Neural Representations with Periodic Activation Functions
* [PDF](https://arxiv.org/pdf/2006.09661.pdf)
* [This gentleman will hopefully make the code open source soon](https://github.com/vsitzmann)

### Bootstrap Your Own Latent A New Approach to Self-Supervised Learning
* [PDF](https://arxiv.org/pdf/2006.07733.pdf)
  - [Built on this paper - Mean teachers are better role models: Weight-averaged consistency targets improve semi-supervised deep learning results](https://arxiv.org/pdf/1703.01780.pdf)
* __Thoughts__: interesting idea but a long road to it being applied for non-research use.