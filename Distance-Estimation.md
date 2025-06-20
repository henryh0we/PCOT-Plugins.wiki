# Distance Estimation Plugins

## Introduction

This set of plugins uses the disparity between the x coordinates of two rectified stereo image pairs to calculate an estimated distance.

## Rectification Plugin

This plugin takes the stereo image pair and known camera data (Camera, Distortion, Rectification and Projection Matricies) and rectifies the image.
<div style="text-align: center;">
<figure>
<img src="https://github.com/user-attachments/assets/b50a3881-583e-4bba-8b09-171ab27ac918" height="300" />
<img src="https://github.com/user-attachments/assets/82ed276e-e930-4f78-80de-2a7fce4ffb7e" height="300" />
</figure>
</div>

Rectification is the process of realigning the pixels between two images so that any pixel in the left image will be on the same line in the right image.

<img src="https://github.com/user-attachments/assets/401525f9-8d6e-4d08-88e8-d3faf65c8d02" height="300" />

This leads to any object within the left image appearing on the same pixel line in the right image.

These rectified images are then passed as the two outputs of the node.

## Selecting Points

Once the images are rectified, you can use the base node "multidot" to select points. 
This allows you to mark desired ROIs (Regions of Interest).
These are the points within the scene that you are interested in estimating the distance to. 
Ensure that each ROI pair has the same "Region name". This is what connects the points across the image.

<img src="https://github.com/user-attachments/assets/a68afa80-0c02-40df-9e20-8f6c3efda339" width="300" /> 
<img src="https://github.com/user-attachments/assets/49ee76fb-db66-4a22-87e4-ab1b139f9010" width="300" />

## Distance Estimation Plugin

Once the points have been added, the images can be attached to the Distance Estimate Plugin.
This compares the x values of ROI pairs, and uses the known baseline between the two cameras, and the focal length of the set up.
These distances are then output as a table, sorted alphabetically by their label name.

<img src="https://github.com/user-attachments/assets/70ed2d2f-b0f4-4bd4-9542-984fd456de23" height="300" />

This table can then be exported as either `.txt`, `.CSV`, or `.html`
<img src="https://github.com/user-attachments/assets/c064d517-300b-4448-9ced-33167963d2a1" width="300" />
<img src="https://github.com/user-attachments/assets/2a2be952-dbd7-4b07-8b7c-189f9ad747d6" width="300" />
<img src="https://github.com/user-attachments/assets/3cdc5fff-f23e-432c-b937-c9f9dc5d5e5d" height="300" />

# Status of the Project and Future Work

This project was carried out as part of the completion of my Undergraduate Degree at Aberystwyth University. 

I am always happy to assist with expanding this set of plugins, if required.

## Current Areas to Expand

* Increase variety of data dumping (add `.json` etc.)
* Rework Selecting of points:
Currently points are selected after rectification. This could be improved upon by allowing the points to be added to the image before rectification, and then the ROIs coordinates can be adjusted to its new position within the rectified image as part of the rectification plugin.
* Currently the plugins only work with data that I have gathered for AUPE. There will need to be some work carried out to allow the program to take camera data from different sources.



