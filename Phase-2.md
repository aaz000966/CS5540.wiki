# CS5540
Principles of Big Data Management 
# https://github.com/aaz000966/CS5540/tree/master/_phase2
# Hello again
###  This is a brief of phase 2 completion required for class 5540 under the supervision of Dr. Praveen Rao.

In this phase, all groups are required to finish the following steps:
* Figure out how to store the tweets in Spark SQL
* Write interesting analytic queries to explore and understand the data – at least 10 queries (must be different conceptually)
* Develop interesting visualizations (e.g., pie chart, heat map, bar graphs)

first of all, we will insert our json file that has 1 million tweets into hdfs: 

![](https://github.com/aaz000966/CS5540/blob/master/_phase2/Doc/Annotation%202019-11-03%20170746.png)
![tweets](https://raw.githubusercontent.com/aaz000966/CS5540/master/Documents/Annotation%202019-09-15%20110600.png)

new tweets link: https://drive.google.com/open?id=11PLgbBBHmHiHzsFUft8u7SVTBos4-Fq8

next, time to start hadoop deamons

![](https://github.com/aaz000966/CS5540/blob/master/_phase2/Doc/Annotation%202019-11-03%20171217.png)

for this phase, we will use zeppelin to make organized code blocks that connected to hadoop_home and Spark_hope to render everything in the shell

more on zeppelin 👍 https://zeppelin.apache.org/

starting zeppelin daemons 

![](https://github.com/aaz000966/CS5540/blob/master/_phase2/Doc/Annotation%202019-11-03%20171306.png)

zeppelin is now accessible through the web browser 

![](https://github.com/aaz000966/CS5540/blob/master/_phase2/Doc/Annotation%202019-11-03%20171415.png)

The notebook we've created 
![](https://raw.githubusercontent.com/aaz000966/CS5540/master/_phase2/Doc/Annotation%202019-11-03%20171552.png)


now let's start working on the dataset. fist of all, importing:
![](https://github.com/aaz000966/CS5540/blob/master/_phase2/Doc/Annotation%202019-11-03%20171518.png)

https://github.com/aaz000966/CS5540/blob/master/_phase2/Doc/Annotation%202019-11-03%20171951.png
https://github.com/aaz000966/CS5540/blob/master/_phase2/Doc/Annotation%202019-11-03%20172004.png
https://github.com/aaz000966/CS5540/blob/master/_phase2/Doc/Annotation%202019-11-03%20172019.png
https://github.com/aaz000966/CS5540/blob/master/_phase2/Doc/Annotation%202019-11-03%20172040.png
https://github.com/aaz000966/CS5540/blob/master/_phase2/Doc/Annotation%202019-11-03%20172114.png
https://github.com/aaz000966/CS5540/blob/master/_phase2/Doc/Annotation%202019-11-03%20172551.png
https://github.com/aaz000966/CS5540/blob/master/_phase2/Doc/Annotation%202019-11-03%20172612.png
https://github.com/aaz000966/CS5540/blob/master/_phase2/Doc/Annotation%202019-11-03%20173112.png
https://github.com/aaz000966/CS5540/blob/master/_phase2/Doc/Annotation%202019-11-03%20173127.png
https://github.com/aaz000966/CS5540/blob/master/_phase2/Doc/Annotation%202019-11-03%20173231.png
https://github.com/aaz000966/CS5540/blob/master/_phase2/Doc/Annotation%202019-11-03%20173300.png
https://github.com/aaz000966/CS5540/blob/master/_phase2/Doc/Annotation%202019-11-03%20173328.png
https://github.com/aaz000966/CS5540/blob/master/_phase2/Doc/Annotation%202019-11-03%20173350.png
https://github.com/aaz000966/CS5540/blob/master/_phase2/Doc/Annotation%202019-11-03%20173430.png
https://github.com/aaz000966/CS5540/blob/master/_phase2/Doc/Annotation%202019-11-03%20173729.png
