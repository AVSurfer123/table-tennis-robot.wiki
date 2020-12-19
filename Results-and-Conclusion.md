## Results
![eureka](https://cdn.fbsbx.com/v/t59.2708-21/131979520_728616854449458_3963046213370304848_n.gif?_nc_cat=107&ccb=2&_nc_sid=041f46&_nc_ohc=olmhsCk9QzUAX_2i2ZO&_nc_ht=cdn.fbsbx.com&oh=da3abe50d86722c03e5636817195ff89&oe=5FDF0F48)
> That feeling when it works never gets old..

Before the project showcase, we were able to reliably track a randomly-generated ball, plan a trajectory to move the arm in an interception position, and actuate the arm to meet the ball right when it reaches the edge of the table on the robot's side. However, it was unable to hit the ball back.

After the project showcase, our group worked a little further on the return trajectory and motion planning for the paddle to  achieve a result which sees us reliably hitting the randomly-generated ping-pong ball to bounce back to the other side of the table.

But pictures speak louder than words, here are some videos showing our final results:

[![Robot](http://img.youtube.com/vi/GxRQ8e-4SoA/0.jpg)](https://www.youtube.com/watch?v=GxRQ8e-4SoA)

[![Robot2](http://img.youtube.com/vi/N9P_oq5yUc8/0.jpg)](https://www.youtube.com/watch?v=N9P_oq5yUc8)
> Click the images to watch the video!

## Conclusion

The finished solution met pretty much all of our criteria within the constraints we've designed around, and we are happy with the results. The only thing we were unable to finish is integrating the JoyCon controller with the simulator to spawn the ball, as we ran out of time and the acceleration readings were being very noisy, making it hard to find the velocity.

During development, we found that the robot moved very slowly and this made it hard to successfully actuate the KUKA KR5 arm quickly enough to intercept the ball. Given that we were working in a simulation environment, we fixed this by removing the joint limit configurations of the arm so it allowed us to speed up the movement of the KUKA KR5 joints. 

Along with controlling, originally our MoveIt planning also proved to be too slow for real-time actuation. The default KDL inverse kinematic solver implementation could not find a solution quickly enough to have our paddle meet the ping pong ball in time, so the ball would fly by before the arm could finish actuating to the interception point. We switched our IK solver to the TRAC IK solver implementation, where we observed vastly-improved calculation times, and saw an increased rate of interceptions. 

The next steps beyond this project submission is to further develop the software to be more consistent more varieties of ball configurations, such as handling spin. Another potential idea which we would happily take on would be to set up another robot arm on the other side of the table and have these robot arms play each other. This would be a great evaluation into how far we can push our software and with some reinforcement learning (an original goal which was removed due to time constraints), our software might even discover better ways to play table tennis than our limited knowledge affords. 

## The Bigger Picture

Robotics has often been touted as golden knowledge with the potential to change lives. Our project is an exploration into how an application of our robotics knowledge can be used to make people's lives happier and entertaining. One of the features we were last working is integration of our software with a Joy-Con controller. This feature opens up the possibility for telepresence, a tool which we now find more useful than ever in the socially distanced times during which this report was written. 

With a way to convert physical movements into software commands, we have bridged the virtual world with the physical, and the possibilities beyond that are endless. In consideration of the bigger picture, we acknowledge that while this technology could be beneficial, it can be used in the wrong way, such as using the fast-actuating paddle as a remote-controlled attack weapon. Ways to prevent this misuse requires taking steps to protect the software from bad actors. Once these concerns are resolved, we hope this project will allow the physically separated to interact as if they were together - we've taken our first baby steps into developing a connected world. 
 


