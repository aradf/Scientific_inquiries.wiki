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

# 1. Introduction

The equations governing the physics of a fission reactor have a few analytical solutions
for use in a few simple cases. The scientific computing community has provided a
variety of numerical approximation techniques to the Neutron Transport Equation.
These algorithms have been accelerated over the years and new algorithms have been
developed and implemented. This effort studies the impact of introducing large parallel
computer environments to push the boundary of acceleration [Ref 2].
Power Iteration is the most popular scheme and robust iteration algorithm introduced to
the solution of the discrete ordinates equations. Additionally, it has been shown that the
resulting linear system can be solved directly [Ref 1] [Ref 4] [Ref 9]. The Generalized
Minimal Residual method (GMRES) from the Krylov Subspace, as well as the Bi-
Conjugate Gradient Stabilized method, are both implemented in MATLAB and their
results are compared (see Appendices A, B, and C). The resulting acceleration due to
these enhanced iterations is measured and analyzed against the Power Iteration.
Furthermore, the Gaussian Elimination iteration is enhanced using Cuda/NVIDIA
technology. An example is implemented in “Cuda C” and executed on the EULER
cluster (see Appendix C). This result demonstrates an additional improvement beyond
the previously implemented algorithms (mentioned above) in MATLAB.2. Discrete Ordinate Equations

# 2.1 Neutron Transport Equation

The Neutron Transport Equation is the fundamental equation governing the interaction
of neutron particles with matter. The most common integration form is as follows
[Ref 6]:
represents the neutron angular flux. It deciphers
The multivariable function
the neutron population within the boundaries of unit volume in a six dimensional phase
space. The parameter
, → , →
is the scattering cross section function
which quantifies the probability of particles scattering from one position to another
position. The total probability of any interaction is described by
,
Ref 6 .
It is obvious that the Neutron Transport Equation is a balanced equation. The left hand
side entails the losses due to spatial leakage and the collision, and the right hand side
describes the gains from in-scattering and the external particle source Ref 6 .
Several computational techniques have been utilized to numerically solve (approximate)
the Neutron Transport Equation. The discrete ordinates method is the one of interest
here. The transport equation is solved for discretized angles, so that
, becomes
for and the integral is approximated with summation of the quadrature weight.
Finally the Finite Difference Approach is used for representing the discretized spatial
variable.

# 2.2 Derivation of the Discrete Ordinates Solution

In this section, a simplified one dimensional slab version of the Discrete Ordinate
Equation is provided. This simplification consists of the one-speed transport equation,
isotropic source, and isotropic scattering. In their textbook “Computational Methods of
Neutron Transport”, Lewis and Miller [Ref 3] detailed the mathematical proof for higher
dimensions of the equations and they are straightforward, so the proof is not duplicated
here in (section 2.2). Below the simplified equation becomes as follows [Ref 3]:
,
,
,
/
(2)In this equation
cos .
is the direction of the traveling particle with respect to the x-axis and
Once the discrete value
below:
replaces the
variable, the second equation takes the form
∑
/

(3) The discrete values of
are the roots of the Legendre Polynomials and the quadrature
are selected to integrate
weights
over the domain -1 < < 1 [Ref 3].
Figure 1 below is a grid along the x-axis used for spatial discretization. Taking the
middle cell as a unit, one can describe the spatial derivative of the angular flux using
at the edge of the cell [Ref 5].
Figure 1: One-Dimensional Spatial Discretization Scheme
Hence, the spatial discretization of the left hand side of the Neutron Transport Equation
gives the equation below [Ref 5]:
Using the Diamond Difference Approximation, one should arrive at the equation below:
After some simple algebra, then one arrives at Eq. 6 below which is a “sweeping”
relationship describing angular flux propagating from one boundary to another. In
addition, notice that the angular flux is in the second term on the right hand side.
Consequently, a Power Iteration scheme is often used, in which a best guess is
assumed for . Sequentially, Q is computed, a sweep is performed, and Q is
recalculated. This process is repeated till is converged [Ref 3] [Ref 5].∑
The Diamond Difference Approach is second order accurate and it is very easy to
implement; however, there is drawback within the diamond difference. It approximates
angular flux with negative values in certain scenarios [Ref 5].
Equation 6 can also be described as a matrix. For the case of iteration counter, from 1
through 6, the matrix below is presented in Eq. 7:
(7)
The acceleration techniques mentioned earlier rely upon the scattering component by
moving the term from the right hand side to the left hand side of Eq. 7. This will allow
for the matrix construction, assuming
,
,
,
and
,
,
. One can reformat the matrix in Eq. 7 such that the size
of the constructed matrix is fixed and does not rely on iteration of the right hand side.
This matrix is constructed below in Equation 8:(8)

