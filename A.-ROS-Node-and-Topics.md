## Node and Topics
### ROS
Robot Operating System(ROS) provides a powerful communication system allowing these different components to communicate with one another.
* **Perception**
  * Robots contain sensors for perceiving the world around them.
* **Decision Making**
  * Software for making high-level decisions.
* **Actuation**
  * Motors and Controllers fractionation.
Ross manages these three complex steps by breaking each of them down into many small Unix processes called **nodes**. Typically each node on the system is responsible for one small and relatively specific portion of the robot's overall functionality.
###### For example:
There may be nodes for each sensor and actuator in the system as well as nodes for things like *position estimation*(Perception), *behavior execution*(Decision Making) and *motor control*(Actuation).

![ROS](https://github.com/fouliex/SimpleArmMoverWithROS/blob/master/misc/ROS.JPG)

### ROS Master Process
At the center of these collections of nodes is ROS Master Process which acts as a sort of manager of all the nodes. The ROS Master maintains a registry of all the active nodes on a system.  It then allows each node to discover other nodes in the system and establish lines of communication with them. In addition to allowing nodes to locate one another and communicate, the ROS master also hosts what's called the parameter server.

#### The parameter server
As it name suggest, it is typically used to store parameters and configuration values that are shared amongst the running nodes.
###### For example:
A mobile robots wheel radius such as [BlueBot](https://github.com/fouliex/BlueBot) may be used by one node to estimate positions and by another to calculate speed. Rather than storing the same information in multiple places nodes can look up the values as needed.
![ROSMASTERPROCESS](https://github.com/fouliex/SimpleArmMoverWithROS/blob/master/misc/ROSMasterProcess.JPG)

### Topic
Nodes can also share data with one another by passing messages over what are called topics.
![Topic](https://github.com/fouliex/SimpleArmMoverWithROS/blob/master/misc/Topic.JPG)

A topic is simply named bus which we can think of as a pipe between nodes through which messages flow. 
* **Publish**
  * In order to send a message on a topic, we say that anode was published to it.
* **Subscribe**
  * Likewise to receive a message on a topic I know and must subscribe to it.
![PublishAndSubscribe](https://github.com/fouliex/SimpleArmMoverWithROS/blob/master/misc/PublishAndSubscribe.JPG)

The arrows represent message flow from publishers to subscribers.It's important to note that each node may simultaneously publish and subscribe to a wide variety of topics. Taken together this network of nodes connected by topics is called publish subscribe or a **Pub Sub Architecture**