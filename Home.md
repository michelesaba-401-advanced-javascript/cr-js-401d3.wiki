Welcome to the cr-js-401d3 wiki!







#Linked Lists 
One characteristic of linked lists is that they are linear data structures, which means that there is a sequence and an order to how they are constructed and traversed.

The biggest differentiator between arrays and linked lists is the way that they use memory in our machines.

Unlike arrays, linked lists don’t need to take up a single block of memory; instead, the memory that they use can be scattered throughout.

The fundamental difference between arrays and linked lists is that arrays are static data structures, while linked lists are dynamic data structures.

A single node is also pretty simple. It has just two parts: data, or the information that the node contains, and a reference to the next node.

A node only knows about what data it contains, and who its neighbor is.

When constructing your code, a few things to keep in mind.
1. When making your Node class, consider requiring a value to be passed in to require that each node has a value. 
2. When making a Linked List, you may want to require that at least one node gets passed in upon instantiation. This first node is what your Head and Current will point too. 