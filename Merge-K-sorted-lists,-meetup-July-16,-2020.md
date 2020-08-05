## This problem was introduced at the meetup [Online Meetup] Cracking the coding interview, held online, via zoom, on Thursday, July 16, 2020, 6pm to 8pm.  Hosted by Hackerdojo, with Vahid Esmaeelzadeh

## Problem:

Given an array of ‘K’ sorted LinkedLists,
merge them into one sorted list.

## Solution #1:

See file

 **_merge_list.py_**

## Solution #2:

See file

 **_merge_list_better.py_**

   
## Discussion:

Solution #1 is not the best solution. A much better solution
can be found at:  Grokking the Coding Interview, Pattern: K-way merge,
Merge K Sorted Lists (medium).

In solution #1, as  I added values to the heap, I had a dictionary
that kept track of what list those values came from. 
This was so I could advance the pointer on that particular list.
This worked, but I had two data structures,
a list and a dictionary, to keep track of it. I don't think
this is a good idea.

The way Grokking did it, they worked with the ListNode 
object as a whole; they did not try to take values out of 
a Listnode object. This is a much better approach.
All they had to do was pop the ListNode off the heap,
and push that  ListNode's  next ListNode onto the heap.
In the class definition of ListNode they used Python's
magic methods to define an overload for __lt__. This is
a key factor their code.  

In solution #2, I did it the way Grokking did it, and 
that is a much simpler and better solution. Notice the
overload of __lt__ in the ListNode object, that is the key.

Grokking sure has a way of exposing your weaknesses, and 
this is a grand way to learn and find out what they are.
In my case, I should have known about using overload for 
__lt__.  The other thing is, I always thought of heaps 
as just values, but you can put objects in there as long 
as you have a way to compare them. This is a valuable 
lesson for me.   



