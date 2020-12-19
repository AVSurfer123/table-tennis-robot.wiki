# Lights, Camera, Action!

![scene](https://lh6.googleusercontent.com/qPv3glFi961-z8HGa0cCuYDLDjNXZXNyVwgea9fZQ1hiCwnF0wx6THC4LVSHvAcWwdXwpSKipbgeO-8H1tP_13bEbJxJmcPhUKPHzGmGGkuqF8b6Am8kDZCHfI_5Krc4JJAhsHCqL-g)

> above: the design of our scene.

Fortunately because we chose to build our project entirely in simulation, we were not hampered by any expenses or shipping times. Before our group started writing any code, our group met multiple times to define our goals for the project. Our project's desired functionality described in a single sentence, is to build a robot which can proficiently play ping pong given randomized ping pong ball trajectories. Our group was also relatively small so we needed to prioritize certain functionalities over nice-to-haves. One major feature we had to postpone development on was the integration of a Joy-Con controller to allow a human to play the ball. 

Additionally to help clarify our priorities, we drew out a logic flow diagram for how we intended our robot to operate. With the robot's order of operations clearly defined we could figure out the ordering of the development of our software components. 

![logic flow](https://scontent-lax3-1.xx.fbcdn.net/v/t1.15752-9/131996310_389524405671340_9043377117486102690_n.png?_nc_cat=102&ccb=2&_nc_sid=ae9488&_nc_ohc=pkL03lG6wUsAX9F1a-p&_nc_ht=scontent-lax3-1.xx&oh=4fd18300f68c6cd0ff2ccfaa06849f76&oe=6002D729) 

> above: logic flow diagram, which helped us define our priorities of what software to develop first. **

Once we knew what the logic flow looked like, the next step was to figure out how to break down the codebase into nodes and topics. The general rule of thumb is there should be only one point of failure within each node. If there is enough potential for a bug which will warrant a topic for debugging, it should be a component by itself. This is modeled after some production systems in the industry where components can be diagnosed and serviced efficiently. After converting the logic into nodes, this is what the node/topic chart looks like:

![node-topic-chart](https://scontent.xx.fbcdn.net/v/t1.15752-0/s417x417/131985316_939937600163939_3356074711472797938_n.png?_nc_cat=100&ccb=2&_nc_sid=58c789&_nc_ohc=DqcodGgGPv8AX-u3UBN&_nc_ad=z-m&_nc_cid=0&_nc_ht=scontent.xx&_nc_tp=30&oh=cd3d8e8a6ce8b5b253cd56d84b447478&oe=60032609)
> above: the node/topic layout of the system. Within each node there may be multiple publishers and listeners. 


The first component in our feedback pipeline would be the ball perception. With the rest of the components downstream which depend on the reported position of the ball, the environment was designed in a way to allow for the highest fidelity results. The ping-pong ball is a bright orange object, which the group realized could enable us to use something simple and elegant like HSV filtering to detect the ball. Similar colors on the KUKA KR5 arm were toned down or replaced as to prevent false detections. 

![hsv](https://scontent-lax3-1.xx.fbcdn.net/v/t1.15752-9/131987806_2044764908993826_4117075480468683903_n.png?_nc_cat=104&ccb=2&_nc_sid=ae9488&_nc_ohc=OOzZstCkomYAX_eCrqh&_nc_ht=scontent-lax3-1.xx&oh=fae1d1ea469d7abb2e3acb5d78b691b4&oe=6002DA6C)

> above: the HSV pipeline with the results highlighted by drawing a code-generated circle around the detected ball.**




