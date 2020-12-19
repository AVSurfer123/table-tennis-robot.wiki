We will describe each portion of our implementation in detail, in approximately what sequential order they are used in the end-to-end pipeline.

## ROS and Gazebo Environment

We used an Ubuntu 16.04 virtual machine with ROS Kinetic. We used a prebuilt KUKA KR5 Gazebo URDF model from [this repo](https://github.com/CesMak/kuka_arm). We got our table tennis table CAD model from [here](https://grabcad.com/library/ping-pong-table-2) and our table tennis paddle CAD model from [here](https://grabcad.com/library/ping-pong-paddle-2).


## Ball Detection

![hsv](https://scontent-lax3-1.xx.fbcdn.net/v/t1.15752-9/131987806_2044764908993826_4117075480468683903_n.png?_nc_cat=104&ccb=2&_nc_sid=ae9488&_nc_ohc=OOzZstCkomYAX_eCrqh&_nc_ht=scontent-lax3-1.xx&oh=fae1d1ea469d7abb2e3acb5d78b691b4&oe=6002DA6C)

> The HSV pipeline with the results highlighted by drawing a code-generated circle around the detected ball.**


## Ball Velocity Filtering

## Ball Trajectory Prediction

## Arm Controller

## Arm Trajectory Planner

## Ball Spawner

### JoyCon Spawner

Besides our personal computers loaded with an Ubuntu 16.04 virtual image, the only other hardware we used was a Nintendo Joy-Con controller. Our original goal was to serve the ball by a human flicking a Joy-Con, and have the robot return it. However, we faced some issues with Joy-Con drivers as well as its noisy acceleration sensors which we weren't able to solve in time.


Why our project should be considered end-to-end is because our group had to write software for almost every aspect. We started with a [generic KUKA KR5 gazebo model implementation](https://github.com/CesMak/kuka_arm). From there, we modified the implementation to support table-tennis games, wrote code for ball perception, trajectory estimation, and return trajectory generation. The return trajectory was then passed was fed into the moveit controller to actuate the KUKA KR5. 
