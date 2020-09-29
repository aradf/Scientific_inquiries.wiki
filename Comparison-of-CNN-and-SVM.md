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
Image recognition often requires the implementation of a particular algorithm in Machine Learning such as Convolution Neutral Network and/or Support Vector Machine.  The ability to effectively build a mathematical model is based on selecting the right starting algorithm and optimizing such algorithm to increase accuracy.  The proper initial algorithm is critical and can be paramount to the stochastic precision of the solution.   In this project, two different mathematical models were constructed to recognize individual digits and their results are compared.  To simulate incoming images, data was acquired from the MNIST data base for training data.  The first algorithm is a Convolution Neural Network (CNN) modeled in Python and implemented in CPlusPlus.  The second algorithm is a Support Vector Machine (SVM) modeled in Python and implemented in CPlusPlus.  Examination of the mathematical models against an identical set of test data showed that the particular CNN had 98.7 percent accuracy compared to SVM’s 97.2 percent accuracy.   Overall, the Python and C++ code implementation of the two algorithms described here provided a controlled environment for the experiment and a detailed understanding of the CNN and SVM mathematical Models necessary for recognizing hand written digits. 

# 1. Introduction
Support Vector Machine (SVM) is a robust algorithm from the supervised machine learning models.  It is used for some classification and regression analysis.  Like any other algorithm, it utilized a set of training data and it’s associated categories to recognize patterns.  SVM model can be represented as points in space.  These points are mapped such that samples of categories are divided by clear gaps which are as wide as possible.  A new example is mapped on the same space and based on where it lands, it is predicted to belong to one of the many categories.  