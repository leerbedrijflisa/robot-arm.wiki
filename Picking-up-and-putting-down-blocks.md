### Picking up || Putting down
We go through 3 stage. Either you choose to pick up a block or put down a block.
* Stage 1. `StartPickUpPutDown(string instruction)` this function sets the rest in motion. It ensures that the robot arm is moving down and reaches the object below it. It will also check if there is a block involved.	
* Stage 2. `StartPickUpPutDown(bool instruction)` will define a boolean as `true` after the animation is completed. The if statements in `Update()` check if any of those booleans are `true` (current boolean names: `goPickUpBlock`, `goPutDownBlock`, `goUpFromPlane`. Just to give an indication). When `goPickUpBlock` and `goPutDownBlock` are `true` then  `GrabRelease(string instruction)` will be called, otherwise if `goUpFromPlane` is `true` that means you've reached the plane and the only command it gets is to get up to the maps boundary.	
* Stage 3. Last but not least important, `GrabRelease(bool instruction)` depending on what instruction you give as parameter, it will(just like the function is called) `Grab` or `Release` a block and afterwards go up after that animation.	
	
===========================
##### Question: Why do we want to check if the any of those booleans are true, why don't we put everything in one function?	
 	  
Well good question.. The reason behind it is : 


We want to wait till the robot arm has reached the object underneath it(stage 2) and give the instruction that the user 
We want to wait till the robot arm has reached the object underneath it(stage 2) and and after that pick it up or put a block down and go up again(stage 3). If we put everything in one function it will execute everything at once and will everything make very messy.