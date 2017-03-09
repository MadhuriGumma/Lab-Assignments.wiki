Implementation of linear regression using Python and TensorFlow:

Linear regression:

Linear regression allows to plot independent variables(X) and dependent variables(Y) in a linear model.The goal is prediction, or forecasting, or error reduction, linear regression can be used to fit a predictive model to an observed data set of y and X values. 

Linear regression models are often fitted using the least squares approach, but they may also be fitted in other ways, such as by minimizing the "lack of fit" in some other norm or by minimizing a version of the least squares loss function as in ridge regression
In the code I have used 

Input:Input is a set of independent variables that are called with numphy as:
trainSalt_x = np.array(list(data["salt"][:rnd_indices]))
trainSalt_y = np.array(list(data["quality"][:rnd_indices]))

and
Test data as below:
testSalt_x = np.array(list(data["salt"][rnd_indices:]))
testSalt_y = np.array(list(data["salt"][rnd_indices:]))

Output is a plot that:
output is a plot depicting the X and Y variables in linear regression