## This is my contribution to the meetup group, Milpitas Interview Prep Whiteboard Meetup Group, Whiteboard Session #1, held at Milpitas Library on Feb 16, 2020, hosted by Daniel Mai.  

## Problem #1:

Given a binary tree, using a depth first search (DFS), 
print out all the nodes at the kth
level of the tree.

## Problem #2 (more advanced):
Given a binary tree, using a depth first search (DFS),
print the count of all nodes at the kth level.
You can also modify it to print the sum of the values
at a given level.  

## Solution #1:

See file

 **_tree_print_level.py_**

Also see file

 **_tree_print_levels_and_examples.py_**
which has variations on this problem, such as
printing all nodes between two levels, or printing all
the nodes on an even level. All these
variations can be done by changing just one or two lines.

## Solution #2:

See file

**_tree_print_level_count.py_**
   
## Discussion:

There are two more files that are useful in understanding these problems. 

 **_tree_print_all_nodes.py_**

 This is the basic code to traverse the tree and 
 print all nodes. If you were struggling at all with the two problems 
 above then you should come here first. Try to get a
 good handle on this code first. Try to understand how
 the recursion is working. Try to understand how the
 nodes are being placed on the stack and taken off
 the stack. This code is used to create all the other
 files here. 

 **_tree_print_count.py_**

 This file is the basic code to count the number of nodes
 in the tree. There are variations on this such as 
 counting the number of left nodes on the tree, or 
 counting nodes at a certain level. The key idea here 
 is you need to use return values as you keep 
 traversing the tree. 