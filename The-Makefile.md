#The Makefile
It is possible to adjust the constants used in the firmware by changing them in the Makefile. Furthermore it is possible to activate the Debug information for the different files. While creating a new Makefile, be sure to include all needed sourcefiles and adjust the paths if needed.  
Makefiles should include the _Makefile.include_, which can be found in the src folder, because it defines default parameters for all constants, which means the Makefile only has to include the specific values that want to be changed.

###The constants
* **K**: The maximum amount of hops for the k-hop algorithm. 
* **MAX_NODES**: The maximum amount of nodes that can be saved at once per sensor in its local view. It depends on the structure of the sensor network which number makes sense. The highest amount is 127, due to the implementation using the Contiki MEMB structure.
* **MAX_EDGES**: The maximum amount of edges that can be saved at once per sensor in its local view. It depends on the structure of the sensor network which number makes sense. The highest amount is 127, due to the implementation using the Contiki MEMB structure.
* **DISCOVERY_INTERVAL_MIN**: The minimum amount of time between two broadcast sessions of the neighbourhood discovery of a sensor.
* **DISCOVERY_INTERVAL_MAX**: The maximum amount of time between two broadcast sessions of the neighbourhood discovery of a sensor.
* **TTL**: The initial time-to-live of the edges in seconds. After a broadcast packet was received a new edge between the source node and the receiving node is created, which will expire once the time-to-live drops to 0. If the edge already exists and the packet is received, the time-to-live will be set to the TTL. The highest amount is 65535 (18 hours, 12 minutes and 15 seconds).
* **NO_PURGE**: Set to 1 if you don't want edges and nodes to be purged once their TTL runs out.
* **NEIGHBOR_DISCOVERY_CHANNEL**: Rime channel the neighbor discovery operates on. Has to be an unused channel.
* **ROUTING_CHANNEL**: Rime channel the local routing protocol operates on. Has to be an unused channel.
* **POSITION_ARRAY_RIMEADDR_OFFSET**: This constant is used if the Rime-address of the sensors does not match the index of position array.
* **NODE_POSITION_ARRAY_LENGTH**: The length of the following NODE_POSITION_ARRAY
* **NODE_POSITION_ARRAY**: This array contains the x and y positions of the sensors as 16bit integer values. The syntax is "{x0,y0},{x1,y1},...,{xNODE_POSITION_ARRAY_LENGTH-1,yNODE_POSITION_ARRAY_LENGTH-1}"

###Debug
* **__GRAPH_OPERATIONS_DEBUG__**: Activate debug information for graph-operations.c.
* **__GRAPH_DEBUG__**: Activate debug information for graph.c.
* **__NEIGHBOR_DISCOVERY_DEBUG__**: Activate debug information for neighbor-discovery.c.
* **__BROADCAST_DEBUG__**: Activate debug information for pbroadcast.c.
* **__ROUTING_DEBUG__**: Activate debug information for routing.c.
* **__SERIALIZE_DEBUG__**: Activate debug information for serialize.c.