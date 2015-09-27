#Quickstart Guide
This guide will help you set up the project.

##Prepare your Workstation
1. Install Instant Contiki (Version 3.0): http://www.contiki-os.org/start.html
2. Set up Git inside the VM: https://help.github.com/articles/set-up-git/
3. Open the console and switch into the folder in which you want to create the repository
4. Clone the sensornet repository recursively:  
`git clone --recursive https://github.com/tud-bp-sensornet/sensornet.git`

**Note: Commit [e3ec7edb4c](https://github.com/tud-bp-sensornet/sensornet/commit/e3ec7edb4c8d874637fbcd882a6a2fb9197746ac) is a working Contiki 2.7 version. Please make sure that the lib folder contains the correct Contiki 2.7 version.**
###Build the Code
To build the code, first switch into the sensornet/src folder and edit [the Makefile](https://github.com/tud-bp-sensornet/sensornet/wiki/The-Makefile) and input the require constants, for example:  
`K = 2`  
`MAX_NODES = 20`  
`MAX_EDGES = 100`  
`DISCOVERY_INTERVAL_MIN = 2`  
`DISCOVERY_INTERVAL_MAX = 4`  
`NODE_POSITION_ARRAY = {50,0},{90,0},{130,0},{130,40},{130,-40},{170,-40}`  
`NODE_POSITION_ARRAY_LENGTH = 6`

After you finished simply switch into the src folder and use make:  
`make TARGET=sky simple-application`

###Simulate with Cooja
For the simulation to work as expected you have to make sure that the NODE_POSITION_ARRAY and NODE_POSITION_ARRAY_LENGTH match the position of the nodes inside of the simulation.  
After you made sure the Makefile is correct you just have to follow the normal steps to use Cooja: http://www.contiki-os.org/start.html#simulation

Inside the folder sensornet/src/test/cooja there are already several Cooja Simulations to verify if the k-hop discovery and the local routing protocol work as expected for the specific configurations of the nodes. They can either be executed manually by opening them in Cooja, or by using the console with:  
`make run-unittests`

The Cooja simulations also get called by the .travis.yml and get executed every time a new commit is pushed. If you add a new simulation, make sure to include it in the .travis.yml.

**Note: The possibility exists that the simulation fails on slow PCs. If this happens it should help to change the timers of the javascript and the timers inside the tested C-file to be more generous.**

###Using Unittests
The folder sensornet/src/test contains several unittests for code that does not require multiple sensors to communicate with each other. To run the unittests, simply switch into the folder and write into the console:  
`make run-unittests`

The unittests also get called by the .travis.yml and get executed every time a new commit is pushed.

**Note: Some of these Tests are directly dependent on sizes of different structures. This is because mock-packets are built and tested if the test returns the expected result.**

###Testing on the TUDμNet
To upload the firmware onto the TUDμNet you have to create a firmware.ihex. To do this, you simply have to execute:  
`make TARGET=sky firmware.ihex`  
If this does not work then try executing:  
`make TARGET=sky firmware`  
`msp430-objcopy firmware.sky -O ihex firmware.ihex`  
