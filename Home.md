Welcome to the welcome-to-the-SLAM wiki!

This github repository was opened on 21 January 2016

**THIS IS OUTDATED - SEE BELOW FOR NEW INSTRUCTIONS**

How to deploy code onto RBP2:

-Open up the .sln file with visual studio 2015

-make sure "ARM" is selected in the drop-down menu near the top - between debug and remote/local machine. The other options is may appear
  as are x64 or x86 (click that, then choose ARM)
  
-choose "Remote Machine" from the dropdown next to "ARM".

-Right click on the "SLAM (Universal Windows)" solution, and at the bottom of this menu, click on properties.

-Go to "Configuration Properties -> Debugging"

-Click on "Machine Name" -> "<Locate>"

-On the next prompt, the RBP2 should appear under automatic. If not there, open the RBP2 from the IoT device portal, copy and paste the
  IP address into manual. Make sure to remove the http and the /'s
  
-Apply

-Run

warning APPX0107 and warning APPX0104 are working as intended. No issues - we just have to generate a certificate at some point.

&nbsp;

**HOW TO RUN SLAM V3 ON A RASPBERRY PI 3 RUNNING LINUX:**

Check: wiringPi needs to be installed on the machine http://wiringpi.com/download-and-install/

Transfer this on folder to the RBP3: https://github.com/KevinMatthewFox/welcome-to-the-SLAM/tree/master/SLAM_v3
Go to root directory of the highest level CMakeLists.txt file

File organization should look like:

     SLAM_V3

          /src

               -CMakeLists.txt

               -.cpp files

               -.h files

          -CMakeLists.txt*

          -README.txt

          <this is the level that you begin the following commands on/>

*The two CMakeLists.txt files are NOT the same

type the following commands:

     mkdir build

     cd build

     cmake ..

     make

     sudo ./src/SLAM

only need to do mkdir build if a build directory does not yet exist. You can check the which files/folders are in the current directory by typing the command

     ls
