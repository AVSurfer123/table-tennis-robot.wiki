# Lights, Camera, Action!

![scene](https://lh6.googleusercontent.com/qPv3glFi961-z8HGa0cCuYDLDjNXZXNyVwgea9fZQ1hiCwnF0wx6THC4LVSHvAcWwdXwpSKipbgeO-8H1tP_13bEbJxJmcPhUKPHzGmGGkuqF8b6Am8kDZCHfI_5Krc4JJAhsHCqL-g)

> The design of our environment scene

Fortunately because we chose to build our project entirely in simulation, we were not hampered by any expenses or shipping times. Before our group started writing any code, our group met multiple times to define our goals for the project. Our project's desired functionality described in a single sentence, is to build a robot which can proficiently play ping pong given randomized ping pong ball trajectories. Our group was also relatively small so we needed to prioritize certain functionalities over nice-to-haves. One major feature we had to postpone development on was the integration of a Joy-Con controller to allow a human to play the ball. 

Additionally to help clarify our priorities, we drew out a logic flow diagram for how we intended our robot to operate. With the robot's order of operations clearly defined we could figure out the ordering of the development of our software components. 

![logic flow](https://scontent-lax3-1.xx.fbcdn.net/v/t1.15752-9/131996310_389524405671340_9043377117486102690_n.png?_nc_cat=102&ccb=2&_nc_sid=ae9488&_nc_ohc=pkL03lG6wUsAX9F1a-p&_nc_ht=scontent-lax3-1.xx&oh=4fd18300f68c6cd0ff2ccfaa06849f76&oe=6002D729) 

> Our logic flow diagram for implementing the ball controller

Once we knew what the logic flow looked like, the next step was to figure out how to break down the codebase into nodes and topics. The general rule of thumb is there should be only one point of failure within each node. If there is enough potential for a section of code to need a topic for debugging, it should be a component by itself. This is modeled after some production systems in the industry where components can be diagnosed and serviced efficiently. After converting the logic into nodes, this is what the node/topic chart looks like:

![node-topic-chart](https://scontent-ort2-2.xx.fbcdn.net/v/t1.15752-0/p480x480/131263019_836189253848869_2668456491595085018_n.png?_nc_cat=103&ccb=2&_nc_sid=ae9488&_nc_ohc=KzWY16K8N5sAX94Yzdz&_nc_ht=scontent-ort2-2.xx&_nc_tp=30&oh=3cd91683c17fc9bc55e6a759b30f2ccc&oe=6001D774)
> above: the node/topic layout of the system. Within each node there may be multiple publishers and listeners. 


The first component in our feedback pipeline would be the ball perception. With the rest of the components downstream which depend on the reported position of the ball, the environment was designed in a way to allow for the highest fidelity results. The ping-pong ball is a bright orange object, which the group realized could enable us to use something simple and elegant like HSV filtering to detect the ball. Similar colors on the KUKA KR5 arm were toned down or replaced as to prevent false detections. 





