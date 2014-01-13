### References
The main install procedure has been take from:

[Setting up Hydro on RaspberryPi](http://wiki.ros.org/ROSberryPi/Setting%20up%20Hydro%20on%20RaspberryPi)

It is reproduced here with some slight changes to have full step by step procedure.

### Raspberry Pi hardware version
This procedure has been tested on a Raspberry Pi with 256 MB RAM.

### Install Raspbian
* Start with NOOBS. There are several ways to do this, and plenty of tutorials on the internet.
* Install Raspbian from NOOBS.

### Tweaks to the OS
On a 256 MB RAM board, we will need to maximise the available RAM and increase the swap size to succeed in the compilation of the necessary packages.

* Reduce GPU memory size to allow more ram  http://elinux.org/RPi_config.txt#Memory

```
sudo nano /boot/config.txt

then edit
gpu_mem=16
```

* Change the size of the swap space in /etc/dphys-swapfile to 500MB (for compilation at least. It could be set back to 100 MB afterwards)

```
sudo nano /etc/dphys-swapfile
```


* It is also possible to overclock the arm processor:

```
sudo nano /boot/config.txt

then edit
arm_freq=800
```
