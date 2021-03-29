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
An object detector is basically a software that allows one to detect an number of objects in an image.  
Support Vector Machine (SVM) is a robust algorithm from the supervised machine learning models.  It is used for some classification and regression analysis.  Like any other algorithm, it utilized a set of training data and it’s associated categories to recognize patterns.  SVM model can be represented as points in N dimensional space.  These points are mapped such that different of categories are divided by clear gaps which are as wide as possible.  The process of classification becomes a simple task of mapping the new point on the same space and based on where it lands, it is predicted to belong to one of the many categories.  This SVM is not limited to two dimensional space.  In short the SVM algorithm finds a hyper plane in an N-dimensional space that uniquely classifies the mapped points.
