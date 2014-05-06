This page will walk you through basic command line interactions with your RoNeX GIO module.

### Echoing topic data to the command line

The rostopic echo command is very useful when you want to display data on a topic and a quick and easy manner. For example, we can display the state of each of the different channels on the GIO module using the following command:

`$ rostopic echo /ronex/general_io/12/state`