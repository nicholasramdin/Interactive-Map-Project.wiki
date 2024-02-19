**General guidelines and overview for programming and development:**

Creating a large installation project with an Interactive Map display and a virtual overlay using OpenCV
Setup:


**Interactive Map Display:**

Create or obtain a map image: Can use a satellite image or any map image that fits project. Ensure that the map image is in a format compatible with OpenCV, such as JPEG or PNG.

Load the map image using OpenCV:

python
Copy code
import cv2

map_image = cv2.imread('path/to/map_image.jpg')
Display the map image:
python
Copy code
cv2.imshow('Interactive Map', map_image)
cv2.waitKey(0)
cv2.destroyAllWindows()
User Interaction:

**Use OpenCV to capture user interactions. This could involve techniques like:**

Detecting mouse clicks or touch events on the map.
Tracking user movements using a camera.
Implement event handling functions to capture and process user interactions.

**Data Analysis and Retention:**

Implement logic to analyze user interactions. For example, we might track the locations where users click on the map or the paths they draw.

Store the interaction data. This could be done in a data structure, a database, or a file, depending on the scale and requirements of your project.

**Itemizing Data:**

Organize the interaction data into meaningful items. For example, if users are marking locations on the map, create items that represent these markings.
Virtual Overlay:

Create a virtual overlay image or graphics that can be overlaid onto the map image.

Overlay the virtual graphics onto the map image using OpenCV functions like cv2.addWeighted().

**Conveying Information:**

Use OpenCV to display the final map with user interactions and the virtual overlay.

If need to convey information in real-time, update the display accordingly.

**Testing and Refinement:**

Test project with different user interactions and scenarios to ensure it works as expected.

Refine code and logic based on testing results.

Documentation and Deployment:

Document code thoroughly, including comments and a README file.

Deploy project on the desired hardware, considering factors like performance, display, and user accessibility.



_________________________________________________________________________________________________________________________________________________________




**To extract the differences between user interactions with the map in OpenCV, we can use image processing techniques to compare frames and detect changes.**

**This is a simplified example using frame differencing and contours to identify regions of interest (ROIs). For this example, we'll assume that the map is static, and the user's interactions create dynamic changes:**

import cv2
import numpy as np

# Initialize OpenCV window
cv2.namedWindow('Interactive Map')

# Load the initial map image
map_image = cv2.imread('path/to/map_image.jpg')
gray_map = cv2.cvtColor(map_image, cv2.COLOR_BGR2GRAY)

# Create a blank image to store the user interactions
user_interactions = np.zeros_like(gray_map)

while True:
    # Capture the current frame
    current_frame = cv2.imread('path/to/current_frame.jpg')
    gray_frame = cv2.cvtColor(current_frame, cv2.COLOR_BGR2GRAY)

    # Calculate the absolute difference between the map and current frame
    frame_diff = cv2.absdiff(gray_map, gray_frame)

    # Threshold the difference to create a binary mask
    _, threshold_diff = cv2.threshold(frame_diff, 30, 255, cv2.THRESH_BINARY)

    # Find contours in the thresholded difference
    contours, _ = cv2.findContours(threshold_diff, cv2.RETR_EXTERNAL, cv2.CHAIN_APPROX_SIMPLE)

    # Process each contour
    for contour in contours:
        # Ignore small contours (noise)
        if cv2.contourArea(contour) > 100:
            # Draw a rectangle around the detected interaction
            x, y, w, h = cv2.boundingRect(contour)
            cv2.rectangle(user_interactions, (x, y), (x + w, y + h), 255, -1)

            # Add tags for relevancy (you can customize this part)
            cv2.putText(user_interactions, 'Tag: Relevant', (x, y - 10), cv2.FONT_HERSHEY_SIMPLEX, 0.5, 255, 2)

    # Display the map with user interactions
    cv2.imshow('Interactive Map', cv2.addWeighted(map_image, 0.8, cv2.cvtColor(user_interactions, cv2.COLOR_GRAY2BGR), 0.2, 0))

    # Break the loop if 'Esc' key is pressed
    if cv2.waitKey(30) == 27:
        break

# Save the final user interaction data
cv2.imwrite('user_interactions.jpg', user_interactions)

# Release resources
cv2.destroyAllWindows()

_________________________________________________________________________________________________________________________________________________________



**Began to work in simplistic stages/modularity:**

**1. Capture the Initial State (Blank Wall):**
Use OpenCV to capture the initial state of the wall without any changes.
Save the captured image for later reference.

**2. Periodic Analysis:**

Implement a loop that runs at regular intervals (e.g., every 5 seconds).
Within each iteration, capture the current state of the wall.
**3. Image Comparison:**

