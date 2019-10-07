LAB REPORT -1

Team ID: 11


Name:     Pravalhika Kampally (Class ID: 12) 

            Part -2 with respective wiki and documentation

            Joshmitha Thammareddy( Class ID: 25)

             Part-3 with respective wiki and documentation

            Rupesh Sai Ram Doddala (Class ID: 7)

             Part-1 with respective wiki and documentation

           

TASK 1: Map Reduce Algorithm


Finding Facebook common friends problem and run the MapReduce job on Apache Hadoop.


![](https://github.com/pravalhika13/Bigdataprogramming-mod1/blob/master/lab1/documentation/1.PNG)

Mapper Phase code: Each line in input file is split into two parts. First is the user and second part is the list of friends for the user. 

![](https://github.com/pravalhika13/Bigdataprogramming-mod1/blob/master/lab1/documentation/1-1.PNG)

Reducer phase code:
A reducer class is created where data is grouped based on key-value pairs where list of friends are produced and finally reduced to find mutual friends.


![](https://github.com/pravalhika13/Bigdataprogramming-mod1/blob/master/lab1/documentation/1-2.PNG)

Driver Phase Code:
Sets mapper and reducer class which takes input and produces the output.

![](https://github.com/pravalhika13/Bigdataprogramming-mod1/blob/master/lab1/documentation/1-3.PNG)

OUTPUT:
This is the output file named part-r-0000 after running the program successfully.

![](https://github.com/pravalhika13/Bigdataprogramming-mod1/blob/master/lab1/documentation/1-4.PNG)

Hue visualization:

![](https://github.com/pravalhika13/Bigdataprogramming-mod1/blob/master/lab1/documentation/1-hue-task1.PNG)

![](https://github.com/pravalhika13/Bigdataprogramming-mod1/blob/master/lab1/documentation/1-huecmd.PNG)

Map Reduce Diagram:

![](https://github.com/pravalhika13/Bigdataprogramming-mod1/blob/master/lab1/documentation/mapreduce%20fdiag.PNG)

TASK 2: Performing MapReduce Algorithm on Youtube Dataset and deriving output.
Problem Statement 1:
Top 5 categories with maximum number of videos uploaded.

Mapper Phase code:

Input file is split using TAB DELIMITER and returns the key-value pairs.

![](https://github.com/pravalhika13/Bigdataprogramming-mod1/blob/master/lab1/documentation/2-1.PNG)

Reducer Phase Code:
Reducer iterates through each value for the respective key and returns the maximum value for that key.
Driver Phase:
Combiner is used along with the reducer to reduce the work load.

![](https://github.com/pravalhika13/Bigdataprogramming-mod1/blob/master/lab1/documentation/2-2.PNG)

OUTPUT:

![](https://github.com/pravalhika13/Bigdataprogramming-mod1/blob/master/lab1/documentation/2-3.PNG)

Hue Visualization:

![](https://github.com/pravalhika13/Bigdataprogramming-mod1/blob/master/lab1/documentation/2-4.PNG)

![](https://github.com/pravalhika13/Bigdataprogramming-mod1/blob/master/lab1/documentation/2-5.PNG)

Problem Statement 2: Top 10 rated videos on you tube.
Mapper phase:

![](https://github.com/pravalhika13/Bigdataprogramming-mod1/blob/master/lab1/documentation/2-6.PNG)

Reducer Phase:

![](https://github.com/pravalhika13/Bigdataprogramming-mod1/blob/master/lab1/documentation/2-7.PNG)

Driver phase:

![](https://github.com/pravalhika13/Bigdataprogramming-mod1/blob/master/lab1/documentation/2-8.PNG)

OUTPUT:

![](https://github.com/pravalhika13/Bigdataprogramming-mod1/blob/master/lab1/documentation/2-2-hue-cmdout.PNG)


![](https://github.com/pravalhika13/Bigdataprogramming-mod1/blob/master/lab1/documentation/2-2-hueout1.PNG)

Task 3: 
HIVE USECASE:
Create Hive table

![](https://github.com/pravalhika13/Bigdataprogramming-mod1/blob/master/lab1/documentation/hive%20create%20table.png)

![](https://github.com/pravalhika13/Bigdataprogramming-mod1/blob/master/lab1/documentation/hive%20query1.png)

![](https://github.com/pravalhika13/Bigdataprogramming-mod1/blob/master/lab1/documentation/hive%20query2a.png)

![](https://github.com/pravalhika13/Bigdataprogramming-mod1/blob/master/lab1/documentation/hive%20query%202b.png)

![](https://github.com/pravalhika13/Bigdataprogramming-mod1/blob/master/lab1/documentation/hive%20query%203.png)

![](https://github.com/pravalhika13/Bigdataprogramming-mod1/blob/master/lab1/documentation/hive%20query%205.png)

![](https://github.com/pravalhika13/Bigdataprogramming-mod1/blob/master/lab1/documentation/hive%20query%206.png)

![](https://github.com/pravalhika13/Bigdataprogramming-mod1/blob/master/lab1/documentation/hive%20query%207.png)

![](https://github.com/pravalhika13/Bigdataprogramming-mod1/blob/master/lab1/documentation/hive%20query%207a.png)

![](https://github.com/pravalhika13/Bigdataprogramming-mod1/blob/master/lab1/documentation/hive%20query%207b.png)

![](https://github.com/pravalhika13/Bigdataprogramming-mod1/blob/master/lab1/documentation/hive%20query%208.png)

![](https://github.com/pravalhika13/Bigdataprogramming-mod1/blob/master/lab1/documentation/hive%20query%209.png)

![](https://github.com/pravalhika13/Bigdataprogramming-mod1/blob/master/lab1/documentation/hive10.PNG)

SOLR USECASE:
Before data is loaded we need to generate an instace directory and data is kept and loaded further to solr using folling commands in terminal.

![](https://github.com/pravalhika13/Bigdataprogramming-mod1/blob/master/lab1/documentation/4-1-0.PNG)

Data is downloaded in the documents column and document should be successful showing status as Success.

![](https://github.com/pravalhika13/Bigdataprogramming-mod1/blob/master/lab1/documentation/4-1.PNG)

![](https://github.com/pravalhika13/Bigdataprogramming-mod1/blob/master/lab1/documentation/4-3.PNG)

![](https://github.com/pravalhika13/Bigdataprogramming-mod1/blob/master/lab1/documentation/4-4-.PNG)

![](https://github.com/pravalhika13/Bigdataprogramming-mod1/blob/master/lab1/documentation/4-5.PNG)

![](https://github.com/pravalhika13/Bigdataprogramming-mod1/blob/master/lab1/documentation/4-6.PNG)

![](https://github.com/pravalhika13/Bigdataprogramming-mod1/blob/master/lab1/documentation/4-7.PNG)

![](https://github.com/pravalhika13/Bigdataprogramming-mod1/blob/master/lab1/documentation/4-8.PNG)

![](https://github.com/pravalhika13/Bigdataprogramming-mod1/blob/master/lab1/documentation/4-9.PNG)

![](https://github.com/pravalhika13/Bigdataprogramming-mod1/blob/master/lab1/documentation/4-s1.PNG)

![](https://github.com/pravalhika13/Bigdataprogramming-mod1/blob/master/lab1/documentation/4-s2.PNG)



