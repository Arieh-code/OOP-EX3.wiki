This class represents a directional weighted graph.

![Digraph](https://user-images.githubusercontent.com/68643157/147404173-dcc0c4f1-b06e-459c-b1ae-4449e46b7c58.png)

## Class objects: 

| **Object**|**Description**|
|-----------|---------------|
|node-map| Represents all the nodes of this graph in a dict|
|Edge-map| Represents all the Edges of this map in a nested Dict|
|mc| Represents the number of changes made in the graph|

## Class functions:

|**Function**|**Description**|
|------------|---------------|
|v_size| Returns the number of vertices in this graph|
|e_size| Returns the number of edges in this graph|
|get_all_v| Returns a dictionary of all the nodes in the graph|
|all_in_edges_of_node| Returns a dictionary of all the edges connected to the given node|
|all_out_edges_of_node| Returns a dictionary of all the edges connected from the given node|
|get_mc| Returns the number of changed made in the graph|
|add_edge| Adds an edge to the graph|
|add_node| Adds a node to the graph|
|remove_node| Removes a node from the graph|
|remove_edge| Removes an edge from the graph|