## Storm meta analytics application

In this lab we created an application that will take metadata and features into storm and collect that information and send it to mongo db. We were unable to get the full client to mongo process seamlessly integrated. For one any data that was sent from the client needed to be done manually with a browser and sending rest calls to the server. Once the server had the data it would pass it through storm and send it to mongo. To send it to mongo we modified the kafkaconsumer from lab6 (updated file in lab 6 file) to pull the data that storm outputs to a topic and make an api call to send that to mongo. 

![](https://github.com/DRinKC/RT-BigData-Project_Team1/blob/master/Tutorial%207%20%26%208/topologypic.png)
_Figure 1. A picture of our storm topology_

![](https://github.com/DRinKC/RT-BigData-Project_Team1/blob/master/Tutorial%207%20%26%208/mongo.png)
_Figure 2. A picture of the final data sent to mongo_