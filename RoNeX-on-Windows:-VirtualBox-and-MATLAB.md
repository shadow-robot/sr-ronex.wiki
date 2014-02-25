This tutorial shows how to interact with RoNeX from MATLAB with minimal prior knowledge of Linux and ROS. RoNeX drivers run on Ubuntu within a VirtualBox virtual machine (A pre-configured VM image is available for download) so a native Linux install is not required.

### Installing VirtualBox + RoNeX Image
### Install MATLAB + ROS toolbox
### Configure VirtualBox Networking
Set both your internet connection network device and Ethercat connection ronex device to bridged adapter mode.
### Configure ROS inside Virtual Machine
Set ROS hostname and master uri according to the ip set by the virtual machine.
### Hardware Configuration
Connect potentiometer to Analogue channel 0.
### MATLAB Code
The MATLAB code below starts a RoNeX node and subscriber to receive RoNeX data.

```matlab
%% Create a Subscriber.
% Create a new node and connect it to the master.
% Type help rosmatlab.node in MATLAB to get more info about it.
%node = rosmatlab.node('my_data_listener_node','http://localhost:11311');
node = rosmatlab.node('my_data_listener_node','http://192.168.0.14:11311');
% Add a subscriber to a topic named my_data to the node to receive message of type std_msgs/Int16MultiArray.
subscriber = rosmatlab.subscriber('/ronex/general_io/12/state','sr_ronex_msgs/GeneralIOState',10,node);
% Set my_function to execute when a valid message is published.
subscriber.setOnNewMessageListeners({@my_function});
%% Keep the node alive for a while.
i = 'a';
while i ~= 'q'
    i = input('q to quit', 's')
end

%% Remove the subscriber from the node.
node.removeSubscriber(subscriber);

%% Clean up workspace.
clear;
```


```matlab
function my_function(message)
mydata = message.getAnalogue();
disp (mydata(1));
end
```

### Execute Programs
Start ROS + RoNeX drivers:

Start MATLAB Code:
