# Overview
### Motivation
To further explore computer vision methods and deploy it as an embedded system application through the use of the Yocto build system.

### Goal
Improving upon a pre-existing project that uses OpenCV and machine learning to detect stop signs and traffic lanes within a video or camera input. This will be done by restructuring the method that the application uses to process each frame such that the number of frames processed per second is relatively similar to that of the input's framerate. The project will initially use video input, but could end up using a camera input as it progresses.

# Target Build System
The project will run on a Jetson Nano and thus must use Yocto as the build system.

# Hardware Platform
As mentioned above, the project will use a Jetson Nano. The motivation for using this board is due to this project uses code from another course project that has been built and runs on the Jetson environment, thus keeping consistency by using the same development and testing environment.

Hardware used for the project:
- Jetson Nano - 1
- C270 Camera - 1 (will be used depending on progress)

# Open Source Projects Used
- OpenCV 4
  - Using the C++ libraries

# Previously Discussed Content
- threads from assignments
- Linked list of threads and/or circular buffer for storing and tracking frames
- Yocto related content from assignments

# New Content
- OpenCV
  - Canny image transform
- Machine learning 
  - Histogram of Gradients (HOG)

# Shared Material
The main portion of the project will come from another course: ECEN 5763 (Embedded Computer Vision or ECV), specifically the final project. 

The final project taken from ECV is already a fully functional project that can detect traffic lanes and stop signs. However, it is not very efficient. The video used to test the application was recorded at an assumed 30 frames per second. On the other hand, the application could only process an average of 9 frames per second. This can be attributed to the application's method of processing each frame which needs to be refined or implement an entirely new method to improve the efficiency.

# Source Code Organization


# Team project members:
I, Cedric Camacho, will be working on this project alone.

# Schedule Page