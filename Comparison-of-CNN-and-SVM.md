***

```          
            Comparison of CNN (Convolution Neural Network) and SVM (Support Vector Machine)
                  as It Applies to the Pattern Recognition of Hand Written Digits 

                              Submitted to CS760 Machine Learning
                                      By Faramarz Arad
                              Department of Nuclear Engineering,
                       University of Wisconsin, Madison May 15th, 2020
```

***
			
# Abstract:
Image recognition often requires the implementation of a particular algorithm in Machine Learning such as Convolution Neutral Network and/or Support Vector Machine.  The ability to effectively build a mathematical model is based on selecting the right starting algorithm and optimizing such algorithm to increase accuracy.  The proper initial algorithm is critical and can be paramount to the stochastic precision of the solution.   In this project, three different mathematical models were constructed to recognize individual digits and their results are compared.  To simulate incoming images, data was acquired from the MNIST data base for training data.  The first algorithm is a Convolution Neural Network (AlexNet) modeled in Python and implemented in CPlusPlus.  The second algorithm was a Convolution Neural Network (VGG-16) modeled in Python and implemented in CPlusPlus.  The third algorithm is a Support Vector Machine (SVM) modeled in Python and implemented in CPlusPlus.  Examination of the mathematical models against an identical set of test data showed that the particular AlexNet (CNN) had 98.7 percent accuracy and VGG 16 (CNN) had 99.4 percent accuracy compared to SVM’s 97.2 percent accuracy.   Overall, the Python and C++ code implementation of the three algorithms described here provided a controlled environment for the experiment and a detailed understanding of the CNN and SVM mathematical Models necessary for recognizing hand written digits. 

# 1. Introduction
Support Vector Machine (SVM) is a robust algorithm from the supervised machine learning models.  It is used for some classification and regression analysis.  Like any other algorithm, it utilized a set of training data and it’s associated categories to recognize patterns.  SVM model can be represented as points in N dimensional space.  These points are mapped such that different of categories are divided by clear gaps which are as wide as possible.  The process of classification becomes a simple task of mapping the new point on the same space and based on where it lands, it is predicted to belong to one of the many categories.  This SVM is not limited to two dimensional space.  In short the SVM algorithm finds a hyper plane in an N-dimensional space that uniquely classifies the mapped points.

Convolution Neural Network (CNN) belongs to the class of deep learning neural network.  It is best suited for image processing, consequently it is used for this hand written digit project.  CNN is inspired by the organization of the visual cortex in the human brain.  In particular, the individual neurons are fully connected and they respond to an activation (stimuli) only in a particular region of receptive field.  Furthermore, the CNN algorithm requires less per-processing in comparison to Artificial Neural network.  This removes the need to hand-engineer filters and makes CNN algorithm very powerful.  

