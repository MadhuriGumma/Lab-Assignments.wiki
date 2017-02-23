1. Naive Bayesian Model: In previous tutorials I have used Random forest and Decision tree Models to predict the images but in this I have used Naive Bayesian model
Input: Input contains a set of images of Musical instruments with classes as (folder name is image_classification_lab4)
a. Flute
b. Guitar
c. Piano
d. Saxophone
e. Tabla
f. Trumpet
g. Veena
h. Violin
Output: Confusion matrix and accuracy(Output screen shots are provided in output screen shots folder which is in Lab 5 submission folder)
 |=================== Confusion matrix ==========================
0.0  1.0  0.0  0.0  0.0  0.0  0.0  0.0  
0.0  3.0  0.0  0.0  0.0  0.0  0.0  0.0  
0.0  1.0  0.0  0.0  0.0  0.0  0.0  0.0  
0.0  1.0  0.0  0.0  0.0  0.0  0.0  0.0  
0.0  1.0  0.0  0.0  0.0  0.0  0.0  0.0  
0.0  1.0  0.0  0.0  0.0  0.0  0.0  0.0  
0.0  2.0  0.0  0.0  0.0  0.0  0.0  0.0  
0.0  1.0  0.0  0.0  0.0  0.0  0.0  0.0  
0.2727272727272727

2. Client-Server: For this we create a superstatic port that is 8081 in NPM web client and send a request to the server program we run in intellij which implements Random Forest model to predict images of musical instruments
Input: Input is a set of images of musical instruments
a. Flute
b. Guitar
c. Piano
Output:
Output is classification of test image into one of the sets(Screen shots are in Lab 5 Submission folder under output screen shots)

3. Google Conversation API:
It is a web space where we can test Google home conversational applications and if approved can be uploaded to Google to be used by many users
Input: We have give the intent, action and Response to the Intent that we have created.
There will be a default welcome intent. The intent I have created is Lab 5 assignment which is in "Sample" agent 
I have created an action that would be describing about the Lab 5 tutorial start date and end date. I have created entities like "@sys.name, @sys.date, @sys.time-period" etc. I have provided the response that will describe about the Lab 5 intent. I made sure it is "**web-hookded**" I have integrated it with conversation API and previewed the app I have created as it has to approved by google to be deployed on Google home. we can preview it in Web simulator
The invocation name is: Hi Madhu

Output: Output is the conversation between google home and the user that is me. Output screen shot is provided in folder under Output screen shots under lab 5 submission folder