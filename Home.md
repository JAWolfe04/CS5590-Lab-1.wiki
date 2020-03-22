* [Team Details](#Team-Details)
* [MapReduce Facebook Usecase](#MapReduce-Facebook-Usecase)
* [MapReduce Youtube Usecase](#MapReduce-Youtube-Usecase)
* [Hive Usecase](#Hive-Usecase)
* [Solr Usecase](#Solr-Usecase)

# Team Details
<table>
    <tr>
        <th>Student</th>
        <th>Email</th>
        <th>Github ID</th>
        <th>Class ID</th>
        <th>Contribution</th>
    </tr>
    <tr>
        <td>Acikgoz, Mehmet</td>
        <td>ma96f@mail.umkc.edu</td>
        <td>acikgozmehmet</td>
        <td>1</td>
        <td>MapReduce Facebook Usecase</td> 
    </tr>
    <tr>
        <td>Attaluri, Lalith Chandra</td>
        <td>la4kf@mail.umkc.edu</td>
        <td>LalithChandraAttaluri</td>
        <td>4</td>
        <td>Hive, Solr Usecase</td>
    </tr>
    <tr>
        <td>Karumanchi, Pranitha Saroj</td>
        <td>pkt59@mail.umkc.edu</td>
        <td>pranithakarumanchi99</td>
        <td>7</td>
        <td></td>
    </tr>
    <tr>
        <td>Wolfe, Jonathan Andrew</td>
        <td>jawhf4@mail.umkc.edu</td>
        <td>JAWolfe04</td>
        <td>17</td>
        <td>MapReduce Youtube Usecase</td>
    </tr>
</table>

# MapReduce Facebook Usecase

**Finding Facebook common friends**:

Facebook has a list of friends (note that friends are a bi-directional thing on Facebook. If I'm your friend, you're mine). They also have lots of disk space and they serve hundreds of millions of requests every day. They've decided to pre-compute calculations when they can to reduce the processing time of requests. One common processing request is the "You and Joe have 230 friends in common" feature. When you visit someone's profile, you see a list of friends that you have in common. We're going to use MapReduce so that we can calculate everyone's common friends.


Assume the friends are stored as Person->[List of Friends], our friends list is then (depicted as "input" in the following figure):


![](https://github.com/JAWolfe04/CS5590-Lab-1/blob/master/question1/Documentation/Map_Reduce_Figure.JPG)

**During the Split-phase:** Each line will be distributed to cluster and each line will be an argument to a mapper. 

**During the Map-phase:** For every friend in the list of friends, the mapper will output a key-value pair. The key will be a friend along with the person. The value will be the list of friends. The key will be sorted so that the friends are in order, causing all pairs of friends to go to the same reducer.

![Mapper: ](https://github.com/JAWolfe04/CS5590-Lab-1/blob/master/question1/Documentation/mapper.JPG)


**During the Shuffle-part:** We group them by their keys and get, before we send these key-value pairs to the reducers,

**During Reducer-phase:** Each line will be passed as an argument to a reducer. The reduce function will simply intersect the lists of values and output the same key with the result of the intersection.

![](https://github.com/JAWolfe04/CS5590-Lab-1/blob/master/question1/Documentation/reducer.JPG)



[Please click on the link to to reach the full source for MutualFriends.](https://github.com/JAWolfe04/CS5590-Lab-1/blob/master/question1/SourceCode/MutualFriends.java)

[ Please click on the link to to reach the source for generating your own test data.](https://github.com/JAWolfe04/CS5590-Lab-1/blob/master/question1/SourceCode/UserFriendsTestData.java)

### Implementation: 
**Test-1:** 

(For the given example above.)

`hadoop jar MutualFriends-1.0.jar MutualFriends /user/cloudera/lab1/test5 /user/cloudera/lab1/test5out`

![](https://github.com/JAWolfe04/CS5590-Lab-1/blob/master/question1/Documentation/1.png)

![](https://github.com/JAWolfe04/CS5590-Lab-1/blob/master/question1/Documentation/2.png)

**Test-2:** 

(A new test data is created with the [UserFriendsTestData.java]
(https://github.com/JAWolfe04/CS5590-Lab-1/blob/master/question1/SourceCode/UserFriendsTestData.java))


`hadoop jar MutualFriends-1.0.jar MutualFriends /user/cloudera/lab1/test10 /user/cloudera/lab1/test10out`

![](https://github.com/JAWolfe04/CS5590-Lab-1/blob/master/question1/Documentation/mr3.png)

![](https://github.com/JAWolfe04/CS5590-Lab-1/blob/master/question1/Documentation/mr4.png)


# MapReduce Youtube Usecase

# Hive Usecase
## Objective:
Take any of the datasets given and write 10 queries in hive. We need to write both complex and innovative queries. Use built-in functions in your queries and Complex queries are used for Solr queries.
## Tools Used
* Cloudera
* Command line interface
* Hive in cloudera
* Superhero dataset
## Data Set
Super heroes data set had been extracted from below URL
 https://www.kaggle.com/claudiodavi/superhero-set/data
## Approach:
First we create the hive table which with table name heros and the complex datatypes I used here are array and float. after creating table , load the dataset into the table and below is the snippet which shows the command.

![](https://github.com/JAWolfe04/CS5590-Lab-1/blob/master/Lab1%20-%20Question%203/Hive/Documentation/Table_description.PNG)

![](https://github.com/JAWolfe04/CS5590-Lab-1/blob/master/Lab1%20-%20Question%203/Hive/Documentation/data_import.PNG)

### Query 1:
Query which displays the names with their height sum and are grouped by name.

![](https://github.com/JAWolfe04/CS5590-Lab-1/blob/master/Lab1%20-%20Question%203/Hive/Documentation/Query1.PNG)

![](https://github.com/JAWolfe04/CS5590-Lab-1/blob/master/Lab1%20-%20Question%203/Hive/Documentation/query1_output.PNG)

### Query 2;
In this query pattern matching is done.

![](https://github.com/JAWolfe04/CS5590-Lab-1/blob/master/Lab1%20-%20Question%203/Hive/Documentation/query2.PNG)

### Query 3:
Query to show the max weight of the alignments given in the dadtaset and grouped by alignment.

![](https://github.com/JAWolfe04/CS5590-Lab-1/blob/master/Lab1%20-%20Question%203/Hive/Documentation/Query3.PNG)

### Query 4:
Query to display the id and gender of the particular data given.

![](https://github.com/JAWolfe04/CS5590-Lab-1/blob/master/Lab1%20-%20Question%203/Hive/Documentation/query4.PNG)

### Query 5:
Query to show the count of the gender of female who have the a particular haircolor and is grouped by haircolor.

![](https://github.com/JAWolfe04/CS5590-Lab-1/blob/master/Lab1%20-%20Question%203/Hive/Documentation/query5.PNG)

### Query 6:
Query selecting a substring from the name column where built in function is used.

![](https://github.com/JAWolfe04/CS5590-Lab-1/blob/master/Lab1%20-%20Question%203/Hive/Documentation/query6.PNG)

### Query 7:
Query which shows the distinct function whic is ued upon the name where it identifies all unique names.

![](https://github.com/JAWolfe04/CS5590-Lab-1/blob/master/Lab1%20-%20Question%203/Hive/Documentation/query7.PNG)

![](https://github.com/JAWolfe04/CS5590-Lab-1/blob/master/Lab1%20-%20Question%203/Hive/Documentation/query7_output.PNG)

### Query 8:
Query which displays the publishers which match the hair color black.

![](https://github.com/JAWolfe04/CS5590-Lab-1/blob/master/Lab1%20-%20Question%203/Hive/Documentation/query8.PNG)

### Query 9:
Query which shows the avg of the weight for the gender male and is grouped by gender.

![](https://github.com/JAWolfe04/CS5590-Lab-1/blob/master/Lab1%20-%20Question%203/Hive/Documentation/query9.PNG)

### Query 10:
Query which shows the publishers and concatenate the haircolor and height where haircolor should not remain empty from the hero table.

![](https://github.com/JAWolfe04/CS5590-Lab-1/blob/master/Lab1%20-%20Question%203/Hive/Documentation/query10.PNG)

# Solr Usecase
## Objective:
Take any of the datasets given and write 10 queries in Solr. We need to write both complex and innovative queries. Use built-in functions in your queries and Complex queries are used for Solr queries.
## Tools Used:
* Cloudera
* Command line interface
* Solr in cloudera
* Super Heroes Dataset
## Approach:
First a core is created and given name and the schema the xml file is edited as present in the fields present in the table. A collection is again created and The following screenshot shows that.

![](https://github.com/JAWolfe04/CS5590-Lab-1/blob/master/Lab1%20-%20Question%203/Solr/Documentation/Solr_configuration.PNG)

![](https://github.com/JAWolfe04/CS5590-Lab-1/blob/master/Lab1%20-%20Question%203/Solr/Documentation/solr_schema.PNG)

Then we need to open the Solr and paste the heros data into the documents space and change the file into CSV and the data is successful, A success message is displayed on the side.

![](https://github.com/JAWolfe04/CS5590-Lab-1/blob/master/Lab1%20-%20Question%203/Solr/Documentation/Solr_data_import.PNG)

### Query 1:
Query that displays Proximity search.

![](https://github.com/JAWolfe04/CS5590-Lab-1/blob/master/Lab1%20-%20Question%203/Solr/Documentation/Solr_query1.PNG)

### Query 2:
Query that shows the eyecolour is blue and race can contain human or blond.

![](https://github.com/JAWolfe04/CS5590-Lab-1/blob/master/Lab1%20-%20Question%203/Solr/Documentation/Solr_query2.PNG)

### Query 3:
In this query AND and NOT operators used.

![](https://github.com/JAWolfe04/CS5590-Lab-1/blob/master/Lab1%20-%20Question%203/Solr/Documentation/Solr_query3.PNG)

### Query 4:
Query that displays the skincolor which is empty.

![](https://github.com/JAWolfe04/CS5590-Lab-1/blob/master/Lab1%20-%20Question%203/Solr/Documentation/Solr_query4.PNG)

### Query 5:
Query that shows which have the same height and weight.

![](https://github.com/JAWolfe04/CS5590-Lab-1/blob/master/Lab1%20-%20Question%203/Solr/Documentation/Solr_query5.PNG)

### Query 6:
Caret symbol is used by the boosting factoR and higher the boosting number and The most near retrieved rows are showed.

![](https://github.com/JAWolfe04/CS5590-Lab-1/blob/master/Lab1%20-%20Question%203/Solr/Documentation/Solr_query6.PNG)

### Query 7:
In this query OR and NOT operators used.

![](https://github.com/JAWolfe04/CS5590-Lab-1/blob/master/Lab1%20-%20Question%203/Solr/Documentation/Solr_query7.PNG)

### Query 8:
Query that list rows where range of height is given but not the the name.

![](https://github.com/JAWolfe04/CS5590-Lab-1/blob/master/Lab1%20-%20Question%203/Solr/Documentation/Solr_query8.PNG)

### Query 9:
Query that list range of weights.

![](https://github.com/JAWolfe04/CS5590-Lab-1/blob/master/Lab1%20-%20Question%203/Solr/Documentation/Solr_query9.PNG)

### Query 10:
Query that shows Proximity of the publisher

![](https://github.com/JAWolfe04/CS5590-Lab-1/blob/master/Lab1%20-%20Question%203/Solr/Documentation/Solr_query10.PNG)