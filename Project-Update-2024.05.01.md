Difference Calculation: Calculate the difference between the frames and threshold this to create the binary mask.

Apply Mask: Apply the binary mask to one of the original color frames or the color difference image to retain the color information in the areas of interest.

generate_unique_filename Function: This function generates a unique filename by appending numbers to the base name if the filename already exists in the specified directory. It ensures that no existing files are overwritten.

File Saving: In the process_and_save_frames function, the unique filenames for the difference image and alpha mask are generated before saving them.

**Script:**

<img width="341" alt="0501Updatescript" src="https://github.com/nicholasramdin/Interactive-Map-Project/assets/31458944/1383c4fd-c209-4088-8935-06fdfc072230">


**First the program captures an image of the initial blank surface:**

![workflow2](https://github.com/nicholasramdin/Interactive-Map-Project/assets/31458944/f3c0d503-0f9c-4e9f-8fd2-4e1025367d0a)

Then users can interact and place "pins" on the projected map:

![Workflow6](https://github.com/nicholasramdin/Interactive-Map-Project/assets/31458944/4a10094c-91ec-4641-b92c-f53a2cf9e5b4)


After, the projected map is removed and the program captures the blank surface containing all of the user's "pins":

![Workflow5](https://github.com/nicholasramdin/Interactive-Map-Project/assets/31458944/5a02ab9f-435d-482c-8ed6-053d3bf17564)


Resulting Alpha Mask:

![layer02](https://github.com/nicholasramdin/Interactive-Map-Project/assets/31458944/464852b0-2375-45d2-8f3a-c9011c38a369)


Using QLab, the world map is then projected and the saved alpha mask image is cue'd up and projected as a layer over the projected world map:

<img width="897" alt="QLabTest" src="https://github.com/nicholasramdin/Interactive-Map-Project/assets/31458944/a047b80a-521f-447d-8dc4-5ce84d2788b9">


![QLabOverlay](https://github.com/nicholasramdin/Interactive-Map-Project/assets/31458944/4ea17f8d-f2b4-44a0-94eb-3120d87bce95)

