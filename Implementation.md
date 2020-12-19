# This is where the fun begins. 

We will describe each portion of our implementation in detail.

## ROS and Gazebo Environment

We used an Ubuntu 16.04 virtual machine with ROS Kinetic. We used a prebuilt KUKA KR5 Gazebo URDF model from [this repo](https://github.com/CesMak/kuka_arm). We used a 

Besides our personal computers loaded with an Ubuntu 16.04 virtual image, the only other hardware we used was a Nintendo Joy-Con controller. 

Why our project should be considered end-to-end is because our group had to write software for almost every aspect. We started with a [generic KUKA KR5 gazebo model implementation](https://github.com/CesMak/kuka_arm). From there, we modified the implementation to support table-tennis games, wrote code for ball perception, trajectory estimation, and return trajectory generation. The return trajectory was then passed was fed into the moveit controller to actuate the KUKA KR5. 

Here is a list of what we accomplished on our journey to develop the best ping pong player in the world:

* outfitting the KUKA KR5 model with a table tennis paddle, and creating a custom ROS environment to support the KR5.
* developing a script and extension to generate and shoot ping pong balls with random valid trajectories
* developing a ball tracking algorithm to estimate the ball pose using HSV filtering and blob detection
* developing a ball velocity estimation algorithm using kalman filtering 
* generating a desired ball return trajectory for the ball using the ball trajectory estimation
* calculating arm trajectory modifications needed to be fed into the IK solver
* passing the results to the moveit controller for the KUKA KR5 
* thoroughly testing the implementation to ensure the entire pipeline is working