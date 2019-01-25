To get the NAOQI SDK working on my computer I first had to create a new environment on anaconda for a 32 bit 2.7.15 version of python. This can be done in the Conda prompt using:

`set CONDA_FORCE_32BIT=1 `  
`conda create -n py27_32 python=2.7`

and activating it either on Anaconda or in the prompt using   

`set CONDA_FORCE_32BIT=1`  
`activate py27_32`

It's also worth typing in 
`conda install anaconda`


Next, download the correct SDK from http://doc.aldebaran.com/1-14/dev/python/install_guide.html#python-install-guide
(we want 1.14.5). If the version 2.7 doesn't show up on the installer, exit and open regedit. Navigate to  

HKEY_CURRENT_USER\Software\Python\PythonCore\  

Create a new key called 2.7-32, and then another key beneath that called InstallPath.  

Find the environment in your Anaconda3/env folder and paste its address into the InstallPath key (eg: mine is C:\Users\james\Anaconda3\envs\py27_32)

Now the installer should see it and work!
