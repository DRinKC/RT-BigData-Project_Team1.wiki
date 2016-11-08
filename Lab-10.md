# Generating Storm Topology from MongoDB; Testing Storm Classifier Bolts

In this lab, our primary focus was to use the model (built by Spark and stored in MongoDB) to generate the classifier bolts in Storm. With this topology, we were able to generate 4 classes to determine if an image was a yeast cell (Class 1), a budding yeast cell (Class 2), a red blood cell (Class 3), or a white blood cell (Class 4). 

Here is the Storm UI showing the 4 classes. Note: This is being run locally, and we had issues generating the diagram.

[[https://github.com/DRinKC/RT-BigData-Project_Team1/blob/master/Tutorial10/ImageClassTopology.png]]

We can see sending the data, which contain feature data of a yeast cell, made it to Storm and was processed correctly, as we can see the output in MongoDB shown below.

[[https://github.com/DRinKC/RT-BigData-Project_Team1/blob/master/Tutorial10/MLabImageClassData.png]]