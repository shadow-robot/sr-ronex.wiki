In this tutorial, we will create a package called __my_first_package__ (inside workspace __my_first_ws__) to interact with RoNeX. Make sure that you read the following tutorials first.

1. [[Creating a workspace for catkin|http://wiki.ros.org/catkin/Tutorials/create_a_workspace]]
2. [[Creating a catkin package|http://wiki.ros.org/ROS/Tutorials/catkin/CreatingPackage]]

# Creating a catkin workspace

Let's create a catkin workspace:

```
$ mkdir -p ~/my_first_ws/src
$ cd ~/my_first_ws/src
$ catkin_init_workspace
```

Even though the workspace is empty (there are no packages in the 'src' folder, just a single CMakeLists.txt link) you can still "build" the workspace:

```
$ cd ~/my_first_ws/
$ catkin_make
```

Before continuing source your new setup.*sh file:

```
$ source devel/setup.bash
```

# Creating a catkin Package

Change directories to the __src__ folder (i.e., THE SOURCE SPACE) in your RoNeX workspace:

```
$ cd ~/ShadowRobot/sr_ronex_ws
$ cd src
```

To create a branch and switch to it at the same time, you can run the git checkout command with the -b switch:

```
$ git checkout -b feature9
Switched to a new branch 'feature9'
```

Now use the __catkin_create_pkg__ script to create a new package called __my_first_package__ which depends on std_msgs, sr_ronex_msgs, sr_ronex_utilities, dynamic_reconfigure, roscpp, and rospy.

```
$ catkin_create_pkg my_first_package std_msgs sr_ronex_msgs sr_ronex_utilities dynamic_reconfigure roscpp rospy
```

This will create a __my_first_package__ folder which contains a [[package.xml|http://wiki.ros.org/catkin/package.xml]] and a [[CMakeLists.txt|http://wiki.ros.org/catkin/CMakeLists.txt]], which have been partially filled out with the information you gave catkin_create_pkg.

# Writing the Source Code

For this tutorial, we simply copy __sr_ronex_flash_LED_with_PWM.cpp__ from the __sr_ronex_examples__ package to the __src__ folder, and rename it to __sr_ronex_flash_LED_with_PWM_2.cpp__.

```
$ cd ~/ShadowRobot/sr_ronex_ws/src/my_first_package
$ cp ../sr_ronex_examples/src/sr_ronex_flash_LED_with_PWM.cpp src/sr_ronex_flash_LED_with_PWM_2.cpp
```

Edit the file (i.e., __sr_ronex_flash_LED_with_PWM_2.cpp__) and change the node name we give to `ros::init`.

```c++
int main(int argc, char **argv)
{
  // Initialize ROS with a unique node name.
  ros::init(argc, argv, "sr_ronex_flash_LED_with_PWM_2");
  
  // Create a handle to this process' node. 
  ros::NodeHandle n;
```

In __sr_ronex_flash_LED_with_PWM_2.cpp__, we use the advertise() function to tell ROS that we want to publish on a given topic name. Note that this version of advertise is a templated convenience function.

```c++
void flash_LED( ros::NodeHandle& n, const std::string& topic )
{
  ros::Publisher pub = n.advertise<sr_ronex_msgs::PWM>( topic, 1000 );

  // .........
}
```

Of course, we have to tell the compiler where it can find the definition of `sr_ronex_msgs::PWM`.

```c++
#include "sr_ronex_msgs/PWM.h"
```

You can find file __PWM.msg__ in the following folder.

```
$ cd ~/ShadowRobot/sr_ronex_ws/src/sr_ronex_msgs/msg
$ cat PWM.msg 
uint16 pwm_period      #PWM period is pwm_period / clock_speed
uint16 pwm_on_time_0   # On time is pwm_on_time_0 / clock speed
uint16 pwm_on_time_1   # on time for 2nd output of the PWM module
```

# Customizing Your Package

Follow [[this instruction|http://wiki.ros.org/ROS/Tutorials/catkin/CreatingPackage#Customizing_the_package.xml]] to customize the package.xml.

## Customizing the CMakeLists.txt

Declare things to be passed to dependent projects. You must invoke catkin_package() before adding any targets (libraries and executables). The reason is because catkin_package() will change the location where the targets are built.

```
catkin_package(
  CATKIN_DEPENDS dynamic_reconfigure roscpp rospy sr_ronex_msgs sr_ronex_utilities std_msgs
)
```

Add the following lines to the end of __CMakeLists.txt__.

```
add_executable(sr_ronex_flash_LED_with_PWM_2 ${PROJECT_SOURCE_DIR}/src/sr_ronex_flash_LED_with_PWM_2.cpp)
add_dependencies(sr_ronex_flash_LED_with_PWM_2 sr_ronex_msgs_gencpp ${PROJECT_NAME}_gencfg)
target_link_libraries(sr_ronex_flash_LED_with_PWM_2 ${catkin_LIBRARIES})
```

# Running the code

Change directories to your RoNeX workspace, and compile the code.

```
$ cd ~/ShadowRobot/sr_ronex_ws
$ catkin_make
```

Now use __rosrun__ to run the code (after starting __roscore__ in another terminal).

```
$ source devel/setup.bash
$ rosrun my_first_package sr_ronex_flash_LED_with_PWM_2
```

Check [[the PWM tutorial|Flash-a-LED-light-using-PWM-(CPP)]] for more information about how to set the experiment etc.

If you want to use __roslaunch__ instead of __rosrun__, create a launch file.

```
$ cd ~/ShadowRobot/sr_ronex_ws/src/my_first_package/
$ mkdir launch/
```

Create launch file __sr_ronex_flash_LED_with_PWM_2.launch__, and place it inside the __launch__ folder.

```
<launch>
  <node name="sr_ronex_flash_LED_with_PWM_2" pkg="my_first_package" type="sr_ronex_flash_LED_with_PWM_2" output="screen"/>
</launch>
```

Now you can use __roslaunch__ to run the code.

```
$ roslaunch my_first_package sr_ronex_flash_LED_with_PWM_2.launch
```

If you are happy with everything, it is now time to git check in files inside `~/ShadowRobot/sr_ronex_ws/src/my_first_package/` and then merge the new git branch (i.e., branch __feature9__ we created earlier) with the original git branch.