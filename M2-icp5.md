**Name**: Pravalhika Kampally

**Class ID**: 12

All required support libraries are to be imported. org.apache.spark imports all the configurations required for the spark.

An object class ICP5 is created and main class is defined. Sparkcontext is the entry point for the project which establishes connection to spark execution environment.

Data file is read and schema is printed using .printSchema

![](https://github.com/pravalhika13/Bigdataprogramming-mod1/blob/master/M2-ICP5/documentation/importcode.PNG?raw=true)

**Q2: Concatenate chunks into list & convert to DataFrame**

**GraphFrames represent graphs:** vertices (e.g., users) and edges (e.g., relationships between users).

**concat** is used to combine any two frames, create a DataFrame and use the lit() function to append a spanish_hi column to the DataFrame. The **lit() **function is especially useful when making boolean comparisons and give alias name to DERIVED table.

![](https://github.com/pravalhika13/Bigdataprogramming-mod1/blob/master/M2-ICP5/documentation/concatcode.PNG)

****Output:****

![](https://github.com/pravalhika13/Bigdataprogramming-mod1/blob/master/M2-ICP5/documentation/concatchunks.PNG)

**Remove duplicates:**

****distinct()**** method to pick unique elements present in the RDD

![](https://github.com/pravalhika13/Bigdataprogramming-mod1/blob/master/M2-ICP5/documentation/doccount_code.PNG?raw=true)

**Output:**

![](https://github.com/pravalhika13/Bigdataprogramming-mod1/blob/master/M2-ICP5/documentation/dockcount.PNG)

**Name columns:**

withColumnRenamed function on DataFrame is used  to change a column name.

![](https://github.com/pravalhika13/Bigdataprogramming-mod1/blob/master/M2-ICP5/documentation/namecol_code.PNG)

![](https://github.com/pravalhika13/Bigdataprogramming-mod1/blob/master/M2-ICP5/documentation/namecol_code2.PNG)

**Output:**

![](https://github.com/pravalhika13/Bigdataprogramming-mod1/blob/master/M2-ICP5/documentation/namecol.PNG)

**Show some vertices:**

![](https://github.com/pravalhika13/Bigdataprogramming-mod1/blob/master/M2-ICP5/documentation/show_ver%20and%20edges_code.PNG)

**Vertices output:**

![](https://github.com/pravalhika13/Bigdataprogramming-mod1/blob/master/M2-ICP5/documentation/showvertices.PNG?raw=true)

**Edges output:**

![](https://github.com/pravalhika13/Bigdataprogramming-mod1/blob/master/M2-ICP5/documentation/show_edges.PNG)

**Vertex-in degree:**

![](https://github.com/pravalhika13/Bigdataprogramming-mod1/blob/master/M2-ICP5/documentation/vertexdegree_code.PNG)

**Output:**

![](https://github.com/pravalhika13/Bigdataprogramming-mod1/blob/master/M2-ICP5/documentation/vertexdegree.PNG)

**Vertex-out degree:**

![](https://github.com/pravalhika13/Bigdataprogramming-mod1/blob/master/M2-ICP5/documentation/outdegree_code.PNG)

**output:**

![](https://github.com/pravalhika13/Bigdataprogramming-mod1/blob/master/M2-ICP5/documentation/outdegree.PNG)

**Apply the motif findings:**

The motif findings is nothing but finding the sub-graphs which can be traversed in either ways. Here, the pattern which is considered is 'a to b' and 'b to a'.

![](https://github.com/pravalhika13/Bigdataprogramming-mod1/blob/master/M2-ICP5/documentation/motif_code.PNG)

**output:**

![](https://github.com/pravalhika13/Bigdataprogramming-mod1/blob/master/M2-ICP5/documentation/motiffinding.PNG)

****Bonus:****

**vertex degree:**

![](https://github.com/pravalhika13/Bigdataprogramming-mod1/blob/master/M2-ICP5/documentation/vertexdegree_code.PNG)

**output:**

![](https://github.com/pravalhika13/Bigdataprogramming-mod1/blob/master/M2-ICP5/documentation/vertexdegree.PNG)

**What are the most common destinations in the dataset from location to location**

This is being done using the groupby function and set the limit to 10 inorder to display the top 10 common destinations.

![](https://github.com/pravalhika13/Bigdataprogramming-mod1/blob/master/M2-ICP5/documentation/commondest_code.PNG?raw=true)

![](https://github.com/pravalhika13/Bigdataprogramming-mod1/blob/master/M2-ICP5/documentation/commondest.PNG)

**What is the station with the highest ratio of in degrees but fewest out degrees. As in, what station acts as almost a pure trip sink. A station where trips end at but rarely start f**rom.

This is being implemented using the join operation.

![](https://github.com/pravalhika13/Bigdataprogramming-mod1/blob/master/M2-ICP5/documentation/hi_in_low_out_code.PNG?raw=true)

![](https://github.com/pravalhika13/Bigdataprogramming-mod1/blob/master/M2-ICP5/documentation/hi_in_low_out.PNG)

****Save graphs generated to a file****

The graphs that are generated for both the vertices and the edges are to be stored in a seperate vertices and edges folder.

![](https://github.com/pravalhika13/Bigdataprogramming-mod1/blob/master/M2-ICP5/documentation/filesave_code.PNG?raw=true)

![](https://github.com/pravalhika13/Bigdataprogramming-mod1/blob/master/M2-ICP5/documentation/filesaveoutput.PNG)






