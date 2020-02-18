
*  ### For those of you who were at the algorithms tutorial on segment trees, Here is my attempt at binary segment trees. The file is
&nbsp;  &nbsp;  &nbsp;  &nbsp;    _****_binaryTreeTreeSegments.js_****_ 


*  ### The meetup was Algorithms Tutorial: Segment Trees Part 2 - More Advanced Concepts, Tech Interviews and competitive programming, and was held at Hackerdojo in Santa Clara on Dec 14, 2019. 



*  ###  The highlight of the code is the console.log statements (print statements). The console.log statements provide a  real time log as you recursively call the traverse function. It is fascinating to see the code working like this. You can see it as it goes up and down the stack. 
 
*  ###  Currently, the code is for input arrays that are of size 2**n, like 8 or 16. ``It can handle any segment provide it.

*  ### The node object has value, left leg, right leg, just like you classic tree node object. It also has a start segment and end segment.  This may be a different style than some of you are doing.  

*  ###  About Skipping levels. Skipping levels is only done to set the start and end segments for a node. It took some some work to figure out the algorithm. Here is how you skip levels.  <br><br> 1 levels   2i + 1 <br> 2 levels   2 *( 2i +1) + 1 <br> 3 levels   2 * ( 2 ( 2i + 1) + 1) +1 <br><br> you can see the pattern and figure out the algorithm yourself, or just grab my code.  
   
*  ### The functions determineStartSeg and determineEndSeg could be combined into one function, but it is more clear keeping them separate.

*  ###  The code is in Javascript. 
  
*  ### How to run. 
  
 ####  &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;       install node on you computer. 
    
 ####  &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;            at the command line type
    
 ####  &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;               `node binaryTreeTreeSegment.js`
