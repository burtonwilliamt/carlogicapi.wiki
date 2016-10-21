#Overview
The Windows installation isn't as "bare-metal" as the Linux counterpart. That is not to say it is without headaches, they just tend to be more about clicking "Next" instead of typing into a terminal interface. Some things to note is that you will need administrative privileges of the machine you are working on. This guide will take you step by step in installing and running the default simulation provided with the Veins framework. 

1. Downloading all dependencies and required files
2. Setting up and unpacking default file structure
3. Making everything come together

##Dependencies
Note that at the time of this tutorial, the newest version of Veins is version 4.4. If you would like to use a different version please refer to the [changelog](http://veins.car2x.org/download/) and take note of the dependencies required for the version you wish on using. For Veins 4.4 download each of the following: 
* [Veins 4.4](http://veins.car2x.org/download/)
* [OMNeT++ 5.0 for Windows](http://omnetpp.org/omnetpp)
* [SUMO **0.25.0** Binaries](http://sumo.dlr.de/wiki/Downloads)
* [Python](https://www.python.org/downloads/)
* [Microsoft Visual C++ 2010 Redistributable Package (x86)](http://www.microsoft.com/download/en/details.aspx?id=5555)

Follow the default installation procedure for Python and Microsoft Visual C++ 2010 Redistributable Package (x86). Veins 4.4, OMNeT++ 5.0, and SUMO 0.25.0 will be covered in the next section. 

##Setting Up and Unpacking File Structure

For simplicity, this tutorial will use ```C:\Users\user\src``` as the "root" directory. In there you will place all the files needed to run the default tutorial.

###OMNeT++{
Unpack the OMNeT++ 5.0 for Windows as ```C:\Users\user\src\omnetpp-5.0```

This should give you a script at ```C:\Users\user\src\omnetpp-4.6\mingwenv.cmd``` which is a [MinGW](http://www.mingw.org/) command line window which basically simulates a Linux environment. Open ```mingwenv.cmd```. 

Just like on a Linux installation, build OMNeT++ 5.0 by running the following. Make sure to examine the output for errors. 
```
./configure
```

Start the build process by running: 
```
make
```

If everything went as intended, ```C:\Users\user\src\omnetpp-5.0\bin\omnetpp``` should have been built.
###}

###SUMO{

Unpack the SUMO binaries as ```C:\Users\user\src\sumo-0.25.0``` taking note that the ```sumo.exe``` executable is located at ```C:\Users\user\src\sumo-0.25.0\bin\sumo.exe```. If you must or wish to build SUMO from source, documentation can be found [here](http://sumo.dlr.de/wiki/Installing/Windows_Build).
###}

###Veins{

This one is an easy one. Just unpack Viens as ```C:\Users\user\src\veins-4.4```. 
###}

##Making Everything Come Together

In the MinGW command line, run 
```
omnetpp
``` 
to start the OMNeT++ 5.0 IDE. Then pick ```C:\Users\user\src\omnetpp-5.0\samples``` as your work space. Import Veins into OMNeT by clicking _File > Import > General > Existing Projects_ and selecting the ```C:\Users\user\src\veins-4.4```  directory. Build the imported project by clicking _Project > Build All_ in the OMNeT IDE. 

NOTE: It is highly reccommended you run ```sumo-gui.exe``` located in the SUMO folder to ensure SUMO is working properly. 

Just so you don't have to manually run SUMO prior to every OMNeT++ simulation, Veins provides you with a python script to take care of it. In the MinGW command line, run
```
/c/Users/user/src/veins-4.4/sumo-launchd.py -vv -c /c/Users/user/src/sumo-0.25.0/bin/sumo.exe
```
This script sets up a TCP proxy between OMNeT++ and SUMO and starts a new copy of the SUMO simulation for every OMNeT++ simulation connecting. You should see the output ```Listening on port 9999``` when the proxy has been set up. Leave this window open and switch back to the OMNeT++ IDE. 

By clicking on a button in the left toolbar, a tiny expansion will open. Scale this expansion for visual comfort and find the file explorer on the left. Simulate the Veins demo by navigating and right clicking ```veins-4.4/examples/veins/omnetpp.ini``` and clicking _Run As > OMNeT++ Simulation_. This should create and start a launch configuration. 

At this stage, you should have a working simulation of a stream of vehicles that get interrupted by an accident. OMNeT++ and SUMO are running in parallel using that TCP proxy to communicate. 


###Comments
During my installation process, I made a couple errors worth noting so others avoid them. 

1. I tried the latest version of SUMO and received a wealth of errors in the process. Am I saying that the newest version of SUMO won't work with Veins 4.4? No. I am saying that my setup was not able to run it out of the box, meaning yours probably won't either. 
2. For some reason I cannot explain, the packaging scheme  of Veins got a little messed up (each package reference was missing a ".base"). Simply deleting and re-unpacking Veins took care of that issue. If you get errors that a certain package cannot be found, try this. 

The official documentation for Veins can be found at <http://veins.car2x.org/>. Any comments or questions can be emailed to delora@rpi.edu. 



