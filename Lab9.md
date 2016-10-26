## Incorporating an Image Classification Bolt in Storm

Currently, we are using Spark to develop locally a function to determine if a given SIFT feature belongs to a yeast cell or not (emit: true or false). This work began yesterday evening and today, after we confirmed to changed the goal of the assignment to classification of image features instead of audio features, for our project does not use any audio data. Not surprisingly, very little progress has been made. Up until now, we worked on completing the Client-> Kafka -> Storm -> MongoDB workflow. We are finally able to implement a working** system. We can now send metadata and feature data to Storm, move the data flow through the bolts to lightly process the data, and send the final results to MongoDB where it is currently stored. 

You can access our updated progress on the Lab 7-8 wiki URL: https://github.com/DRinKC/RT-BigData-Project_Team1/wiki/Lab-7,8

** _System works if you send simple string data repeatedly to satisfy the buffer size minimum to kick-off Storm. This is an issue we plan to address at a later date after classification is implemented in Storm._