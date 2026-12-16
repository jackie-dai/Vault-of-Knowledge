## Loss Functions

L1 Loss - Absolute Loss
$$
L(y, f(x)) = |y-f(x)|
$$
L2 Loss - Squared Loss
$$
L(y, f(x)) = (y-f(x))^2
$$

**Empirical Risk**
L1 and L2 loss are only for one observation. To compute the loss across the dataset, we can average the loss.
$$
\hat{R}=\frac{1}{n} \Sigma_i L(y,f(x))
$$

**True Risk (population risk)**
Estimating the risk on future unseen data.
For squared loss it is 
$$
R=E[(Y-f(X))^2]
$$
**Empirical Risk Minimization (ERM)**
$$
\hat{f}=\underset{f\in F}{argmin}\space \hat{R(f)}
$$
Finding the function class that minimizes the empirical risk