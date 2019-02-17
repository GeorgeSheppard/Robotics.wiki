The encoders are extraordinarily difficult to set up on a pc, it is much easier to just use the lab computer, unless you hate yourself. 
# On lab pc  
# Bottom Encoders  
To connect to the bottom encoders just connect the circuit board on the bottom of the swing to the lab pc (there are usb extenders around), then make sure you add the path of the libraries so python can access them. For this project these libraries are all contained in the /hidlibs/ folder. From the interface.py file it should be clear how these folders are added to the path (sys.path.insert) (make sure you run interface.py from the right directory otherwise import won't work).  

# Top Encoder  
To connect the top encoder there is a box containing a component that interfaces with it. This box should be powered using the power supply also in the lab with 6.5 V (any less will give false readings). This box can then be connected to the pc, once again will need the correct libraries but these are contained in the /hidlibs/ folder.

# On your own pc (linux)  
# Bottom Encoders  

**This doesn't work fully work, I would advise to not do this as it will just wind you up.**  
This tutorial may or may not be close to how you get the bottom encoders to work on a pc other than the lab one. I would advise just using the lab pc, it will save you a lot of time, you can edit code on your own pc then just use git to transfer it easily.  

  
## Install Hidapi:
Full tutorial on    
https://github.com/signal11/hidapi  

Or can follow summary here:  
First cd to directory you want to install it (I used documents):  
> `cd Documents`  

Then clone the repository:  
> `git clone https://github.com/signal11/hidapi`  

Then run this:    
> `sudo apt-get install libudev-dev libusb-1.0-0-dev libfox-1.6-dev`  

Then this:    
> `sudo apt-get install autotools-dev autoconf automake libtool`  

Then this:  
> `./bootstrap`  
> `./configure`  
> `make`  
> `make install`  

**May need this, not sure:**  
Not sure if this makes a difference or not, but may need to link the shared objects, first check where Hidapi is installed, for me in /usr/local/lib, in this directory the shared objects associated with Hidapi can be found.  
First check that this directory is included in the path, I added this:  
> `export LD_LIBRARY_PATH=/usr/local/lib`  

Then connect the libraries via:  
> `sudo ldconfig`  


## Install MCP2210:  
Take a folder named 'hidlibs' from the lab computer, it should contain two subfolders named 'hid' and 'mcp2210'.  
Place this folder alongside the script you are running that needs to access it, aka hingeencoder.py. This is important as other versions of hid and mcp2210 are not modified so will **not** work.  

If everything is setup as expected then your directory should look like this:  
```
.  
+-- hingeencoder.py  
+-- hidlibs  
|   +-- hid  
|   |   +-- __init__.py  
|   |   +-- __init__.pyc  
|   +-- mcp2210  
|   |   +-- __init__.py
|   |   +-- __init__.pyc
|   |   +-- device.py  
|   |   +-- device.pyc  
|   |   +-- commands.py    
|   |   +-- commands.pyc  
```  

To check the installation is setup correctly run the following from the same level as the hingeencoder file:  
> `python2.7`  

Then inside the interactive terminal:  
> `import sys`  
> `sys.path.insert(1, 'hidlibs')`  
> `from mcp2210 import MCP2210`  
> `import hid`  
> `hid.enumerate()`    

There should be no errors, and the enumerate should list all devices connected.


## Udev rules:  
To allow your pc to talk to the device you need to add a Udev rule, so first change directory to where udev rules are on your pc, for Ubuntu this was:    
> `cd /etc/udev/rules.d`  

Then create a new file to place the rule into:  
> `sudo nano 10-local.rules`  

Inside this file place the following:  
> `ACTION=="add", ATTRS{idVendor}=="04d8", ATTRS{idProduct}=="00de", MODE="0666"`  

The idVendor and idProduct are the product and vendor id and can be changed for allowing different devices.


