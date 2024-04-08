### 2024.01.29

Reviewed research and deliverables on scope conceptualization of the project which included Use Case, video mapping libraries, video capturing technology, existing programs and software similar to what we are trying to accomplish as well as what environments and software we can use to build the project. 

### 2024.02.07

Research and begin to program and test in OpenCV using Python the ability to extract images and image differentiation. Reviewed pseudo code deliverables and modified code to continue on with testing.

### 2024.02.19

Thoroughly broke down the general overview for the project's programming and development as well as identified the early stages of modularity that we will be working on in order to achieve the capabilities needed of the program we are building. Began programming and testing using Python in OpenCV with image reading, identification of image differentiation and extraction of differentiation.

Further researched required on how to deal with the threshold difference when the color values are the same.

Theorized that instead of ending with an images that is greyscale end up with an image that is binary (either white or black) / (absolute or binary diff). 

Research on how to de-noise captured frames.

Research connection, calls and functions between OpenCV and external camera captures.

### 2024.02.26

Thoroughly researched and documented connection, calls and functions regarding how OpenCV acquires images from external camera. Programmed script using the cv2.VideoCapture class initializing a VideoCapture object which opens a connection to the camera and continuously grabs frames. 

### 2024.03.04

Discussed the potential application to use a blur effect to remove speckles from extracted image differential frames.
Test with re-alpha of the image difference.
Investigate other methods to de-speckle.

https://stackoverflow.com/questions/30369031/remove-spurious-small-islands-of-noise-in-an-image-python-opencv

Review de-noise OpenCV documentation
Principle of de-noise/de-speckling imagery
Apply alpha mask to second image.

### 2024.03.18

Researched, programmed and tested capturing frames utilizing the histogram equalization technique in order to take the difference between two images while considering low contrast regions. Histogram equalization enhances the contrast of images by redistributing the intensity values of pixels.

### 2024.03.25

Working from the previous iteration of utilizing the histogram equalization technique, the script was updated to help working with the ability to identify the boundary of the difference areas between the two images and created an alpha map using image differencing techniques and contour detection in OpenCV. 

Test working with more contrast. 
Try using different colored paper when testing.
Program and test taking the first image take second image then do diff on boolean (low contrast)
Split into RGB into 3/ take r/g/b and convert to greyscale. 

https://www.analyticsvidhya.com/blog/2021/05/image-processing-using-opencv-with-practical-examples/

### 2024.04.01

Program and test further with identifying the boundary of the difference areas. Theorizing a similar process with the way the alpha map is created.

Possible solution or alternative can be an AI to identify the boundary. Post processing editing done in photoshop can be another alternative. 