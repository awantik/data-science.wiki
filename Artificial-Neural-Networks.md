![Logical Computation with Neurons](https://www.safaribooksonline.com/library/view/hands-on-machine-learning/9781491962282/assets/mlst_1003.png)

### The Perceptron
* Simplest ANN
* Based upon - Linear Threashold Unit (LTU). In neurons, you give signals. In perceptron you give numbers.
* Each connection is associated with weight
* LTU computes weighted sum of inputs

![Perceptron](https://www.safaribooksonline.com/library/view/hands-on-machine-learning/9781491962282/assets/mlst_1004.png)
 
* A single LTU can be used for simple linear binary classification
* Computes linear combination of inputs, & if result is more than a threshold - it gives positive otherwise negative
* A perceptron is single layer of LTU, with each neuron connected to all inputs.

![iris](https://www.safaribooksonline.com/library/view/hands-on-machine-learning/9781491962282/assets/mlst_1005.png)

* Perceptron do not output class probalility, they just make hard prediction.
* This limitation of perceptron can be entirely eleminated by stacking multiple perceptrons

![perceptron](https://www.safaribooksonline.com/library/view/hands-on-machine-learning/9781491962282/assets/mlst_1006.png)

### Multi-Layer Perceptron & Backpropagation
![mlp](https://www.safaribooksonline.com/library/view/hands-on-machine-learning/9781491962282/assets/mlst_1007.png)

### Deep Neural Networks
* Having multiple hidden layers