# 3 Discrete Ordinates Approximation Results

## 3.1 Example of the 1-D Power Iteration
In this effort, the 1-D Discrete Ordinates Approximation was implemented in MATLAB.
The standard Power Iteration scheme with transport sweep produced the results found
in Figure 2. This graph represents a 1-Dim slab of a 10 cm width and a uniform
composition with a cross-section of:
1.0 and
0.5 . The source is
uniformly distributed throughout the slab and it is isotropic. The boundary conditions
are vacuum. In addition, this graph represents S 2 through S 32 approximation with
spatial mesh intervals of 2000. The convergence criteria is 1x 10 -6 .
Figure 2: The Discrete Ordinates S2 through S32 in a 1-D slab

## 3.2 Implementation and Comparison of the MethodsThe Power Iteration method using forward and backward sweep is very straightforward,
easy to implement, and computer memory efficient. Equation 7 can be solved iteratively
by assuming the best initial value for Q at the left boundary condition and positive
for
is due to
direction ordinates. In this left to right sweep the value of ,
the vacuum boundary condition. An analogous condition applies for the negative
direction ordinates.
The Power Iteration method has a high computational cost in highly diffusive scenarios
when the ratio
is a relatively large value. The net result is a large number of
iterations occurs before convergence is achieved. This increase in iteration is a
posteriori observation. Assuming the initial scattering source is zero, the right hand side
of Eq. 6 is just the external source. After the first complete iteration, where the
algorithm has swept from left to right and then from right to left, all particles which have
collided at least once are included in the sweep. For scenarios with high scattering,
particles collide many times. It takes many iterations to include all of them in the Power
Iteration calculation.
In addition, Gaussian Elimination was implemented in this effort utilizing MATLAB’s
“backslash” command. GMRES and BiCG-STAB functions were invoked from the
MATLAB library to implement a Krylov Space Method and the Bi-Conjugate Gradient
Stabilized Method. The convergence criteria is set to be the tolerance of 1x10 -4 for this
comparison.
The impact of mesh count increase from a small to a large number of spatial mesh size
is investigated. Figure 3 below represents the CPU time responses of these four
methods. It is the computational expense which is plotted as a function of mesh size.
The total time for each result includes the matrix construction, the ILU preconditioning,
and the MATLAB library function’s execution time.Figure 3: Computational Expense Plotted as a Function of Mesh Size
For the 4 Methods
As Figure 3 shows, the Power Iteration method is significantly slower than the three
other methods. This makes sense since the size of the constructed matrix does not
change with iteration. The Krylov Sub-Space Solver, Gaussian Elimination, and the Bi-
Conjugate Gradient stabilized methods have all accelerated the Discrete Ordinates
Method. At the mesh size of 2000, the Power Iteration takes four seconds while the
three other methods take a little more than three seconds.

# 4. Further Acceleration (Parallelizing)

