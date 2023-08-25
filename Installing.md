In order to run MAVS-MATLAB, the MAVS software must first be installed on your system. See info below.

# Prerequisites
* Python 3.9 
* MATLAB R2022b
  * The "Robotics and Autonomous Systems" toolbox is required to run the GUI, but not the interface in general.
* MSU Autonomous Vehicle Simulator
  * [Request access to MAVS](https://www.cavs.msstate.edu/capabilities/mavs_request.php)

# Building MAVS
The MAVS-MATLAB repo requires MAVS to be built and installed on your machine first. Follow the instructions here:

https://mavs-documentation.readthedocs.io/en/latest/MavsBuildInstructions/

Use Visual Studio to build the mavs-matlab DLL in Windows 64 mode - Note: POSITION INDEPENDENT CODE MUST BE OFF

# Getting the MAVS-MATLAB Repo
From a terminal, run 
```bash
$git clone git@gitlab.com:cgoodin/mavs-matlab.git
```

This will create a folder called "mavs-matlab" with all the necessary files for building and running the library.

# Building MAVS-MATLAB
1. Open MATLAB from your mavs-matlab directory
2. Edit "build_mavs_interface_lib.m" to point to your mavs files installed in the previous step
	i. Edit line 2 to point to your "mavs_matlab_interface.h" file in the "mavs/src" directory.
	ii. Edit line 3 to point to the location of your "mavs_matlab.dll" file in your mavs install directory 
3. Run "build_mavs_interface_lib.m" to construct the matlab interface
4. Add the orignal and MATLAB DLLs to the path by running set_mavs_interface_paths.m
5. Test the interface by running scripts/test_mavs_interface.m