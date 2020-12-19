The purpose of our trajectory estimation function is to have our software try and estimate where the ping pong ball will meet the imaginary plane we had devised in our design phase.

The input of this portion of the software is the estimation of the ball positions and velocities along with time stamps. To predict the trajectory of the ball, we use a simple ballistic model that considered only the gravity and the coefficient of restitution. The spin and the aerodynamics of the ball is not included, as they are difficult to implement in both the simulator and the prediction algorithm. 

The model will simulate the trajectory, and the points are then extrapolated to where it meets the imaginary plane. The output is the predicted position on the plane, as well as its velocity and the predicted reaching time stamp. We use these information to generate the hit back velocity and the time to hit.

![pred_traj](https://scontent-lax3-2.xx.fbcdn.net/v/t1.15752-9/132034576_3912483848763960_8633091570370032076_n.png?_nc_cat=106&ccb=2&_nc_sid=ae9488&_nc_ohc=co3IWQtlX70AX_k67Pi&_nc_ht=scontent-lax3-2.xx&oh=f8012deb085278c257053ccaeb68d900&oe=60026C2F)
> Predicted trajectory and end position using filtered results from our vision-based ball detection node.

