A General I/O Module consists of one GIO Node board and one GIO Peripheral board. Each module has 12 Analogue sampling channels (12bits, 1kHz) (a GIO Node board has 6 analogue input channels, a GIO Peripheral board has also 6).

This example demonstrates how to read analogue data with RoNeX. As input, you can use for example a potentiometer (a three-terminal resistor with a sliding contact that forms an adjustable voltage divider).

# The code

Change directories to your sr_ronex_examples package.

```
$ roscd sr_ronex_examples/
$ cd src
$ pwd

```

C++ file __sr_ronex_read_analog_data.cpp__ is located inside the __src__ directory.

```c++
/*
* Copyright (c) 2013, Shadow Robot Company, All rights reserved.
* 
* This library is free software; you can redistribute it and/or
* modify it under the terms of the GNU Lesser General Public
* License as published by the Free Software Foundation; either
* version 3.0 of the License, or (at your option) any later version.
* 
* This library is distributed in the hope that it will be useful,
* but WITHOUT ANY WARRANTY; without even the implied warranty of
* MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE. See the GNU
* Lesser General Public License for more details.
* 
* You should have received a copy of the GNU Lesser General Public
* License along with this library.
*/

/**
 * @file   sr_ronex_read_analog_data.cpp
 * @author Yi Li <yi@shadowrobot.com>
 * @brief  Demonstrate how to read analogue data with RoNeX.
 **/

//-------------------------------------------------------------------------------

#include <string>
#include <ros/ros.h>
#include <ros/console.h>
#include <boost/lexical_cast.hpp>

#include "sr_ronex_msgs/GeneralIOState.h"
#include "sr_ronex_utilities/sr_ronex_utilities.hpp"

//-------------------------------------------------------------------------------

/**
 * This class demonstrates how to find the General I/O module with the given ronex_id.
 **/
class SrRonexFindGeneralIOModule
{
public:
  SrRonexFindGeneralIOModule() {}
  ~SrRonexFindGeneralIOModule() {}
  
public:
  /**
   * Find the path of the General I/O module with the given ronex_id.
   *
   * @param ronex_id_as_int Select the General I/O module.
   * @param path The path of the module.
   * @return True if the module is found and the path is set. Otherwise, false.
   **/ 
  bool get_path_( const short unsigned int& ronex_id_as_int, std::string& path )
  {
    std::string ronex_id = this->to_string_(ronex_id_as_int);
    
    // Wait until there's at least one General I/O module.
    ros::Rate loop_rate(10);
    std::string param;
    while ( ros::param::get("/ronex/devices/0/ronex_id", param ) == false )
    {
      ROS_INFO_STREAM( "Waiting for General I/O module to be loaded properly.\n" );
      loop_rate.sleep();
    }

    // When -1 is returned, the module with the given id is not present on the parameter server. 
    // Note that ronex parameter id starts from zero.
    int ronex_parameter_id = ronex::get_ronex_param_id(ronex_id);
    if ( ronex_parameter_id == -1 )
    {
      ROS_ERROR_STREAM( "Did not find the General I/O module with ronex_id " << ronex_id << ".\n" );
      return false; // Failed to set path.
    }
    
    // The module is present on the parameter server and ronex_parameter_id
    // contains the id on which the module is stored on the parameter server.
    
    std::string path_key = ronex::get_ronex_devices_string( ronex_parameter_id, std::string("path") );
    ros::param::get( path_key, path );

    return true; // Path is set.
  }
  
private:
  /**
   * Convert the given integer into a string.
   *
   * @param d The integer to be converted.
   * @return The integer as a string. 
   **/
  std::string to_string_(int d)
  {
    return boost::lexical_cast<std::string>(d);
  }
};

//-------------------------------------------------------------------------------

/**
 * The callback function given to the subscribe() call.
 *
 * @param msg A const pointer to a message of type sr_ronex_msgs::GeneralIOState.
 **/
void generalIOState_callback(const sr_ronex_msgs::GeneralIOState::ConstPtr& msg)
{
  const std::vector<short unsigned int> &analogue = msg->analogue;
  const size_t len = analogue.size();
  for (size_t k = 0; k < len; k++)
    ROS_INFO_STREAM( "analogue[" << k << "] = " << analogue[k] << "\n" );
}

//-------------------------------------------------------------------------------

/**
 * This class demonstrates how to read analogue data with RoNeX.
 **/
int main(int argc, char **argv)
{
  // Initialize ROS with a unique node name.
  ros::init(argc, argv, "sr_ronex_read_analog_data");
  
  // Create a handle to this process' node. 
  ros::NodeHandle n;

  // Get the path of the General I/O module with the given ronex id.
  // Note that you may have to set the value of ronex_id,
  // depending on which General I/O board the input device is connected to.
  short unsigned int ronex_id; 
  std::cout << "Please enter the ronex id: ";
  std::cin >> ronex_id;
  std::string path;
  SrRonexFindGeneralIOModule findModule;
  if ( findModule.get_path_( ronex_id, path ) )
  {
    /**
     * The subscribe() call is how you tell ROS that you want to receive messages
     * on a given topic. Messages are passed to a callback function. The second
     * parameter to the subscribe() function is the size of the message queue.
     **/
    // For example "/ronex/general_io/1" + "/state"
    std::string topic = path + "/state"; 
    ros::Subscriber sub = n.subscribe( topic.c_str(), 
                                       1000,
                                       generalIOState_callback);
    
    /**
     * ros::spin() will enter a loop, pumping callbacks.  With this version, all
     * callbacks will be called from within this thread (the main one).  ros::spin()
     * will exit when Ctrl-C is pressed, or the node is shutdown by the master.
     **/
    ros::spin();
  }
  
  return 0;
}

//-------------------------------------------------------------------------------
```

