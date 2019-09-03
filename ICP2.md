**Name**: Pravalhika Kampally

**class ID**: 17

**Topic**: Hadoop Map Reduce and Hadoop Distributed File System

**Task:** WordCount (Map reduce)

**Given text file: ** https://umkc.app.box.com/s/r4jtmjnoip7g0q8tzyqb2naa78u50t3c

**Question 1:** Counting the frequency of words in the given input with MapReduce algorithm.

**MapReduce: **  

There are two important tasks in map reduce function. One is mapper and the other is reducer

**Code for Mapper:** 

**Map:** Here for the given text input is broken into small clusters of data i.e., individual elements are broken down to tuples in the form of key- value pairs.

**Code: ** A mapper function is defined and in the function definition objects like key , value are defined in which out text have to be broken in the form of key value pairs and any error throws an IO Exception.

![](https://github.com/pravalhika13/Bigdataprogramming-mod1/blob/master/ICP2/documentation/mapper.PNG)

**Code for Reducer:**

**Reduce:** The output from the mapper is taken as the input and reducer combines this data tuples.

**Code:** Reducer function is defined and an iterator is set with the for loop. Based on the frequency of the particular word tat particular key value is generated For this process we defined sum and every time word is repeated sum value is appended.

key-->word    value--> frequency

![](https://github.com/pravalhika13/Bigdataprogramming-mod1/blob/master/ICP2/documentation/reducer.PNG?raw=true)

Initially a jar file is created in the cloudera input path which can be used for the output and new jar file for second part and so on based on our program.

**output: ** 

![](https://github.com/pravalhika13/Bigdataprogramming-mod1/blob/master/ICP2/documentation/out1.PNG)

**Question 2:** 

Counting the frequency of words in given text file that starts with letter ‘a’

**given text file: **  https://umkc.app.box.com/s/r4jtmjnoip7g0q8tzyqb2naa78u50t3c

**Code: **

It uses same Map reduce concept with mapper and reducer task. We just gave a conditional if statement where **charAt(0) ** implies the firtst place of a word this is given if charAt(0) is a or A is sorted out it if it is true then it is written back to our output.

![](https://github.com/pravalhika13/Bigdataprogramming-mod1/blob/master/ICP2/documentation/mapper.PNG?raw=true)

**output:**

![](https://github.com/pravalhika13/Bigdataprogramming-mod1/blob/master/ICP2/documentation/out2.PNG)

**Bonus point: **
 Determine the prime number in input and print number only once.

**Code:**  A for loop is given with i and w. integer.parseint(string)  returns an integer i.e converts string to integer. w is the word and if w%i==0. If this statement is true then the given number is prime and number is printed back. sum is appended and for loop repeats. 

![](https://github.com/pravalhika13/Bigdataprogramming-mod1/blob/master/ICP2/documentation/wordcountp.PNG?raw=true)

**Output:**

![](https://github.com/pravalhika13/Bigdataprogramming-mod1/blob/master/ICP2/documentation/out3.PNG)