# 2. Basics of Support Vector Machine.
The Mathematical Model implemented by a Support Vector Machine algorithm is intended to  identify a hyper-plane in an N-Dimensional space (Note N is the number of features used for the classification).  Some of the key variables in optimizing a SVM are optimal hyper-plane and maximizing the margin.  In a two dimensional example, there are many hyper-planes.  The optimal hyper-plane will maximize the margin.  The optimal hyper-plane is analogous to a decision boundary, a new point can be mapped to either side of this boundary and consequently easily classified.  The dimension N represent the number of the features and size of the classification.  Higher number of classification numbers correspond to three, four, or N dimensions [SVM ](https://www.google.com/imgres?imgurl=https%3A%2F%2Fimages.squarespace-cdn.com%2Fcontent%2Fv1%2F5a2a067e8dd04151f6e8250d%2F1592817448581-LPTLZ99V3CJ40YRN3OHA%2Fke17ZwdGBToddI8pDm48kJWYh7Bw83zHemrjcKN6Z0oUqsxRUqqbr1mOJYKfIPR7LoDQ9mXPOjoJoqy81S2I8N_N4V1vUb5AoIIIbLZhVYxCRW4BPu10St3TBAUQYVKcXT4G28TFb86YHgyv49i_kk3baLDYObRAWZkFqEMEEI5ICuyYEr985hO3OcvjyCbT%2Fimage-asset.png%3Fformat%3D500w&imgrefurl=https%3A%2F%2Filumeo.com.br%2Ftodos-posts%2F2020%2F06%2F22%2Fum-tour-pelos-10-principais-algoritmos-de-machine-learning&tbnid=UMBjOR1Kh8KocM&vet=12ahUKEwip3fOq64_sAhUHdqwKHbOtDDwQMygBegQIARAX..i&docid=VRoXuMMaSJjIIM&w=500&h=211&q=machine%20learning%20hyperplane&ved=2ahUKEwip3fOq64_sAhUHdqwKHbOtDDwQMygBegQIARAX).

# 3. Basics of Convolution Neural Network
A convolutional neural network (CNN, or ConvNet) is a member of deep neural networks family.  It is commonly applied to analyzing visual images.  They are applied to image classification, medical image analysis, natural language processing. A convolutional neural network like Artificial Neural Netowork contains an input and an output layer, along with multiple hidden layers. The hidden layers of a CNN typically consist of a number of convolutional layers, the activation function is commonly a Relu Layer, it is  followed by a pooling layers, fully connected layers, and normalization layers.

The input to a CNN architectured solution for a two dimensional classification is a tensor with length of four.  For example a tensor of [3, 1, 28, 8] has a batch of three images, 1 color channel, Height of length 28, and width of length 28.  After passing through a 2-dim convolutional layer, the image becomes abstracted to a feature map.  A convolutional layer  should have the following hyper parameters: (1) Convolutional kernels defined by a width and height. (2) The number of input channels and output channels. (3) The depth of the Convolution filter  is equal to the number channels of the input feature map.

Convolutional networks mostly utilize pooling layers (max pooling) to streamline the computation. Pooling layers reduce the dimensions of a hidden layer by combining the outputs of neuron clusters from a layer into a single neuron in the following layer. 

Fully connected layers connect every neuron in one layer to every neuron in following layer.  In simple terms, the flattened matrix goes through a fully connected layer to classify the images. 

The CNNs solution for Image recognition is trained by gradient descent.  This uses back-propagation to learn the convolution kernel coefficients directly from images tensor of hand-written values. Consequently, the training or learning process is fully automated and it makes CNN fully suited to a myriad of image recognition scenarios and plethora of image types. This approach became a foundation of modern computer vision. In practice, a data engineer can change the training data applied to the same exact application and produce a solid image classification solution.

# 4. Advanced (CNN) Alexnet and VGG 16
Real life is never simple and has many more variables which are captured in the small datasets used in a controlled environment for basic CNN models. In the recent years, a large datasets like ImageNet was introduced, datasets consist of hundreds of thousands to millions of labeled images became available.  This had data for over a 1000 images.  A capable deep learning model became essential.  AlexNet is a CNN solution whose architecture consists of eight layers: five convolutional layers and three fully-connected layers.  

VGG 16 is another highly accurate CNN model proposed by K. Simonyan and A. Zisserman from the University of Oxford in the paper “Very Deep Convolutional Networks for Large-Scale Image Recognition”.   It makes an improvement over AlexNet by replacing large kernel-sized filters (11 and 5 in the first and second convolutional layer) with multiple 3×3 kernel-sized filters one after another.  The input to cov1 layer is a tensor-flow of size 3 x 224 x 224 (RGB image). The image is processed through a sequential stack of convolutional layers containing filters with a very small receptive field.  The 2-dim convolutional layers have a stride of 1 pixel as well as spatial padding of is 1-pixel. This architecture has five max-pooling layers and they are performed over a 2×2 pixel window, with stride 2.


# 5. Performance evaluation.
The controlled environment data was acquired from the MNIST data set.  Three different contrived models were SVM, AlexNet, VGG 16.  The models were constructed using Python Keras (Tensor Flow) , Python Py-torch, C plus pulus Lib-torch.  The net result were

# 6. Conclusion.
