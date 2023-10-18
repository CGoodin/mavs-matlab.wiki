The MAVS-MATLAB API is demonstrated in the script "MavsApiExample.m". Using the API allows you to create custom simulations with whichever sensors, vehicles, terrains, and inputs and outputs you want. 

When using the API, it's convenient to first get the path to the data folder for later use:

```matlab
mavs_data_path = clib.mavs_matlab_interface.mavs.matlab.GetMavsDataPath();
```

# Creating and Loading a Scene
To create a scene, first specify the scene to load, then call the MavsScene class with the desired scene as an argument.
```matlab
scene_to_load = mavs_data_path+"\scenes\cube_scene.json"
scene = MavsScene(scene_to_load);
```

# Creating and Loading a Vehicle
To load a vehicle in MAVS, you must specify the vehicle file you want to load, the initial positon of the vehicle, and the initial heading of the vehicle. The position is in local ENU meters and the heading is in radians North of East.
```matlab
veh_to_load = mavs_data_path+"\vehicles\rp3d_vehicles\mrzr4_tires_low_gear.json";
initial_position = [20.0, 0.0];
initial_heading = pi/2.0;
vehicle = MavsVehicle(veh_to_load, initial_position, initial_heading);
```

# Creating Camera and Lidar Sensors
To create a lidar sensor, calll the MavsLidar class with the sensor type as an argument. The available lidar types are **VLP-16**, **OS1**, **OS2**, **HDL-64E**, **HDL-32E**, **RS32**, and **M8**.

```matlab
lidar = MavsLidar('VLP-16');
% set the offset of the sensor from the vehicle CG
% [x,y,z] vector and quaternion [w, x, y, z]
% forward = x, +z=up, right handed system

```
The sensor will be mounted to a vehicle, and you can set its relative position and orientation relative to the vehicle center-of-gravity (CG). This is similar to a transform in ROS. The offset is the x-y-z offset relative to the CG. *X* is the longitudinal direction of the vehicle, out the front window. *Y* is the lateral direction of the vehicle, out the driver's side (left) door. *Z* is the up direction, out the vehicle roof.

The orientation is defined by a normalized quaternion in [w, x, y, z] format.

```matlab
relative_pos = [0.0, 0.0, 2.0];
relative_ori = [1.0, 0.0, 0.0, 0.0];
lidar.SetOffset(relative_pos, relative_ori);
```
To create a camera, create the camera object using the mavs-matlab camera class.
```matlab
camera = MavsCamera();
```

Next, intialize the camera by specifying the number of pixels in the horizontal and vertical directions and the size of the imaging plane in the horizontal and vertical directions, and finally the focal length.

The image plane dimensions and focal length have units of meters.
```matlab
% arguments are: 
% num_horizontal_pixels, num_vertical_pixels, 
% horiz_plane_size (m), vert_plane size (m), focal length (m)
camera.Initialize(480,270,0.006222, 0.0035, 0.0035);
```
Similar to the lidar, you can set the sensor offset relative to the vehicle CG. In this case, the camera will follow behind the vehicle.
```matlab
camera.SetOffset([-10.0, 0.0, 3.0], [1.0, 0.0, 0.0, 0.0]);
```

# Running the Simulation Loop
Start the simulation loop by opening the camera window (which will be used to drive the vehicle), setting the time step, and initializing as frame counter variable.

```matlab
camera.Display();
frame_count = 0; % set the frame count to zero
sim_dt = 0.01; % 100 Hz timestep
```

The simulation loop will remain active while the camera window is open:
```matlab
while(camera.IsOpen())
...
end
```

With the camera window highlighted, (on top), you can drive the vehicle in the simulation using the W-A-S-D keys. Inside the simulation loop, first get the driving commands:
```matlab
[throttle, steering, braking] = camera.GetDrivingCommand();
```
Next, update the vehicle state using the driving commands:
```matlab
vehicle.Update(scene.id, throttle, steering, braking, sim_dt);
```

Finally, update and display the sensors at every 10th simulation step. Since the time step is 100 Hz, this is equivalent to updating the sensors at 10 Hz.
```matlab
if (mod(frame_count,10)==0)
    % Get the current vehicle pose
    [pos, ori] = vehicle.GetPose();
    camera.SetPose(pos,ori); % Set the camera pose
    camera.Update(scene.id); % Update the camera
    camera.Display(); % Display the camera
    lidar.SetPose(pos,ori); % Set the lidar pose
    lidar.Update(scene.id); % Update the lidar
    lidar.Display(); % Display the lidar
end
```

You need to update the frame counter at the bottom of the loop. The complete simulation loop looks like this:
```matlab
while(camera.IsOpen())
    % get the driving commands from the camera window
    [throttle, steering, braking] = camera.GetDrivingCommand();

    % update the vehicle using the driving commands
    vehicle.Update(scene.id, throttle, steering, braking, sim_dt);

    % update the sensors every 10th step (10 Hz)
    if (mod(frame_count,10)==0)
        % Get the current vehicle pose
        [pos, ori] = vehicle.GetPose();
        camera.SetPose(pos,ori); % Set the camera pose
        camera.Update(scene.id); % Update the camera
        camera.Display(); % Display the camera
        lidar.SetPose(pos,ori); % Set the lidar pose
        lidar.Update(scene.id); % Update the lidar
        lidar.Display(); % Display the lidar
    end

    frame_count = frame_count + 1; % update the frame counter
end % simulation loop
```