Traditionally, different types of methods have been used to accelerate the Power
Iteration technique. The basis for the coarse mesh rebalance and the synthetic
acceleration methods have been studied for a long time [Ref 6]. This effort looked at
the impact of different algorithms beyond just power iteration and implemented these
other algorithms to further measure their implicit acceleration. However, there are
additional ways to push the boundaries of acceleration and they are dependent on the
immergence of new hardware technologies. In 2007, NVIDIA introduced a variety of
enhanced GPU (Graphical Processing Units) hardware capable of launching up to 1500
threads per processing unit concurrently. This technology was first introduced to
manipulate large matrices for the development of faster video games; however, the
scientific community has since caught on and is increasingly using this hardware [Ref
10]. The Gaussian Elimination method was implemented in “Cuda C” and executed on
the Euler Cluster within UW Madison’s computer mainframe to measure the possibilityof using this technology for further acceleration of the solution of the Discrete Ordinates
Equation. Although there were a handful of studies done already, no Gaussian
Elimination studies were identified. This effort calculated the impact of NVIDIA
hardware in a new way for the purpose of acceleration on the Discrete Ordinates
Equation solution.
Figure 4: GPU Time Measurement of Gaussian Elimination
In Different Mesh Sizes
Figure 4 demonstrates the GPU time computation expense as a function of mesh size.
In the case of a mesh size of 1000, computational expense is measured to be 380
milliseconds, which is an additional acceleration by a factor of 4.

# 5. Conclusion

This effort has numerically approximated the solution to the Discrete Ordinates Method
with four different algorithms. The Power Iteration approach was improved upon by the
Krylov Sub-Space (GMRES), Gaussian Elimination, and Bi-Conjugate Gradient
Stabilized methods. The Gaussian Elimination method had the most promising
outcome on acceleration for the purpose of this study. It eludes that the MATLAB
platform was already optimized for the elimination library function. Moreover, parallel
computation was introduced utilizing the Cuda/NVIDIA platform. The resulting
developed code was then executed on UW Madison’s Euler Cluster to push the
boundary of the Discrete Ordinates Method’s acceleration. These are promising results
for the Scientific Community, specifically in the field of Nuclear Engineering, since the
future applications of such a platform are significant and could be a game changer in
the calculation and design of Nuclear Power Plants.

# 6.References:

[1] B.W. Patton and J.P. Holloway. Application of Preconditioned GMRES to the
Numerical Solution of the Neutron Transport Equation. Annals of Nuclear Energy,
Volume 29, Issue 2, January, 2002, pp.109–136.

[2] F.D. Swesty. The Solution of the Time-Dependent SN Equations on Parallel
Architectures. Workshop Notes from ‘Computational Science and Engineering’ Lecture,
State University of New York at Stony Brook, www.searchgate.net, January, 2006.

[3] E.E. Lewis and W.F. Miller Jr. Computational Methods of Neutron Transport.
American Nuclear Society, Lagrange Park, IL, 1993.

[4] Jeffrey Willert, H. Park, and D.A. Knoll. A Comparison of Acceleration Methods for
Solving the Neutron Transport K-Eigenvalue Problem. Journal of Computational
Physics, Volume 274, 1 October 2014, pp. 681-694.

[5] Weston M. Stacey. Nuclear Reactor Physics, Ed. 2. Wiley-VCH Verlag GmbH & Co.
KGaA, Weinheim, 2007, pp. 354-359.

[6] E.E. Lewis and W.F. Miller Jr. Computational Methods of Neutron Transport.
American Nuclear Society. Lagrange Park, IL, 1993, Chapter 3.

[7] Y. Saad and H. A. Van Der Vorst. Iterative Solution of Linear Systems in the 20 th
Century, Journal of Computational and Applied Mathematics, Volume 123, 2000,
pp. 1–33.

[8] Y. Saad. Krylov Subspace Methods for Solving Large Un-Symmetric Linear
Systems, Mathematics of Computation, Volume 37, 1981, pp. 105–126.

[9] Y. Saad and M. H. Schultz. GMRES: A Generalized Minimal Residual Algorithm
For Solving Non-Symmetric Linear Systems, SIAM Journal on Scientific and Statistical
Computing, Volume 7, 1986, pp. 856–869.

[10] http://docs.nvidia.com.

# 7. Copy of the report in PDF.

[NE705_Final_Project_Faramarz_Arad.pdf](https://github.com/aradf/DeepLearning/files/10471453/NE705_Final_Project_Faramarz_Arad.pdf)
