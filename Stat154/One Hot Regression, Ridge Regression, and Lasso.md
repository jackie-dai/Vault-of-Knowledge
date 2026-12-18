
## One Hot Regression

Problem: linear regression can only fit linear patterns, but many IRL situations need to be interv
aled.

One hot regression divides into intervals and fits to each interval.

The design matrix X has a column for each coefficient/interval.
For example for measuring the number of customers in a store morning, day, and night.

The design matrix would look like
$$
X=
	\begin{bmatrix} 1 & 0 & 0 \\ 0 & 1 & 0 \\ 
	0 & 0 & 1
	\end{bmatrix}
$$
We typically use $X^TX$ to sum up the observations for each group.

$X^Ty$ is the sum of the outcomes for each entry

Now, apply the OLS normal equations
$$
X^TX\hat{\beta}=X^Ty
$$

To estimate the OLS coefficient $\beta$, divide the sum of the outcomes by the number of observations for each group
$$
\hat{\beta}= \frac{S_k}{N_k}
$$

## Regularization
When fitting linear regression onto data, it may overfit, focusing too much on outliers or noisy data. Regularization punishes high coefficients and lessens their impact on the result. Aims to shrink variance **at the expense of bias**.

### L1 Regularization Lasso

$$
penalty=\lambda \sum_{j=1}|\beta_{j}|
$$
### L2 Regularization Ridge

$$
penalty=\lambda \sum_{j=1}\beta_{j}^2
$$