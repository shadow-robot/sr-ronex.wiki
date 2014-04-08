This example demonstrates how to flash an LED using [PWM (Pulse Width Modulation)](http://www.acroname.com/robotics/info/concepts/pwm.html) by varying duty cycle (i.e., the amount of time in the period that the pulse is active or high).

Note that General I/O (GIO) module consists of one GIO Node board and one GIO Peripheral board, so there are 12 digital I/O channels (a GIO Node board has 6 digital I/O channels, a GIO Peripheral board has also 6 digital I/O channels). PWM is available on all 12 digital channels.

For this example, we assume that the LED is connected to digital channel 0.

# The code
First change directories to your __sr_ronex_examples__ package.

```
$ roscd sr_ronex_examples/
```


C++ file __sr_ronex_flash_LED_with_PWM.cpp__ is located inside the __src__ directory.

```c++
#include <ros/ros.h>
#include "sr_ronex_msgs/PWM.h"

void flash_LED( ros::NodeHandle& n, const std::string& topic )
{
  ros::Publisher pub = n.advertise<sr_ronex_msgs::PWM>( topic, 1000 );
  short unsigned int pwm_period = 320;
  short unsigned int pwm_on_time_0 = pwm_period;
  short unsigned int pwm_on_time_1 = 0;
  
  ros::Rate loop_rate(100); 
  while ( ros::ok() )
  {   
    pwm_on_time_0 -= 10;
    if (pwm_on_time_0 == 0 || pwm_on_time_0 > pwm_period)
      pwm_on_time_0 = pwm_period;
    sr_ronex_msgs::PWM msg;
    msg.pwm_period    = pwm_period;
    msg.pwm_on_time_0 = pwm_on_time_0;
    msg.pwm_on_time_1 = pwm_on_time_1;
    pub.publish(msg);   
    ros::spinOnce();
    loop_rate.sleep();
  }
}

int main(int argc, char **argv)
{
  ros::init(argc, argv, "sr_ronex_flash_LED_with_PWM");
  ros::NodeHandle n;
  std::string topic = "/ronex/general_io/12/command/pwm/0"; 
  flash_LED( n, topic );
  return 0;
}
```

## The Code Explained
Now lets have a look at the code:

```c++
#include <ros/ros.h>
#include "sr_ronex_msgs/PWM.h"
```
First we load import appropriate modules and messages,  including the standard ros.h header to create a ros node and get access to the topics, sleep function etc and the PWM message format we're going to publish.

```c++
int main(int argc, char **argv)
{
  ros::init(argc, argv, "sr_ronex_flash_LED_with_PWM");
  ros::NodeHandle n;
  std::string topic = "/ronex/general_io/12/command/pwm/0"; 
  flash_LED( n, topic );
  return 0;
}
```
In the main function (at the bottom of the file) we initialise the ROS node that will publish the messages, and add a handle to this node. We then set up the topic to be published to (we assume the LED is connected to digital channel 0), then call the function to flash the LED.

For simplicity, in this example we hard code the ronex id (12), and you will need to change it to correspond to that of your RoNeX GIO module. To make this example more robust, the path to the first connected device could be retrieved from the parameter server. To learn how to do this you can follow the  [[Parse Parameter Server (CPP) Tutorial|Parse Parameter Server (CPP)]].


```c++
void flash_LED( ros::NodeHandle& n, const std::string& topic )
{
  ros::Publisher pub = n.advertise<sr_ronex_msgs::PWM>( topic, 1000 );
  short unsigned int pwm_period = 320;
  short unsigned int pwm_on_time_0 = pwm_period;
  short unsigned int pwm_on_time_1 = 0;
```
The handle to the node we created in the main function and the name of the topic to be published to is passed to the flash_LED function from the main function. The publisher is then initialised, with message format PWM, the topic name passed from main, and a queue size of 1000. We set the PWM period to 320, and then the on time for channel 0 to the same value. This means corresponds to a 100% duty cycle, meaning the LED will receive full power. Channel 1 is not used, so we set the on time to 0. 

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
$ roslaunch sr_ronex_examples sr_ronex_flash_LED_with_PWM.launch
```

Note that all digital I/O channels are inputs by default. Therefore, in order to flash the LED light, we have to make sure that it is used as an output instead. The easiest way is to use [[GUI|Dynamic Reconfigure GUI]] and set `input_mode_0` to `false`.

```
$ rosrun rqt_reconfigure rqt_reconfigure
```

Configuration parameters of a ronex module can also be set from a user-defined [[launchfile|Ronex params launchfile]]. For example, the following code turns on the output mode for the digital I/O pin number 0 on the General I/O module with ronex id 2.

```
<launch>
...
<node pkg="dynamic_reconfigure" type="dynparam" name="dynparam_i2" args="set /ronex/general_io/2 input_mode_0 false" />
...
</launch>
```

Now you should be able to see the flashing light.