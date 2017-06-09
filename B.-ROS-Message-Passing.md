## Message Passing
Each ROS distribution comes with a variety of predefined message types which are available for your use.
There are message types for communicating physical quantities such as
* Positions
* Velocities
* Accelerations
* Rotations
* Durations

There are also messages for communicating sensor readings such as:
* Laser Scans
* Images
* Point Clouds
* Inertial Measurements

It's important to note that although the named messages would seem to imply text-based contents they can, in fact, contain any kind of data.

##### Message type example
![Message type](https://github.com/fouliex/SimpleArmMoverWithROS/blob/master/misc/ROSMessageType.JPG)

In this case, the topic called `/camera_Images` is transporting image messages from the camera node to the **position estimator node**. The `wheel_encoders` topic is transporting rotation messages from `the wheel_encoders` node to the **position estimator** node and so on.
