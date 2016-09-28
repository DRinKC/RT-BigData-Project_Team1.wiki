## Classification of Objects in Videos

In this lab, we focused on being able to detect different objects, extract key feature information from those objects and test the ability of two classification algorithms (Random Forest and Decision Trees) to properly identify and classify those objects. In our project, we looked at two different videos of time-lapse microscopy taken from YouTube of yeast cells budding (https://www.youtube.com/watch?v=BTHYaf-EuYs) and of white blood cells moving around red blood cells (https://www.youtube.com/watch?v=2TKTSHrw5QI). 

Our program successfully detects both budding yeast cells and white blood cells, but only for specific frames and for specific orientations. The reason for low rate of detection is probably due to both the nature of the video and cells (e.g., features of cell is not too distinct from background, or resolution isn't as sharp as it should be) and the tuning parameters, which still requires further investigation to determine which parameters need fine-tuning.

Yeast Model: 

[[https://github.com/DRinKC/RT-BigData-Project_Team1/blob/master/Tutorial5/Output/buddingYeast.jpg]]

Detection of Yeast: 

[[https://github.com/DRinKC/RT-BigData-Project_Team1/blob/master/Tutorial5/Output/yeastDetection.jpg]]

White Blood Cell Model:

[[https://github.com/DRinKC/RT-BigData-Project_Team1/blob/master/Tutorial5/Output/whiteBC.jpg]]

Detection of White Blood Cell: 

[[https://github.com/DRinKC/RT-BigData-Project_Team1/blob/master/Tutorial5/Output/wbcDetection.jpg]]

Classification seems to perform very well, however. We combined feature data of white blood cells, budding yeast cells and sea lions and test both Random Forest and Decision Tree algorithms on their ability to classify each accurately. Below is the output of both algorithms, which indicate good performance, most likely due to the objects themselves being quite distinct from each other.

Random Forest Output: 

[[https://github.com/DRinKC/RT-BigData-Project_Team1/blob/master/Tutorial5/Output/RF_output.jpg]]

Decision Tree Output: 

[[https://github.com/DRinKC/RT-BigData-Project_Team1/blob/master/Tutorial5/Output/DT_output.jpg]]