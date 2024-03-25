To identify the boundary of the difference areas between two images and create an alpha map, we can use image differencing techniques and contour detection in OpenCV.  


![histogramAlphaMask](https://github.com/nicholasramdin/Interactive-Map-Project/assets/31458944/369d766f-fd96-4fa0-81eb-ca89d76e88b8)



![histogramAlphaMask2](https://github.com/nicholasramdin/Interactive-Map-Project/assets/31458944/c25c76db-8f15-4512-bd9f-0a06ce49f675)



This script captures frames from the camera at regular intervals, performs histogram equalization on each frame, and then computes the alpha map between consecutive frames. The alpha map indicates the boundary of the difference areas between the frames. Finally, it saves the alpha map as a separate image.


