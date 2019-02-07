Install Hidapi:
Follow tutorial on  
https://github.com/signal11/hidapi  


Install MCP2210:  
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

Udev rules:
 


