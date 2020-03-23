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

[Please feel free to click on the link to watch the implementation](https://drive.google.com/open?id=1yQnJuYCDNsgj8OaaiXGeWnowywPaju0F)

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

### Youtube Video
[![Video Demonstration](https://img.youtube.com/vi/***Video ID***/0.jpg)](https://www.youtube.com/watch?v=***Video ID***)
<!--Replace the ***Video ID*** with your youtube video ID
e.g https://www.youtube.com/watch?v=zXVSVpHTsCs       zXVSVpHTsCs is the video ID
-->

# MapReduce Youtube Usecase
## Objective:
Implement MapReducealgorithm to perform analysis on Youtube dataset. Using the Youtube dataset perform some Analysis and draw out some insights like what are the top 10 rated videos on YouTube, who uploaded the most number of videos.

#### Problem set 1
Find out what are the top 5 categories with maximum number of videos uploaded.

#### Problem set 2
Find the top 10 rated videos on youtube.

## Input:
The input dataset is a dataset of youtube data found [here](https://github.com/JAWolfe04/CS5590-Lab-1/blob/master/Question2/Sources/youtubedata.txt).  
The data consists of rows of youtube video data separated by tabs and a different video for each row. There is no header in the dataset, the data may be incomplete with only the video ID in a row and each row consisting of:  
* Column 1: Video ID of 11 characters.
* Column 2: Uploader of the video.
* Column 3: Interval between the day of establishment of Youtube and the date of uploading of the video.
* Column 4: Category of the video.
* Column 5: Length of the video.
* Column 6: Number of views for the video.
* Column 7: Rating on the video.
* Column 8: Number of ratings given for the video.
* Column 9: Number of comments done on the videos.
* Column 10: Related video IDs with the uploaded video.

The dataset was stored in hadoop with:
```
hadoop fs -mkdir /user/cloudera/Youtube
hadoop fs -mkdir /user/cloudera/Youtube/Input
hadoop fs -put /home/cloudera/youtubedata.txt /user/cloudera/Youtube/Input
```
![Import Dataset](https://github.com/JAWolfe04/CS5590-Lab-1/blob/master/Question2/Documentation/Import%20Data.png)

## Approach:
#### Problem set 1
The source code for this problem set can be found [here](https://github.com/JAWolfe04/CS5590-Lab-1/blob/master/Question2/Sources/YoutubeQ1/src/youtubeq1/YoutubeQ1.java). The challenge for this dataset involves mapping the categories to each video in the mapping stage then reducing them into a sum of videos in each category in the reduce stage and maintaining a list of the top 5 categories with the most videos.  

The mapping stage is fairly straight forward with mapping each video's category as a key to a video count of 1 for the value. The challenge arises from the fact that the dataset was tab delimited and some of the data is incomplete and does not have any values beyond a video ID. For such videos, they were filtered out by only writing those with the required info with the following code:
```java
public void map(Object key, Text value, Context context) throws IOException, InterruptedException {
	String[] row = value.toString().split("\t");
	if(row.length >= 4) {
		context.write(new Text(row[3]), new IntWritable(1));
	}
}
```

The next challenge was to reduce the categories into a video count and rank them in the top 5 categories list if they have more than the categories already in the list. To maintain the list, a dynamic array was required to store the list of category and count pair in the reducer class:
```java
private ArrayList<String[]> topFiveCatagories = new ArrayList<String[]>();
```

The first action of the reducer was to count the videos with the same category. Once the count was finished, the category and count were either added to the list in order with addToArrayList method if the list was less than 5 categories or if the last item in the list had a lower count in which case the last item was dropped and the current category was inserted into the proper place:
```java
public void reduce(Text key, Iterable<IntWritable> values, Context context) throws IOException, InterruptedException {				
	int sum = 0;
	for(IntWritable value : values) {
		sum += Integer.parseInt(value.toString());
	}
	
	if(topFiveCatagories.size() < 5) {
		addToArrayList(topFiveCatagories, key.toString(), sum);
	} else if(Integer.parseInt(topFiveCatagories.get(4)[1]) < sum) {
		topFiveCatagories.remove(4);
		addToArrayList(topFiveCatagories, key.toString(), sum);
	}
}
```

The addToArrayList method was used to handle adding the data to a list and maintain the priority:
```java
private void addToArrayList(ArrayList<String[]> array, String key, int value) {
	int index = 0;
	while(index < array.size() && Integer.parseInt(array.get(index)[1]) > value) {
		++index;
	}
	String[] video = {key, String.valueOf(value)};
	array.add(index, video);
}
```

Once all of the categories were reduced, the cleanup method is called to write the resulting list to the output:
```java
public void cleanup(Context context) throws IOException, InterruptedException {
	for(String[] cat : topFiveCatagories) {
		context.write(new Text(cat[0]), new IntWritable(Integer.parseInt(cat[1])));
	}
}
```

Once all of the coding was completed, the jar file was complied in eclipse and used in the cloudera terminal with:
```
hadoop jar YoutubeQ1.jar youtubeq1.YoutubeQ1 /user/cloudera/Youtube/Input /user/cloudera/Youtube/Output/Q1
```
![Run Problem Set 1](https://github.com/JAWolfe04/CS5590-Lab-1/blob/master/Question2/Documentation/Run%20mapreduce%20for%20question%201.png)

#### Problem set 2
The source code for this problem set can be found [here](https://github.com/JAWolfe04/CS5590-Lab-1/blob/master/Question2/Sources/YoutubeQ2/src/youtubeq2/YoutubeQ2.java). The challenges for this problem set were very similar to that of the first problem set. The mapper needed to associate the rating with the video ID and the reducer created a list of the 10 top videos with the highest rating.

In the mapping stage, all that needed to be done was to split each row into video data and separate each data entry by tab then pass along the key/value pair to the reducer. The video ID as the key and rating  as the value were passed along to the reducer. Any row without a rating was not passed to the reducer: 
```java
public void map(Object key, Text value, Context context)
	throws IOException, InterruptedException {
	String[] row = value.toString().split("\t");
	if(row.length >= 7) {
		context.write(new Text(row[0]), new FloatWritable(Float.parseFloat(row[6])));
	}
}
```

In the reducer class, a dynamic array was used to hold the key/value pairing of the video ID and rating of the top 10 videos by rating in order:
```java
private ArrayList<String[]> topTenRatedVideos = new ArrayList<String[]>();
```

Items were added in the same manner as described in problem set 1 with the method:
```java
private void addToArrayList(ArrayList<String[]> array, String key, float value) {
	int index = 0;
	while(index < array.size() && 
		Float.parseFloat(array.get(index)[1])
		> value) {
		++index;
	}
	String[] video = {key, String.valueOf(value)};
	array.add(index, video);
}
```

The challenge of the reduce is to simply get the rating from the value for each video and either add it to the top 10 list if the list has less than 10 video or add the video to the list if it has a higher rating than the lowest rating while also removing the lowest rated and inserting the video in the appropriate place.
```java
public void reduce(Text key, Iterable<FloatWritable> values, Context context) throws IOException, InterruptedException {
		
	float rating = 0; 
	
	for(FloatWritable value : values) {
		rating = Float.parseFloat(value.toString());
	}
	
	if(topTenRatedVideos.size() < 10) {
		addToArrayList(topTenRatedVideos, key.toString(), rating);
	} else if(Float.parseFloat(topTenRatedVideos.get(9)[1]) 
			< rating) {
		topTenRatedVideos.remove(9);
		addToArrayList(topTenRatedVideos, key.toString(), rating);
	}
}
```

Once the videos were all reduced into a top 10 list, the cleanup method is run and writes to the output the generated top 10 list.
```java
public void cleanup(Context context) throws IOException, InterruptedException {			
	for(String[] video : topTenRatedVideos) {
		context.write(new Text(video[0]), new FloatWritable(Float.parseFloat(video[1])));
	}
}
```

Once all of the coding was completed, the jar file was complied in eclipse and used in the cloudera terminal with:
```
hadoop jar YoutubeQ2.jar youtubeq2.YoutubeQ2 /user/cloudera/Youtube/Input /user/cloudera/Youtube/Output/Q2
```
![Run Problem Set 2](https://github.com/JAWolfe04/CS5590-Lab-1/blob/master/Question2/Documentation/Run%20mapreduce%20for%20question%202.png)

## Output:
* [Console Log](https://github.com/JAWolfe04/CS5590-Lab-1/blob/master/Question2/Sources/Part2Logs.txt) 
* [Problem set 1 Output](https://github.com/JAWolfe04/CS5590-Lab-1/blob/master/Question2/Sources/Q1Output.txt)
* [Problem set 2 Output](https://github.com/JAWolfe04/CS5590-Lab-1/blob/master/Question2/Sources/Q2Output.txt)
    * The output of problem set 2 only reflects 10 of the videos with a 5 star rating. There are numerous 5 star out of 5 stars videos in the dataset.

#### Problem set 1:  
The output was printed to the console with:
```
hadoop fs -cat /user/cloudera/Youtube/Output/Q1/part-r-00000 | head -20
```
![Problem set 1 Output](https://github.com/JAWolfe04/CS5590-Lab-1/blob/master/Question2/Documentation/Question%201%20Results.png)

#### Problem set 2:  
The output was printed to the console with:
```
hadoop fs -cat /user/cloudera/Youtube/Output/Q2/part-r-00000 | head -20
```
![Problem set 2 Output](https://github.com/JAWolfe04/CS5590-Lab-1/blob/master/Question2/Documentation/Question%202%20Results.png)

## Youtube Video:
[![Part 2 Demonstration](https://img.youtube.com/vi/ByFJSyxcC-Q/0.jpg)](https://www.youtube.com/watch?v=ByFJSyxcC-Q)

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

## Youtube Video
[![Video Demonstration](https://img.youtube.com/vi/***Video ID***/0.jpg)](https://www.youtube.com/watch?v=***Video ID***)
<!--Replace the ***Video ID*** with your youtube video ID
e.g https://www.youtube.com/watch?v=zXVSVpHTsCs       zXVSVpHTsCs is the video ID
-->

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

## Youtube Video
[![Video Demonstration](https://img.youtube.com/vi/***Video ID***/0.jpg)](https://www.youtube.com/watch?v=***Video ID***)
<!--Replace the ***Video ID*** with your youtube video ID
e.g https://www.youtube.com/watch?v=zXVSVpHTsCs       zXVSVpHTsCs is the video ID
-->

[Please feel free to click to download and watch the implementation of Hadoop Map-Reduce Algorithm for finding Facebook mutual friends-Mehmet Acikgoz](https://drive.google.com/open?id=1yQnJuYCDNsgj8OaaiXGeWnowywPaju0F)
