# General remarks

A "frame" is defined as a pair of images including any derived parameters. Single analyses consist of one single frame (one image pair + results); a time-resolved analysis consists of multiple frames (several image pairs + results). A "session" is defined as a collection of single or multiple frames including any derived parameters and all the settings of the GUI. Sessions can be saved and reloaded in PIVlab.  
The **coordinate system** is defined as follows: The standard coordinate system of image data has its origin at the top left. PIVlab uses this coodinate system too. Velocities in the horizontal direction (x) are called 'u' and velocities in the vertical direction (y) are called 'v'. Positive u is top-to-bottom, and positive v is left-to-right. **This coordinate system can be adjusted / modified after calibration** (see below).  
When creating masks, manually rejecting vectors, selecting areas/ poly-lines etc., the left mouse button performs the desired task, whereas the right mouse button ends this task. The GUI is menu-based; selecting a menu item will change the panel that is displayed on the right hand side. When doing PIV analyses, the work flow should start at the left side of the menu, and continue to the right side.  
PIVlab uses "tool tips" everywhere. When you would like to see more information on a setting or a parameter, simply hover your mouse over the feature. A tool tip will appear and give you more detailed information.

# Tutorial - Analyzing a series of images

This tutorial will show you how to process a series of image pairs. Some of the possibilities of PIVlab will be demonstrated.

## Import images

First, load some images by selecting _File_ -> _New session_. Click _Load images_ in the panel that appears on the left side of the screen. 

![](https://github.com/user-attachments/assets/ceaa6167-ec2e-4ca3-b9e5-029690a7faf8)

Select the images _PIVlab\_Karman\_01.bmp_ till _PIVlab\_Karman\_04.bmp_ that you can find in the PIVlab/Examples folder. Set the sequencing style to _'time resolved'_ and click _Add_, then _Import_. 

![](https://github.com/user-attachments/assets/fdeefd0e-025d-4e5b-ad80-2f57f95e23f9)