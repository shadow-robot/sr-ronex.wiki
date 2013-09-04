**Description of the steps that were taken to catkinize sr-ronex-dev stack**

_Software used_
* Ubuntu 12.04 LTS
* ROS hydro
* branched sr-ronex-dev from F-multiple-modules

_Steps_

* Create a workspace folder to contain all packages of a stack and create a src folder there
 e.g.  sr_ronex_ws/src

* cd to the main folder (sr_ronex_ws) and run catkin_make. This will create some subfolders and files for cmake

* cd to src subfolder, git clone any stack you want to catkinize and run catkinize_stack           
e.g                                                                     
git clone https://github.com/shadow-robot/sr-ronex-dev.git sr_ronex                      
catkinize_stack sr_ronex 1.0.0

* catkinize_stack will backup old CMakeLists.txt and manifest.xml and create new CMakeLists.txt files and package.xml

* catkinize_stack will create a subfolder with the same name as the stack's folder e.g. /sr_ronex/sr_ronex
and put there a package.xml that replaces stack.xml. The latter is backed-up on its previous location

* in order to follow the filesystem conventions for catkin move contents of sr_ronex_ws/sr_ronex to sr_ronex_ws/src
and delete sr_ronex_ws/sr_ronex

_CMakeLists.txt_

* since sr_common_msg contains messages edit its CMakeLists.txt like so

  1. add message_generation in find_package      :   
  find_package(catkin REQUIRED COMPONENTS message_generation std_msgs sensor_msgs)
  2. modify add_message_files like so     :    
  add_message_files(FILES BoolArray.msg GeneralIOState.msg PWM.msg)       
  3. modify catkin_package like so    :    
  catkin_package(CATKIN_DEPENDS message_runtime std_msgs sensor_msgs)      
  4. modify generate_messages like so    :    
  generate_messages(DEPENDENCIES std_msgs sensor_msgs)   

_package.xml_
* in all package.xml files modify maintainer field to put email address in quotation marks :              
< <maintainer email="software@shadowrobot.com">Toni Oliver</maintainer> >



_References_

[http://wiki.ros.org/catkin](http://wiki.ros.org/catkin)

[http://wiki.ros.org/catkin_or_rosbuild](http://wiki.ros.org/catkin_or_rosbuild)

[http://wiki.ros.org/catkin/migrating_from_rosbuild](http://wiki.ros.org/catkin_or_rosbuild)