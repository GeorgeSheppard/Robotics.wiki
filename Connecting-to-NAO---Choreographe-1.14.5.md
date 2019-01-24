How I successfully connected to NAO in Choreographe 1.14.5
(Windows 10, two Ethernet cables, the TalkTalk router, USB adapter to Ethernet)

There are three ways to do this:
### A) Laptop AND NAO wired to router
i) Plug the laptop and NAO into the router via Ethernet (tested using the LAN1 and LAN2 ports)  
ii) Make sure router is on. Press WLAN button on side.

### B) ONLY laptop wired to router
i) Connect only the laptop to the router via Ethernet (tested on LAN1 port)  
ii) Set the router to WLAN mode. NAO will automatically connect to the router.

### C) Laptop wired directly to NAO
i) Plug the Ethernet cable into both NAO and the laptop  

After this NAO _should_ appear in Choreographe, though will occasionally disconnect sporadically.  
It will have both a local and a wireless address - use the wireless in case B, else use the wired.
(The IP's currently are 192.168.1.2 for local, 192.168.1.3 for wireless)

Default port is always 9559.
