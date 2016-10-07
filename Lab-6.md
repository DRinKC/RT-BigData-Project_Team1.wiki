## "Client" Application to send main frames, features, and metadata to "Storm"

In this lab we created an application that takes a video and object image and extracts the key frames, features, and metadata and sends it to a kafka consumer end point.

The way that this works is primarily through two jar files (currently split due to file errors and size restraints). The two jars at work are "Lab6MainFrame.jar" and "NewKafkaProducer.jar" and finally "NewKafkaConsumer.jar". Lab6MainFrame.jar currently requires that there be a file in the directory called output that contains the directories frames, mainframes, and realFrames. Each of these will be filled without put frames and the output directory will have two output files: features.txt and metadata.txt. From there NewKafkaProducer.jar is run which takes these files (for main frames it uses "realFrames") and sends them to the consumer. The following commands were used to achieve this:

1. Run the Lab6MainFrame.jar to fill in the output files (frames and features)
    java -jar Lab6MainFram.jar yest.mkv buddingYest.jpg
2. Make sure the consumer and producer are running
    java -cp NewKafkaConsumer.jar SimpleConsumer
    java -cp NewKafkaProducer.jar SimpleProducer

Note: the programs currently assume the topic to be "Group01Topic". A future potential modification of this program would be to have it take as an input the topic name.