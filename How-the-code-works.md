# /Code/  
There are three main files in this folder: interface, robot_interface, and encoder_interface. Robot_interface is responsible for collecting values from the robot and controlling it, encoder_interface is responsible for collecting values from the bottom and top hinge encoders, and interface is responsible for connecting these both together while adding additional methods for storing data, reading data, putting data through an algorithm, and testing.  

Depending on the setup mode at the top of the interface file, this interface can be used for Testing algorithms using old data, collecting new data in the lab and using the algorithm, or any combination of these two. The different modes will either connect to the real components (robot and encoders), or will connect to a fake version of them mocked in Training_functions. This means that everything that can be done in lab, can also be done at home, except connecting to the real components obviously.  

If run in it's real mode, it will collect data a specified amount of times per second, place these values through the algorithm which may change the position of the robot etc, and then write the data to a file in the Output_data folder. In testing mode it will load a specified file from Output_data, and run it line by line through the algorithm, by placing prints in the algorithm you will then be able to see if your algorithm functions as you want it to. Additionally, it will overwrite the position column of the file being used as the data source, this means that if you then run any plots from analysis you are able to see if your code reacts to different scenarios as you would expect it to. This is very useful as it means by the time you test it on nao you know if all the logic is correct. If you are away from lab then the hinge encoder values and values for the robot will all be 1, as can be seen in the Training_functions folder.

The other files present here are utility_functions, which just contains some functions that are useful, limb_data, and positions. Limb_data contains a dictionary which gives a shorthand name for each component on nao, then the longer name that nao requires to be passed in, as well as other useful information like the minimum value for the joint, the maximum value, and the total range of the joint.  

Positions contains a set of dictionaries. Each of these dictionaries correspond to a different position of nao, for example the extended position is with his legs stretched out and leant back. These positions can then be switched easily through the use of the robot class.  

# /Analysis/    
This folder contains the analysis tools used for the project.

# /Example_code/  
This contains some initial example code taken from the nao documentation, it is no longer as useful as the interface code however.