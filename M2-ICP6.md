**Name:** Pravalhika Kampally

**Class ID:** 12

**Input & Output:**

Import the dataset as a csv file and create data frames directly on import than create graph out of the data frame created.

withcolumnrenamed: used to rename column of dataframe.

GraphFrames is a package for Apache Spark that provides DataFrame-based graphs

![](https://github.com/pravalhika13/Bigdataprogramming-mod1/blob/master/M2ICP6/Documentation/1.JPG)

**Output:**

![](https://github.com/pravalhika13/Bigdataprogramming-mod1/blob/master/M2ICP6/Documentation/1o.JPG)

**Triangle Count:**

Compute the number of triangles passing through each vertex.

The algorithm is relatively straightforward and can be computed in three steps:

1.Compute the set of neighbours for each vertex.
2.For each edge compute the intersection of the sets and send the count to both vertices.
3.Compute the sum at each vertex and divide by two since each triangle is counted twice.

![](https://github.com/pravalhika13/Bigdataprogramming-mod1/blob/master/M2ICP6/Documentation/2.JPG)

**Output:**

![](https://github.com/pravalhika13/Bigdataprogramming-mod1/blob/master/M2ICP6/Documentation/2o.JPG)

**Find Shortest Paths with respect to Landmarks:**


![](https://github.com/pravalhika13/Bigdataprogramming-mod1/blob/master/M2ICP6/Documentation/3.JPG)

**output:**

![](https://github.com/pravalhika13/Bigdataprogramming-mod1/blob/master/M2ICP6/Documentation/3o.JPG)

**Apply Page Rank algorithm on the dataset:**

The intuition behind PageRank is that the web can be represented as a graph, with links between pages as directed edges. The importance or "popularity" of a page on the web can be determined by how many other pages link to it.

First transform an input RDD of a list of edges into an output RDD of a list of nodes and their PageRank scores.

![](https://github.com/pravalhika13/Bigdataprogramming-mod1/blob/master/M2ICP6/Documentation/4.JPG)

**output:**

![](https://github.com/pravalhika13/Bigdataprogramming-mod1/blob/master/M2ICP6/Documentation/4o.JPG)

**Save graphs generated to a file:**


![](https://github.com/pravalhika13/Bigdataprogramming-mod1/blob/master/M2ICP6/Documentation/5.JPG)

**output:**

![](https://github.com/pravalhika13/Bigdataprogramming-mod1/blob/master/M2ICP6/Documentation/5o.JPG)

**Bonus:**

**Apply Label Propagation Algorithm:**

Static Label Propagation for detecting communities in networks.
Each node in the network is initially assigned to its own community. At every superstep, nodes send their community affiliation to all neighbors and update their state to the mode community affiliation of incoming messages.

Parameters:
graph - the graph for which to compute the community affiliation


![](https://github.com/pravalhika13/Bigdataprogramming-mod1/blob/master/M2ICP6/Documentation/b1.JPG)

**output:**

![](https://github.com/pravalhika13/Bigdataprogramming-mod1/blob/master/M2ICP6/Documentation/b1o.JPG)

Apply Breadth First Search algorithm:

Breadth-first search is an algorithm for traversing or searching tree or graph data structures. It starts at the tree root, and explores all of the neighbor nodes at the present depth prior to moving on to the nodes at the next depth level.

![](https://github.com/pravalhika13/Bigdataprogramming-mod1/blob/master/M2ICP6/Documentation/b2.JPG)

output:

![](https://github.com/pravalhika13/Bigdataprogramming-mod1/blob/master/M2ICP6/Documentation/b2o.JPG)
