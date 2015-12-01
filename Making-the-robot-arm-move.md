Making the robot arm move
===========================

The robot arm move to the left and right with simple commands such as `move left` and `move right`. The way it moves is through linear interpolation, or lerping for short.

Using the Robot Arm Controller
------------------------------

The Robot Arm Controller receives the incoming messages from the Network Listener, and checks if it's either `move right` or `move left`. It will then do a lerp, depending on the command that was given. 

How the Robot Arm Controller works
----------------------------------

