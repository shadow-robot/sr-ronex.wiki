This page describes some of the key parameters, services and topics in the RoNeX system. If you're unfamiliar with these concepts, you can read more about the ROS system architecture [here](http://wiki.ros.org/ROS/Concepts).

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

#### /ronex/general_io/12/input_mode_0 (0-11)
These parameters (one for each digital io channel) contain the current mode of each digital channel, True for input mode, and False for output mode.

#### /ronex/general_io/12/pwm_clock_divider
The master clock divider, used in configuring PWM output parameters. For more information on using PWM functionality see the [tutorials](Tutorials-(andy-draft)).

#### /ronex/general_io/12/pwm_period_0 (0-5)
The cycle period for each PWM unit. For more information on using PWM functionality see the [tutorials](Tutorials-(andy-draft)).

## Services
ROS Services provide a reliable communication method for operations that require a response or confirmation, such as the updating of system configuration.

Any of these services can be called directly from the command line using [rosservice call](http://wiki.ros.org/rosservice), or from a program as described [here](Dynamic-Reconfigure-Cpp) 

#### /ronex/general_io/12/set_parameters
This service allows for dynamic reconfiguration of the module parameters listed above. Usage can be found in the [tutorials](Tutorials-(andy-draft)).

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

#### /ronex/general_io/12/command/digital/0 (0-11) [std_msgs/Bool]
By publishing a Boolean value to one of these topics, you can turn the corresponding digital output on or off (if it has been configured as an ouput using the input_mode parameter).

#### /ronex/general_io/12/command/pwm/0 (0-5) [sr_ronex_msgs/PWM]
Publishing to one of these topics configures the corresponding PWM module. There are 6 modules in total, each controlling 2 channels. You can configure the period for each module, and the on time for each channel individually.

#### /ronex/general_io/12/parameter_updates
RoNeX publishes information on the current configuration of the module i/o channels to this topic, including input_mode, clock divider and PWM period. As the name suggests, parameter updates will be reflected in the data published on this topic.

#### /ronex/general_io/12/parameter_descriptions
RoNeX publishes a short description of the function of each of the module parameters to this topic.

#### /ronex/general_io/12/state
This topic contains the current state of all of the channels on the RoNeX module, including digital channel values and input_mode configuration, PWM clock divider and analogue input values. If you're looking to monitor the activities of your RoNeX module, this is the place to get the information.