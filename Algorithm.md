To understand the EM algorithm let us assume that given statistical model generates a set of observed data denoted by X, a set of unobserved data or missing values denoted by Z and a vector of unknown parameters θ [18] . With the help of available observed data set X and Z missing values, we will try to find out unknown parameters θ using an estimation method, known as Maximum Likelihood Estimation (MLE) function i.e. 

> ### LF(θ;X,Z)=P(X,Z|θ)

The original likelihood LF(θ|X) is referred to as the incomplete-data likelihood function [19]. The maximum likelihood estimate of the unknown parameters is calculated by the bordering likelihood of the observed data:

> ### LF(θ;X)=P(X|θ)=∫P(X,Z|θ)dZ                                   ..................(4)                          

Finding a maximum or minimum likelihood solution requires taking the derivatives of the likelihood function with respect to all the unknown values, the parameters and simultaneously solving the resulting equations. This is generally impossible in statistical models with missing variables. Instead, the result is typically a set of interlocking equations in which the solution to the parameters requires the values of the missing variables and vice versa, but substituting one set of equations into the other produces an unsolvable equation. 

![Flowchart of Expectation Maximization Algorithm](https://github.com/annumaheshwari/The-Expectation_Maximization_Algorithm/blob/master/Source/flowchart_EM.PNG)

Figure 1 : A flowchart for EM algorithm[2]

Figure 1 shows an overview of Expectation Maximization (EM) algorithm. After initialization, the E-step and M-step are alternates until the parameter estimation has converged (no more change in the estimate) [2]. The EM algorithm repeats an iterative process that is guaranteed to increase the likelihood of the parameter at each iteration, and that converges to a local maximum of the likelihood function. Let θ<sup>0</sup> denote the current value of the parameter θ. The EM update rule θ<sup>0</sup> replaces by  θ<sup>1</sup>, the value of θ that maximizes the following quantity.

> ### Q(θ,θ<sup>0</sup>)=LF[logP(X,Z|θ)|X,θ<sup>0</sup>]=∫logP(X,Z|θ)P(Z|X,θ<sup>0</sup>)dZ       ............(5)

The Expectation maximization algorithm find the MLE (Maximum Likelihood Estimation) by iteratively applying these two steps:
1. <B>Expectation Step(E-step):</B> This step calculates the expected value of the log likelihood function with respect to the conditional distribution of Z given X under the current estimation of parameters θ<sup>(t)</sup>:

     > ###  Q(θ|θ<sup>(t)</sup>)=E<sub>(Z|X,θ<sup>t</sup>)</sub>logLF(θ;X,Z)                           ............(6)

2. <B>Maximization Step(M-Step):</B> This step uses the data from the expectation step. This step finds the parameters that maximize the quantity calculated in E-Step:

     > ### θ<sup>(t+1)</sup>=argmax<sub>θ</sub>Q(θ|θ<sup>t</sup>)                                     ..........(7)        

where “argmax” means “the value that maximizes the function”. The models to which expectation maximization algorithm is applied, use Z as a missing variable having membership within one of the following set of groups:
* The observed data points X may be discrete (countable or finite set) or continuous (uncountable or infinite set). A vector is associated with each of data point.
* The missing values (aka latent variables) Z are discrete, generated from fixed number of values and one latent variable is associated with one observed unit.
* The parameters are continuous, can be of two types: Parameters that are associated with all the data points, and those associated with a specific value of a missing variable.
 