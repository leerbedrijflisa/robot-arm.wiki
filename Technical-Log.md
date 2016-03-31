Iteration 5
-----------

* All messages send by the robot arm server are lower-case.
* Messages processed by the robot arm server should be case insensitive.
* For now, changing the speed is queued just like any other command. In the future, we may add a command to change the speed immediately for debugging purposes.
* Scanning a block returns just the color, without `ok`.
* Changing the speed returns `ok` just like any other command.
* If you try to grab a block while you are already holding a block, or you try to drop a block while you're not holding any block, the animation still plays to give feedback to the user.

Notes
-----------
* The needle gets included in the 