This page will tell you everything you'll need to know to get started with your new GIO module, including the interfaces provided and various ways to interact with the module through said interfaces. 

### Precursor: General RoNeX Setup

Before starting with the GIO module, you will need to run through the General RoNeX setup procedures in the sections listed below:

[[Setting up your computer|Setting-up-your-computer]]

[[Launching the RoNeX driver|Launching-the-ronex-driver]]

[[Overview of the system|Overview-of-the-system]]

### GIO Overview

Once you've set up your system and launched the driver, you can start to familiarise yourself with the GIO module. The driver launch process is universal, it will automatically detect the modules present on the bus and activate the appropriate interfaces.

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

3. This tutorial shows how to access and adjust various system parameters from your program:

[[Access the General I/O module(s) listed in the parameter server|Parse-Parameter-Server-(Python)-(andy-draft)]]

4. This 

[[Changing the configuration|Dynamic-Reconfigure-Python]]