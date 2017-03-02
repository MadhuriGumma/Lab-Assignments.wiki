Image Classification/Object Detection Problem:

1. Image classification and Feature detection follows a process called Fuzzy classification where the features are extracted from a video with the help of images and are classified into classes called "Ocean" and "JellyFish" using SIFT or SURF and the generated feature file "Ocean.txt" files are sent to object detection program to get the confusion matrix and accuracy value
Input: Set of images and a Video to get features
Output from feature detection: A set of feature values

Input to Object detection program:  A set of feature values
Output: Confusion matrix and accuracy
1.0 : (0,100.0);
(1,0.0);
(2,0.0)
(0.0,2.0)
(0.0,0.0)
(0.0,1.0)
Accuracy:0.3333333333333333
Confusion Matrix:
1.0  0.0  0.0  
1.0  0.0  0.0  
1.0  0.0  0.0  

Image Classification and Object detection through spark API in Android:

For this we have taken the existing code of Fuzzy logic that we have used to run on Machine and extracted the IP address of the machine and specified port number 8080 and ran it in the Android mobile "10.99.3.35/8080/get_custom" which allows it to run on the mobile along with gradle build that we added along to make it Android compatable
Input: Set of images that are used to build the model using Random forest
a. Piano
b. Guitar
c. Flute
Output: Image prediction with the help of histogram generated through the trained model

Image classification through Clarifai API:

This Google API is a trained API which when added into the code helps it to classify images with a great accuracy
It almost provides above 90 percent and also specifies all the features or different objects in the image. I have added the API Client ID and Client secret and created a new class called **clarifai class** in the Translate app which contains Login activity. This contains a view called "**PredictImage**" which helps in predicting the image that is given as input and gives output of the accuracy and the first value is the main and dominating object

Input: Image that needs to be tested
Output: Prediction results(Screenshots are specified in the folder called output screenshots)
https://github.com/MadhuriGumma/Lab-![Clarifai API output Screenshot](https://github.com/MadhuriGumma/Lab-Assignments/blob/master/Tutorial6_submission/Output%20Screenshots/Output%20CLarifai%20API/output1.jpeg)