First, install the Hidapi library:  
Change directory to where you want to install it  
> `cd {directory}`  

1. Clone the repository  
git clone https://github.com/apmorton/pyhidapi.git  

2. Setup the repository  
> `cd pyhidapi`  

> `python2.7 setup.py install`  

Install Hidapi:
Follow tutorial on  
https://github.com/signal11/hidapi

Install MCP2210:  
Take a folder named 'hidlibs' from the lab computer, it should contain two subfolders named 'hid' and 'mcp2210'.  
Place this folder alongside the script you are running that needs to access it, aka hingeencoder.py. This is important as other versions of hid and mcp2210 are not modified so will **not** work.

Udev rules:
 


