***
---
                      Implementation and Comparison of
                 Computational Algorithms as They Apply to the
           Solution of Discrete Ordinates Equation Approximation and
             Parallelization of Gaussian Elimination Acceleration
                     For the Neutron Transport Equation
                              Submitted to
                       NEEP 705, Advance Reactor Theory
                                 By
                             Faramarz Arad
                     Department of Nuclear Engineering,
                      University of Wisconsin, Madison
                        December 11th, 2017Abstract

# Abstract

This effort is intended to implement the discrete ordinates method for one-dimensional
neutron transport and compare several solutions of the resulting algorithms.
Historically, iteration techniques have been used to accelerate convergence; however,
here an alternative approach is investigated. To start with, a system of Discrete
Ordinates Solution Equations are implemented in MATLAB using Power Iteration and
then the system of this matrix equation is solved utilizing a Krylov Subspace Solver
called GMRES, Gaussian Elimination, and the Bi-Conjugate Gradient Stabilized
methods. Secondly, the computational expense for these algorithms are compared and
then the Gaussian Elimination method is enhanced further utilizing parallel computing
on a NVIDIA platform. Once the computational expense was plotted as a function of
mesh size, this study demonstrated that the Gaussian Elimination, the Krylov Subspace
Solver (GMRES), and the Bi-Conjugate Gradient Stabilized algorithms are more
efficient than Power Iteration (see Figure 3). Moreover, the introduction of the NVIDIA
parallel platform did accelerate the Gaussian Elimination method. In one case, the
matrix size of 1000 was improved by a factor of four (see Figure 4). In conclusion, the
new code implemented for this study discovered that the graphical processing unit
(GPU), originally developed for computer games by NVIDIA, will have a significant
impact in the acceleration of numerous scientific computing applications [Ref 1], [Ref 7],
[Ref 8], [Ref 10].

PDF format of the report.

[NE705_Final_Project_Faramarz_Arad.pdf](https://github.com/aradf/DeepLearning/files/10471453/NE705_Final_Project_Faramarz_Arad.pdf)
