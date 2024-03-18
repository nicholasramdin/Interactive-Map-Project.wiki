 * -initializes default camera
 * -display frame as Camera Feed
 * -'s' key captures frame and saves frame as .jpg
 * -'q' key breaks loop

webcamtest.py

import cv2

# Initialize VideoCapture with the camera index (usually 0 for default camera)
cap = cv2.VideoCapture(0)

# Check if the camera opened successfully
if not cap.isOpened():
    print("Error: Could not open camera.")
    exit()

# Continuously grab frames from the camera
while True:
    # Capture a frame
    ret, frame = cap.read()

    # Check if the frame was captured successfully
    if not ret:
        print("Error: Could not read frame.")
        break

    # Display the frame
    cv2.imshow('Camera Feed', frame)

    # Save the frame if 's' key is pressed
    key = cv2.waitKey(1)
    if key == ord('s'):
        cv2.imwrite('captured_frame.jpg', frame)
        print("Frame saved as captured_frame.jpg")

    # Break the loop if 'q' key is pressed
    elif key == ord('q'):
        break

# Release the VideoCapture and close any open windows
cap.release()
cv2.destroyAllWindows()

_________________________________________________________________________________________________

captureAtinterval.py

* -A directory named 'captured_frames' is created to store captured frames.
* -The interval_seconds variable determines the time interval between captures.
* -Frames are saved with incremental filenames (captured_frame1.jpg, captured_frame2.jpg, and so on) in the 'captured_frames' directory.
* -Capture Interval here is set to 10 seconds.

import cv2
import os

# Initialize VideoCapture with the camera index (usually 0 for default camera)
cap = cv2.VideoCapture(0)

# Check if the camera opened successfully
if not cap.isOpened():
    print("Error: Could not open camera.")
    exit()

# Create a directory to save captured frames
save_directory = 'captured_frames'
os.makedirs(save_directory, exist_ok=True)

# Set the interval (in seconds) between captures
interval_seconds = 5

# Initialize frame counter
frame_count = 0

# Continuously grab frames from the camera
while True:
    # Capture a frame
    ret, frame = cap.read()

    # Check if the frame was captured successfully
    if not ret:
        print("Error: Could not read frame.")
        break

    # Display the frame
    cv2.imshow('Camera Feed', frame)

    # Save the frame if the interval has passed
    frame_count += 1
    if frame_count % int(cap.get(cv2.CAP_PROP_FPS) * interval_seconds) == 0:
        save_path = os.path.join(save_directory, f'captured_frame{frame_count}.jpg')
        cv2.imwrite(save_path, frame)
        print(f"Frame {frame_count} saved as {save_path}")

    # Break the loop if 'q' key is pressed
    key = cv2.waitKey(1)
    if key == ord('q'):
        break

# Release the VideoCapture and close any open windows
cap.release()
cv2.destroyAllWindows()

______________________________________________________________________________________________



extractdiff.py


* -captures frames at regular intervals
* -computes the absolute difference between consecutive frames
* -thresholds the difference to create a binary image, and saves the binary difference as a separate image.

import cv2
import os

# Initialize VideoCapture with the camera index (usually 0 for default camera)
cap = cv2.VideoCapture(0)

# Check if the camera opened successfully
if not cap.isOpened():
    print("Error: Could not open camera.")
    exit()

# Create a directory to save captured frames and differences
save_directory = 'captured_frames'
os.makedirs(save_directory, exist_ok=True)
diff_directory = 'differences'
os.makedirs(diff_directory, exist_ok=True)

# Set the interval (in seconds) between captures
interval_seconds = 10

# Initialize frame counter
frame_count = 0

# Initialize previous frame
prev_frame = None

# Continuously grab frames from the camera
while True:
    # Capture a frame
    ret, frame = cap.read()

    # Check if the frame was captured successfully
    if not ret:
        print("Error: Could not read frame.")
        break

    # Display the frame
    cv2.imshow('Camera Feed', frame)

    # Save the frame if the interval has passed
    frame_count += 1
    if frame_count % int(cap.get(cv2.CAP_PROP_FPS) * interval_seconds) == 0:
        save_path = os.path.join(save_directory, f'captured_frame{frame_count}.jpg')
        cv2.imwrite(save_path, frame)
        print(f"Frame {frame_count} saved as {save_path}")

        # Compute the absolute difference between frames
        if prev_frame is not None:
            difference = cv2.absdiff(prev_frame, frame)

            # Apply thresholding to create a binary difference image
            _, binary_difference = cv2.threshold(difference, 30, 255, cv2.THRESH_BINARY)

            # Save the binary difference as a separate image
            diff_save_path = os.path.join(diff_directory, f'difference_frame{frame_count}.jpg')
            cv2.imwrite(diff_save_path, binary_difference)
            print(f"Difference extracted and saved as {diff_save_path}")

        # Update the previous frame
        prev_frame = frame.copy()

    # Break the loop if 'q' key is pressed
    key = cv2.waitKey(1)
    if key == ord('q'):
        break

