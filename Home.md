# **Directed weighted graph python implementation**
This project implements a directed weighted graph. 
This project is built from 3 main classes:
1. **node_data** - This class implements the structure of node \ vertex in the graph. 
each vertex is built from: key (unique id), info (string), tag (float), mark (string), position ( tuple include the position of the node on the graph (x,y,z)), and dictionary of edges (the key is the destination node id and the value is the weight between this two nodes)
2. **DiGraph** - This class implements the structure of the graph. Each graph is built from a dictionary of node (the keys are the node ids and the values are the nodes data). 
In this class, there are methods to return: the number of nodes in the graph, the number of edges in the graph, dictionary of all the nodes in the graph, dictionary of all the edges from the specific node to another and to specific node from another. there are also methods to add node or edge and remove node or edge from the graph 
3. **Graph_Algo** - This class implements the methods we can operate on the graph in our project. In addition, each graph has another dictionary that stores the predecessor of the node during the Dijkstra traverse.
In this class, there are methods to: return this graph, load graph from JSON file, save the graph to JSON file, find the shortest path and distance between two nodes (using the Dijkstra algorithm), find the strongly connected components of the graph (using the BFS algorithm) and method to plot the graph. 
# **Comparing run times on different methods**
In this project, we were required to compare between there main methods in the project:
- shortest path
- connected components
- connected component
The comparison was between the Java implementation of directed weighted graph, python implementation, and the networkx library implementation (of these methods) in python. 

# A graph showing the run times in the different implementations

![](https://github.com/noyohana/Ex3/blob/main/comparison.png)

# A table containing the data from the graph 

![](https://github.com/noyohana/Ex3/blob/main/table.png)

From the graph above we can assume that the methods we secluded compare between, the python implementation was more efficient because we used similar algorithms to built both of the methods and the running time of the python project were shorter

We run the projects computer with CPU: intel i7 and RAM:16G
