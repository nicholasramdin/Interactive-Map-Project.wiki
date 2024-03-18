
To achieve the desired result of taking the difference between two images while considering low contrast regions, we can utilize the histogram equalization technique. Histogram equalization enhances the contrast of images by redistributing the intensity values of pixels. By applying histogram equalization to both images before computing the difference, we can make the differences more discernible, even in low-contrast regions.

This script performs histogram equalization on each captured frame before saving it. We can then use the equalized frames to compute the difference between them, resulting in a more effective detection of changes, even in low-contrast regions.

![historgramscreenshot](https://github.com/nicholasramdin/Interactive-Map-Project/assets/31458944/b500c175-4c9b-44eb-99ec-02c57e54bc37)


![cap1](https://github.com/nicholasramdin/Interactive-Map-Project/assets/31458944/d3d9187a-cc2d-4ece-88e6-8aacd7aa88c2)


![equalized](https://github.com/nicholasramdin/Interactive-Map-Project/assets/31458944/09351f9b-d11f-405f-bac3-a5082b307aa0)


![equalized diff](https://github.com/nicholasramdin/Interactive-Map-Project/assets/31458944/757a1787-fdb3-4d11-b9b8-507f332a38e8)


