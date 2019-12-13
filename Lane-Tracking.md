### Reading Input Frames
To get each image frames from an input video I used ffmpeg, similar to Project 5. I processed each frame as follows. 
### Masking to Find Region of Interest
Since the camera on the RC car is moving through a horizontal place, each frame will have the same region of interest. To only focus on this region, we created a mask, which was applied by bitwise-anding to Canny-edge detected version of the frame.
***
<img src="https://raw.githubusercontent.com/kazuki-shin/av-perception/master/mask.png" alt="mask" width="250"/>
&
<img src="https://raw.githubusercontent.com/kazuki-shin/av-perception/master/canny.png" alt="canny" width="250"/>
=
<img src="https://raw.githubusercontent.com/kazuki-shin/av-perception/master/masked.png" alt="masked" width="250"/>
<h3>OpenCV's Line Detector</h3>
Next, we used OpenCV's line segment detector to detect all lines in this filtered down image. Specifically, <code>cv2.createLineSegmentDetector()</code> and <code>lsd.detect()</code>. We initially used the <code>lsd.drawSegments()</code> function from OpenCV to display the lines on the image, however we opted to create our own line drawing function in order to change the line width. 
<img src="https://raw.githubusercontent.com/kazuki-shin/av-perception/master/small_lines.png" alt="small" width="600"/>
<h3>Filtering to Relevant Lines</h3>
As can be seen from the image above, there are way too many lines detected that are not a part of the lane, even with the mask. To filter this down, we decided to only exclude lines less than a certain thresholded length, as well as lines whose angles are close to horizontal or vertical. 
<img src="https://raw.githubusercontent.com/kazuki-shin/av-perception/master/big_lines.png" alt="big_lines" width="250"/>