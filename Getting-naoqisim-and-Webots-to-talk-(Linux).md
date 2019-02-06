1. Install naoqisim-master (following the github's instructions) and webots. Ensure the Aldebaran folder is also installed (unsure if required).
(if any errors occur consult James' bash, may need to define an extra environment variable)

2. To connect to the robot/simulation, two different environment variables are required. You will need both pynaoqi 1.14.5 and pynaoqi 2.1.4 downloaded somewhere. (can be downloaded from the NAO website/resources)

Connect to Robot:  
`export PYTHONPATH=${PYTHONPATH}:/home/james/Desktop/pynaoqi-1-14-5`

Connect to Webots:  
`export PYTHONPATH=${PYTHONPATH}:/home/james/Desktop/pynaoqi-2-1-4`
`export LD_LIBRARY_PATH="/home/james/naoqisim-master/aldebaran/simulator-sdk/lib"`

3. Open up the world naoqisim.wbt in the naoqisim folder. Wait for it to finish initialising

4. Open Python - code should now work.


NOTES:  
The LD_LIBRARY_PATH variable in bash will prevent the libboost error.
Change the directories to whatever your directory actually is.

