- yarpserver --write
- new terminal: `gazebo -slibgazebo_yarp_clock.so`
- new terminal: `YARP_CLOCK=/clock yarprobotinterface --config launch-wholebodydynamics.xml`
- Put the icub model in the gazebo simulation
-  YARP_CLOCK=/clock yarprobotinterface --config launch-fbe-analogsens.xml   
- new terminal:
      yarp rpc /wholeBodyDynamics/rpc
               >> resetOffset all
               exit
- YARP_CLOCK=/clock WalkingModule



communicate with the WalkingModule:

yarp rpc /walking-coordinator/rpc

the following commands are allowed:

    prepareRobot: put iCub in the home position;
    startWalking: run the controller;
    pauseWalking: the controller is paused, you can start again the controller sending startWalking command;
    stopWalking: the controller is stopped, in order to start again the controller you have to prepare again the robot.
    setGoal x y: send the desired final position, x and y are expressed in iCub fixed frame.

