Welcome to the cr-js-401d3 wiki!
#Async

We can compare synchronous and asynchronous programming using a small
example: a program that fetches two resources from the network and then
combines results.
In a synchronous environment, where the request function returns only after
it has done its work, the easiest way to perform this task is to make the requests
one after the other. This has the drawback that the second request will be
started only when the first has finished. The total time taken will be at least
the sum of the two response times.




# Buffers
2-base = Binary. 
When data is processed, it does so in chunks and these chunks, depending on the time required to process can be stored in waiting areas. 
That “waiting area” is the buffer! It is a small physical location in your computer, usually in the RAM, where data are temporally gathered, wait, and are eventually sent out for processing during streaming.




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