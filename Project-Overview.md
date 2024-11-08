# Overview

# Target Build System
The project will run on a Jetson Nano and thus must use Yocto as the build system.

# Hardware Platform


Hardware used for the project:
- Jetson Nano - 1
- C270 Camera - 1 (for initial testing?)

# Open Source Projects Used

# Previously Discussed Content
- threads from assignments
- Linked list of threads and/or circular buffer for storing and tracking frames
- Yocto related content from assignments

# New Content
- OpenCV
  - Canny image transform
- Machine learning 
  - Histogram of Gradient (HOG)

# Shared Material
The main portion of the project will come from another course: ECEN 5763 (Embedded Computer Vision or ECV), specifically the final project. 

The final project taken from ECV is already a fully functional project that can detect traffic lanes and stop signs. However, it is not very efficient. The video used to test the application was recorded at an assumed 30 frames per second. On the other hand, the application could only process an average of 9 frames per second. This can be attributed to the application's method of processing each frame which needs to be refined or implement an entirely new method to improve the efficiency.

# Source Code Organization

# Group Overview

# Team project members:

# Schedule Page