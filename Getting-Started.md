Hello years after us  
For a quick guide that shows you how to use our code without explaining it, follow the set of instructions below:  
Clone the repository onto the lab computer:  
git clone https://github.com/GeorgeSheppard/Robotics  
Turn on and connect both the large and small encoders (guide is available and demonstrators will be able to help). Basically just plug them both in to the computer, and make sure the large encoder has 6.6V through it and that the power rail is actually on (common mistake of ours, you will get all zeros from the large encoder if this is the case).  
Plug the router into the computer using the ethernet to usb adapter provided. This should be all that is required to set up the router and connect to nao.  

Open Geany and any file from the Algorithms file. The algorithm file defines what the robot is going to do, and there are a series of classes in the Single_Pendulum and Triple_Pendulum folders that do different things. There will be examples in the algorithm file that will work straight away. Once you have decided what you want the robot to do then you can run the code, which you will want to do by running plot.sh. e.g.  
./plot.sh Real  
At this point Nao will change to the seated position and calibrate, if there are any errors at this point then the encoders or nao isn't set up correctly. Take a look at the longer guides to find out why. If there are logs coming up then everything is working as expected, and if you have picked algorithms that actually change positions then nao will be moving. After the algorithm is finished, a plot of the large encoder angle over time will come up, if the algorithm keeps on going you probably haven't put a limit on the run time.  

The best place to start in understanding the code would be the interface file, as this is the centre of the application. From there you should be able to follow the imports to see how things work.