**Name**: Pravalhika Kampally

**Class ID:** 17

**Topic**: Cloudera(Configuration/ Hue)

**Task** : Cloudera installations and Visualization of Hadoop File with Hue

**Datasets**: Shakespeare.txt, word_line.txt

**Question 1:**

**Use the given data sets and load it in hadoop hdfs**

Input & Output screenshots:

**-mkdir**: ICP1 is the directory created in local disk and two text files or data sets are kept in the same directory and another directory named hadoopfiles has been created in hdfs using **mkdir** command.

![](https://github.com/pravalhika13/Bigdataprogramming-mod1/blob/master/ICP1/documentation/ICP1.PNG?raw=true)


**-copyFromLocal** is used to load the data set from local filebase to hadoop hdfs. For example word_list.txt or Shakespeare.txt from ICP1 directory in localdisk has been loaded to hadoop hdfs where names as hadoopfile(name given by me)

![](https://github.com/pravalhika13/Bigdataprogramming-mod1/blob/master/ICP1/documentation/mkdir.PNG?raw=true)

**Question 2:**

**Use the second file and append it to the second file**

Input and Output Screenshots:

**-cat**: Using -cat is nothing but Concat operation is performed between two text files. 

word_lis.txt from hadoop files has been appended to shakespeare.txt from hadoopfiles and loaded to output3.txt file.

**-put:** -put is used to load appended files to output3.txt file using pipeline operation.

![](https://github.com/pravalhika13/Bigdataprogramming-mod1/blob/master/ICP1/documentation/concat.PNG?raw=true)

**Question 3:**  **Create a new text file and load it into hdfs and try to append all three datasets.**

New text file is created with the name sample.txt and random text is given.

![](https://github.com/pravalhika13/Bigdataprogramming-mod1/blob/master/ICP1/documentation/sample1.PNG?raw=true)


**-cat** command is used such that all three files are appended and loaded into finaloutput.txt file using pipeline symbol and -put command. pipelining is the technique used to push all the three files into our designated file.

![](https://github.com/pravalhika13/Bigdataprogramming-mod1/blob/master/ICP1/documentation/concat.PNG?raw=true)


**Question 4:****Visualize file with hue**

Hue is the tool used for visualization. Here we need to show all the appended files in hue. Go through the path or browse through the file where the merged file is present and display it using hue.

![](https://github.com/pravalhika13/Bigdataprogramming-mod1/blob/master/ICP1/documentation/visualization.PNG?raw=true)

**Question 5:** 

**View the first and last lines(approximately 5) of merged dataset using appropriate hdfs commands**

****-head:** ** head is used to display the first few lines of the merged dataset.

![](https://github.com/pravalhika13/Bigdataprogramming-mod1/blob/master/ICP1/documentation/head.PNG?raw=true)

**-tail:** tail command is used to display the last few lines of the merged data set.

![](https://github.com/pravalhika13/Bigdataprogramming-mod1/blob/master/ICP1/documentation/tail.PNG)



















