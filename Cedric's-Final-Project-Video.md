# Overview
This page provides an overview of Cedric's contribution to AESD Final Project: Advanced Driver Assistance System

# Video Outline
Demo video link: [DEMO VID](https://drive.google.com/file/d/1H0Qx2nHiKLe3EuSCWGSxtVnpT05GAaaR/view?usp=sharing)

The video demonstrates
 - Annotated video
   - video with the addition of representations of the detected environment
 - Edge detection
   - used for an approximate lane detection
   - red lines depicting where the lanes are detected
 - Stop sign detection
   - red square around the detected stop sign

# Challenges
- adding OpenCV for linux image via yocto
  - while dependencies were automatically checked by yocto, initial bring up would not read camera or video input correctly
  - sending display back to user when using ssh
- getting adas code working
  - some parameters while creating pthreads were causing errors during build time
- getting the Raspberry Pi 3 to render more than 1-2 frames per second (not able to fix)
  - gstreamer could only render the test video at 1-2 FPS
  - bypassing display with OpenCV's save video function did not improve it
- vpshere memory usage exceeded
  - when using higher resolutions
  - had to limit threads when using saving higher resolution video


# Lessons Learned
- Further customizing image for target hardware
- using POSIX timer threads
- how to use various packages for linux image
- further customizing build variables for code through yocto recipes