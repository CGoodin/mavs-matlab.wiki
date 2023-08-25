# Running the GUI

1. Open MATLAB from your mavs-matlab directory
2. Add the orignal and MATLAB DLLs to the path by running set_mavs_interface_paths.m
3. From the mavs-matlab/scripts directory, run "MavsApp.m". This will display the GUI.

### Loading a Scene
To load the scene, click on the "Load Scene" button.

![image info](./images/Slide1.PNG)

Choose the "cube_scene.json" example. The scene may take a moment to load. While it loads, the button will display a "Loading" message.

![image info](./images/Slide2.PNG)

When the scene is loaded, the button will display "Loaded" and be greyed out. You can click the "View Scene" button to open a window that allows you to view the scene. A camera window will open. Move through the scene with the W-A-S-D keys, Page Up and Page Down, and the arrow keys.

### Defining the Mission
Set the extent of the mission coordinates, the start position and orientation of the vehilce, and the goal point for the mission. For this example, set the start pose to (-75,-75,0) and the goal point to (75,75). Clicking the "View Mission" button will show a top-down view of the scene with the start point as a yellow dot and the goal point as a green dot. 

You can close the view window and adjust the start and stop locations and scene extents, then view the adjusted mission by cliking the "View Mission" button again. When you are happy with the mission layout, close the view window and click the "Approve Mission" button.

![image info](./images/Slide4.PNG)

### Loading a Vehicle
Load a vehicle by clicking the "Load Vehicle" button and selecting the desired vehicle from the MAVS-RP3D vehicle database. When the vehicle is loaded, the button will turn green and say "Loaded"

### Adding a Lidar Sensor
Click the "Add Sensor" button to add a lidar to the vehicle. This will open a popup window like the one shown below.

![image info](./images/Slide6.PNG)

Select the sensor type and model from the dropdown. The offset fields specify the x-y-z (longitudinal, lateral, and vertical) offset of the sensor from the vehicle center of gravity. The relative orientation fields are with respect to the vector looking out the front of the vehicle. Once you are finished adding the sensor, click the "Add" button.

### Recording a Playback Video
To save the simulation to an mp4 video for playback, first click the "Save Video" checkbbox. Next, click the "Set Output File" button to select the name and save location of the video. DO NOT add an extension to the file name, just the file name itself.

### Running the Simulation
Once everything is configured, click the "Run Simulation" button. The button will turn red and say "Running Simulation..." as shown below. It may take a few moments for the simulation popup window to appear as the simulation loads. The simulation window will eventually open as it appears below.

![image info](./images/Slide10.PNG)

The bottom frame shows the point cloud, color coded by height. The top left frame shows the vehicle in the selected scene. The top right frame shows the output of the MATLAB path planning and perception algorithms used in the demonstration. When the simulation finishes, the simulation popup window will close and your playback video (if you elected to save one) will be automatically created in the directory you selected.