You can give aliases (i.e., pseudonyms) to your RoNeX modules (such as General I/O modules). An alias will be used as a unique identifier for one specific RoNeX module instead of its serial number.

# Set an alias for a RoNeX module

Start a roscore in a terminal:

```
$ roscore
```

Then in another terminal, set the RoNeX module to use the alias `test_ronex`. In the following command, we use `1234` as the serial number - replace it with your own.

```
$ rosparam set /ronex/mapping/1234 "test_ronex"
```