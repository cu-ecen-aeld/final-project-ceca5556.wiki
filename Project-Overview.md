# Overview
### Motivation
To further explore computer vision methods and deploy it as an embedded system application through the use of the Yocto build system.

### Goal
Improving upon a pre-existing project that uses OpenCV and machine learning to detect stop signs and traffic lanes within a video or camera input. This will be done by restructuring the method that the application uses to process each frame such that the number of frames processed per second is relatively similar to that of the input's framerate. The project will initially use video input, but could end up using a camera input as it progresses.

An additional optional goal: setup the system to work in a practical setting using a camera input. This would require setting up the system to work within a car and possibly with a monitor to track how well it works

### Block diagram
![5713_block_diagram_rasp](https://github.com/user-attachments/assets/35bbac75-0bcb-43f9-a431-201b9a263e18)


# Target Build System
The project will use the Yocto build system to create an image for the hardware.

# Hardware Platform
The hardware in question is a Raspberry Pi 3.

Hardware used for the project:
- Raspberry Pi 3 - 1
- C270 Camera - 1 (will be used depending on progress)

# Open Source Projects Used
- [OpenCV](https://github.com/opencv/opencv)
  - Using the C++ libraries

- [Stop sign detection](https://github.com/maurehur/Stop-Sign-detection_OpenCV/tree/master)
  - using only the pre-trained model (the XML file) 

# Previously Discussed Content
- threads from assignments
- Linked list of threads and/or circular buffer for storing and tracking frames
- Yocto related content from assignments
- SIGEV_THREAD POSIX timer
  - covered in lectures but not used in any previous assignments

# New Content
- OpenCV
  - Canny image transform
- Machine learning 
  - Histogram of Gradients (HOG) or Haar cascade


# Shared Material
The main portion of the project will come from another course: ECEN 5763 (Embedded Computer Vision or ECV), specifically the final project. 

The final project taken from ECV is already a fully functional project that can detect traffic lanes and stop signs. However, it is not very efficient. The video used to test the application was recorded at an assumed 30 frames per second. On the other hand, the application could only process an average of 9 frames per second. This can be attributed to the application's method of processing each frame which needs to be refined or implement an entirely new method to improve the efficiency.

A challenge set video from ECV named [IMG_2839_MOV_AdobeExpress.mp4](https://o365coloradoedu-my.sharepoint.com/personal/siewerts_colorado_edu/_layouts/15/onedrive.aspx?ga=1&id=%2Fpersonal%2Fsiewerts%5Fcolorado%5Fedu%2FDocuments%2FESEE%2DWeb%2DResources%2FECV%2D5763%2DCU%2FChallenge%2DSet%2DVideo%2FColorado%2DChallenge%2DSet%2FBoulder%5Fvideos%5FSet1) will also be used as the input video.

# Source Code Organization
The Yocto build system will be hosted in the [final-project-ceca5556](https://github.com/cu-ecen-aeld/final-project-ceca5556.git) repository

The application code for the project will be hosted in the [ECEN-5713-ADAS](https://github.com/ceca5556/ECEN-5713-ADAS) repository


# Team project members:
I, Cedric Camacho, will be working on this project alone.

# Schedule Page
The schedule can be found [here](https://github.com/users/ceca5556/projects/2)

# Student Video Demo
Stuent video demo is found [here](https://github.com/cu-ecen-aeld/final-project-ceca5556/wiki/Cedric's-Final-Project-Video)

# Future Work
 - get target hardware to meet definition of done from [#9](https://github.com/users/ceca5556/projects/2/views/1?pane=issue&itemId=87158248&issue=cu-ecen-aeld%7Cfinal-project-ceca5556%7C9) 
 - adjust the region of interest portion of code to more modular (not hard coded for a specific video) to accommodate different videos and cameras. Additionally, adjust code in order to safely test camera functionality in a practical setting (outside, in a car, etc.)