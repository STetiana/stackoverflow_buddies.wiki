The row target value we aim to predict is either CompTotal or ConvertedCompYearly.

For supervised training (e.g. linear regression/decision tree): 
* if a row’s target is missing, that row cannot be used for supervised training as there is no ground truth.  
* We will drop rows with missing targets from the training set when supervised training methods are used.

For unsupervised training (e.g. clustering/k-means): 
* rows with missing target values can be used because unsupervised methods don't require target labels.
