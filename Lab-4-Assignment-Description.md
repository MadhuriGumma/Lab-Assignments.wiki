Image Classification:

The project follows the same steps as that of the Design diagram we have drawn in the PS-4

Input set of images --> Training set of data --> Extract Descriptors ----K-Means--> Clustering ---->Desicion Tree generation----> Histogram Creation --->Feature Description ---> Labelling ---> Validation --->Testing data ---> Confusion Matrix generation & Accuracy calculation

1. The above flow is followed by the project. In this instead of Random Forest model which is no. of decision trees generated over no. of iterations, single decision tree is used. 
2. For this, I have used "**DecisionTree**" which contains "**trainClassifier**" function that has different attributes as below:
              val model = DecisionTree.trainClassifier(training, numClasses, categoricalFeaturesInfo
                , impurity, maxDepth, maxBins)
3. To use the above model, I have first created "Clusters" to know which image is nearer to the image description and a Histogram is generated over the trained data set by extracting descriptors through SIFT & SURF

4. The Training data set contains "**Types of Musical Instruments**" like "Flute, Guitar, Piano, Saxophone, Tabla, Trumpet, Veena & Violin" which contains images of the instruments

5. After I got clusters and Key Descriptors I have fed the testing data to the model that contains instruments as part of the image.

6. The result is a confusion matrix as below:
 |=================== Confusion matrix ==========================
0.0  0.0  1.0  0.0  0.0  0.0  0.0  0.0  
0.0  1.0  2.0  0.0  0.0  0.0  0.0  0.0  
0.0  0.0  0.0  1.0  0.0  0.0  0.0  0.0  
0.0  0.0  0.0  1.0  0.0  0.0  0.0  0.0  
0.0  0.0  1.0  0.0  0.0  0.0  0.0  0.0  
0.0  1.0  0.0  0.0  0.0  0.0  0.0  0.0  
0.0  0.0  2.0  0.0  0.0  0.0  0.0  0.0  
1.0  0.0  0.0  0.0  0.0  0.0  0.0  0.0 

The accuracy that I have got is very low due to lack of image clarity which is: 0.18181818181818182

7. The project contains 4 Scala Objects:

a. IPApp_lab4 --> Which contains the main code where collaboration of feature description from Utils and Model is done
b. ClassificationModel_lab4 --> Contains code for Confusion_matrix generation
c. IPSettings_lab4 --> Contains paths for directories and Decision tree
d. ImageClassificationUtils_lab4 --> Contains feature descriptions and extraction and mapping to vectors

8. The descision tree generated has 9 nodes:
{"class":"org.apache.spark.mllib.tree.DecisionTreeModel","version":"1.0","algo":"Classification","numNodes":9}
