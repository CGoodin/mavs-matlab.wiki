To run the GUI, from you mavs-matlab directory open the "LaunchMavs.m" script and run from the MATLAB development environment. You will be given a choice to run a simple driving example or run the GUI.

![image info](./images/mavs_popup.png)

If you select driving example, a simulation window will pop up. With the window highlighted (on top), use the W-A-S-D keys to drive the vehicle.

If you select the MAVS GUI, a GUI window will open up that enables you to load the scene, mission, vehicle, and sensors of your choice.

![image info](./images/mavs_gui_blank.png)


To load the scene, click on the "Load Scene" button.

![image info](./images/Slide1.PNG)

Choose the "cube_scene.json" example. The scene may take a moment to load. While it loads, the button will display a "Loading" message. Once the scene is loaded, you can click the "View Scene" button to open a window that allows you to view the scene. A camera window will open. Move through the scene with the W-A-S-D keys, Page Up and Page Down, and the arrow keys.

To set the extent of the mission coordinates, you must define the start position and orientation of the vehilce, and the goal point for the mission. The lower-left and uppper right corner of the mission area of interest (AOI) are defined in local East-North-Up coordinates (ENU) in meters. The "Start Pose" is the x-y position of the vehicle in ENU meters and the heading is radians North of East. Clicking the "View Mission" button will show a top-down view of the scene with the start point as a yellow dot and the goal point as a green dot. 

You can close the view window and adjust the start and stop locations and scene extents, then view the adjusted mission by cliking the "View Mission" button again. 


Load a vehicle by clicking the "Load Vehicle" button and selecting the desired vehicle from the MAVS-RP3D vehicle database. 

Click the "Add Sensor" button to add a lidar to the vehicle. This will open a popup window like the one shown below.

![image info](./images/sensor_popup.png)

Select the sensor type and model from the dropdown. The offset fields specify the x-y-z (longitudinal, lateral, and vertical) offset of the sensor from the vehicle center of gravity. The relative orientation fields are with respect to the vector looking out the front of the vehicle. Once you are finished adding the sensor, click the "Add" button. You can add as many sensors as you want. The list of added sensors will be displayed in the GUI.


To save the simulation to an mp4 video for playback, first click the "Save Video" checkbbox. Next, click the "Set Output File" button to select the name and save location of the video. DO NOT add an extension to the file name, just the file name itself.


Once everything is configured, click the "Run Simulation" button. The button will turn red and say "Running Simulation..." as shown below. It may take a few moments for the simulation popup window to appear as the simulation loads. The simulation window will eventually open as it appears below.

![image info](./images/Slide10.PNG)

The bottom frame shows the point cloud, color coded by height. The top left frame shows the vehicle in the selected scene. The top right frame shows the output of the MATLAB path planning and perception algorithms used in the demonstration. When the simulation finishes, the simulation popup window will close and your playback video (if you elected to save one) will be automatically created in the directory you selected.