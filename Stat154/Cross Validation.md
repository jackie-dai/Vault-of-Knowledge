
Before we move to cross validation, it is helpful to understand validation error.

## Validation Error
Using the training data, we split into two groups, training data and validation data. 
X = (X_train, y_train), Y=(X_val, y_val)

Now fit the model on X and compute the loss with the validation data. 

## Cross Validation


This is for one fold
![[Pasted image 20261006113426.png]]
Fit on everything except the kth fold, using kth fold as validation set. *here, the sum is iterating over the data points for a single fold. All folds are equal length N/K *


Now we average the error for the rest of the folds
![[Pasted image 20261006113442.png]]

![[Pasted image 20261203151210.png]]
*split the data into k=10 folds, fitting the model on 1-k folds and testing on the leftout fold. Repeated 10 times then averaged*

Typically we use a mix of cross-validation and training-test split
1. Split the dataset into train and test (test will not be used until the very end)
2. cross validation on the train set
3. final evaluation on the test set we split at the beginning

## Subpopulations
If our test set is not representative of the whole population (like irl we often use convenience sampling), then there will be poor performance.

## Tuning ridge regression with CV
Test with multiple values of $\lambda$ and pick the $\lambda$ with the lowest validation MSE

