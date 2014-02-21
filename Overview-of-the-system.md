The serial number of the sample RoNeX GIO module used here was 12. On other systems the number 12 will be replaced with the serial number corresponding to the connected GIO module.

### Available parameters
```
/robot_description
/ronex/devices/0/path
/ronex/devices/0/product_id
/ronex/devices/0/product_name
/ronex/devices/0/ronex_id
/ronex/devices/0/serial
/ronex/general_io/12/input_mode_0
/ronex/general_io/12/input_mode_1
/ronex/general_io/12/input_mode_10
/ronex/general_io/12/input_mode_11
/ronex/general_io/12/input_mode_2
/ronex/general_io/12/input_mode_3
/ronex/general_io/12/input_mode_4
/ronex/general_io/12/input_mode_5
/ronex/general_io/12/input_mode_6
/ronex/general_io/12/input_mode_7
/ronex/general_io/12/input_mode_8
/ronex/general_io/12/input_mode_9
/ronex/general_io/12/pwm_clock_divider
/ronex/general_io/12/pwm_period_0
/ronex/general_io/12/pwm_period_1
/ronex/general_io/12/pwm_period_2
/ronex/general_io/12/pwm_period_3
/ronex/general_io/12/pwm_period_4
/ronex/general_io/12/pwm_period_5
/ronex_12_passthrough/ronex_id
/ronex_12_passthrough/type
/rosdistro
/roslaunch/uris/host_localhost__52466
/rosversion
/run_id
```

### Available Services
```
/ronex/general_io/12/set_parameters
/ronex/get_loggers
/pr2_controller_manager/reload_controller_libraries
/pr2_controller_manager/switch_controller
/pr2_controller_manager/list_controller_types
/pr2_controller_manager/list_controllers
/ronex/set_logger_level
/pr2_controller_manager/unload_controller
/pr2_ethercat/publish_trace
/pr2_ethercat/reset_motors
/pr2_ethercat/halt_motors
/pr2_controller_manager/load_controller
```

### Available topics
```
/diagnostics
/joint_states
/mechanism_statistics
/pr2_ethercat/motors_halted
/ronex/general_io/12/command/digital/0
/ronex/general_io/12/command/digital/1
/ronex/general_io/12/command/digital/10
/ronex/general_io/12/command/digital/11
/ronex/general_io/12/command/digital/2
/ronex/general_io/12/command/digital/3
/ronex/general_io/12/command/digital/4
/ronex/general_io/12/command/digital/5
/ronex/general_io/12/command/digital/6
/ronex/general_io/12/command/digital/7
/ronex/general_io/12/command/digital/8
/ronex/general_io/12/command/digital/9
/ronex/general_io/12/command/pwm/0
/ronex/general_io/12/command/pwm/1
/ronex/general_io/12/command/pwm/2
/ronex/general_io/12/command/pwm/3
/ronex/general_io/12/command/pwm/4
/ronex/general_io/12/command/pwm/5
/ronex/general_io/12/parameter_descriptions
/ronex/general_io/12/parameter_updates
/ronex/general_io/12/state
/rosout
/rosout_agg
```

#### Published topics
```
/ronex/general_io/12/parameter_updates [dynamic_reconfigure/Config]
/ronex/general_io/12/parameter_descriptions [dynamic_reconfigure/ConfigDescription]
/joint_states [sensor_msgs/JointState]
/rosout [rosgraph_msgs/Log]
/pr2_ethercat/motors_halted [std_msgs/Bool]
/mechanism_statistics [pr2_mechanism_msgs/MechanismStatistics]
/ronex/general_io/12/state [sr_ronex_msgs/GeneralIOState]
/diagnostics [diagnostic_msgs/DiagnosticArray]
```

#### Subscribed topics
```
/ronex/general_io/12/command/pwm/5 [sr_ronex_msgs/PWM]
/ronex/general_io/12/command/pwm/4 [sr_ronex_msgs/PWM]
/ronex/general_io/12/command/pwm/1 [sr_ronex_msgs/PWM]
/ronex/general_io/12/command/pwm/0 [sr_ronex_msgs/PWM]
/ronex/general_io/12/command/pwm/3 [sr_ronex_msgs/PWM]
/ronex/general_io/12/command/pwm/2 [sr_ronex_msgs/PWM]
/ronex/general_io/12/command/digital/11 [std_msgs/Bool]
/ronex/general_io/12/command/digital/10 [std_msgs/Bool]
/ronex/general_io/12/command/digital/9 [std_msgs/Bool]
/ronex/general_io/12/command/digital/8 [std_msgs/Bool]
/ronex/general_io/12/command/digital/1 [std_msgs/Bool]
/ronex/general_io/12/command/digital/0 [std_msgs/Bool]
/ronex/general_io/12/command/digital/3 [std_msgs/Bool]
/ronex/general_io/12/command/digital/2 [std_msgs/Bool]
/ronex/general_io/12/command/digital/5 [std_msgs/Bool]
/ronex/general_io/12/command/digital/4 [std_msgs/Bool]
/ronex/general_io/12/command/digital/7 [std_msgs/Bool]
/ronex/general_io/12/command/digital/6 [std_msgs/Bool]
```