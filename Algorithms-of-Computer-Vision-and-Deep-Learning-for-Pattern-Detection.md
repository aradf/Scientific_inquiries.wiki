***
```
                 Algorithms of Computer Vision vs Deep Learning 
          as It Applies to the Pattern Detection of Hand Written Digits 

                      Submitted to CS766 Computer Vision 
                                By Faramarz Arad
                      Department of Nuclear Engineering,
                 University of Wisconsin, Madison May 15th, 2021
```
***

# Abstract:
Deep Learning has recently expanded the boundaries of Pattern Detection beyond what is traditionally a computer vision domain. The effectiveness of the mathematical model is predicated upon benefits and drawbacks of either approach.  The aim of this report is to promote a discussion by comparing classical computer vision algorithms against deep learning.  Furthermore the starting algorithm, preprocessing the data, and optimization can impact the accuracy and speed of the solution.  Consequently, all these factors are critical and can be paramount to the stochastic precision of the solution.  In this project, six different mathematical models were constructed to detect individual digits and their results are compared.  To simulate incoming data, house address plaque were acquired from the internet for training data.  Deep Learning models were Yolo-v2 (You Only Look Once), SSD (Single Shot Multi-box Detector), ACF (Aggregate Channel Features), R-CNN (Region-based Convolutional Neural Network).  Computer Vision models were Template Masking (Sliding Windows), HOG (Histogram of Gradient Feature), and Cascade Object Detection.


Image recognition often requires the implementation of a particular algorithm in Machine Learning such as Convolution Neutral Network and/or Support Vector Machine.  The ability to effectively build a mathematical model is based on selecting the right starting algorithm and optimizing such algorithm to increase accuracy.  The proper initial algorithm is critical and can be paramount to the stochastic precision of the solution.   In this project, three different mathematical models were constructed to recognize individual digits and their results are compared.  To simulate incoming images, data was acquired from the MNIST data base for training data.  The first algorithm is a Convolution Neural Network (AlexNet) modeled in Python and implemented in CPlusPlus.  The second algorithm was a Convolution Neural Network (VGG-16) modeled in Python and implemented in CPlusPlus.  The third algorithm is a Support Vector Machine (SVM) modeled in Python and implemented in CPlusPlus.  Examination of the mathematical models against an identical set of test data showed that the particular AlexNet (CNN) had 98.7 percent accuracy and VGG 16 (CNN) had 99.4 percent accuracy compared to SVM’s 97.2 percent accuracy.   Overall, the Python and C++ code implementation of the three algorithms described here provided a controlled environment for the experiment and a detailed understanding of the CNN and SVM mathematical Models necessary for recognizing hand written digits. 