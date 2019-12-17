* ### This repository contains code to show to people. 
* ###  For those of you who were at the algorithms tutorial on segment trees, there is code in here for you to take a look at.  
* ### The spirit of the code is to show and demonstrate the core concepts of what we are doing that day. 
* ### The highlight of the code is the console.log statements (print statements). The console.log statements provide a real time log as you recursively call the traverse function. It is fascinating to see the code working likemthis. You can see it as it goes up and down the stack. 
 
* ### Currently, the code is for input arrays that are of size 2**n, like 8 or 16. It can handle any segment provide it.

* ### The node object has value, left leg, right leg, just like you classic tree node object. It also has a start segment and end segment.  This may be a different style than some of you are doing.  

* ###  About Skipping levels. Skipping levels is only done to set the start and end segments for a node. It took somesome work to figure out the algorithm. Here is how you skip levels. <br><br>  1  &nbsp;&nbsp; level &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;  2i + 1  <br> 2  &nbsp;&nbsp; levels &nbsp;&nbsp;&nbsp;&nbsp;  2 ( 2i +1) + 1  <br>  3 &nbsp;&nbsp; levels &nbsp;&nbsp;&nbsp;&nbsp;  2 ( 2 ( 2i + 1) + 1) +1  <br><br>you can see the pattern and figure out the algorithm yourself, or just grab my code.  
   
* ### The functions determineStartSeg and determineEndSeg could be combined into one function, but it is more clear keeping them separate.
  
* ### The code is in Javascript. 
 
* ### How to run. 
 
####  &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; install node on you computer. 
   
####  &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; at the command line type
   
####  &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;   `node binaryTreeTreeSegment.js`
	 
