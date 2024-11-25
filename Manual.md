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

The images are loaded in PIVlab. The image list on the panel on the left side displays the images that you selected. The letters _'A'_ & _'B'_ denote the first and the second image of one image pair (= one "frame"). In the lower left corner, you will find a slider to navigate through all frames, and a button (_Toggle A/B_) to toggle between the individual images within one frame.

![](https://github.com/user-attachments/assets/ac241e40-5809-4739-bba0-39f5ff4fa611)

## **Zooming, setting a region of interest and a mask**

In the menu, continue to _Image settings -> Define region of interest (ROI)_. When you do not set a ROI, then the whole image will be analyzed (which is fine most of the time). If you would like to select a region of interest, you would click _Select ROI_, and then left click and drag to draw a rectangle. You could also enter coordinates by hand.

![](https://github.com/user-attachments/assets/90825a50-c32f-4050-9025-83c9f27fb807)

Additionally, you should apply a mask to exclude areas in the image from the analysis. Navigate to _Image settings -> Define masks to exclude regions from analysis_ in the menu. The mask should be applied to exclude the dark object (a cylindrical rod) from the analyses. First, you should zoom into this black circle a bit, so it is easier to draw a mask. Click the magnifier icon to enable zooming mode, then drag a zooming rectangle around the rod:

![](https://github.com/user-attachments/assets/b155e4e9-edec-4a30-8036-77097537a754)

The image will be magnified. You need to click this button again to disable zooming mode. If you want to reset any zoom or pan, click this button again, then right click in the image and select "Reset Zoom/Pan" from the pop-up menu. But, as we want to draw a mask now, keep the image zoomed.  
Image masking has quite a number of options that you should explore yourself. There is a basic mode and an expert mode. The expert mode allows to draw masks automatically, the basic mode is for drawing shapes manually. You can import masks that you generated somewhere else, save masks and load masks from other PIVlab sessions.

We want to use the basic mode and draw a circle over the dark rod: Click _circle_, and then click + drag with the mouse to generate a circle. You can scale and move the circle to get a perfect matching mask.

![](https://github.com/user-attachments/assets/b39584b5-0623-4672-a56d-424564444a17)

Additionally, we want to mask the shadows on top of the rod. Click the _brighter_ button multiple times to enhance the display brightness a bit to make it easier to see the shadows.

![](https://github.com/user-attachments/assets/7e3906a8-cbaa-4e51-b5b5-34db16ae36e9)

Now, click on _Polygon_ to draw polygons over the shadows. Left click to set points, right click or double click to end the polygon. To cancel drawing a polygon, click ESC. To delete a polygon after it has been drawn, right click on the shape and select _Delete Polygon._

![](https://github.com/user-attachments/assets/f14b5171-f4a9-4204-9715-85b54cb22404)