## The Code Explained

```c++
  // Get the path of the General I/O module with the given ronex id.
  // Note that you may have to set the value of ronex_id,
  // depending on which General I/O board the input device is connected to.
  short unsigned int ronex_id; 
  std::cout << "Please enter the ronex id: ";
  std::cin >> ronex_id;
  std::string path;
  SrRonexFindGeneralIOModule findModule;
  if ( findModule.get_path_( ronex_id, path ) )
  {
    /**
     * The subscribe() call is how you tell ROS that you want to receive messages
     * on a given topic. Messages are passed to a callback function. The second
     * parameter to the subscribe() function is the size of the message queue.
     **/
    // For example "/ronex/general_io/1" + "/state"
    std::string topic = path + "/state"; 
    ros::Subscriber sub = n.subscribe( topic.c_str(), 
                                       1000,
                                       generalIOState_callback);
    
    /**
     * ros::spin() will enter a loop, pumping callbacks.  With this version, all
     * callbacks will be called from within this thread (the main one).  ros::spin()
     * will exit when Ctrl-C is pressed, or the node is shutdown by the master.
     **/
    ros::spin();
  }
```

First, we have to get the ronex id of the General I/O module that is connected to the potentiometer. Follow simply tutorial [[Parse Parameter Server (CPP)|Parse Parameter Server (CPP)]] to retrieve the ronex id. 

Note that ronex id is defined as a string. Here we assume that an alias name has not been given to it. Simply input the ronex id as an integer on the command line.

```c++
  /**
   * Find the path of the General I/O module with the given ronex_id.
   *
   * @param ronex_id_as_int Select the General I/O module.
   * @param path The path of the module.
   * @return True if the module is found and the path is set. Otherwise, false.
   **/ 
  bool get_path_( const short unsigned int& ronex_id_as_int, std::string& path )
  {
    std::string ronex_id = this->to_string_(ronex_id_as_int);
    
    // Wait until there's at least one General I/O module.
    ros::Rate loop_rate(10);
    std::string param;
    while ( ros::param::get("/ronex/devices/0/ronex_id", param ) == false )
    {
      ROS_INFO_STREAM( "Waiting for General I/O module to be loaded properly.\n" );
      loop_rate.sleep();
    }

    // When -1 is returned, the module with the given id is not present on the parameter server. 
    // Note that ronex parameter id starts from zero.
    int ronex_parameter_id = ronex::get_ronex_param_id(ronex_id);
    if ( ronex_parameter_id == -1 )
    {
      ROS_ERROR_STREAM( "Did not find the General I/O module with ronex_id " << ronex_id << ".\n" );
      return false; // Failed to set path.
    }
    
    // The module is present on the parameter server and ronex_parameter_id
    // contains the id on which the module is stored on the parameter server.
    
    std::string path_key = ronex::get_ronex_devices_string( ronex_parameter_id, std::string("path") );
    ros::param::get( path_key, path );

    return true; // Path is set.
  }
```

Once the ronex id is given (as an integer), it is converted back to string, and the attempt to find the General I/O module with that ronex id is made. If it fails, function `ronex::get_ronex_param_id` returns `-1`. Otherwise, a path to the module (e.g., `/ronex/general_io/1`, where the number is the value of the serial id) is set. 

Note that in the main function, the topic of messages that we will receive (from the potentiometer) is set by

```c++
    // For example "/ronex/general_io/1" + "/state"
    std::string topic = path + "/state"; 
```

```c++
/**
 * The callback function given to the subscribe() call.
 *
 * @param msg A const pointer to a message of type sr_ronex_msgs::GeneralIOState.
 **/
void generalIOState_callback(const sr_ronex_msgs::GeneralIOState::ConstPtr& msg)
{
  const std::vector<short unsigned int> &analogue = msg->analogue;
  const size_t len = analogue.size();
  for (size_t k = 0; k < len; k++)
    ROS_INFO_STREAM( "analogue[" << k << "] = " << analogue[k] << "\n" );
}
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
$ roslaunch sr_ronex_examples sr_ronex_read_analog_data.cpp
```

Now you should to able to see the analogue data on the console. 
