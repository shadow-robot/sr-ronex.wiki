This wiki contains documentation about your RoNeX. If you can't find the information you are looking for, [please let us know](https://github.com/shadow-robot/sr-ronex/issues?state=open "RoNeX Issues")!

##### Table of Contents
 - [Setting up your environment](#Setting up your environment)
 - [Launching the RoNeX driver](#Launching the RoNeX driver)
 - [Overview of the system](#Overview of the system)
 - [Working with the RoNeX](#Working with the RoNeX)

## Setting up your environment
The current RoNeX driver is based on [ROS](http://www.ros.org "ROS"). We recommend installing the [ROS Hydro](http://wiki.ros.org/hydro/Installation/Ubuntu "Installing ROS Hydro") on Ubuntu Linux.

### Installing the drivers for ROS Hydro
This is the **easiest and recommended way** to install the RoNeX drivers. To install the drivers and their dependencies, simply run:

```
 > sudo apt-get install ros-hydro-sr-ronex
```

### Installing the drivers for ROS Groovy
Due to some changes to the pr2 code base that were integrated in ROS Hydro only, if you want to use RoNeX with ROS Groovy, you'll have to install it from sources. This is a more time consuming approach. If you need to go down this route, please follow [[these instructions|Groovy Install]].

## Launching the RoNeX driver
To start the driver, you'll need elevated permissions. Run:

```
 > sudo -s
 > roslaunch sr_ronex_launch sr_ronex.launch
```

By default the driver is looking for the RoNeX on **eth0**. If you want to start it another interface, you can prefix the launch command with the correct ethercat port:

```
 > ETHERCAT_PORT=eth1 roslaunch sr_ronex_launch sr_ronex.launch
```

## Overview of the system
### Available parameters

### Available topics
#### Published topics

#### Subscribed topics

## Working with the RoNeX

Please go to the [[Tutorials|Tutorials]] wiki page for examples on how to interact with the RoNeX.
