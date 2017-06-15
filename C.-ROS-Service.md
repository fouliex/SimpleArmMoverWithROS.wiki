## Service
Passing messages over topics between publishers and subscribers are useful but it's not a one size fits all communication solution. There are times when a request-response pattern is useful. For these types of interactions, ROS provides what are called services like topic's services allow the passing of messages between nodes. However, unlike topic, a service is not a bus and there are not publishers or subscribers associated with them Instead nodes interacting via services do so on a one to one basis using a request in response messages.

For example, let's say that the behavior executor node wants to capture an image from the camera we could just have it subscribe to the camera images topic. It would then receive a new image each time the camera node publishes one.
![camera Subcription](https://github.com/fouliex/SimpleArmMoverWithROS/blob/master/misc/CameraSubcription.JPG)

However, this might be undesirable if the executor only wants to capture an image every once in a while. Instead of subscribing to the camera images topic we can create a new service for the camera node. Let's call it `capture_image`. 
![Camera Service](https://github.com/fouliex/SimpleArmMoverWithROS/blob/master/misc/CameraService.JPG)

The request message definition might be a custom message type called exposure time and the response might just be an image message by issuing a service call the capture image service. The behavior executor node or any other node for that matter is able to request the camera should capture an image with a given exposure time setting. The camera node will respond to the request by sending a message containing the image.

