This tutorial shows how you can access RoNex data directly from a controller.

As input, we use here a potentiometer (a three-terminal resistor with a sliding contact that forms an adjustable voltage divider). And it is connected to the first analogue sampling channel (i.e., index 0) on the General I/O module with [[alias|Using-aliases-with-your-RoNeX]] "test_ronex". 

Files belonging to this tutorial can be found in the **sr_ronex_examples** package.

 - *model/simple_robot.urdf*: a description of the robot
 - *launch/sr_ronex_simple_controller.launch*: a launch file to start the drivers, the controllers, and a few utils.
 - *config/data_access_controller.yaml*: the parameter settings.

For a detailed desription of how these files are use, please read this tutorial: [[Control a Joint Based Robot with RoNeX|Control-a-Joint-Based-Robot-with-RoNeX]].

