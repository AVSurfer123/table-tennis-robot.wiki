# We're glad you're here.

For our final project for the Fall 2020 offering of the [EECS C106A](https://ucb-ee106.github.io/106a-fa20site/) course, we set out to develop end-to-end software in the gazebo simulator which will control a KUKA KR5 arm to return any ping pong ball. 

In previous semesters, this project was recognized to be challenging due to the need for fast perception and actuation, which the Baxters 
would not be able to accommodate. With an option to use a simulator for our project, we saw an opportunity to make many semester's attempts to make the ping-pong playing robot a reality. 

Our project interestingly sits at the intersection of a few of the hottest focus areas in the field of robotics. The most visible application is the opportunity to work with robot arm planning and manipulation. One reason why we chose to use the Kuka KR5 was because its phyical characteristics resemble those of most real-world robotic arms, so our results may be applicable to other arm models as well. But our robotic arm's motion wouldn't be possible without some sensing. The second focus area is computer vision - our group uses efficient methods to perform image segmentation with an efficiency that rivals implementations in the field. Lastly there's a factor human-machine interaction which we had an opportunity to explore within the project as we plan to write and integrate software to convert Joy-Con controls into robot commands.

![Kuka KR5](https://scontent.xx.fbcdn.net/v/t1.15752-0/s417x417/131986211_1196290000786593_6202681216286104052_n.png?_nc_cat=110&ccb=2&_nc_sid=58c789&_nc_ohc=RJMih6hhYEUAX-3jneO&_nc_ad=z-m&_nc_cid=0&_nc_ht=scontent.xx&_nc_tp=30&oh=e136b686987da5f8da35a812f7b86a16&oe=6003E31F)

> The 6 DOF KUKA KR5 arm, converted into a model for our simulator

Here is a list of what we accomplished on our journey to develop the best ping pong player in the world:

* outfitting the KUKA KR5 model with a table tennis paddle, and creating a custom ROS environment to support the KR5.
* developing a script and extension to generate and shoot ping pong balls with random valid trajectories
* developing a ball tracking algorithm to estimate the ball pose using HSV filtering and blob detection
* developing a ball velocity estimation algorithm using kalman filtering 
* generating a desired ball return trajectory for the ball using the ball trajectory estimation
* calculating arm trajectory modifications needed to be fed into the IK solver
* passing the results to the moveit controller for the KUKA KR5 
* thoroughly testing the implementation to ensure the entire pipeline is working

Our software once completed, can generate kinematic plans to guide a 6-DOF robotic arm to hit the ball back to the other side of the table. The immediate real world application for this software is as an opponent to a human table tennis player. This can be helpful for table tennis novices looking to improve their skills to table tennis champions who just want a good challenge. With some slight modifications, this software may also play other ball-related sports like tennis or squash.

For us, this project will be a good challenge as well. Click the following below to learn more: 

-> [Design](https://github.com/AVSurfer123/table-tennis-robot/wiki/Design)

-> [Implementation](https://github.com/AVSurfer123/table-tennis-robot/wiki/Implementation)
