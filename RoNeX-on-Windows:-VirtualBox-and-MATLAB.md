This tutorial shows how to interact with RoNeX from MATLAB with minimal prior knowledge of Linux and ROS. RoNeX drivers run on Ubuntu within a VirtualBox virtual machine (A pre-configured VM image is available for download) so a native Linux install is not required. We use the MATLAB ROS support package under MATLAB R2013a or R2013b to send/receive data from RoNeX and process it in MATLAB. 

### Installing VirtualBox + RoNeX Image

First download + install virtualbox 
[[https://www.virtualbox.org/wiki/Downloads]]

Next download our Virtual Machine image, which has Ubuntu, ROS and RoNeX drivers pre-installed.
[[https://whereweputourimage.com]]


### Configure VirtualBox

Import Appliance, OVF image file.

Configure both internet connection network device and Ethercat connection ronex device to bridged adapter mode.

### Install MATLAB + ROS toolbox

To interact with ROS you will require MATLAB R2013a or R2013b. If you don't have MATLAB already, you can head over to the Mathworks website to find out how to get it:

[[http://www.mathworks.com/]]

Once MATLAB is set up, you will need to set up ROS support by downloading it from here:

[[http://www.mathworks.com/hardware-support/robot-operating-system.html]]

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
