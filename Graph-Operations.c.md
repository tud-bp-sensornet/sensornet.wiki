#Graph-Operations.c

Graph-Operations.c contains complex functions that are performed on the information known inside the [Information-Pool](https://github.com/tud-bp-sensornet/sensornet/wiki/Graph.c).  

###Hop Array
It contains a function to generate an array containing information how many hops each node inside the Information-Pool is away from the sensor. This happens by performing a Djikstra algorithm over the known edges. If there are nodes inside the Information-Pool that can't be reached during the Djikstra algorithm then they won't be inside the returned array. This can happen if there was a packet drop containing the edge between the reachable nodes of the sensor and the "island" of connected nodes that can't be reached.  

###Purge
Furthermore there is a purge function which gets called every time before a sensor starts broadcasting its local view to make sure that no deprecated information gets send around. Purge removes edges if their TTL has dropped to 0 and nodes which do not have outgoing or ingoing edges. Due to the implementation of purge it has to be called periodically and the time between two function calls can't be longer than (2^16)-1 seconds due to the overflow of clock_seconds(), which is an uint_16.