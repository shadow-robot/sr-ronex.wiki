This tutorial will walk you through the basics of using the dynamic reconfigure client from a python script to adjust your RoNeX configuration. If you are often executing different RoNeX scripts that require different module configuration, it may be beneficial adjust the configuration at the start of each script.

This example can be found under sr_ronex_examples/src/change_ronex_configuration.py

# The Code

```python
#!/usr/bin/env python

import rospy
import dynamic_reconfigure.client

#--------------------------------------------------------------------------------
class ChangeRonexConfigurationExample(object):

    def __init__(self):
        ronex_id = "test_ronex"
        ronex_path = "/ronex/general_io/" + ronex_id + "/"
        self.configure_ronex(ronex_path)
        
    def configure_ronex(self, path):
        client = dynamic_reconfigure.client.Client(path)
        params = { 'input_mode_0' : False, 'input_mode_1' : False, 'pwm_period_0' : 200 , 'pwm_clock_divider' : 3000}
        config = client.update_configuration(params)
#--------------------------------------------------------------------------------

if __name__ == "__main__":
    rospy.init_node("change_ronex_configuration_py")
    ChangeRonexConfigurationExample()

#--------------------------------------------------------------------------------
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

Let's run it:

```
$ rosrun sr_ronex_examples change_ronex_configuration.py
```

Now if you echo the contents of the RoNeX parameter_descriptions topic, you should see that the configuration has been updated accordingly.