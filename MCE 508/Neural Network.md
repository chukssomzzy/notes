PN eural Network are very sophisticated modeling technique capable of Modeling complex functions. Neural Network are a broad class of models that mimic functioning inside the human brain and are known as biological neurons. 

## Biological Neuron 
The biological neuron is the most important functional unit in human brain. A human brain has approximately 10<sup>11</sup> computing elements called neurons, which communicate through a connection network of axons and synapses having a density of approximately 10<sup>4</sup> synapses per neuron. A typical neuron has three major regions: cell body, axon and dendrites. 

### How they connect 
Dendrite receives information from neurons through axons long fibers that serve as transmission lines. The axons dendrite contact organ is called synapse. The signal reaching a synapse and received by dendrites are electrical impulses.

Neurons elements and their functions 
1. Dendrites: Receives information 
2. Cell body: Process information 
3. Axon: Carries information to other neurons 
4. Synapse: Junction between axon end and dendrites of other neuron 
![[IMG-20240409-WA0044.jpg]]

### Artificial Neuron 
The dendrites of an artificial neuron are modelled as weights. The strength of the connection between an input and a neuron is proportional to the weight. Negative weight values reflect ==inhibitory== connections, while positive weight values reflect ==excitatory== connections. An adder sums all the inputs modified by the respective weight know as ==linear combination==. Finally an activation function controls the amplitude of the output of the neuron. 
> An acceptable range of output is usually between 0 and 1, or -1 and 1. The output is passed through axons to give output. 

The artificial neuron receives the information / inputs $$(X_1, X_2, X_3, X_4, ..., X_4)$$ The inputs are fed in connection with weights, where the total input is the weighted sum of inputs for all the sources represented as $$ I = w_1 \bullet X_1 + w_2 \bullet X_2 + w_3 \bullet X_3 + ... w_p \bullet X_p$$
$$ = \sum w_ix_i $$
The input I is fed to the transfer function or activation function which converts input I into output Y. $$ Y = f(I) $$
The output goes to other neuron or environment for processing. 

![[IMG-20240411-WA0073.jpg]]

## Artificial Neural Network 
ANN consists of many simple neurons. The neurons interact with each other using weighted connection similar to biological neurons. Inputs to artificial Neural Network are multiplied by corresponding weights then segregated and then subjected to nonlinear filtering to determine the state or active level of of the neurons. 
> The network consists of one or more layers between input and output layers. There is no clear-cut methodology to decide parameters, topologies and method of training of ANN. Hence building ANN is time consuming and computer intensive. However these can be used in realtime because of inherent parallelism and noise immunity characteristics. 


*The development of ANN is performed in two phases*

### Training Phase 
In this phase, the ANN tries to memorize the pattern of learning data set. This phase consists of the following modules: 

#### Selection of Neuron Characteristics 
Neurons can be characterized by two operations: aggregation and activation function. Nonlinear filtering aka activation function can be characterized by several functions which are problem dependent: sigmoidal and tangent hyperbolic functions being most common.

#### Selection of Topology 
> Topology of ANN deals with the number of neurons in each layer and their interconnections.

Too few hidden neurons hinder the learning process, while too many occasional degrade the ANN generalization capability. There is no clear cut when it comes to choosing the Topology of ANN, one rough guideline is the geometric pyramid rule. 

#### Error Minimization Process 
When ANNs are trained, the weights of the links are changed/adjusted so as to achieve minimum error. During this process, a part of the entire data set is used as training set, and the error is minimized on this set. The most commonly used error calculation function is (RMS) function: $$ Error = (1/2) * \sqrt (\sum[(actual - predicted)^k])$$
where k is the order of norm. 

#### Selection of Training Pattern and Preprocessing 
Selection of the training data is very critical for building ANN. Although Preprocessing is not mandatory, it definitely improves the performance of the network and reduces the learning time. 

#### Stopping Criteria of Training 
The process of adjusting weights of an ANN is repeated until the termination conditions is met. The training process may be terminated if any of below is met: 
1. The error goes below a specific value 
2. The magnitude of gradient reaches below a certain value. 
3. Specific number of iteration is complete. 
### Testing Phase 
Here ANN tries to predicts and test data sets. 
> The performance of ANN on test dataset represents the ANN generalization ability. 

In actual practice the dataset is divided into two one is use for training and the other is used for testing. 
> A generalize Neural Network would perform well for both testing and training data. 


#### ANN Model 
An ANN is powerful data modelling technique that is able to capture and represent complex input and output relationships. Neural Network resembles the brain in the following way: 
1. Acquire knowledge through learning
2. A Neural Network knowledge is stored in interneural connection knowns synaptic weight. 
![[Screenshot_20240412-014708.jpg]]

The ANN consists of a layer of three layer of units: input layer units connected to a layer of hidden units connected to layer of output unit. 
- The activity of the input unit represent the raw information that is fed into the network. 
- The activity of each hidden unit is determine by the input unit and the weight of the connection of the input and the hidden unit. 
![[Screenshot_20240412-015912.jpg]]

#### Building an ANN 
1. At the input layer the number of input = number of neurons 
2. At the output the number of outputs = number of input neurons = 1
3. At the hidden layer, the number of neuron and layer is not fixed, it would take n > 0 number to represent a complex functions. Let assume single hidden layer with two neurons. 
4. Assign weights. according to the above architecture, number of weights = p * q + q * r = 3 * 2 + 2 * 1 = 8. Assign weights randomly in the range of ±1.0. 
5. Decide activation function. Here, logistic function is taken for all neurons. $$ f(x) = \frac{e^x}{1 + e^x} $$
6. Select appropriate training pattern, that is, input-output pairs 
7. Training of ANN model 
	for the above selected training patterns, calculate the ANN output and compare with the desired output to determine the error E (i.e, desired output - actual output). Finally minimize the error using some optimization technique. The sum-squared error may be written as $$ E = \sum ^{n}_{i=1}(Y_i-V_i)^2 $$
For the model the desired output Y = 1 and the output V = 0.531, hence the error is 1 - 0.531 = 0.469. 
> Training of Neural Network is the process of update the weight of the network so that the error is minimized.

The error is fed back to the network to update the weight of the network. This will complete one cycle. The cycle is done many times til the error is minimized. The complete stage is known as epoch. 

#### Backpropagation 
Backpropagation is the procedure of adjustments of weight in a Neural Network. 
Hence E, the total prediction error is also a function of W. $$ E(W) = \sum[Y_i - V_i(W)]^2 $$
##### Gradient Descent Method 
For every individual weight W<sub>1</sub>, the updating formula is given as $$ W_{new} = W_{old} + \alpha * (\frac {\delta E}{\delta W})|_{W_{old}}$$
Where \alpha is a learning parameter and is generally taken between 0 and 1. 

##### Learning Parameter 
Too big a learning parameters leads to large leaps in weight space that result in the risk of missing global minimal. Too small of a learning parameter take a long time to converge to global minimal and once stuck in the local minimal find it hard to get out of it. 

Gradient decent procedure: 
1. Start with a random point (w1, w2) 
2. Move to a better point (w1', w2') where the error surface is lower 
3. Keep moving till you reach (w1*, w2'*), where the error is minimum 


#### Training Algorithms 

Decide the network architecture 
( Hidden layers, neuron in each layer)