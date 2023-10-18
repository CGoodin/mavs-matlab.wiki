This page outlines how to install the MAVS-MATLAB simulator. MAVS-MATLAB gives a limited API to the core MAVS library. Note that a full MAVS installation (featuring the C++ API) can be requested [here](https://www.cavs.msstate.edu/capabilities/mavs_request.php).

# Prerequisites
* Python 3.9 
* MATLAB R2022b
  * The "Robotics and Autonomous Systems" toolbox is required to run the GUI, but not the interface in general.

# Getting the MAVS-MATLAB Repo
From a terminal, run 
```bash
$git clone git@gitlab.com:cgoodin/mavs-matlab.git
```

This will create a folder called "mavs-matlab" with all the necessary files for running MAVS-MATLAB.

# Setting the path to the data folder
The first time you run the MAVS-MATLAB interface, you may get a popup message about and invalid file path and asking you to set the path to the MAVS data folder. In this case, if your mavs-matlab is cloned in "C:\" for example, then you would hit "OK" and select the file path "C:\mavs-matlab\mavs\data". You will only have to do this step the first time you run the program after the initial installation.