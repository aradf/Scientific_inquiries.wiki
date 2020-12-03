
***

```          
                        Implementation of a Three Layer Artificial Neutral 
                               Network as It Applies to the Pattern 
                                Recognition of Hand Written Digits 

                 Submitted to CS 539, Introduction to Artificial Intelligence
                                      By Faramarz Arad
                              Department of Nuclear Engineering,
                       University of Wisconsin, Madison May 15th, 2020
```

***
			
# Abstract:
Image recognition often requires the implementation of a particular algorithm in Machine Learning such as Artificial Neutral Network.  The ability to effectively build this mathematical model is based on a few components such as the training data, forward and backward propagation, and hyper-parameters.  The right combination is critical and can be paramount to the stochastic precision of an algorithm.  In this project, an Artificial Neural Network was constructed to investigate the relationship and functionality of these basic components.  To simulate incoming images, data was acquired from the MNIST data base for training data.  A three-layer neural network was contrived to recognize individual digits.  Linear algebra functions were implemented for backward and forward propagation along with gradient descent.  Examination of the mathematical model against the test data showed that the particular three-layer neural network along with learned biases and weights produce 96.23 percent accuracy.  The mini-batch procedure was utilized to explore these features and evaluate the network’s weights, biases, and cost function.  Overall, the Python and C++ code implementation with concepts described here provided a detailed understanding of the Neural Network Mathematical Model necessary for recognizing hand written digits. 

# 1. Introduction
Deep Learning is a special type of classification solution intended to represent a computational model designed after biological functions.  Artificial Neural Network (ANNs) are the deep learning models inspired by the neuroscientific aspect of human brain.  Advancements in computational resource like GPU and Cude C have made the Neural Networks models very popular for image processing in the recent years.  High resolution photographs have gradually increased the image sizes.   Larger scale neural network models are optimized and they can produce more accurate results much faster.  Since the accuracy and the scale of the neural network has increased, these algorithm can handle more complex tasks.  Consequently, they can recognize an entire sequence of objects like characters instead of identifying a single object.  Neural Network has proven to be a useful tool in processing large amount of data and rendering useful predictions in scientific fields [Ref 1].  
The human brain can effortlessly recognize hand written digits.  It has visual cortex with millions of neurons.  In addition there are multiple layers of cortex which make this task deceptively easy.   This project is a computer program which implements a “Hello World” of Neural Network approach by learning to recognize a simple hand written digit.  

# 2. Basics of Artificial Neural Network.
Neural Network approach to the algorithmic model is based upon taking a large number of handwritten digits, also known as the training data, such that the algorithm learns to recognize hand written digits. Naturally, the accuracy of the algorithm improves by increasing the size of the training data, since the neural network can learn more about how to recognize digits as the size of training data increases.  This particular project takes advantage of the sigmoid neurons to implement perceptions.  In general perception mathematical model takes a number of inputs and produces a single output (Figure 1.0).  In this particular perception x1, x2, x3, and x4 are the inputs.  In addition, the inputs can be much more or fewer and the size is configurable in this computer program.  The training data acquired dictates this example to have 784 inputs.  Furthermore, this constant of 784 is easily modifiable since the computer program will adjust automatically. 



x1
x2
x3
x4

Neural Network Segmentation is not implemented for this project and will not be discussed at all.  This solution is only focused on the classification of a single hand written digit.  Since the training data is 28 by 28 pixels, the input layer has 784 neurons.  Since there are 10 digits, the output layer has 10 neurons.  The holistic method of trial error decided the size of the hidden layer to be 30 neurons.  
The MNIST has hundreds of example to be used for training data.  A set of 60000 images is utilized for this purpose.  This set is divided to 50000 and 10000.  The first bucket is for training data and the second bucket is for validation and verification.  
Stochastic Gradient Descent along with a quadratic cost function allow us to train the algorithm.  The learning process is basically a technique developed here to produce a set of biases, weights, and learning rate for the three layers to minimize the cost function for the training data.
Apart from the MNIST training data, the Python Library Numpy, and the Standard Template Library for C++ is needed to implement linear algebra functions.  The required libraries are installed on the Ubunto Operating System for this solution.   The centerpiece of the design is an Object Oriented Class named “Network”.  This class has a constructor which takes the parameters to initialize for the number of layers and the corresponding neurons. The basis, weights, and the learning rate are randomly selected based on a General Gaussian Distribution.  The Network class has additional methods like “feedward”, “sigmoid”, “StochasticGradientDescent”, “UpdateMiniBatch”, “evaluate”, and “BackPropogation”.  In this project the Python code is initially taken from http://neuralnetworksanddeeplearning.com.  It is modified to fit the particular features.  The mathematical model is implemented in C and CPlusPlus.  This decision allows for speedy conversion to Cuda C in Nvidia/GPU code.  There is no optimization implemented at this point.

# 3. Performance evaluation.
The algorithm is quite strait forward.  The first step is to take a set of training data and populate the activation set inside a main loop.  The main loop performs “Feedforward”, “Output Error”, and “Backpropagation”.  To implement the stochastic gradient descent in practice one needs an outer loop generating mini-batches of training example.  The choice of hyper-parameters impacts the performance.  The learning rate of 3.0 and the quadratic cost function were used as the initial values.  Trial error methodology was used to determine a near-optimal performance.  Running the Python code showed the quadratic cost learns five times slower for the same learning rate on the average.  The experience suggest the reasonable starting point is to divide the learning rate by five.  This is not a rigorous and scientific argument, it is holistic.  This holistic approach will guard against a few things.  For example, the alternative is to use test data to evaluate the hyper-parameters, it is possible to over fit the hyper-parameters for the particularities of the test data.  Consequently, the algorithm would not learn to generalize for other sets of data.  In this particular effort, the full training set of 50,000 images are selected, 30 hidden neurons, and learning rate of 0.5, mini batch size of 10, and 30 epochs is eventually selected.  The classification accuracy fluctuated across the trial error procedure.  In particular accuracy of 96.23 percent on the training data was close to 94.33 percent on the test data.  It was learned that the best ways of reducing the overfitting is to increase the size of the training data.  With large enough training data it is difficult to over fit.  The only drawback is the training data is expensive and difficult to acquire.  In addition, increasing the number of the hidden layers and the size of the hidden layers were also attempted.  Large network have the potential to be more powerful than small networks.  Alternatively, the weight decay from the regularization could be implemented in this solution.  This will allow for a smaller network model and increase the accuracy.  This could be implemented by adding more terms to the cross-entropy equation.  

# 4. Conclusion.
This project was an Artificial Neural Network model implemented to recognize hand written digits.  The algorithm is very flexible such that the number of neurons in a layer and the number of hidden layers are configurable.  Consequently, a holistic method of trial and error determined a near-optimal combination of biases and weights to recognize digits with 96.23 percent accuracy.  Furthermore, this activity was instrumental in understanding all the intricate details that constitutes a Neural Network mathematical model.  This particular type of deep learning algorithm has been touted to be a black box in the sense that it won’t provide any insight or understanding regarding the function it approximates.  However, this feature is a point of strength as well, since the once developed algorithm can be utilized to recognize other images by changing the training data. 

# 5. Performance evaluation.
In this project, three different models were contrived and constructed using Python Keras (Tensor Flow) , Python Py-torch, C plus pulus Lib-torch.  

# References:
[1] I. Goodfellow, Y. Bengio, and A. Courville.  Deep Learning (Adaptive Computation and Machine learning series).  Ed. 1. MIT Press, Cambridge MA, London England, 2017, Chapter 1.
