**Name**: Pravalhika Kampally

**Class ID**: 17

**Title**: HIVE

**Task 1**: **Create Hive Tables and Perform Queries for Use Case based on Petrol Data. See the Slides for details. **

Dataset:  https://umkc.box.com/s/7umnwj8u6rhtmegrqg13vgf1qs4qdtw0

* Creating table with table name given as 'petrol' and attributes in braces with its data type. 
* ROW FORMAT tells hive to expect file to contain one row per line and new line character means new records and is stored as a textline.

* Loading data from respective path where dataset is loaded into the table we created.(inpath implies from that particular path).


![](https://github.com/pravalhika13/Bigdataprogramming-mod1/blob/master/icp4/documentation/a1.PNG?raw=true)

**1)In real life what is the total amount of petrol in volume sold by every distributor?**

* GROUP BY statement in SQL is used to group identical data with the SELECT statement.
* Example: From the below screenshot Bharat is the distributer_name and total amount in petrol in volume is given by 83662.

![](https://github.com/pravalhika13/Bigdataprogramming-mod1/blob/master/icp4/documentation/a2.PNG?raw=true)

**2)Which are the top 10 distributors ID’s for selling petrol and also display the amount of petrol sold in volume by them individually?**

DESC implies descending order. LIMIT 10 specifies limited number of rows i.e., top 10 rows as given for the SELECT criteria from the table name petrol which is created.

![](https://github.com/pravalhika13/Bigdataprogramming-mod1/blob/master/icp4/documentation/a3.PNG?raw=true)

**3)Find real life 10 distributor name who sold petrol in the least amount.**

Here there is no ctriteria like top 10 hence we just end the query with limit 10 where desc sorting is absent.

![](https://github.com/pravalhika13/Bigdataprogramming-mod1/blob/master/icp4/documentation/a4.PNG?raw=true)

**4)List all distributors who have this difference, along with the year and the difference which they have in that year.**

![](https://github.com/pravalhika13/Bigdataprogramming-mod1/blob/master/icp4/documentation/a5.PNG?raw=true)

**TASK 2: Create Hive Tables and Perform Queries for Use Case based on Olympics Data. See the Slides for details.**

Dataset:  https://umkc.box.com/s/f918eea7k6mw6h7qiwj4b8im97c6hy84

Table name OLYMPIC is created with respective attributes and its data types with new line and rows saved as a text file as explained above.

Second part is loading data from the path where data set is downloaded into table names OLYMPIC.

![](https://github.com/pravalhika13/Bigdataprogramming-mod1/blob/master/icp4/documentation/b1.PNG?raw=true)

1)Using the dataset list the total number of medals won by each country in swimming.

GROUP BY with the attribute based on swimming with SELECT statement from the table named OLYMPIC.

![](https://github.com/pravalhika13/Bigdataprogramming-mod1/blob/master/icp4/documentation/2_2_q.PNG?raw=true)


![](https://github.com/pravalhika13/Bigdataprogramming-mod1/blob/master/icp4/documentation/b2.PNG?raw=true)

**2)Display real life number of medals India won year wise.**

country='India' is mentioned since we need to display medals for particular Country named India from the table we created.

![](https://github.com/pravalhika13/Bigdataprogramming-mod1/blob/master/icp4/documentation/b3.PNG?raw=true)

**3)Find the total number of medals each country won display the name along with total medals.**

No particular country need to be selected hence leave it as just GROUP BY country.

![](https://github.com/pravalhika13/Bigdataprogramming-mod1/blob/master/icp4/documentation/b4.PNG?raw=true)

**4)Find the real life number of gold medals each country won.**

For SELECT statement ie., for specific conditions SUM(gold) implies total medals specially gold for each country hence given GROUP BY country.

![](https://github.com/pravalhika13/Bigdataprogramming-mod1/blob/master/icp4/documentation/b5.PNG?raw=true)

**5)Which country got medals for Shooting, year wise classification?**

We need medals for shooting hence sport="shooting" category is given for a country and year wise classification. Therefore we gave it as GROUP BY country and year.

![](https://github.com/pravalhika13/Bigdataprogramming-mod1/blob/master/icp4/documentation/b6.PNG?raw=true)

**Task 3** : Creating 3 tables movies, ratings and users and performing queries on it.

Dataset:https://umkc.box.com/s/m3i7oabkj00boxuiskv5d4aoklh85w3x

![](https://github.com/pravalhika13/Bigdataprogramming-mod1/blob/master/icp4/documentation/3-1.PNG?raw=true)


**List all movies with genre of movie is “Action” and “Drama”**


![](https://github.com/pravalhika13/Bigdataprogramming-mod1/blob/master/icp4/documentation/3-2.PNG?raw=true)


**For Ratings table: List movie ids of all movies with rating equal to 5**


![](https://github.com/pravalhika13/Bigdataprogramming-mod1/blob/master/icp4/documentation/3-3.PNG?raw=true)


**Find top 11 average rated "Action" movies with descending order of rating.**


![](https://github.com/pravalhika13/Bigdataprogramming-mod1/blob/master/icp4/documentation/3-4.PNG?raw=true)










