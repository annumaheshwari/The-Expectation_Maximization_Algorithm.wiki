To understand the EM algorithm let us assume that given statistical model generates a set of observed data denoted by X, a set of unobserved data or missing values denoted by Z and a vector of unknown parameters θ [18] . With the help of available observed data set X and Z missing values, we will try to find out unknown parameters θ using an estimation method, known as Maximum Likelihood Estimation (MLE) function i.e. 

LF(θ;X,Z)=P(X,Z|θ)

The original likelihood LF(θ|X) is referred to as the incomplete-data likelihood function [19]. The maximum likelihood estimate of the unknown parameters is calculated by the bordering likelihood of the observed data:

LF(θ;X)=P(X|θ)=∫▒〖P(X,Z|θ)dZ                                   (4)〗                            

Finding a maximum or minimum likelihood solution requires taking the derivatives of the likelihood function with respect to all the unknown values, the parameters and simultaneously solving the resulting equations. This is generally impossible in statistical models with missing variables. Instead, the result is typically a set of interlocking equations in which the solution to the parameters requires the values of the missing variables and vice versa, but substituting one set of equations into the other produces an unsolvable equation. 

![Flowchart of Expectation Maximization Algorithm](https://github.com/annumaheshwari/The-Expectation_Maximization_Algorithm/blob/master/Source/flowchart_EM.PNG)