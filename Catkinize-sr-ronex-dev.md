<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Strict//EN"
 "http://www.w3.org/TR/xhtml1/DTD/xhtml1-strict.dtd">
<html xmlns="http://www.w3.org/1999/xhtml">
<head>
 <title>Catkine sr_ronex</title>
  <meta http-equiv="Content-Type"
   content="text/html; charset=utf-8"/>
</head>

<body>

<h2><b>Description of the steps that were taken to catkinize sr-ronex-dev stack</b></h2>

<h3>Software used</h3>
<p>
 <ul>
  <li>Ubuntu 12.04 LTS</li>
  <li>branched sr-ronex-dev from F-multiple-modules branch</li>
  <li>ros-hydro-desktop-full</li>
  <li>ros-hydro-pr2-controller-interface</li>
  <li>ros-hydro-pr2-ethercat-drivers</li>
  <li>ros-hydro-pr2-hardware-interface</li>
  <li>ros-hydro-pr2-common</li>
</ul>
</p>

<h3>Steps taken</h3>
<p>
 <ul>
  <li>Create a workspace folder to contain all packages of a stack and create a src folder there e.g.<br>
  sr_ronex_ws/src<br></li>
  <li>cd to the main folder (sr_ronex_ws) and run catkin_make. This will create some subfolders and files for cmake</li>
  <li>cd to src subfolder, git clone any stack you want to catkinize and run catkinize_stack e.g<br>
   <code>git clone https://github.com/shadow-robot/sr-ronex-dev.git sr_ronex</code><br>
   <code>catkinize_stack sr_ronex 1.0.0</code><br></li>
  <li>catkinize_stack will backup old CMakeLists.txt and manifest.xml and create new CMakeLists.txt files and package.xml</li>
  <li>catkinize_stack will create a subfolder with the same name as the stack's folder e.g. /sr_ronex/sr_ronex
   and put there a package.xml that replaces stack.xml. The latter is backed-up on its previous location<br>
   in order to follow the filesystem conventions for catkin move contents of sr_ronex_ws/sr_ronex to sr_ronex_ws/src
   and delete sr_ronex_ws/sr_ronex</li>
 </ul>
</p>

<h3>CMakeLists.txt</h3>
<p>
 <ul>
  <li>since sr_common_msg contains messages edit its CMakeLists.txt like so<br>
  <ol>
   <li>add message_generation in find_package :<br>
    <code>find_package(catkin REQUIRED COMPONENTS message_generation std_msgs sensor_msgs)</code></li>
   <li>modify add_message_files like so :<br>
    <code>add_message_files(FILES BoolArray.msg GeneralIOState.msg PWM.msg)</code></li>
   <li>modify catkin_package like so :<br>
    <code>catkin_package(CATKIN_DEPENDS message_runtime std_msgs sensor_msgs)</code></li>
   <li>modify generate_messages like so :<br>
    <code>generate_messages(DEPENDENCIES std_msgs sensor_msgs)</code></li>
  </ol><br></li>
  <li>sr_ronex_ethercat_drivers has a cfg file so the following line was required<br>
   generate_dynamic_reconfigure_options(cfg/GeneralIO.cfg)<br>
   also the following changes were required at GeneralIO.cfg file<br>
   Remove <code>import roslib;roslib.load_manifest(PACKAGE)"</code><br>
   Change <code>from dynamic_reconfigure.parameter_generator import *</code><br>
   to <code>from dynamic_reconfigure.parameter_generator_catkin import *</code></li>
  <li>sr_ronex_ethercat_drivers also contains tests that use rostest and depend on gtest.
   These lines are needed for any package that contains tests.<br>
   <code>add_rostest_gtest(test_ethercat_drivers test/test_ethercat_drivers.test test/test_ethercat_drivers.cpp)</code><br>
   <code>target_link_libraries(test_ethercat_drivers ${PROJECT_NAME} ${GTEST_LIBRARIES})</code></li>
  <li>for projects using sr_common_msgs, include the dependency to auto-generated component sr_common_msgs_gencpp<br>
   <code>add_dependencies(sr_ronex_controllers sr_common_msgs_gencpp)</code><br>
   <code>add_dependencies(sr_ronex_ethercat_drivers sr_common_msgs_gencpp)</code></li>
 </ul>
</p>

<h3>package.xml</h3>
<p>
 <ul>
  <li>in all package.xml files modify maintainer field to put email address in quotation marks :<br>
   <code>&lt;maintainer email="software@shadowrobot.com"&gt;Toni Oliver&lt;/maintainer&gt;</code></li>
  <li>for any package that uses tests add this line<br>
   <code>&lt;test_depend&gt;gtest&lt;/test_depend&gt;</code><br>
   <code>&lt;build_depend&gt;rostest&lt;/build_depend&gt;</code></li>
  <li>for any package that uses dynamic_reconfigure add these lines<br>
   <code>&lt;build_depend&gt;dynamic_reconfigure&lt;/build_depend&gt;</code><br>
   <code>&lt;run_depend&gt;dynamic_reconfigure&lt;/run_depend&gt;</code></li>
 </ul>
</p>

<h3>References</h3>
<p>
 <a href="http://wiki.ros.org/catkin/conceptual_overview" target="_blank">Catkin conceptual overview</a><br>
 <a href="http://wiki.ros.org/catkin" target="_blank">Description of catkin</a><br>
 <a href="http://wiki.ros.org/catkin_or_rosbuild" target="_blank">Differences between catkin and rosbuild</a><br>
 <a href="http://wiki.ros.org/catkin/migrating_from_rosbuild" target="_blank">Migrating from rosbuild</a><br>
</p>

<html>
<body>