Compare the current state image with the initial state image to detect changes.
You can use techniques such as image differencing or histogram comparison.
**4. Thresholding and Masking:**

Apply thresholding to identify regions with significant changes.
Create a mask to highlight the changed areas.
**5. Contour Detection:**

Find contours in the masked image to identify the shapes of the changes.
Use contour properties to filter out small or irrelevant changes.
**6. Store Relevant Changes:**

Save or store the regions of interest that correspond to relevant changes.
Add tags or metadata to describe the nature of the change (e.g., "paper attached").

**7. Repeat:**
Continue this process in the loop for the desired analysis period.


pseudo code/skeleton :

import cv2
import time

# Function to capture and process the current state
def capture_and_process():
    # Capture the current state
    current_state = capture_image()

    # Compare with the initial state
    changes = compare_images(initial_state, current_state)

    # Process changes and store relevant information
    process_changes(changes)

# Function to capture an image
def capture_image():
    # Use OpenCV to capture an image from the camera
    # ...

    # Preprocess the image if needed
    # ...

    return preprocessed_image

# Function to compare two images
def compare_images(image1, image2):
    # Implement image comparison logic (e.g., image differencing, histogram comparison)
    # ...

    # Return the regions with changes
    return changes

# Function to process changes and store relevant information
def process_changes(changes):
    # Apply thresholding and masking
    # ...

    # Find contours
    contours, _ = cv2.findContours(masked_changes, cv2.RETR_EXTERNAL, cv2.CHAIN_APPROX_SIMPLE)

    # Iterate over contours and store relevant changes
    for contour in contours:
        # Filter contours based on area or other criteria
        # ...

        # Store the relevant changes (e.g., save as an image with tags)
        save_change(contour)

# Function to save relevant changes
def save_change(contour):
    # Extract the region of interest from the image using the contour
    # ...

    # Save or store the relevant change
    # ...

# Main loop
while True:
    # Capture and process the current state
    capture_and_process()

    # Wait for the next iteration
    time.sleep(5)  # Adjust the time interval as needed

_________________________________________________________________________________________________________________________________________________________



Simplifying it further/breaking it down:

We have two images of a wall, one image is of the blank wall, the other is the wall with a piece of paper on it

Program so that OpenCV will load both these images, extract the difference between the two and save the difference as a separate image.

In theory, the difference should be the piece of paper so the goal is to extract the piece of paper and save that as a third separate image.


Developed script (work in progress):

import cv2
import numpy as np

# Load the images
blank_wall = cv2.imread(r'C:\Users\nicho\OneDrive\Desktop\InteractiveMapProject\blank_wall.jpg')
wall_with_paper = cv2.imread(r'C:\Users\nicho\OneDrive\Desktop\InteractiveMapProject\wall_with_paper.jpg')

# Resize the images
resized_blank_wall = cv2.resize(blank_wall, (400, 300))
resized_wall_with_paper = cv2.resize(wall_with_paper, (400, 300))

# Convert the images to grayscale
gray_blank_wall = cv2.cvtColor(resized_blank_wall, cv2.COLOR_BGR2GRAY)
gray_wall_with_paper = cv2.cvtColor(resized_wall_with_paper, cv2.COLOR_BGR2GRAY)

# Compute the absolute difference between the two images
difference = cv2.absdiff(gray_blank_wall, gray_wall_with_paper)

# Apply thresholding to highlight the differences
_, thresholded_difference = cv2.threshold(difference, 30, 255, cv2.THRESH_BINARY)

# Find contours in the thresholded difference image
contours, _ = cv2.findContours(thresholded_difference, cv2.RETR_EXTERNAL, cv2.CHAIN_APPROX_SIMPLE)

# Iterate over contours and extract the regions with differences
for contour in contours:
    x, y, w, h = cv2.boundingRect(contour)

    # Extract the region of interest (ROI) from the wall with paper
    paper_roi = resized_wall_with_paper[y:y+h, x:x+w]

    # Save the extracted paper as a separate image
    cv2.imwrite(r'C:\Users\nicho\OneDrive\Desktop\InteractiveMapProject\extracted_paper.jpg', paper_roi)

# Display the images for visualization (optional)
cv2.imshow('Resized Blank Wall', resized_blank_wall)
cv2.imshow('Resized Wall with Paper', resized_wall_with_paper)
cv2.imshow('Difference Image', difference)
cv2.imshow('Extracted Paper', paper_roi)
cv2.waitKey(0)
cv2.destroyAllWindows()



![wip2_18](https://github.com/nicholasramdin/Interactive-Map-Project/assets/31458944/63224a7a-0447-413e-83ce-4ed8c210c1f9)
