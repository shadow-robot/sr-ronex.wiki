This page describes some of the key parameters, services and topics in the RoNeX system. If you're unfamiliar with these concepts, you can read more about the ROS system architecture [here](http://wiki.ros.org/ROS/Concepts).

The serial number of the sample RoNeX GIO module used here was 12. On other systems the number 12 will be replaced with the serial number corresponding to the connected GIO module.

### Parameters
The parameter server acts as a database of information to be shared between various nodes running within your ROS system.

Any of these parameters can be read using the [rosparam get](http://wiki.ros.org/rosparam) command. Module parameters such as input modes or click dividers are dynamic parameters, and as such you need to use the dynamic reconfigure interfaces listed in the changing the configuration section of the [tutorials](Tutorials-(andy-draft)) in order for them to update correctly.

```
/robot_description
```
This parameter will contain a copy of your robot's URDF file, to be used by amongst other things, joint controllers and visualisation tools. 

```
/ronex/devices/0/path
```
The path to the first detected RoNeX device, all parameters, topics and services related to this device will start with this path.

```
/ronex/devices/0/product_id
```
For internal use only.

```
/ronex/devices/0/product_name
```
This parameter tells you the type of module detected.

```
/ronex/devices/0/ronex_id
```
The pre-programmed id of the RoNeX module, which allows you distinguish between different modules of the same type on the bus.

```
/ronex/devices/0/serial
```
The device serial number, This will be the same as the device id by default.

```
/ronex/general_io/12/input_mode_0 (0-11)
```
These parameters (one for each digital io channel) contain the current mode of each digital channel, True for input mode, and False for output mode.

```
/ronex/general_io/12/pwm_clock_divider
```
The master clock divider, used in configuring PWM output parameters. For more information on using PWM functionality see the [tutorials](Tutorials-(andy-draft)).

```
/ronex/general_io/12/pwm_period_0 (0-5)
```
The cycle period for each PWM unit. For more information on using PWM functionality see the [tutorials](Tutorials-(andy-draft)).

### Services
ROS Services provide a reliable communication method for operations that require a response or confirmation, such as the updating of system configuration.

Any of these services can be called directly from the command line using [rosservice call](http://wiki.ros.org/rosservice), or from a program as described [here](Dynamic-Reconfigure-Cpp) 

```
/ronex/general_io/12/set_parameters
```
This service allows for dynamic reconfiguration of the module parameters listed above. Usage can be found in the [tutorials](Tutorials-(andy-draft)).

```
/pr2_ethercat/reset_motors
```
Calling this service will reset the motors into operational mode after the halt_motors service has been called.

```
/pr2_ethercat/halt_motors
```
This service can be used as a safety measure to stop the movement of your robot joints.

### Topics

ROS Topics provide a flexible, connectionless way to transfer data between nodes.

Topics can be published or subscribed to from the command line or within a program. For more information see the [tutorials](Tutorials-(andy-draft)).

```
/diagnostics [diagnostic_msgs/DiagnosticArray]
```

```
/joint_states [sensor_msgs/JointState]
```

```
/mechanism_statistics [pr2_mechanism_msgs/MechanismStatistics]
```

```
/pr2_ethercat/motors_halted
```

```
/ronex/general_io/12/command/digital/0 (0-11) [std_msgs/Bool]
```

```
/ronex/general_io/12/command/pwm/0 (0-5) [sr_ronex_msgs/PWM]
```

```
/ronex/general_io/12/parameter_updates [dynamic_reconfigure/Config]
```

```
/ronex/general_io/12/parameter_descriptions [dynamic_reconfigure/ConfigDescription]
```

```
/ronex/general_io/12/state [sr_ronex_msgs/GeneralIOState]
```