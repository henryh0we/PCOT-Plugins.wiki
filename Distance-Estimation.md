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



