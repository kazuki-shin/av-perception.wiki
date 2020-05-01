# Welcome to the wiki page for autonomous_vehicle_perception!
* Vision RC build and ROS Architecture (Kazuki)
* Video Stitching (Kshitij)
* Image Processing and Enhancement (Aneesh and Rishav)
* Lane Tracking (Rishav)
* Stop Sign Detection (Aneesh)
* Traffic Light Detection (Aneesh)
* Human Detection (Kazuki and Kshitij)

# Project Pipeline
# 1. Building the RC
<h3>Vision RC build and ROS Architecture</h3>
<img src="https://github.com/kazuki-shin/av-perception/blob/master/images/rc.png?raw=true" alt="big_lines" width="600"/>
<br>
This project was very exciting because we were able to showcase the many computer visions techniques we learned from lecture and projects with a physical product, the vision RC. The main build on the vision RC car consists of the RC body, arduino for the motor controls, 3 logitech cameras for recording video, and Jetson TX1 for edge based computing and image processing. By using ROS we were able to create our own custom ROS package and communicate with the RC in real time. The camera and motor nodes published data to the master node which we then called a subscriber to read that information. Then that ROS bag information is processed with the many vision techniques described throughout the rest of the wiki. Finally, based off the newly calculated values, we publish new commands for the motor controller such as accelerate, break, and steer. Through the use of publishing and subscribing to particular ROS topics, we were able to control the RC seamlessly.

# 2. Video Stitching

## Approach
We stitch images with cameras at angles 45 degrees to the left and right of the centre camera. We do this so that we can detect stop signs and humans outside the field of view of the cybertruck To stitch two overlapping video frames together, we map one image plane to the other. We identify key points in both images, match between them to find point correspondences, and compute a projective transformation, called a homography that maps from one set of points to the other. Once we recover the homography, we project all frames onto the same coordinate space, and stitch them together to generate the video output. We detect lanes using the center camera for better stability and then we use the stitched images to detect humans and stop signs in side cameras

## Improvements using hyper-parameters
Computing the homography for every time step leads to instability in the stitched images and the relative location of the points w.r.t to the cameras center. This causes the object and lane detection algorithms to malfunction. But on careful observation it can be seen that the cameras relative angles with respect to each other do not change, therefore the homography should not change across time. Therefore the final algorithm tests different hyper-parameters for the first frame and uses the same homographies to stitch the images for the rest of the episode. This leads to not only significant improvement in stability but in compute time also. The different hyper-parameters that were tested were number of matched points, the RANSAC threshold, the threshold for finding the best matched point and number of iterations. The algorithm was also tested to use only scaled versions of the red channel of the image, so that matching can be based on the lanes of the track.

## Difficulties
We experimented with multiple configurations of cameras to get the optimal overlap while taking advantages of three cameras. We also experimented with RANSAC threshold to improve the image stitching.
<br>
<br> RC 3 camera frame stitching video: https://youtu.be/Q6waUAMwE_o
<img src="https://github.com/kazuki-shin/av-perception/blob/master/images/stitch.png?raw=true" alt="small" width="600"/>

# 3. Image Processing and Enhancement
<h3>Contrast Enhancement</h3>
Contrasting an image was implemented with the goal of generating more defined edges within the image. Image contrast would help the RC better decipher objects thus increasing the overall detection accuracy. Increasing contrast de-noises the overall image, creating more defined edges.
<h4> Original Image </h4>
<img src="https://github.com/kazuki-shin/av-perception/blob/master/images/original_Image.png?raw=true" alt="small" width="600"/> 
<h4> Contrasted Image </h4>
<img src="https://github.com/kazuki-shin/av-perception/blob/master/images/contrasted_Image.png?raw=true" alt="small" width="600"/> 

# 4. Lane Tracking
Final lane tracking video: <a> https://youtu.be/aBdBwSj_L_E </a>
### Reading Input Frames
To get each image frames from an input video I used ffmpeg, similar to Project 5. I processed each frame as follows. 
### Masking to Find Region of Interest
Since the camera on the RC car is moving through a horizontal place, each frame will have the same region of interest. To only focus on this region, we created a mask, which was applied by bitwise-anding to Canny-edge detected version of the frame.
***
<img src="https://raw.githubusercontent.com/kazuki-shin/av-perception/master/images/mask.png" alt="mask" width="250"/>
&
<img src="https://raw.githubusercontent.com/kazuki-shin/av-perception/master/images/canny.png" alt="canny" width="250"/>
=
<img src="https://raw.githubusercontent.com/kazuki-shin/av-perception/master/images/masked.png" alt="masked" width="250"/>
<h3>OpenCV's Line Detector</h3>
Next, we used OpenCV's line segment detector to detect all lines in this filtered down image. Specifically, <code>cv2.createLineSegmentDetector()</code> and <code>lsd.detect()</code>. We initially used the <code>lsd.drawSegments()</code> function from OpenCV to display the lines on the image, however we opted to create our own line drawing function in order to change the line width. \
<img src="https://raw.githubusercontent.com/kazuki-shin/av-perception/master/images/small_lines.png" alt="small" width="600"/>
<h3>Filtering to Relevant Lines</h3>
As can be seen from the image above, there are way too many lines detected that are not a part of the lane, even with the mask. To filter this down, we decided to only exclude lines less than a certain thresholded length, as well as lines whose angles are close to horizontal or vertical. \
<img src="https://raw.githubusercontent.com/kazuki-shin/av-perception/master/images/big_lines.png" alt="big_lines" width="600"/>

