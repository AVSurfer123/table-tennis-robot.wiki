# Lights, Camera, Action!

![scene](https://lh6.googleusercontent.com/qPv3glFi961-z8HGa0cCuYDLDjNXZXNyVwgea9fZQ1hiCwnF0wx6THC4LVSHvAcWwdXwpSKipbgeO-8H1tP_13bEbJxJmcPhUKPHzGmGGkuqF8b6Am8kDZCHfI_5Krc4JJAhsHCqL-g)

> The design of our environment layout.

## Brainstorming

Fortunately because we chose to build our project entirely in simulation, we were not hampered by any expenses or shipping times. Before our group started writing any code, our group met multiple times to define our goals for the project. Our project's desired functionality described in a single sentence, is to build a robot which can proficiently return any ping pong ball given randomized trajectories. Our group was also relatively small with 3 people so we needed to prioritize certain functionalities over nice-to-haves. One planned feature we had to postpone development on was the integration of a Joy-Con controller to allow a human to serve the ball. 

Additionally to help clarify our priorities, we drew out a logic flow diagram for how we intended our robot to operate. With the robot's order of operations clearly defined we could figure out the ordering of the development of our software components. 

![logic flow](https://scontent-lax3-1.xx.fbcdn.net/v/t1.15752-9/131996310_389524405671340_9043377117486102690_n.png?_nc_cat=102&ccb=2&_nc_sid=ae9488&_nc_ohc=pkL03lG6wUsAX9F1a-p&_nc_ht=scontent-lax3-1.xx&oh=4fd18300f68c6cd0ff2ccfaa06849f76&oe=6002D729) 

> Our logic flow diagram for implementing the ball controller

## Systems Design

Once we knew what the logic flow looked like, the next step was to figure out how to break down the codebase into nodes and topics. The general rule of thumb is there should be only one point of failure within each node. If there is enough potential for a section of code to need a topic for debugging, it should be a component by itself. This is modeled after production systems in the industry where components can be diagnosed and serviced efficiently. After converting the logic into nodes, this is what the node/topic chart looks like:

![node-topic-chart](https://scontent-ort2-2.xx.fbcdn.net/v/t1.15752-0/p480x480/131263019_836189253848869_2668456491595085018_n.png?_nc_cat=103&ccb=2&_nc_sid=ae9488&_nc_ohc=KzWY16K8N5sAX94Yzdz&_nc_ht=scontent-ort2-2.xx&_nc_tp=30&oh=3cd91683c17fc9bc55e6a759b30f2ccc&oe=6001D774)
> The node/topic layout of the system. Within each node there may be multiple publishers and subscribers 

## Hitting the Ball

From the beginning one of the biggest questions we grappled with is how our software was going to determine an optimal location to hit the ball. Give our time constraints, we also reasoned it was important to make incremental progress, in case we reached the deadline before completing all the project objectives. The fastest way to achieve this incremental progress is to lay out a set of milestones. 

One such milestone is to have the robot's attached paddle meet the ping pong ball mid-flight. How we approached this problem is to reduce the problem space by estimating where the ball would be on a vertical plane completely covered by the KUKA KR5 arm's reachable workspace. The tradeoff here is that accomplishing this may not bring us closer to implementing complex game strategies where the paddle may intercept the ball at different locations. The second reason why we decided with this approach was because complex game strategies would be best supplemented and evaluated with an adversary, which was not planned to be included within our timeline. Our decision, however, will allow people to see the fruits of our efforts sooner, especially when showcase comes around.

![design_plane](https://scontent-lax3-1.xx.fbcdn.net/v/t1.15752-9/132010782_243889830494677_2778841775455330117_n.png?_nc_cat=101&ccb=2&_nc_sid=ae9488&_nc_ohc=JL8ho0RpaDYAX_WtFiF&_nc_ht=scontent-lax3-1.xx&oh=6daf296c6702fe5024ca729e56840588&oe=6003FB92)

> A design sketch from the design phase illustrating this vertical plane where the software would attempt to estimate its intersection with the ping pong ball.

[Next: click here to read about our implementation >](https://github.com/AVSurfer123/table-tennis-robot/wiki/Implementation)



