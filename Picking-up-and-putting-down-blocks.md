### Picking up && Putting down
We go through 3 stage. Either you choose to pick up a block or put down a block.
* Stage 1. `StartPickUpPutDown()` with the parameter `(\/ ) (;,,; ) (\/ )`


	
* Stage 1. First we start the process with calling the `StartPickUpPutDown()`. This function starts it all, it ensures that the robot arm is going downwards till it reaches an object. with or without a block it doesn't matter. 
After the animation a boolean(depending on what instruction you gave through the parameter of the function) will be defined as `true`.(current boolean names: `goPickUpBlock`, `goPutDownBlock`, `goUpFromPlane`. Just to give an indication)	
* Stage 2. The if statements in the `Update()` will check if any of those booleans are true. If one is `true` the right function will be called with the correct instruction.	
* Stage 3. Last but not least important, `GrabRelease()` will be called in those if statements (again depends on the instruction). This function commands the robot arm to `Grab` or `Release` a block and afterwards go up to the maps boundary.


