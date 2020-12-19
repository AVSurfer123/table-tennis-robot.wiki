# Hi!

We set out to develop end-to-end software in the gazebo simulator which will control a KUKA KR5 arm to play a game of ping pong. 

In previous semesters, this project was recognized to be challenging due to the need for fast perception and actuation, which the Baxters would not be able to accommodate. 

Why our project should be considered end-to-end is because our group had to write software for every aspect. Here is a list of what we accomplished on our way to develop the best ping pong player in the world.

* outfitting the KUKA KR5 model with a table tennis paddle, and creating a custom ROS environment
* developing a ball tracking algorithm to estimate the ball pose using HSV filtering, and kalman filtering 
* generating an appropriate return trajectory to pass to the IK solver.
* passing the results to the moveit controller for the KUKA KR5 
* thoroughly testing the implementation to ensure the entire pipeline is working.

Our software once completed, can generate kinematic plans to guide a 6-DOF robotic arm to hit the ball back to the other side of the table. This can be helpful for table tennis novices looking to improve their skills to table tennis champions who just want a good challenge. 

For us, this project will be a good challenge as well. Click the following below to learn more: 

-> [Designing the project](https://github.com/AVSurfer123/table-tennis-robot/wiki/Design)
-> [Implementation](https://github.com/AVSurfer123/table-tennis-robot/wiki/Implementation)
