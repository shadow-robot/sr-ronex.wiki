# Set an alias for your RoNeX

To be able to run this example, you'll need to setup an alias for your RoNeX. This alias will be used as a unique identifier for your RoNeX instead of its serial number. For this, start a roscore in an opened terminal:

```
$ roscore
```

Then in another terminal, set your RoNeX to use the alias `test_ronex`. In the following command, we use `1234` as the serial number - replace it with your own.

```
$ rosparam set /ronex/mapping/1234 "test_ronex"
```
