This page describes some of the key parameters, topics and services in the RoNeX system.

The serial number of the sample RoNeX GIO module used here was 12. On other systems the number 12 will be replaced with the serial number corresponding to the connected GIO module.

### Available parameters
```
/robot_description
/ronex/devices/0/path
/ronex/devices/0/product_id
/ronex/devices/0/product_name
/ronex/devices/0/ronex_id
/ronex/devices/0/serial
/ronex/general_io/12/input_mode_0 (0-11)
/ronex/general_io/12/pwm_clock_divider
/ronex/general_io/12/pwm_period_0 (0-5)
```

### Available Services
```
/ronex/general_io/12/set_parameters
/pr2_ethercat/reset_motors
/pr2_ethercat/halt_motors
```

### Available topics
```
/diagnostics [diagnostic_msgs/DiagnosticArray]
/joint_states [sensor_msgs/JointState]
/mechanism_statistics [pr2_mechanism_msgs/MechanismStatistics]
/pr2_ethercat/motors_halted
/ronex/general_io/12/command/digital/0 (0-11) [std_msgs/Bool]
/ronex/general_io/12/command/pwm/0 (0-5) [sr_ronex_msgs/PWM]
/ronex/general_io/12/parameter_updates [dynamic_reconfigure/Config]
/ronex/general_io/12/parameter_descriptions [dynamic_reconfigure/ConfigDescription]
/ronex/general_io/12/state [sr_ronex_msgs/GeneralIOState]
```