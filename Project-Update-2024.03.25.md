To identify the boundary of the difference areas between two images and create an alpha map, we can use image differencing techniques and contour detection in OpenCV.  


![histogramAlphaMask](https://github.com/nicholasramdin/Interactive-Map-Project/assets/31458944/369d766f-fd96-4fa0-81eb-ca89d76e88b8)
![histogramAlphaMask2](https://github.com/nicholasramdin/Interactive-Map-Project/assets/31458944/5d978064-4653-40a3-92df-e8a45290690a)


This script captures frames from the camera at regular intervals, performs histogram equalization on each frame, and then computes the alpha map between consecutive frames. The alpha map indicates the boundary of the difference areas between the frames. Finally, it saves the alpha map as a separate image.


![cap1](https://github.com/nicholasramdin/Interactive-Map-Project/assets/31458944/46133c90-c53e-4847-a64c-a086cf48678a)



![equaliz1](https://github.com/nicholasramdin/Interactive-Map-Project/assets/31458944/431b3976-5aa7-4fca-b991-c5ea587e69c2)



![alphaMask1](https://github.com/nicholasramdin/Interactive-Map-Project/assets/31458944/be09fef1-d8c0-4e37-83ef-62a1b2d61a33)

