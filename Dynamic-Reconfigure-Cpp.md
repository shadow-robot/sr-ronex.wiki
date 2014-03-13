This tutorial will walk you through the basics of using the dynamic reconfigure client in a C++ script to adjust your RoNeX configuration. If you are often executing different RoNeX scripts that require different module configuration, it may be beneficial adjust the configuration at the start of each script.

This example can be found under sr_ronex_examples/src/change_ronex_configuration.cpp
# The Code

```cpp

#include <ros/ros.h>
#include <ros/console.h>
#include <string>

#include <dynamic_reconfigure/BoolParameter.h>
#include <dynamic_reconfigure/IntParameter.h>
#include <dynamic_reconfigure/Reconfigure.h>
#include <dynamic_reconfigure/Config.h>

class ChangeRonexConfigurationExample
{
public:

  ChangeRonexConfigurationExample()
  {
  }

  ~ChangeRonexConfigurationExample()
  {
  }

  void configureRonex(std::string path)
  {
    dynamic_reconfigure::ReconfigureRequest srv_req;
    dynamic_reconfigure::ReconfigureResponse srv_resp;
    dynamic_reconfigure::BoolParameter bool_param;
    dynamic_reconfigure::IntParameter int_param;
    dynamic_reconfigure::Config conf;

    bool_param.name = "input_mode_0";
    bool_param.value = false;
    conf.bools.push_back(bool_param);

    bool_param.name = "input_mode_1";
    bool_param.value = false;
    conf.bools.push_back(bool_param);

    int_param.name = "pwm_period_0";
    int_param.value = 200;
    conf.ints.push_back(int_param);

    int_param.name = "pwm_clock_divider";
    int_param.value = 3000;
    conf.ints.push_back(int_param);

    srv_req.config = conf;

    ros::service::call(path + "/set_parameters", srv_req, srv_resp);
  }

};

int main(int argc, char **argv)
{
  ros::init(argc, argv, "change_ronex_configuration_cpp");
  ChangeRonexConfigurationExample example;
  std::string ronex_id = "test_ronex";
  std::string ronex_path = "/ronex/general_io/" + ronex_id + "/";
  example.configureRonex(ronex_path);
  return 0;
}
```

# The Code Explained

Now lets break down the code to make it easier to reuse in other programs:

```python
#!/usr/bin/env python

import rospy
import dynamic_reconfigure.client
```
We need to import the dynamic reconfigure client module at the start of the script.

```python
if __name__ == "__main__":
    rospy.init_node("change_ronex_configuration_py")
    ChangeRonexConfigurationExample()
```
At the bottom of the script we have the main function where we initialise a node to carry out the config changes. If you've already created a node in your script for other purposes, you can just use that one. We then call the ChangeRonexConfigurationExample class which will execute the config changes.

```python
    def __init__(self):
        ronex_id = "test_ronex"
        ronex_path = "/ronex/general_io/" + ronex_id + "/"
        self.configure_ronex(ronex_path)
```
The class' init function gets called automatically. Here we set the path to the RoNeX module for which we want to change the configuration. This example assumes the alias "test_ronex" has already been set for your module, as described in [[this tutorial|Using-aliases-with-your-RoNeX]]. Alternatively you can just use the serial number of your RoNeX module here instead. This path is then passed to the configure_ronex function.

```python
    def configure_ronex(self, path):
        client = dynamic_reconfigure.client.Client(path)
        params = { 'input_mode_0' : False, 'input_mode_1' : False, 'pwm_period_0' : 200 , 'pwm_clock_divider' : 3000}
        config = client.update_configuration(params)
```

Here we create a client instance and tell it the path to the RoNeX module to configure. Next we list the parameters than we want to change, here we are setting the first digital I/O channel to output mode,the second channel to input mode, adjusting pwm_period_0 and the PWM clock divider. We then call update_configuration to pass these changes to the dynamic reconfigure server.

The contents of this configure_ronex function (plus the dynamic reconfigure client module import from the top of the script) are all you really need if you want change your configuration from an existing script.

# Running the code

Make sure that a roscore is up and running:

```
$ roscore
```

Then run the driver (see [Launch driver](Home#launching-the-ronex-driver) ).

Now we can execute the example script:

```
$ rosrun sr_ronex_examples change_ronex_configuration.py
```

Now if you echo the contents of the parameter_descriptions topic for this module, you should see that the configuration has been updated accordingly.