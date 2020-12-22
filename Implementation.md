## On this Page:

* [ROS and Gazebo Environment](https://github.com/AVSurfer123/table-tennis-robot/wiki/Implementation#ros-and-gazebo-environment)
* [Ball Detection](https://github.com/AVSurfer123/table-tennis-robot/wiki/Implementation#ball-detection)
* [Ball Velocity Filtering](https://github.com/AVSurfer123/table-tennis-robot/wiki/Implementation#ball-velocity-filtering)
* [Ball Trajectory Prediction](https://github.com/AVSurfer123/table-tennis-robot/wiki/Implementation#ball-trajectory-prediction)
* [Arm Controller](https://github.com/AVSurfer123/table-tennis-robot/wiki/Implementation#arm-controller)
* [Arm Trajectory Planner](https://github.com/AVSurfer123/table-tennis-robot/wiki/Implementation#arm-trajectory-planner)
* [Ball Spawner](https://github.com/AVSurfer123/table-tennis-robot/wiki/Implementation#ball-spawner)
* [Joy-Con Spawner](https://github.com/AVSurfer123/table-tennis-robot/wiki/Implementation#joy-con-spawner)

After finalizing the design, we began implementation of our code. Some aspects of the project were well-covered by the design, and some parts turned out to behave a little differently than expected during implementation. We will describe each portion of our implementation in detail, in approximately what sequential order they are used in the end-to-end pipeline.

## ROS and Gazebo Environment

We used an Ubuntu 16.04 virtual machine with ROS Kinetic and Gazebo 7. We used a prebuilt 6-DoF KUKA KR5 Gazebo URDF model from [this repo](https://github.com/CesMak/kuka_arm). We got our table tennis table CAD model from [here](https://grabcad.com/library/ping-pong-table-2) and our table tennis paddle CAD model from [here](https://grabcad.com/library/ping-pong-paddle-2). All the robot URDFs are in the `kuka_kr5/kr5_description` package and our Gazebo model and world files can be found in the `kuka_kr5/kuka_kr5_gazebo` package.

![kr5](https://scontent-ort2-2.xx.fbcdn.net/v/t1.15752-0/p480x480/131670404_1624522777744569_5481496589665147940_n.png?_nc_cat=107&ccb=2&_nc_sid=ae9488&_nc_ohc=hi31E4rPgNoAX-O4rpY&_nc_ht=scontent-ort2-2.xx&_nc_tp=30&oh=b20ad0551c66b1efc608c61fd525cb87&oe=6003250D)

## Ball Detection

The first component in our feedback pipeline would be the ball perception. With the rest of the components downstream which depend on the reported position of the ball, it was critical, especially in the early stages of the project, to have the ball detector working accurately so any problems can be better diagnosed. 

The ping-pong ball is a bright orange object, which the group realized could enable us to use something simple and elegant like HSV filtering to detect the ball. During the design phase, the environment was planned in a way to allow for the highest fidelity results, but an unexpected difficulty that we didn't account for was that our orange-colored KUKA KR5 arm may occasionally interfere with software tuned to detect a similarly orange-colored ball. Similar colors on the KUKA KR5 arm were toned down or replaced as to prevent false detections. 

![ball](https://scontent-lax3-1.xx.fbcdn.net/v/t1.15752-9/132038981_397165461388797_8223731812956562198_n.png?_nc_cat=103&ccb=2&_nc_sid=ae9488&_nc_ohc=5QM4utjEkvwAX-ZbNFV&_nc_ht=scontent-lax3-1.xx&oh=4c92df3a7159d070c82a77e39587f5cc&oe=5FDEA571)

> Up close, the ping pong ball is observed to be a few shades of orange.

The input to the ball detector is a set of two images from the top and side cameras. HSV filtering is performed on these images to filter blobs of pixels whose color resembles that of the ping pong ball. The isolated blob's top right and bottom left coordinates are then averaged to determine the approximate center, and the image coordinates are converted into PointStamped rostopic messages using linear interpolation of the camera's image pixels calibrated relative to the camera's pose in the world frame. The tuned HSV range to filter the orange ping pong ball are [0,100,100] - [50,255,255] for the lower bound and upper bound respectively.

The ball detection pipeline is implemented in `ball_detection/src/ball_tracker.py`.

![hsv](https://scontent-lax3-1.xx.fbcdn.net/v/t1.15752-9/131987806_2044764908993826_4117075480468683903_n.png?_nc_cat=104&ccb=2&_nc_sid=ae9488&_nc_ohc=OOzZstCkomYAX_eCrqh&_nc_ht=scontent-lax3-1.xx&oh=fae1d1ea469d7abb2e3acb5d78b691b4&oe=6002DA6C)

> The HSV pipeline with the results highlighted by drawing a code-generated circle around the detected ball.

## Ball Velocity Filtering

Now that we have an estimate of the ball's pose in world coordinates, we need to estimate the ball's velocity during the trajectory. At the same time, we can filter our position estimate by incorporating the dynamics of the ball falling. We tried using 2 different methods to solve this. These filters are implemented in `ball_detection/src/velocity_filter.py`. We also needed to use a custom message to pass information about the ball to our topics, and this definition is at `ball_detection/msg/PosVelTimed.msg`.

### Exponential Moving Average

We first implemented an exponential moving average filter for both the predicted position and predicted velocity. An EMA filter does the following ![](https://latex.codecogs.com/gif.latex?%5Chat%7Bx%7D_%7Bn%7D%20%3D%20%5Calpha%20*f%28%5Chat%7Bx%7D_%7Bn-1%7D%2C%20t%29%20&plus;%20%281-%5Calpha%29*x_%7Bn%7D)
where ![](https://latex.codecogs.com/gif.latex?%5Chat%7Bx%7D) is the estimate of the current value, ![](https://latex.codecogs.com/gif.latex?f) is the dynamics function for our system, ![](https://latex.codecogs.com/gif.latex?x) is our new observation, and ![](https://latex.codecogs.com/gif.latex?%5Calpha) is a mixing constant. We used standard ballistic equations to implement the dynamics of the ball into our equation, so our estimated next position becomes ![](https://latex.codecogs.com/gif.latex?x%20%3D%20x_0%20&plus;%20v_0t%20&plus;%20%5Cfrac%7B1%7D%7B2%7Dat%5E2) and our estimated velocity becomes ![](https://latex.codecogs.com/gif.latex?v%20%3D%20v_0t%20&plus;%20at). The mixing constant is a hyperparameter that determines how much to rely on the previous filtered observation versus how much to rely on the dynamics and we chose [.15, .15, .25] for x,y,z directions respectively. This filter worked really well, mostly due to the pose from the ball detection node being very close estimate of the ground truth pose. An example trajectory is shown below. 

### Kalman Filter

Though our EMA was good, we wanted to try using a Kalman filter as its an industry standard estimation algorithm. It acts very similarly to a EMA filter, except now the mixing constant is dynamically changed as a function of the measure variance of our state variables. Importantly, a Kalman filter assumes that we have a linear state space model, which we do, and that the noise in our sensors are Gaussian white noise, which is a reasonable assumption. We use these equations from a wonderful [EECS 126 note](https://inst.eecs.berkeley.edu/~ee126/fa20/notes/kalman.pdf).

![kalman_equations](https://scontent-ort2-2.xx.fbcdn.net/v/t1.15752-9/131573259_3836731289713071_2783593548670154353_n.png?_nc_cat=109&ccb=2&_nc_sid=ae9488&_nc_ohc=-6LJpwYiIngAX9FiXPP&_nc_oc=AQm9B94DQrqvfBLrkRoqdV8WaiuCRMfq4BQ2LOV7j8HrGESF6y1dcJUuvtbCrr7pzBY&_nc_ht=scontent-ort2-2.xx&oh=0e9ba8650e928a2570c6507f90cd1cf1&oe=6004D539)

We use [position, velocity] as our state vector and find the appropriate dynamics matrices after discretization, which will be the same as the dynamics from the previous section but written in state space form. ![](https://latex.codecogs.com/gif.latex?A%20%3D%20%5Cbegin%7Bbmatrix%7D1%20%26%20%5CDelta%20t%20%5C%5C%200%20%26%201%20%5Cend%7Bbmatrix%7D) ![](https://latex.codecogs.com/gif.latex?B%20%3D%20%5Cbegin%7Bbmatrix%7D%5Cfrac%7B1%7D%7B2%7Da%5CDelta%20t%5E2%20%5C%5C%20a%20%5CDelta%20t%20%5Cend%7Bbmatrix%7D) ![](https://latex.codecogs.com/gif.latex?C%20%3D%20%5Cbegin%7Bbmatrix%7D%201%20%26%200%20%5C%5C%200%20%26%201%20%5Cend%7Bbmatrix%7D). Finally we chose our covariance matrices for the noise in ![](https://latex.codecogs.com/gif.latex?x) and noise in ![](https://latex.codecogs.com/gif.latex?y) to be ![](https://latex.codecogs.com/gif.latex?%5CSigma_v%20%3D%20.04I) and ![](https://latex.codecogs.com/gif.latex?%5CSigma_w%20%3D%20.4I) respectively. However, the Kalman filter doesn't perform any better than the EMA filter, and we think it is due to our original pose estimate (in blue below) already being very close to the ground truth (in teal). 

![trajectory_plot](https://scontent-ort2-2.xx.fbcdn.net/v/t1.15752-9/131673821_1051797742006335_4593793618424769861_n.png?_nc_cat=106&ccb=2&_nc_sid=ae9488&_nc_ohc=fyn0C5E1bewAX9t4Rkg&_nc_ht=scontent-ort2-2.xx&oh=47dfae19860c3fabae5e70d9cfd58ddd&oe=6004585A)

## Ball Trajectory Prediction

The purpose of our trajectory estimation function is to have our software try and estimate where the ping pong ball will meet the xz-plane in front of the robot, like in our original design.

The input of this portion of the software is the estimation of the ball positions and velocities along with time stamps, all from the filtering node above. To predict the trajectory of the ball, we use a simple ballistic model that considered only the gravity and the coefficient of restitution. The spin and the aerodynamics of the ball is not included, as they are difficult to implement in both the simulator and the prediction algorithm. 

The model will simulate the trajectory, and the points are then extrapolated to where it meets the xz-plane. The output is the predicted position on the plane, as well as its velocity and the predicted reaching time stamp. This code is located in `ball_detection/predict.py`.

We used a Jupyter notebook to test all our preliminary methods for the ball tracking pipeline, and also to replay ROS Bag files to generate nice visualizations like below. The notebook is at `experiment_data/ball_path_test.ipynb`.

![pred_traj](https://scontent-lax3-2.xx.fbcdn.net/v/t1.15752-9/132034576_3912483848763960_8633091570370032076_n.png?_nc_cat=106&ccb=2&_nc_sid=ae9488&_nc_ohc=co3IWQtlX70AX_k67Pi&_nc_ht=scontent-lax3-2.xx&oh=f8012deb085278c257053ccaeb68d900&oe=60026C2F)
> Predicted trajectory and end position using filtered results from our vision-based ball detection node.


## Arm Controller

Now that we know where the ball is going to be, we need to move the arm there. We use the standard [`ros_control`](http://wiki.ros.org/ros_control) framework to simulate the hardware interface on the robot. We use the `PositionJointInterface` along with a PID controller with manual gains to be able to set the position of any joint on the robot. However, controlling in joint space is not very useful so we need a way to convert this to Cartesian space. 

To do this, we use the [`MoveIt framework`](http://docs.ros.org/en/kinetic/api/moveit_tutorials/html/index.html) to easily plan in Cartesian space. MoveIt will combine a inverse kinematics(IK) solver with a motion planning algorithm to create trajectories in Cartesian space and then convert the trajectories to joint space, all while obeying scene constraints. We used the MoveIt Setup Assistant to generate the boilerplate MoveIt files for our KR5 robot with the tool frame being our table tennis paddle, and is located in `kuka_kr5/kuka_moveit_config`. We found that the TRAC IK solver is significantly better than the default KDL solver, and in fact necessary to allow for real-time actuation. We also chose the RRTConnect planning algorithm and added the table tennis table as a box constraint so that the paddle would never hit the table during its trajectory. 

Finally, we hooked MoveIt up to `ros_control` by creating a `JointTrajectoryController` which is used in the backend `MoveGroup` to actuate the motors given a planned trajectory. This is done through the [MoveGroupCommander Python API](http://docs.ros.org/en/kinetic/api/moveit_commander/html/classmoveit__commander_1_1move__group_1_1MoveGroupCommander.html), and in `kuka_kr5/planning/src/robot_controller.py`, where we wrote a `move_to_goal` function that brings the table tennis racquet to any feasible world coordinate. One important thing is that in order to increase the trajectory speed due to internal MoveIt limitations, we multiply the velocity of each waypoint by a user demanded motor speed. 

## Arm Trajectory Planner

Finally, we use the `move_to_goal` function to plan a trajectory that goes directly to the estimated ball position given by our trajectory prediction node. We execute the trajectory immediately after a good estimate of the ball state is published and the paddle will then wait at the position where the ball would hit the xz-plane. We next calculate the second arm trajectory, called the hit back trajectory, to actually hit the ball to the other side.

We first calculate the hit back orientation of the paddle using a heuristic based on the predicted ball's position and velocity. The code for this is located in `kuka_kr5/planning/src/paddle_angle_dummy.py`. The hit back trajectory is a simple straight line normal to the outward direction of the paddle, with distance and velocity also tuned from the predicted state of the ball. A major challenge we faced is to hit the ball back at the correct timing and make solid contact with the racquet. To properly do this, we utilize the trajectory duration that is produced by the MoveIt planner for the hit back trajectory. We ensure that the hit back trajectory finishes its execution 0.1 seconds after the predicted hit time, and this allows the racquet to have solid contact with the ball throughout the trajectory, and hitting the ball back in over 80% of the scenarios. The final controls pipeline is located at `kuka_kr5/planning/src/ball_controller.py` which incorporates both `robot_controller.py` and `paddle_angle_dummy.py`.

## Ball Spawner

To actually spawn in ping pong balls for the robot to hit, we have a ball spawner utility which uses a Gazebo plugin to introduce velocity into our ball model file. The ball spawner is called using a Gazebo ROS service called `spawn_urdf`. The ball starting position and velocities can be manually adjusted from the CLI, or it can be randomized. This ball spawner introduces an element of randomness that enables us to thoroughly test our robotics pipeline with a variety of ball configurations. This file is located at `kuka_kr5/kuka_kr5_gazebo/src/spawn_ball.py`.

![boop](https://cdn.fbsbx.com/v/t59.2708-21/131848430_847840679383224_229004347414449372_n.gif?_nc_cat=110&ccb=2&_nc_sid=041f46&_nc_ohc=V8-cHtJvrAUAX8IsaJc&_nc_ht=cdn.fbsbx.com&oh=9012923d0368201f1b91bba2a6065362&oe=5FE2BFE6)
> Pictured: the robot hard at work reacting to randomly-generated balls.

### Joy-Con Spawner

Our original goal was to also be able to serve the ball by a human flicking a Joy-Con, and have the robot return it. However, we ran out of time to finish it and were facing issues with its noisy acceleration sensors which provided bad velocity estimates.

[Next: click here to read the results and conclusion > ](https://github.com/AVSurfer123/table-tennis-robot/wiki/Results-and-Conclusion)