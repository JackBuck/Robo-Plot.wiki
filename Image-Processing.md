### Camera photos  
[Photos of test path using pi camera](https://drive.google.com/drive/folders/0B1bLptTMLGBZNEF2aGpPUWNZQzg?usp=sharing)

### Useful Links #
#### General Image Processing #
https://www.raspberrypi.org/blog/an-image-processing-robot-for-robocup-junior/

#### Focussing the camera close up
http://raspi.tv/2013/adapt-your-raspberry-pi-camera-for-close-up-use

#### Tutorials #
https://github.com/OpenLabTools/OpenLabTools/wiki/Using-the-Raspberry-Pi-camera-module-with-SimpleCV


#### Links which look interesting but not fully read yet.  
http://stackoverflow.com/questions/4837124/stroke-width-transform-swt-implementation-java-c  
http://nzee-wifi.blogspot.co.uk/2013/01/line-following-robot-using-camera-basic.html  
http://www.seattlerobotics.org/encoder/200011/LineDetect2.htm  
http://raspberrypi.stackexchange.com/questions/22040/take-images-in-a-short-time-using-the-raspberry-pi-camera-module  
http://raspberrypi.stackexchange.com/questions/24232/picamera-taking-pictures-fast-and-processing-them  
https://www.raspberrypi.org/forums/viewtopic.php?f=43&t=50075  
**http://www.pyimagesearch.com/2015/12/28/increasing-raspberry-pi-fps-with-python-and-opencv/**  

http://www.roborealm.com/tutorial/line_following/slide010.php


Useful links for HH  
http://stackoverflow.com/questions/20130227/matplotlib-connect-scatterplot-points-with-line-python
http://stackoverflow.com/questions/19766757/replacing-numpy-elements-if-condition-is-met
https://www.researchgate.net/publication/263985989_APPROXIMATION_OF_POLYGONAL_CURVES_WITH_MINIMUM_NUMBER_OF_LINE_SEGMENTS_OR_MINIMUM_ERROR  
[Drawing Lines Python](http://stackoverflow.com/questions/13053443/drawing-a-line-on-an-image-with-pil)   
[Select part of image](http://stackoverflow.com/questions/6496394/how-can-i-select-a-part-of-a-image-using-python)  
[Draw rectangle around area of interest](http://www.nafisahmad.com/2014/10/how-to-draw-rectangle-with-more-then.html)
[Draw Rectangle 2](http://stackoverflow.com/questions/37435369/matplotlib-how-to-draw-a-rectangle-on-image)  
[Draw a circle on an image](http://stackoverflow.com/questions/2980366/python-draw-a-circle-with-pil)  
[Combine images into 1 file](http://stackoverflow.com/questions/30227466/combine-several-images-horizontally-with-python)  




Number recognition links  
http://hanzratech.in/2015/02/24/handwritten-digit-recognition-using-opencv-sklearn-and-python.html   
https://saxenarajat99.wordpress.com/2014/10/04/optical-character-recognition-in-python/  
https://github.com/haywood/Handwriting-Recognition-System  
http://softwarerecs.stackexchange.com/questions/27834/accurate-open-source-ocr-for-handwritten-numbers  
https://www.learnopencv.com/blob-detection-using-opencv-python-c/

### Number recognition ###
IDEA:
1.
Create a path whereby if a photo is taken at each point the entire a4 sheet is covered.  
Create a blank mask over the a4 sheet. This is so we can blank out numbers already found.  
Move around these points taking photos.  

* [First apply the mask to the photo](http://stackoverflow.com/questions/10469235/apply-mask-to-color-image) to cover any artifacts already analysed.
* [Detect Artifacts](http://docs.opencv.org/3.2.0/d4/d73/tutorial_py_contours_begin.html)  
(also see colour detection code)
* [Use bounding boxes](http://docs.opencv.org/3.1.0/da/d0c/tutorial_bounding_rects_circles.html)
* [Group artifacts that are sufficiently close (assume they are part of the same number)](http://answers.opencv.org/question/27897/creating-regions-of-interest-roi-by-clustering-fragmented-contours/)  
* Combine bounding boxes of grouped artifacts.
* Check whether the artifacts lie entirely within the photo (i.e. the bounding box does not touch the edges of the photo.    


 * If inside 
    * Take the image within the bounding box and apply a white border. 
    * [Give this image to the the OCR.](http://www.manejandodatos.es/2014/11/ocr-python-easy/) [using a number only feature](http://softwarerecs.stackexchange.com/questions/27834/accurate-open-source-ocr-for-handwritten-numbers)   
_**Max a function to do this would be useful! Try it for just numbers first then see it will recognise a full stop for a point! Below are some mock images to try - I will get camera images asap.**_  
[NumberRecognition1](https://drive.google.com/open?id=0B1bLptTMLGBZWTFaLVV0cXZ1MVU)  
[NumberRecognition1DOT](https://drive.google.com/open?id=0B1bLptTMLGBZbC1lUnVCV0JWd1k)  
[NumberRecognition34](https://drive.google.com/open?id=0B1bLptTMLGBZVVhuYU15WVM0bzA)  
[NumberRecognition34DOT](https://drive.google.com/open?id=0B1bLptTMLGBZelRqRjBzdkdIVE0)  
    * Store resulting number and centre position in a sortable container 
    * Add bounding box to mask 

 * If outside it is an 'overlapping' artifact - store artifact centre.  

* Once all the artifacts have been examined for each 'overlapping' artifact:
 * Move to the centre of the artifact
 * Take photo and apply mask
 * Examine photo for central artifact(s) - Process artifact as above (group, combine bounding boxes, analyse, add to container)

* Move to the next position in original list.


* Sort list of positions based on the number identified. (Do we want to check for gaps or just accept it may not be perfect?)
* Offset positions for pen.
* Create curve from points.
* Follow curve.




