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
Deep Learning has recently expanded the boundaries of Pattern Detection beyond what is traditionally a Computer Vision domain. The effectiveness of the mathematical model is predicated upon benefits and drawbacks of either approach.  The aim of this report is to promote a discussion by comparing classical computer vision algorithms against deep learning.  Furthermore the starting algorithm, preprocessing the data, and optimization can impact the accuracy and computational cost (speed) of the solution.  Consequently, all these factors are critical and can be paramount to the stochastic precision of the solution.  In this project, six different mathematical models were constructed to detect individual digits and their results are compared.  To simulate incoming data, house address plaque were acquired from the internet for training data.  Matlab and CPlusPlus were utilized to implement a Yolo-v2 (You Only Look Once), a SSD (Single Shot Multi-box Detector), an ACF (Aggregate Channel Features), a R-CNN (Region-based Convolutional Neural Network) from the Deep Learning models.  Matlab and CPlusPlus were utilized to implement Template Masking (Sliding Windows), HOG (Histogram of Gradient Feature), and Cascade Object Detection from the Computer Vision models.  Examination of the algorithms against an identical set of test data showed that the Yolo V2 is an eﬀicient multi-class and multiple instance object detector with the least amount of computation steps, ACF is an efficient single-class and multiple instance object detector with highest computation steps, R-CNN is an efficient single-class and multiple instance object detector, Template Masking is the least accurate single-class and multiple instance detector with the highest computational steps, Cascade Object Detector is the most accurate single-class and multiple instance object detector.  Overall, the matlab and CPlusPlus code implementation of the  algorithms described here provided a controlled environment for the experiment and a detailed understanding of when a particular mathematical Models necessary for recognizing hand written digits. 

# 1. Introduction
An object detector is basically a solution that is tasked to identify all objects in an image of different classification along with their class labels and their bounding boxes.  It could be a static image or a stream of images. A recent example is an autonomous systems in automobiles that has to know what is in it's surrounding.  The classical computer vision provides two types of techniques.  The first type is image segmentation like blob analysis and color threshold.  the second type is feature based like HOG, Scan and Match, and SURF.  The machine learning techniques are SVM (Support Vector Machine) and Viola-Jones algorithms.  The SVMs are used in a combination with computer vision methods to extract features and then feed them to SVM for classification.  Cascade object detectors are a variation of Viola-Jones algorithms.  Yolo, SSD, R-CNN are examples of very deep learning trends which both identify and classify the features.  In machine learning, the feature extraction component is handled by the computer vision techniques.  In deep learning, the feature extraction component is part of the black box and is handled by deep learning techniques.  This introduces the concept of ground truth (a method to train detectors) and considerably more data for labeling.

# 2. Basics of Yolo-V2.
Yolo-V2 stands for You Only Look Once.  it is a high speed real time detection algorithm.  Upon Yolo algorithm's published paper, the input image is divided into N x N (here 19x19) squares.  The Yolo network predicts multiple bounding boxes with different aspect ratios at each square.  



