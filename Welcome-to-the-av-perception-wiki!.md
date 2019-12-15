# Project Pipeline
* ROS architecture
* Video Stitching
* Image Processing and Enhancement
* Lane Tracking
* Traffic Light Detection
* Human Detection

# Project Proposal
# 1. ROS architecture
# 2. Video Stitching (Kshitij)

## Overview
We stitch images with cameras at angles 45 degrees to the left and right of the centre camera. We do this so that we can detect stop signs and humans outside the field of view of the cybertruck To stitch two overlapping video frames together, we map one image plane to the other. We identify key points in both images, match between them to find point correspondences, and compute a projective transformation, called a homography that maps from one set of points to the other. Once we recover the homography, we project all frames onto the same coordinate space, and stitch them together to generate the video output. We detect lanes using the center camera for better stability and then we use the stitched images to detect humans and stop signs in side cameras

## Difficulties
We experimented with multiple configurations of cameras to get the optimal overlap while taking advantages of three cameras. We also experimented with RANSAC threshold to improve the image stitching.

# 3. Image Processing and Enhancement
# 4. Lane Tracking
# 5. Traffic Light Detection
# 6. Human Detection
