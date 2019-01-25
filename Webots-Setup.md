## Creating an account  
First register by going to this link:  
https://cyberbotics.com/register  
After registering the email needs to be confirmed and then log in at:  
https://cyberbotics.com/login


## Linux:  
Requires 2.0 GB of storage space total.
Go to the following link to download the 64 bit installation: (Warning 1.3 GB file so will take a while)  
https://github.com/omichel/webots/releases/download/R2019a/webots-R2019a-x86-64.tar.bz2  
Alternatively follow this link to browse through different versions and operating systems:  
https://cyberbotics.com/download

Once downloaded extract to a directory of your choice, personally I just used Documents.  
Once extracted navigate to the root directory of the project, for me:  
> `cd Documents/webots-R2019a-x86-64/webots`  

Then run webots with: (WARNING: THIS WILL EAT UP YOUR RAM CLOSE OTHER APPLICATIONS FIRST)  
> `./webots`  

This should start up a graphical interface. There is a better way of installing that is much cleaner than this but requires more effort and I don't know how to do it.  

## Optional: Adding Webots to application list  
First navigate to  '/usr/share/applications'  
> `cd ../../usr/share/applications`  

Then create a custom desktop file  
> `sudo nano webots.desktop`  

In this file add the following: (Replacing the directory to whatever yours is, last webots is the executable file webots, doesn't need .sh)
[Desktop Entry]  
Name=Webots  
Exec=/home/george/Documents/webots-R2019a-x86-64/webots/webots  
StartupNotify=true  
Terminal=false  
Type=Application  

Exit and save  
You should now have a file called Webots in your /usr/share/applications, should now be able to access this from show applications so can be launched like any other application.



