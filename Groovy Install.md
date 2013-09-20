 We assume you've installed ROS groovy [following those instructions](http://wiki.ros.org/groovy/Installation/Ubuntu).

 - You'll need to install the following packages to be able to build from source.

```
> sudo apt-get install python-rosdep python-wstool build-essential
> sudo rosdep init
> rosdep update
```

 - First you'll need to create a catkin workspace to download and compile the different packages. This directory can be placed wherever you want. We'll use `~/catkin_ws` for this step by step.

```
 > mkdir -p ~/catkin_ws/src
 > cd ~/catkin_ws/src
 > wstool init
 > wstool merge ~/Downloads/ronex-groovy.rosinstall
 > wstool update
 rosdep install --from-paths src --ignore-src --rosdistro groovy -y
```
