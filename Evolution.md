## <B>History </B>

The Expectation Maximization algorithm was discovered and employed independently by several different researchers until Dempster [1] brought their ideas together, proved convergence and coined the term “Expectation Maximization Algorithm”.

## <B> Gensis of EM Algorithm</B>

In the domain of signal processing, a very common task is to estimate the parameters of the probability distribution function. One of the most frequently occurred estimation problem is the estimation of the mean of a signal in noise. There may also be data dropouts or clustering is such a way that he number of underlying data points is unknown or truncated [2]. The Expectation maximization algorithm is the solution to these kinds of problems because it produces maximum likelihood estimates of the parameters when a many-to-one mapping exists from an underlying distribution to the distribution that governs the observation. The expectation maximization algorithm describes an iterative method that maximizes an expected value at each iteration [6]. The previous state-of-the-art-works of traditional algorithms and applications have used sequence analysis and model-based clustering for data points. one of the loopholes of previous algorithms is discussed below:

<B>Problem Statement:</B> Assume that we observe data X, from a probability distribution which can be defined as follows:
\theta

> ### P(X|θ)=∫P(X|Z,θ)P(Z|θ)dZ=LF[P(X|Z,θ)|θ]                                          ............(1)

> ### e<sup>2</sup><sub>tot</sub> = &#8721;<sup><sup>n</sup></sup><sub><sub>i=1<>/sub></sub>(e<sup>2</sup>2</sup><sub>i</sub>)

In the above equation (1) θ is a parameter of interest, and Z is unobserved or hidden variable. The integral symbol represents the summation symbol where Z is a discrete variable and the multiple integration symbol when Z is a continuous multidimensional variable.
A way to estimate θ is by maximizing the log-likelihood function where the likelihood represents the probability distribution of the observed data X, given θ. The solution of the optimization problem can be formalized as given below:

> ### θ<sup>*</sup>=argmaxL(θ)=argmax log P(X|θ)                                      .............(2)     

The concern with this approach is that the summation that appears in the formula of the log-likelihood

> ### logP(X|θ)=log(∫P(X|Z,θ)P(Z|θ)dZ)                                                .............(3)

is very difficult to evaluate in general.  This difficulty gave birth to EM algorithm. To overcome the above-mentioned problem, the expectation maximization algorithm is given in [Algorithm](https://github.com/annumaheshwari/The-Expectation_Maximization_Algorithm/wiki/Algorithm). 