This page describes some of the key parameters, services and topics in the RoNeX system. If you're unfamiliar with these concepts, you can read more about the ROS system architecture [here](http://wiki.ros.org/ROS/Concepts). If you're new to ROS you may also find it helpful to run through some of the [ROS Wiki Tutorials](http://wiki.ros.org/ROS/Tutorials).

Most of this information corresponds to the GIO module, an SPI module for example will present different interfaces to the user, and will subsequently be described elsewhere. The serial number of the sample RoNeX GIO module used here was 12. On other systems the number 12 will be replaced with the serial number corresponding to the connected GIO module.

## Parameters
The parameter server acts as a database of information to be shared between various nodes running within your ROS system.

Any of these parameters can be read using the [rosparam get](http://wiki.ros.org/rosparam) command. Module parameters such as input modes or click dividers are dynamic parameters, and as such you need to use the dynamic reconfigure interfaces listed in the changing the configuration section of the [tutorials](Tutorials-(andy-draft)) in order for them to update correctly.

#### /robot_description
This parameter will contain a copy of your robot's URDF file, to be used by amongst other things, joint controllers and visualisation tools. 

#### /ronex/devices/0/path
The path to the first detected RoNeX device, all parameters, topics and services related to this device will start with this path.

#### /ronex/devices/0/product_id
This parameter tells you the product_id number corresponding to the type of module detected.

#### /ronex/devices/0/product_name
This parameter tells you the name corresponding to the type of module detected.

#### /ronex/devices/0/ronex_id
This parameter will contain the id of the RoNeX module, which will be the module alias if you have set one (as described [here](Using-aliases-with-your-RoNeX), otherwise it will match the serial number.

#### /ronex/devices/0/serial
The pre-programmed serial number of the RoNeX module, which allows you distinguish between different modules of the same type on the bus.

## Services
ROS Services provide a reliable communication method for operations that require a response or confirmation, such as the updating of system configuration.

Any of these services can be called directly from the command line using [rosservice call](http://wiki.ros.org/rosservice), or from a program as described [here](Dynamic-Reconfigure-Cpp) 

#### /pr2_ethercat/reset_motors
Calling this service will reset the motors into operational mode after the halt_motors service has been called.

#### /pr2_ethercat/halt_motors
This service can be used as a safety measure to stop the movement of your robot joints.

## Topics

ROS Topics provide a fast, flexible way to transfer data between nodes.

Topics can be published or subscribed to from the command line or within a program. For more information see the [tutorials](Tutorials-(andy-draft)).

#### /diagnostics
RoNeX publishes diagnostics messages containing information on connected modules and communication status to this topic. 

#### /joint_states
Once you've got some joint controllers up and running this topic will contain the current state of each of the joints, including name, position, velocity and effort data where available.

#### /mechanism_statistics
The controller manager publishes actuator, joint and controller states for each controlled joint to this topic.

#### /pr2_ethercat/motors_halted
Data on this topic shows whether the joint controllers are in active or halted state.