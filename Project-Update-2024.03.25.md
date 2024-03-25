To identify the boundary of the difference areas between two images and create an alpha map, we can use image differencing techniques and contour detection in OpenCV.  




![histogramAlphaMask](https://github.com/nicholasramdin/Interactive-Map-Project/assets/31458944/c8c3f348-7b53-4971-867f-2d97f0327e70)


This script captures frames from the camera at regular intervals, performs histogram equalization on each frame, and then computes the alpha map between consecutive frames. The alpha map indicates the boundary of the difference areas between the frames. Finally, it saves the alpha map as a separate image.


