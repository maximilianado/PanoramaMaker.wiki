Welcome to the PanoramaMaker wiki!

The code of this program has the beginning in a lecture of the TU Berlin called 'Photogrammetric Computer Vision'. In exercise 2 we have to create a program that gets a number of images and give the possibility to combine these images to one, a panorama image. The program based on C++ and openCV and uses Cmake.

From this code snippet we create a complete program to load images, combine images automatically or not, change the range of colour of the images for a better result, change the size of the resulting image and save it on your system.

What the code snippet gives:
* load images from a given directory (given with the command line by starting the program)
* possibility to choose corresponding points in two different images to combine the images at these points
* background calculation for transforming one image to match the points
* saves the resulting image at the position of the program start

What is to do:
* create an user interface to choose images
* define algorithms to find automatically the corresponding points of two images
* add a possibility to choose the automatic choosing or not at the interface
* define algorithms to change the colour of an image to match the colour range of both images
* create an user interface option for saving the new panorama with specified properties at a directory of there choose