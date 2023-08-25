# Installing

In order to run MAVS-MATLAB, the MAVS software must first be installed on your system. See info below.

## Prerequisites
* Python 3.9 
* MATLAB R2022b, including the "Robotics and Autonomous Systems" toolbox
* MSU Autonomous Vehicle Simulator (see below)

## Getting the MAVS-MATLAB Repo
From a terminal, run 
```bash
$git clone git@gitlab.com:cgoodin/mavs-matlab.git
```

This will create a folder called "mavs-matlab" with all the necessary files for building and running the library.

## Building MAVS
The MAVS-MATLAB repo requires MAVS to be built and installed on your machine first. Follow the instructions here:

https://mavs-documentation.readthedocs.io/en/latest/MavsBuildInstructions/

Use Visual Studio to build the mavs-matlab DLL in Windows 64 mode - Note: POSITION INDEPENDENT CODE MUST BE OFF

## Building MAVS-MATLAB
1. Open MATLAB from your mavs-matlab directory
2. Run "build_mavs_interface_lib.m" to construct the matlab interface
3. Add the orignal and MATLAB DLLs to the path by running set_mavs_interface_paths.m
4. Test the interface by running scripts/test_mavs_interface.m