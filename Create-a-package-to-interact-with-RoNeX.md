Suppose that you want to create a package called `my_first_package` to interact with RoNeX.

Change directories to the __src__ directory (i.e., THE SOURCE SPACE) in your RoNeX workspace:

```
$ cd ~/ShadowRobot/sr_ronex_ws
$ cd src
```

To create a branch and switch to it at the same time, you can run the git checkout command with the -b switch:

```
$ git checkout -b feature9
Switched to a new branch 'feature9'
```

Add `<run_depend>my_first_package</run_depend>` to __sr_ronex/package.xml__. Afterwards, the xml file should looks like this.

```xml
  <!-- Dependencies needed after this package is compiled. -->
  <run_depend>sr_ronex_launch</run_depend>
  <run_depend>sr_ronex_transmissions</run_depend>
  <run_depend>sr_ronex_msgs</run_depend>
  <run_depend>sr_ronex_controllers</run_depend>
  <run_depend>sr_ronex_drivers</run_depend>
  <run_depend>sr_ronex_hardware_interface</run_depend>
  <run_depend>sr_ronex_external_protocol</run_depend>
  <run_depend>sr_ronex_examples</run_depend>
  <run_depend>my_first_package</run_depend>

  <!-- Dependencies needed only for running tests. -->
</package>
```