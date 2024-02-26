# - How does OpenCV acquire images from external camera?
# - connnection,calls,functions etc.


# In OpenCV, we can acquire images from an external camera using the cv2.VideoCapture class. The basic steps involve initializing a VideoCapture object, opening a connection to the camera, and continuously grabbing frames. For example:

# ________________________________________________________________________________

# import cv2

# # Initialize VideoCapture with the camera index (usually 0 for default camera)
# cap = cv2.VideoCapture(0)

# # Check if the camera opened successfully
# if not cap.isOpened():
#     print("Error: Could not open camera.")
#     exit()

# # Continuously grab frames from the camera
# while True:
#     # Capture a frame
#     ret, frame = cap.read()

#     # Check if the frame was captured successfully
#     if not ret:
#         print("Error: Could not read frame.")
#         break

#     # Display the frame (optional)
#     cv2.imshow('Camera Feed', frame)

#     # Break the loop if 'q' key is pressed
#     if cv2.waitKey(1) & 0xFF == ord('q'):
#         break

# # Release the VideoCapture and close any open windows
# cap.release()
# cv2.destroyAllWindows()


# __________________________________________________

# cv2.VideoCapture(0) initializes a VideoCapture object, and 0 represents the default camera index. If we have multiple cameras, we can change the index accordingly.
# cap.isOpened() checks if the VideoCapture object was opened successfully.
# cap.read() captures a frame from the camera.
# cv2.imshow('Camera Feed', frame) displays the captured frame (optional).
# The loop continues until the 'q' key is pressed, at which point the script releases the VideoCapture and closes any open windows.