Welcome to the Plate-Detection wiki!


The project aims to locate a license plate in real-world car images. Focused **on daylight, night and with open car headlights** on three different images in this project. Three different algorithms have been developed for three different images. The problem was approached as finding the rectangle within the image.
The general algorithm is as follows. Different algorithms for daylight, night and car image with headlights on will be explained at the end of this section.
A grub-cut algorithm was applied to the image to define a certain portion of the image as the foreground and the remaining background. Although the grub-cut algorithm is not very suitable for adaptive results, it is useful for this project. Then the image was converted grayscale and applied the median filter for removing noises. Canny edge detection algorithm was used.
**Canny edge detection algorithm** can be broken down to 5 different steps: 
1. Applying Gaussian filter to smoothing the image for remove the distortion
2. Finding the intensity gradients of the image
3. Applying non-maximum suppression to eliminating spurious response to edge detection
4. Applying double thresholding to determine potential edges
5. Tracking edge by hysteresis: Finalize the detection of edges by suppressing all the other edges that are weak and not connected to strong edges.

Then, I implemented the function in the **OpenCV library**, which is used to find contours. To find the rectangle, I used another function in the OpenCV library that works with the **Douglas Peucker algorithm**.
Finally, the license plate was detected and cropped.

**At Daylight**


First, the image was resized and converted to grayscale. Noises were removed by applying the median filter. Then, the above-mentioned steps were performed. 

![at Daylight](https://github.com/mervedadas/Plate-Detection/blob/master/wiki/atDaylight.jpg)

**At Night**


First the image was resized and convert gray scale. Then, special kernel was determined to give an average filter. 
After that, the mean filter was applied for blurring and dilation for joining broken parts of a plate. Then, the above-mentioned steps were performed. 

![at Night](https://github.com/mervedadas/Plate-Detection/blob/master/wiki/atNight.jpg)


**With highlight**


The image was resized and converted grayscale. Then, the above-mentioned steps were performed. 

![with Highlight](https://github.com/mervedadas/Plate-Detection/blob/master/wiki/withHighlight.jpg)



