## Tutorials and Literature

### Neural Network Resources
* [Neural Network Tutorial](http://karpathy.github.io/neuralnets/)
  * Perhaps skip the section on back-propagation, we'll be using neuroevolution for learning instead.
* [Neural Network Tutorial Video (3Blue1Brown)](https://www.youtube.com/watch?v=aircAruvnKk)
  * The entire series is pretty good. ([Learning/Gradient Descent](https://www.youtube.com/watch?v=IHZwWFHWa-w), [Backpropagation](https://www.youtube.com/watch?v=Ilg3gGewQ5U), [Backpropagation Calculus](https://www.youtube.com/watch?v=tIeHLnjs5U8))
* [Stanford Neural Network Tutorial](http://cs231n.github.io/classification/)
  * Website for a Stanford course concerning building Neural Networks for Visual Recognition. The notes are very detailed, and describes how to build everything from scratch, complete with code examples.
  * See the remainder of the module: [preprocessing and loss](http://cs231n.github.io/neural-networks-2/), [learning and evaluation](http://cs231n.github.io/neural-networks-3/), [complete code example](http://cs231n.github.io/neural-networks-case-study/)

### Neuroevolution and Genetic Algorithm Resources
* [Brief Introduction to Genetic Algorithms](https://towardsdatascience.com/introduction-to-genetic-algorithms-including-example-code-e396e98d8bf3)
  * Genetic Algorithms are currently the most popular form of neuroevolution. NEAT uses an advanced genetic algorithm that changes the structure of the network along with the weights, while keeping track of common ancestors to promote sensible crossovers.

### NEAT Neural Network Resources:
* [Original NEAT paper](http://nn.cs.utexas.edu/downloads/papers/stanley.gecco02_1.pdf)

### Convolutional Neural Network Resources
**Note:** Convolutional Neural Networks (CNNs) are the state-of-the-art right now for tasks such as visual recognition and natural language processing, but they haven't seen much use in other disciplines. CNNs replace the fully connected layers of standard NNs with convolutional layers, via filters: this causes the network to assume that points close to each other in the input data are correlated, while points further apart don't share as much information. Thus, CNNs excel at tasks involving features with significant spatial structure (such as image processing, NLP, etc.). There doesn't seem to be much literature involving using CNNs for other problems; however, the question of whether those problems can be modified so that CNNs can succeed at them is an interesting one.
* [CNN Tutorial](http://cs231n.github.io/convolutional-networks/)
  * From the same Stanford course the Neural Network tutorial is from. It has [another section](http://cs231n.github.io/understanding-cnn/), but the remainder of the module is under construction.
* [Interpretable CNNs Paper](https://arxiv.org/pdf/1710.00935.pdf)
  * Recent paper describing how to create human-interpretable CNNs for image recognition. They introduce a loss function that encourages the high-layer filters to activate on single sub-components located at a particular region of the image. This, in turn, results in filters that recognize human understandable object parts (such as a "face" filter, or a "car wheel" filter).
* [Interpretable CNNs via Decision Trees Paper](https://arxiv.org/pdf/1802.00121.pdf)
  * A follow-up to the above paper, in which they construct a decision tree to infer the contributions of each filter to the prediction, and use it to generate high level summaries of the filter sets, which can then produce human readable explanations of the sub-decisions the CNN made to arrive at its prediction.


## Inspiration!

### NEAT AI Examples:
* [NEAT Asteroids AI Example (CodeBullet)](https://www.youtube.com/watch?v=N1WRualRBOQ)
  * The original inspiration for this project.
* [NEAT PacMan AI Example (CodeBullet)](https://www.youtube.com/watch?v=QpyHYRBKy8U)
* [NEAT Mario AI Example (SethBling)](https://www.youtube.com/watch?v=qv6UVOQ0F44)
  * Includes a nice visualization of the network as it is learned.
* [NEAT Flappy Bird AI Example (jodusan123)](https://www.youtube.com/watch?v=L6bbFgjkqK0)
  * From clueless to nearly perfect in only 21 generations! Almost certainly due to the species breeding that NEAT promotes.