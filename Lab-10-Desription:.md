Reception Inception layer:

The LeNet5 architecture was fundamental, in particular the insight that image features are distributed across the entire image, and convolutions with learnable parameters are an effective way to extract similar features at multiple location with few parameters. At the time there was no GPU to help training, and even CPUs were slow. Therefore being able to save parameters and computation was a key advantage. This is in contrast to using each pixel as a separate input of a large multi-layer neural network. LeNet5 explained that those should not be used in the first layer, because images are highly spatially correlated, and using individual pixel of the image as separate input features would not take advantage of these correlations.

Data Set: The data set that I have taken is of:
1. Piano
2. Guitar
3. Flute

Which I have given as test and validation sets to the Reception layer which generated the graphs which are in Output Screen shots of the the corresponding folders of the programs

Convolution Neural Networks:

 Image classification is the task of taking an input image and outputting a class (a cat, dog, etc) or a probability of classes that best describes the image.When a computer sees an image (takes an image as input), it will see an array of pixel values. Depending on the resolution and size of the image, it will see a 32 x 32 x 3 array of numbers (The 3 refers to RGB values). Just to drive home the point, let's say we have a color image in JPG form and its size is 480 x 480. The representative array will be 480 x 480 x 3. Each of these numbers is given a value from 0 to 255 which describes the pixel intensity at that point.

Data Set:

1. Piano
2. Guitar
3. Flute which are also the input labels that are given outputlabels.txt and a graph output graph.pb is generated

The validation output of retrain is given as input to the Convolutional Neural network program
The output screenshots are in the corresponding folder of CNN program