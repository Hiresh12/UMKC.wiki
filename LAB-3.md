                                         # BIG DATA ANALYTICS AND APPLICATIONS – LAB 3

## Hiresh Jakkala Bhaskar – 8<br>
## Anvesh Mandadi – 17<br>
### AIM :<br>
### Part -1: <br>
•	To Develop a show and model using the dataset <br>
o	I used images that has objects like table, door, kitchen, jacket<br>
o	This dataset is used to train the model so that we can identify the indoor activities described in the image <br>
o	This is help us in track the activities of children and pets in home<br>
•	To make the model to tell caption for the given test images<br>
•	To compute the performance metrics of the model using BLEU.<br>
### Part -2:<br>
•	Analyze the dataset using machine learning (unsupervised)<br>
### Step Followed:<br>

### Part 1:<br>
•	Pre-processing the dataset to generate lemma for the captions, splitting the dataset into train and test data.<br>
•	Extract the features from the train images and captions<br>
•	Train the model using CNN and LSTM (features->relu->image embedding->dropout->LSTM)<br>
•	Save the model<br>
•	Generate captions for the test data and calculate the performance metrics of the model<br>
### Part 2:<br>
•	Apply K-Means clustering to create clusters from the captions of the dataset<br>
•	Use the k-means model to predict the cluster the given input text belongs to<br>

### Code Implementation:<br>
•	Extracting features<br>
![](https://github.com/Hiresh12/UMKC/blob/master/CS5542%20-%20Big%20Data%20Analytics%20and%20Apps/LAB3/Documents/1.png)

•	Loading Captions and creating Vocabulary<br>

![](https://github.com/Hiresh12/UMKC/blob/master/CS5542%20-%20Big%20Data%20Analytics%20and%20Apps/LAB3/Documents/2.png)

![](https://github.com/Hiresh12/UMKC/blob/master/CS5542%20-%20Big%20Data%20Analytics%20and%20Apps/LAB3/Documents/3.png)

•	Develop Model<br>

![](https://github.com/Hiresh12/UMKC/blob/master/CS5542%20-%20Big%20Data%20Analytics%20and%20Apps/LAB3/Documents/4.png)

•	Generate Captions for the test data<br>

![](https://github.com/Hiresh12/UMKC/blob/master/CS5542%20-%20Big%20Data%20Analytics%20and%20Apps/LAB3/Documents/5.png)

•	Computing performance of the model<br>

![](https://github.com/Hiresh12/UMKC/blob/master/CS5542%20-%20Big%20Data%20Analytics%20and%20Apps/LAB3/Documents/6.png)

### Sample Test images:<br>

![](https://github.com/Hiresh12/UMKC/blob/master/CS5542%20-%20Big%20Data%20Analytics%20and%20Apps/LAB3/Documents/7.png)
![](https://github.com/Hiresh12/UMKC/blob/master/CS5542%20-%20Big%20Data%20Analytics%20and%20Apps/LAB3/Documents/8.png)

### Sample Captions:<br>


![](https://github.com/Hiresh12/UMKC/blob/master/CS5542%20-%20Big%20Data%20Analytics%20and%20Apps/LAB3/Documents/9.png)

### Performance of the model (BLEU):<br>

![](https://github.com/Hiresh12/UMKC/blob/master/CS5542%20-%20Big%20Data%20Analytics%20and%20Apps/LAB3/Documents/10.png)

### Part 2:<br>
### Code:<br>

[](https://github.com/Hiresh12/UMKC/blob/master/CS5542%20-%20Big%20Data%20Analytics%20and%20Apps/LAB3/Documents/11.png)
[](https://github.com/Hiresh12/UMKC/blob/master/CS5542%20-%20Big%20Data%20Analytics%20and%20Apps/LAB3/Documents/12.png)

### Prediction:<br>
For input “boy is playing”, model predicted that it belongs to cluster-3<br>

[](https://github.com/Hiresh12/UMKC/blob/master/CS5542%20-%20Big%20Data%20Analytics%20and%20Apps/LAB3/Documents/13.png)

