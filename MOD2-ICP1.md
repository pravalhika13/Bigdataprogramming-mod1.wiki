**Name**: Pravalhika Kampally

**Class ID**: 12

**TASK 1: SPARK PROGRAMMING**

1. Install Intellij Idea 2019.1.1

2. Install scala tools while installing Intellij Idea 2019.1

3. a) Create a project in scala and select SBT after that run a sample program

b) Set the hadoop home directory to (Drive_Letter)://winutils in the program

Task 1 : Spark program on word count with two transformations and two actions.

In actions we used count, foreach, take.

take() - This function returns elements. Here it is used to return the output.

foreach() - It is used to store the output. It does not return any values.

We used transformations map, flatmap , reducebykey

flatmap() - one to many transformation. Each word is treated as an individual element.

map() - one to one transformation. it's function depends on the condition. Here, function is used to count the number of times a word is repeated.

New project is created in Scala and sbt is selected where sbt is scala based project.

![](https://github.com/pravalhika13/Bigdataprogramming-mod1/blob/master/M2-ICP1/documentation/0-1.PNG)

Name, location, jdk, sbt and scala versions are selected for the newly created project. 

![](https://github.com/pravalhika13/Bigdataprogramming-mod1/blob/master/M2-ICP1/documentation/0-2.PNG)


setAppName gives spark driver application a name, setMaster specifies the master URL for a distributed cluster and Sparkcontext is the entry point for spark environment.

Here input is taken as a text file. 

![](https://github.com/pravalhika13/Bigdataprogramming-mod1/blob/master/M2-ICP1/documentation/1.JPG)


This is the input for word count example.

![](https://github.com/pravalhika13/Bigdataprogramming-mod1/blob/master/M2-ICP1/documentation/2.JPG)


This is the output for the above program

![](https://github.com/pravalhika13/Bigdataprogramming-mod1/blob/master/M2-ICP1/documentation/3.JPG)

Secondary Sorting in Map Reduce:

Secondary sorting is used to sort the values in the reducer phase. Take any input of your interest and perform secondary sorting on it.

This is the input for the secondary sorting program.


![](https://github.com/pravalhika13/Bigdataprogramming-mod1/blob/master/M2-ICP1/documentation/4.JPG)

Outputs


![](https://github.com/pravalhika13/Bigdataprogramming-mod1/blob/master/M2-ICP1/documentation/5.JPG)


![](https://github.com/pravalhika13/Bigdataprogramming-mod1/blob/master/M2-ICP1/documentation/6.JPG)


![](https://github.com/pravalhika13/Bigdataprogramming-mod1/blob/master/M2-ICP1/documentation/7.JPG)


![](https://github.com/pravalhika13/Bigdataprogramming-mod1/blob/master/M2-ICP1/documentation/8.JPG)