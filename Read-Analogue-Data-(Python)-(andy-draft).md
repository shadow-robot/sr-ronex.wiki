A General I/O Module consists of one GIO Node board and one GIO Peripheral board. Each module has 12 Analogue sampling channels (12bits, 1kHz) (a GIO Node board has 6 analogue input channels, a GIO Peripheral board has also 6).

This example demonstrates how to read analogue data with RoNeX. As input, you can use for example a potentiometer (a three-terminal resistor with a sliding contact that forms an adjustable voltage divider).

# The code

If you followed the standard installation process (deb package through apt-get install) the python code will be found by doing:

```
$ cd /opt/ros/hydro/lib/sr_ronex_examples
```

If you installed the package from source, change directories to your __sr_ronex_examples__ package.

```
$ roscd sr_ronex_examples/
$ cd src
$ pwd

```

Python file __sr_ronex_read_analog_data.py__ is located inside the __src__ directory.

```python
#!/usr/bin/env python

# ####################################################################
# Copyright (c) 2013, Shadow Robot Company, All rights reserved.
# 
# This library is free software; you can redistribute it and/or
# modify it under the terms of the GNU Lesser General Public
# License as published by the Free Software Foundation; either
# version 3.0 of the License, or (at your option) any later version.
#
# This library is distributed in the hope that it will be useful,
# but WITHOUT ANY WARRANTY; without even the implied warranty of
# MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE. See the GNU
# Lesser General Public License for more details.
#
# You should have received a copy of the GNU Lesser General Public
# License along with this library.
# ####################################################################

import roslib; roslib.load_manifest('sr_ronex_examples')
import rospy
from time import sleep
from sr_ronex_msgs.msg import GeneralIOState

#--------------------------------------------------------------------------------

"""
The callback function given to the subscribe() call.
"""
def generalIOState_callback(data):
    # Note that the type of data.analogue is tuple.
    analogue = data.analogue 
    rospy.loginfo( "analogue = %s", analogue )

#--------------------------------------------------------------------------------

"""
This class demonstrates how to find the General I/O module with the given ronex_id.
"""
class SrRonexFindGeneralIOModule(object):

    def __init__(self, ronex_id):
        self.ronex_id = ronex_id
        
    """
    Get the path of the General I/O module with the given ronex_id.
    Note that None is returned if the module is not found.
    """
    def get_path(self):
        """
        Find the ronexes present on the system.
        """
        # Wait until there's one ronex.
        while True:
            try:
                rospy.get_param("/ronex/devices/0/ronex_id")
                break
            except:
                rospy.loginfo("Waiting for the ronex to be loaded properly.")
                sleep(0.1)

        """
        Retrieve all the ronex parameter ids from the parameter server.
        If there are three General I/O modules, then ronex_param_ids is [0,1,2].
        Note that the id starts from zero. And the size of the returned variable
        is equal to the number of General I/O modules.
        """
        ronex_param_ids = rospy.get_param("/ronex/devices")
        for key in ronex_param_ids:
            if self.ronex_id == ronex_param_ids[key]["ronex_id"]:
                path = ronex_param_ids[key]["path"]
                return path

#--------------------------------------------------------------------------------

"""
Assume that your RoNeX consists of a Bridge (IN) module, and one 
or multiple General I/O module(s). This example demonstrates how 
to read analogue data with RoNeX.
"""
if __name__ == "__main__":
    rospy.init_node("sr_ronex_read_analog_data")

    # Note that you may have to set the value of ronex_id,
    # depending on which General I/O board the input device is connected to.
    ronex_id = raw_input( "Please enter the ronex id: " )
    findModule = SrRonexFindGeneralIOModule( str(ronex_id) )
    path = findModule.get_path()

    if path != None:
        # For example "/ronex/general_io/1" + "/state".
        topic = path + "/state"
        rospy.Subscriber( topic, GeneralIOState, generalIOState_callback )
        rospy.spin()
    else:
        rospy.loginfo("Failed to find the General I/O module with the given ronex_id %s.", ronex_id)

#--------------------------------------------------------------------------------
```

## The Code Explained

```python
    # Note that you may have to set the value of ronex_id,
    # depending on which General I/O board the input device is connected to.
    ronex_id = raw_input( "Please enter the ronex id: " )
    findModule = SrRonexFindGeneralIOModule( str(ronex_id) )
    path = findModule.get_path()

    if path != None:
        # For example "/ronex/general_io/1" + "/state".
        topic = path + "/state"
        rospy.Subscriber( topic, GeneralIOState, generalIOState_callback )
        rospy.spin()
    else:
        rospy.loginfo("Failed to find the General I/O module with the given ronex_id %s.", ronex_id)
```

First, we have to get the ronex id of the General I/O module that is connected to the potentiometer. Follow simply tutorial [[Parse Parameter Server (Python)|Parse Parameter Server (Python)]] to retrieve the ronex id.

Note that ronex id is defined as a string. Here we assume that an alias name has not been given to it. Simply input the ronex id as an integer on the command line, and it will be converted to a string.

```python
    """
    Get the path of the General I/O module with the given ronex_id.
    Note that None is returned if the module is not found.
    """
    def get_path(self):
        """
        Find the ronexes present on the system.
        """
        # Wait until there's one ronex.
        while True:
            try:
                rospy.get_param("/ronex/devices/0/ronex_id")
                break
            except:
                rospy.loginfo("Waiting for the ronex to be loaded properly.")
                sleep(0.1)

        """
        Retrieve all the ronex parameter ids from the parameter server.
        If there are three General I/O modules, then ronex_param_ids is [0,1,2].
        Note that the id starts from zero. And the size of the returned variable
        is equal to the number of General I/O modules.
        """
        ronex_param_ids = rospy.get_param("/ronex/devices")
        for key in ronex_param_ids:
            if self.ronex_id == ronex_param_ids[key]["ronex_id"]:
                path = ronex_param_ids[key]["path"]
                return path
```

The attempt to find the General I/O module with that ronex id is made. If it fails, method `get_path` returns `None`. Otherwise, a path to the module (e.g., `/ronex/general_io/1`, where the number is the value of the ronex id) is set. 

Note that in the main function, the topic of messages that we will want to receive from for example the potentiometer is set by 

```python
    // For example "/ronex/general_io/1" + "/state"
    std::string topic = path + "/state";
```

```python
"""
The callback function given to the subscribe() call.
"""
def generalIOState_callback(data):
    # Note that the type of data.analogue is tuple.
    analogue = data.analogue 
    rospy.loginfo( "analogue = %s", analogue )
```

The received analogue data is simply outputted to console.

# Running the code

Make sure that a roscore is up and running:

```
$ roscore
```

If you are using catkin, make sure you have sourced your workspace's setup.sh file after calling catkin_make but before trying to use your applications:

```
# In your catkin workspace
$ source ./devel/setup.bash
```

Let's run it:

```
$ rosrun sr_ronex_examples sr_ronex_read_analog_data.py
```

Now you should to able to see the analogue data on the console. 