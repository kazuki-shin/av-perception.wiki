### Reading Input Frames
To get each image frames from an input video I used ffmpeg, similar to Project 5. I processed each frame as follows. 
### Masking to Find Region of Interest
Since the camera on the RC car is moving through a horizontal place, each frame will have the same region of interest. To only focus on this region, we created a mask, which was applied by bitwise-anding to Canny-edge detected version of the frame.
***
<img src="https://raw.githubusercontent.com/kazuki-shin/av-perception/master/mask.png" alt="mask" width="200"/>
&
<img src="https://raw.githubusercontent.com/kazuki-shin/av-perception/master/canny.png" alt="canny" width="200"/>
=<img src="https://raw.githubusercontent.com/kazuki-shin/av-perception/master/masked.png" alt="masked" width="200"/>