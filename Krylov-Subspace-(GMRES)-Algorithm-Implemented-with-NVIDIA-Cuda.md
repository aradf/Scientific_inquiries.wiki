***
---
                           EP 759 Final Project Report
                         University of Wisconsin-Madison
                            Technical Report Fall 2017
                    Implementation of Krylov Subspace (GMRES)
                    Algorithm in NVIDIA/Cuda C and MATLAB and
                Comparison of the Results of the Two Platforms When
                       Applied to a System of Linear Equations
                                       By
                                  Faramarz Arad
                            December 21, 2017Abstract

# Abstract

This effort implements a parallelized architecture for the Krylov Subspace Method (GMRES) [Ref 1] in
Cuda C language on the Euler Cluster platform [Ref 5, 7, 8] and compares it against another
implementation of the Krylov Subspace Method (GMRES) in MATLAB script [Ref 10] on an 8th Gen
Intel® Core™ i7 Quad Processors platform as these implementations apply to solving a system of
linear equations. In this work, matrices of sizes twenty by twenty to a thousand by a thousand are
constructed in an ASCII flat file format. These matrices, consisting of float numbers, are parsed through
the two applications, are solved using the Krylov Subspace (GMRES) algorithm implemented in two
platforms, and their corresponding computational expenses are then plotted as a function of matrix size.
The resulting graphs, indicated that the parallelized version of the algorithm is faster by a factor of twenty
percent for the 1000 by 1000 matrix. This numerical experimentation further indicates that the
Generalized Minimal Residual Method (GMRES) could be readily applied to a linear system such as Ax
= b [Ref 1] when the matrix is large and sparse. This observation is most useful, since it is very common
that these systems involve several million of pieces of data and thousands of unknowns. Consequently,
the scientific computing application as it applies to solving a linear system of equations, can be
accelerated substantially utilizing the NVIDIA/Cuda technology; however, cost versus reward must be
accounted for. This effort ultimately demonstrates that the boundaries of computational speed can be
increased beyond the existing limits, typically used in current scientific applications, utilizing Cuda
C/NVIDIA technology.Contents

# PDF format of the report.

[EP759_Faramarz_Arad_Report_Submitted.pdf](https://github.com/aradf/DeepLearning/files/10471444/EP759_Faramarz_Arad_Report_Submitted.pdf)
