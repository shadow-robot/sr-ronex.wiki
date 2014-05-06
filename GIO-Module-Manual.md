This page will tell you everything you'll need to know to get started with your new GIO module, including the interfaces provided and various ways to interact with the module through said interfaces. 

### Precursor: General RoNeX Setup

Before starting with the GIO module, you will need to run through the General RoNeX setup procedures in the sections listed below:

How to install Ubuntu, ROS and the RoNeX packages on your machine and configure them correctly:

[[Setting up your computer|Setting-up-your-computer]]

How to launch the RoNeX driver (this process is universal, it will automatically detect the modules present on the bus and activate the appropriate interfaces):

[[Launching the RoNeX driver|Launching-the-ronex-driver]]

An overview of the interfaces the RoNeX system provides, regardless of which functional modules you have connected:

[[Overview of the system|Overview-of-the-system]]

### GIO Overview

Once you've set up your system and launched the driver, you can start to familiarise yourself with the GIO module.

First of all let's have a look through the interfaces the GIO module provides in the [[GIO Module System Overview|GIO-Module-System-Overview]].

### Command Line Interactions

We can access these interfaces using ROS's command line tools, as described on the [[GIO Module Command Line|GIO-Module-Command-Line]] page.

### ROS GUI Interactions

There are a number of tools included in the rqt_gui packages, that allow us to interact with RoNeX through the standard ROS GUI, without having to go through typing out the terminal commands repeatedly. A brief introduction into using these tools can be found on the [[GIO Module GUI|GIO-Module-GUI]] page.

### Interacting with the GIO from a Python program

Now we're familiar with the basic operation of the GIO module from the command line and GUI, we can take a step to automate the interactions by writing them into a program. This section covers Python scripting, while the following section is for C++. While coding in Python is sometimes simpler, it is mainly down to user preference when selecting which language to use.

1. This tutorial shows you how to use a PWM module to to flash an LED connected to your GIO module:

[[Flash an LED using PWM|Flash-an-LED-using-PWM-(Python)-(andy-draft)]]

2. This tutorial shows how to read data from the analogue channels into your program:

[[Read data from analogue input device(s)|Read-Analogue-Data-(Python)-(andy-draft)]]

3. This tutorial shows how to access data relating to your GIO module on the ROS parameter server, from within your program:

[[Access the General I/O module(s) listed in the parameter server|Parse-Parameter-Server-(Python)-(andy-draft)]]

4. This tutorial shows how to dynamically change the configuration of your GIO module such as setting digital channels as inputs or outputs, from your program:

[[Changing the configuration|Dynamic-Reconfigure-Python]]


### Interacting with the GIO from a C++ program

This section covers interacting with your GIO module from a C++ program.

1. This tutorial shows you how to use a PWM module to to flash an LED connected to your GIO module:

[[Flash an LED using PWM|Flash-an-LED-using-PWM-(CPP)-(andy-draft)]]

2. This tutorial shows how to read data from the analogue channels into your program:

[[Read data from analogue input device(s)|Read-Analogue-Data-(CPP)-(andy-draft)]]

3. This tutorial shows how to access data relating to your GIO module on the ROS parameter server, from within your program:

[[Access the General I/O module(s) listed in the parameter server|Parse-Parameter-Server-(CPP)-(andy-draft)]]

4. This tutorial shows how to dynamically change the configuration of your GIO module such as setting digital channels as inputs or outputs, from your program:

[[Changing the configuration|Dynamic-Reconfigure-CPP]]