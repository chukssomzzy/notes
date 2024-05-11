![[ANN.canvas|ANN]]
## Perceptron 
A Perceptron is a structural building block of every deep learning (Perceptron is a single node).

## Equation Of a Simple Perceptron 
![[IMG_20240321_121814_252.jpg]]

Equation that gives output to a single perceptron 
$$ y=g(W_{0}+\sum_{i=1}^{m}x_{i}w_{i})
$$
where: g = Non-linear function activation function. 

![[IMG_20240321_122751_461.jpg]]

## Common Activation Function
1. Sigmaid Function
$$ g(z)=\frac{1}{1+e^{-z}}
$$
$$ 
g^{1}(z)=g(z)(1-g(z))
$$
2.  Hyperbolic Tangent 

$$g(z)=\frac{e^{z}-e^{-2}}{e^{z}+e^{-z}}
$$ $$
g^{\prime}(z)=1-g(z)^{2}
$$
3. Rectified Linear Unit 
	$$ 
	g(z) = max (0,2) 
	$$ ![[IMG_20240321_124237_370.jpg]]

An artificial neural network has three important concept. 
1. Forward Propagation 
2. Backward Propagation or updating 
3. Activation Function 
The equation described below explain forward propagation. 

The development artificial neural network has two phases: 
1. Training Phase 
2. Testing Phase

### Training Phase
In the training phase the neural network tries to learn the pattern of learning the dataset. The training includes: 
1. Selection of neuron of perceptron characteristics.
2. Selection of the topology
### Selection of neuron of perception characteristics
Neuron are characterised by two operation:
1. Aggregation (bringing together the weighted input)
2. Activation function or Non-linear filtering. 
3. Error minimization function
This non-linear filtering can be sigmodal or hyperbolic for common network.

### Selection of topology
The topology of a ANN, deals with the number of neurons in each layer and the interconnections. A few hidden neuron hinders the learning process which too many occasional layer degrades capability of the system/network. There is no known topology for the network. 

### Error Minimization Function 
When artificial network are trained is weight of the links are charged/adjusted. So as to achieve minimum error. When ANN are trained the chain. During this process  the part of the entire dataset is used as training set and error is minimised on this set. Calculation for error may be done using various functions, the commonly used is the min-square error which is given by:

![[IMG_20240321_131228_693.jpg]]

### Selection Of Training Pattern and Preprocessing: 
Selection of training data is very critical for building the network the preprocessing is not mandatory, it helps to improve the performance of the network and reduce learning time.

### Stopping 
The process of adjusting weight of an ANN is repeted untill the termination process is met. The training process is terminated is any of this conditions are met: 
1. The error goes below a specific value
2. The magnitude of gradient reaches a below a certain value. 
3. A specific number of iteration are complete.

## Multi Layer Perceptron 


