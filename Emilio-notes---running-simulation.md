- yarpserver --write
- new terminal: `gazebo -slibgazebo_yarp_clock.so`
- Put the icub model in the gazebo simulation
- new terminal: `YARP_CLOCK=/clock yarprobotinterface --config launch-wholebodydynamics.xml`
-  YARP_CLOCK=/clock yarprobotinterface --config launch-fbe-analogsens.xml   
- new terminal:
      yarp rpc /wholeBodyDynamics/rpc
               >> resetOffset all
      (you can close the terminal)
- new terminal: `YARP_CLOCK=/clock WalkingLoggerModule`
- new terminal: YARP_CLOCK=/clock WalkingModule

communicate with the WalkingModule:

yarp rpc /walking-coordinator/rpc

the following commands are allowed:

    prepareRobot: put iCub in the home position;
    startWalking: run the controller;
    pauseWalking: the controller is paused, you can start again the controller sending startWalking command;
    stopWalking: the controller is stopped, in order to start again the controller you have to prepare again the robot.
    setGoal x y: send the desired final position, x and y are expressed in iCub fixed frame.