# Release the VideoCapture and close any open windows
cap.release()
cv2.destroyAllWindows()


![Screenshot 2024-03-03 223411](https://github.com/nicholasramdin/Interactive-Map-Project/assets/31458944/8f6f1763-444d-4e9e-9fe2-1f559ef1cc25)

![Screenshot 2024-03-03 223450](https://github.com/nicholasramdin/Interactive-Map-Project/assets/31458944/b130fe75-ac94-44fc-b656-1ee5379c3452)

![Screenshot 2024-03-03 223522](https://github.com/nicholasramdin/Interactive-Map-Project/assets/31458944/bc2ae623-f20c-42af-8c84-212327747078)


___________________________________________________________________________________________________________________________________________________


thresholdfix.py

* -uses adaptive thresholding and morphological operations to enhance the extraction of the actual object and reduce the impact of shadows or lighting variations 

* -need to further adjust parameters and experiment with different techniques to improve the results based on specific environment and conditions.


import cv2
import os

# Initialize VideoCapture with the camera index (usually 0 for default camera)
cap = cv2.VideoCapture(0)

# Check if the camera opened successfully
if not cap.isOpened():
    print("Error: Could not open camera.")
    exit()

# Create a directory to save captured frames and differences
save_directory = 'captured_frames'
os.makedirs(save_directory, exist_ok=True)
diff_directory = 'differences'
os.makedirs(diff_directory, exist_ok=True)

# Set the interval (in seconds) between captures
interval_seconds = 10

# Initialize frame counter
frame_count = 0

# Initialize previous frame
prev_frame = None

# Continuously grab frames from the camera
while True:
    # Capture a frame
    ret, frame = cap.read()

    # Check if the frame was captured successfully
    if not ret:
        print("Error: Could not read frame.")
        break

    # Display the frame
    cv2.imshow('Camera Feed', frame)

    # Save the frame if the interval has passed
    frame_count += 1
    if frame_count % int(cap.get(cv2.CAP_PROP_FPS) * interval_seconds) == 0:
        save_path = os.path.join(save_directory, f'captured_frame{frame_count}.jpg')
        cv2.imwrite(save_path, frame)
        print(f"Frame {frame_count} saved as {save_path}")

        # Compute the absolute difference between frames
        if prev_frame is not None:
            difference = cv2.absdiff(prev_frame, frame)

            # Convert the difference image to grayscale
            gray_difference = cv2.cvtColor(difference, cv2.COLOR_BGR2GRAY)

            # Apply adaptive thresholding to create a binary difference image
            binary_difference = cv2.adaptiveThreshold(gray_difference, 255, cv2.ADAPTIVE_THRESH_MEAN_C, cv2.THRESH_BINARY, 11, 2)

            # Perform morphological operations to clean up the binary difference
            kernel = cv2.getStructuringElement(cv2.MORPH_ELLIPSE, (5, 5))
            binary_difference = cv2.morphologyEx(binary_difference, cv2.MORPH_OPEN, kernel)

            # Save the binary difference as a separate image
            diff_save_path = os.path.join(diff_directory, f'difference_frame{frame_count}.jpg')
            cv2.imwrite(diff_save_path, binary_difference)
            print(f"Difference extracted and saved as {diff_save_path}")

        # Update the previous frame
        prev_frame = frame.copy()

    # Break the loop if 'q' key is pressed
    key = cv2.waitKey(1)
    if key == ord('q'):
        break

# Release the VideoCapture and close any open windows
cap.release()
cv2.destroyAllWindows()



![Screenshot 2024-03-04 103928](https://github.com/nicholasramdin/Interactive-Map-Project/assets/31458944/480b3859-0e9d-4846-b660-110747bd69ff)



![Screenshot 2024-03-04 103949](https://github.com/nicholasramdin/Interactive-Map-Project/assets/31458944/e1362a67-ea80-4ca2-adcb-ccc997c29778)




![Screenshot 2024-03-04 104019](https://github.com/nicholasramdin/Interactive-Map-Project/assets/31458944/277af555-61bc-4fb7-89f6-e04d8193ed55)
