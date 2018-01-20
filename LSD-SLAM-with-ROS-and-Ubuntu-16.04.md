## Pre-requisites
1. [ROS Kinetic](http://wiki.ros.org/kinetic/Installation/Ubuntu)

## Installation
    sudo apt install libsuitesparse-dev libqglviewer-dev-qt4 ros-kinetic-libg2o  
    sudo ln -s /usr/lib/x86_64-linux-gnu/libQGLViewer-qt4.so /usr/lib/x86_64-linux-gnu/libQGLViewer.so  
    
    cd ros_workspace  
    git clone https://github.com/kevin-george/lsd_slam.git src/lsd_slam  
    catkin_make # This will fail
    
    python src/lsd_slam/lsd_slam_viewer/src/lsd_slam_viewer/cfg/LSDSLAMViewerParamsConfig.py 
    cp src/lsd_slam/lsd_slam_viewer/cfg/cpp/lsd_slam_viewer/LSDSLAMViewerParamsConfig.h src/lsd_slam/lsd_slam_viewer/src/lsd_slam_viewer
    python src/lsd_slam/lsd_slam_core/src/lsd_slam_core/cfg/LSDParamsConfig.py
    cp src/lsd_slam/lsd_slam_core/cfg/cpp/lsd_slam_core/LSDParamsConfig.h src/lsd_slam/lsd_slam_core/src/lsd_slam_core/
    python src/lsd_slam/lsd_slam_core/src/lsd_slam_core/cfg/LSDDebugParamsConfig.py
    cp src/lsd_slam/lsd_slam_core/cfg/cpp/lsd_slam_core/LSDDebugParamsConfig.h src/lsd_slam/lsd_slam_core/src/lsd_slam_core/
    
    catkin_make

## Usage
1. **Run a cv_camera node. You will need to clone and build the cv_camera ROS package to use this.**  

    rosrun cv_camera cv_camera_node /cv_camera/image_raw:=/camera/image_raw  
2. **Run the LSD_SLAM node. There is a calibration param file to test with, in the repo. Please make your own to get better results :)** 

    rosrun lsd_slam_core live_slam /image:=/camera/image_raw _calib:=src/lsd_slam/calibration_params
