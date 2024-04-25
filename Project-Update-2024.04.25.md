Uses OpenCV to capture frames from a camera feed, allows the user to manually capture two frames with the press of a key (SPACE), and then computes the difference between these two frames. The program highlights the difference and saves it as a separate image. This program can be useful for tasks like motion detection or change detection in a static scene.

Here’s a step-by-step breakdown of the program:

Initialize Camera: The program starts the camera feed using OpenCV.
Capture Frames: The user can press a key (for instance, the space bar) to capture a frame. Two frames need to be captured.
Compute Difference: After capturing two frames, the program computes the absolute difference between them to identify changes.
Thresholding: Apply a threshold to clearly delineate the significant changes.
Save Image: The difference image, which highlights changes, is saved as a separate file.

<img width="548" alt="Screen Shot 2024-04-25 at 1 21 24 PM" src="https://github.com/nicholasramdin/Interactive-Map-Project/assets/31458944/3352ce5d-0023-471e-8e72-d7f31ce4cb3a">



In prototype testing this was what the program was capturing first, a projected map onto a wall surface.

![cap1](https://github.com/nicholasramdin/Interactive-Map-Project/assets/31458944/fb948546-c3f5-4c6b-af9f-239848228b27)


Then by adding a post-it note onto the projected map surface this was the second capture the program captured.

![cap2](https://github.com/nicholasramdin/Interactive-Map-Project/assets/31458944/d2e08a0b-8733-4321-9b97-3301c6e83581)


The program then computes the absolute difference between these captures and applies thresholding  to clearly delineate the significant changes and saves the image. 

End result difference image

![difference_image](https://github.com/nicholasramdin/Interactive-Map-Project/assets/31458944/c2a80b49-1380-4421-b0a8-aaef0df9a62d)

