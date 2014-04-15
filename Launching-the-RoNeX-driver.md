To start the driver, you'll need elevated permissions. Run:

```
 > sudo -s
 > roslaunch sr_ronex_launch sr_ronex.launch
```

By default the driver is looking for the RoNeX on **eth0**. If you want to start it another interface, you can prefix the launch command with the correct ethercat port:

```
 > roslaunch sr_ronex_launch sr_ronex.launch ethercat_port:=eth1
```
