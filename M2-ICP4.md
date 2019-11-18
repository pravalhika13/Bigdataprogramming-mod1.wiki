**Name:** Pravalhika Kampally

**Class ID: **12

**Mail ID:** pkqz7@mail.umkc.edu

**Task : Apache Spark Streaming**

**Task 1 : Spark Streaming using Log File Generator**

Given Text file:

![](https://github.com/pravalhika13/Bigdataprogramming-mod1/blob/master/M2-ICP4/documantation/text%20file.PNG)

Spark streaming is used for real time transmission of data.

Using file.py we are generating log files. Here we are generating 30 log files for the lorem.txt to be saved.

Initially we write code for log file generation upto 30.

![](https://github.com/pravalhika13/Bigdataprogramming-mod1/blob/master/M2-ICP4/documantation/file%20code.PNG?raw=true)


LOG FILES GENERATED:

![](https://github.com/pravalhika13/Bigdataprogramming-mod1/blob/master/M2-ICP4/documantation/file.PNG?raw=true)

Word count on streaming data i.e., on above code:

![](https://github.com/pravalhika13/Bigdataprogramming-mod1/blob/master/M2-ICP4/documantation/wordcount%20code.PNG?raw=true)

![](https://github.com/pravalhika13/Bigdataprogramming-mod1/blob/master/M2-ICP4/documantation/wordcount.PNG?raw=true)

This is code for streaming words through port 9999

streaming code:

![](https://github.com/pravalhika13/Bigdataprogramming-mod1/blob/master/M2-ICP4/documantation/streaming%20code.PNG?raw=true)

Socket listen code:

For wordcount using Tcp socket we give the port address. Then start it in the command prompt using netcat and then execute wordcount.py.
We can give any data in the command prompt whose output i.e wordcount is returnedwhile executing wordcount.py. It also shows at which time text is entered and then the wordcount.


![](https://github.com/pravalhika13/Bigdataprogramming-mod1/blob/master/M2-ICP4/documantation/sockentlisten%20code.PNG)

Output:

Here we create a socket manager and the internet address of IPV4 for the TCP connection and stream the data. It listens to the port and accepts the data and streams it successfully. If any error occurs the client is disconnected.


![](https://github.com/pravalhika13/Bigdataprogramming-mod1/blob/master/M2-ICP4/documantation/socketlisten.PNG)

Full word count:

![](https://github.com/pravalhika13/Bigdataprogramming-mod1/blob/master/M2-ICP4/documantation/fullwordcount%20code.PNG)

output:

![](https://github.com/pravalhika13/Bigdataprogramming-mod1/blob/master/M2-ICP4/documantation/fullwordcount.PNG)

**BONUS:**

![](https://github.com/pravalhika13/Bigdataprogramming-mod1/blob/master/M2-ICP4/documantation/charfreq%20bonus%20code.PNG)

![](https://github.com/pravalhika13/Bigdataprogramming-mod1/blob/master/M2-ICP4/documantation/charfreq.PNG?raw=true)








