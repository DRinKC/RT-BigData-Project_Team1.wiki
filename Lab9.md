## Incorporating an Image Classification Bolt in Storm

Currently, we are using Spark to develop locally a function to determine if a given SIFT feature belongs to a yeast cell or not (emit: true or false). 

Here we can see the SparkModelBuilder building the IF/Else decision tree if it is either a yeast cell or a white blood cell.

[[https://github.com/DRinKC/RT-BigData-Project_Team1/blob/master/Tutorial9/ImagesOfRunningAndAddingToMongo/2FeatureClassifierYeastVsWhite.png]]

And here we can see the successful input of this tree into the MongoDB, which will be used in Lab 10 to generate the Storm topology.


[[https://github.com/DRinKC/RT-BigData-Project_Team1/blob/master/Tutorial9/ImagesOfRunningAndAddingToMongo/2FeatureClassifierYeastVsWhiteInMongo.png]]