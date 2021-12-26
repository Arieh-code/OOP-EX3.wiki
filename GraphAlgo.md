This class implements the GraphAlgoInterface. The GraphAlgo class object contains a graph to enable running the algorithms on it. 

## Class Functions:

|**Object**|**Description**|
|----------|---------------|
|get_graph| Return the directed graph on which the algorithm works|
|load_from_json| Loads a graph from a Json file|
|save_to_json| Saves the graph as Json format file|
|shortest_path| Returns the shortest path as weight and route between two nodes, using Dijkstra's Algorithm|
|TSP| Returns a list of the visited nodes in order|
|centerPoint| Returns the key of the most central point and its maximum distance to the furthest node|
|plot_graph| Created a plot of the graph|

## plot_graph illustration:

![G1](https://user-images.githubusercontent.com/68643157/147404573-f7c0aeee-d559-485e-9e95-9e25a29e8f4e.png)