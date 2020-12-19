The purpose of our trajectory estimation function is to have our software try and estimate where the ping pong ball will meet the imaginary plane we had devised in our design phase.

The input of this portion of the software is the filtered ball pose velocities. They are then use dynamics equations to simulate the trajectory, and the points are then extrapolated to where it meets the imaginary plane. The output topic from this node describes where the software thinks the ping pong ball should meet the paddle.

![pred_traj](https://scontent-lax3-2.xx.fbcdn.net/v/t1.15752-9/132034576_3912483848763960_8633091570370032076_n.png?_nc_cat=106&ccb=2&_nc_sid=ae9488&_nc_ohc=co3IWQtlX70AX_k67Pi&_nc_ht=scontent-lax3-2.xx&oh=f8012deb085278c257053ccaeb68d900&oe=60026C2F)
> Predicted trajectory using filtered results from our vision-based ball detection node.

