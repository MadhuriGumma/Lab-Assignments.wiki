Implementation of linear regression using Python and TensorFlow:

Linear regression:

Linear regression allows to plot independent variables(X) and dependent variables(Y) in a linear model.The goal is prediction, or forecasting, or error reduction, linear regression can be used to fit a predictive model to an observed data set of y and X values. 

Linear regression models are often fitted using the least squares approach, but they may also be fitted in other ways, such as by minimizing the "lack of fit" in some other norm or by minimizing a version of the least squares loss function as in ridge regression
In the code I have used 

Input:Input is a set of independent variables that are called with numphy as:
data = pandas.read_csv("WWWusage.csv", header=0,delimiter=',')//The data is about the internet usage per minute
rnd_indices = 100
traindata_time = np.array(list(data["time"][:rnd_indices]))
traindata2_internetusage = np.array(list(data["WWWusage"][:rnd_indices]))

and
Test data as below:
testdata_time = np.array(list(data["time"][rnd_indices:]))
testdata2_internetusage = np.array(list(data["WWWusage"][rnd_indices:]))


Output is a plot that:
output is a plot depicting the X and Y variables in linear regression which is in the folder Lab7 linear regression also the training and testing cost

-1.61875 0.353716
Optimization Finished!
Training cost= 1545.59 W= 1.87642 b= 19.7733 

Testing cost= 0.0
Absolute square loss difference: 1545.59