# 5. Stop Sign Detection

In order to detect stop signs, our goal was to detecting octagonal shapes within the image. To do this we used Open CV's <code>cv2.threshold()</code> to get a threshold in which we could detect contours within our given image. If the pixel was greater than the default threshold value of 0, the pixels were set with values up to 255.  Using the threshold, we used <code>cv2.findContours()</code> to find sets of continuous points above the threshold in which the colors or intensities matched. This function returns all the identifiable objects in the image. We then looped through every object and used the <code>cv2.approxPolyDP()</code> to approximate the number of sides in the object. If that was equal to 8, we knew that it was an octagon, and we assumed that to be the stop sign. We then took the center of the object that was recognized as a polygon and drew a rectangle around it for use to verify that the object selected was actually a stop sign. This functionality has many great applications because the RC can use the detector to stop. The size of the detected stop sign is also very important because this gives insight into the distance of the RC from the stop sign. When it approaches the stop sign, the RC stops for 2 seconds. \
<img src="https://github.com/kazuki-shin/av-perception/blob/master/images/stop.png?raw=true" alt="big_lines" width="600"/>

# 6. Traffic Light Detection
In order to detect traffic lights, we used both shape detection and color detection. We initially tried to just use shape detection using <code>cv2.HoughCircles()</code> to try and recognize the circles for the red, green, and yellow lights. After running our program on an image with no background noise at all this worked very well. Unfortunately, with background noise, the function was detecting several circles across the image and so it failed to detect just the traffic lights specifically. That is why we decided to add another element to our analysis, namely color detection. We used HSV to first create masks for the colors red, yellow and green. After deciding on the range of HSV values we wanted to consider for each color, we used <code> cv2.inRange() </code> to create the mask with values in this range. We then passed in the three masks into <code>cv2.HoughCircles()</code> to detect the red, green and yellow circles in the image. We then parsed the objects returned to us from <code>cv2.HoughCircles()</code> to evaluate which of them most aligned with the traffic lights. This analysis was done by looking at the center (x,y) coordinate returned to use from HoughCircles and evaluating coordinates within a radius of 5. If the majority of those points were also the same color as the center (x,y) coordinate we deemed that to be a traffic light. In order to confirm our results we circled the object using <code>cv2.circle()</code> and labeled it with the color our functions recognized using <code>cv2.putText()</code>. Traffic light detection has some great applications for the RC because it when green is detected, the RC will go. For yellow it will start to slow down and for red it will stop. \
<img src="https://github.com/kazuki-shin/av-perception/blob/master/images/finalCircleDetection.png?raw=true" alt="big_lines" width="600"/>

# 7. Human Detection
<h3>Pretrained Network: Yolo v3 Darknet</h3>
A huge component of vision for autonomous vehicles is the ability to detect pedestrians who are walking across the street. Since the human body is hard to detect using the basic techniques we know from OpenCV, we took the approach of using YOLO, a state-of-the-art real-time object detection model.<br>

YOLOv3 is extremely fast and accurate. It applies a single neural network to the full image. This network divides the image into regions and predicts bounding boxes and probabilities for each region. These bounding boxes are weighted by the predicted probabilities.

The darknet model has several advantages over classifier-based systems. It looks at the whole image at test time so its predictions are informed by global context in the image. It also makes predictions with a single network evaluation unlike systems like R-CNN which require thousands for a single image. This makes it extremely fast, more than 1000x faster than R-CNN and 100x faster than Fast R-CNN.  
<br> Video of human detection: https://youtu.be/znmFBI7egOg 
<br> Credits to pjreddie for darknet model: https://pjreddie.com/darknet/yolo/
<img src="https://github.com/kazuki-shin/av-perception/blob/master/images/human.jpg?raw=true" alt="big_lines" width="600"/>



