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
    </tr>
    <tr>
        <td>Acikgoz, Mehmet</td>
        <td>ma96f@mail.umkc.edu</td>
        <td>acikgozmehmet</td>
        <td>1</td>
    </tr>
    <tr>
        <td>Attaluri, Lalith Chandra</td>
        <td>la4kf@mail.umkc.edu</td>
        <td></td>
        <td>4</td>
    </tr>
    <tr>
        <td>Karumanchi, Pranitha Saroj</td>
        <td>pkt59@mail.umkc.edu</td>
        <td></td>
        <td>7</td>
    </tr>
    <tr>
        <td>Wolfe, Jonathan Andrew</td>
        <td>jawhf4@mail.umkc.edu</td>
        <td>JAWolfe04</td>
        <td>17</td>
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

# Solr Usecase