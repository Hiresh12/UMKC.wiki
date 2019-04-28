## BIG DATA ANALYTICS AND APPLICATIONS – LAB 4

### Hiresh Jakkala Bhaskar – 8
### Anvesh Mandadi – 17
### AIM :
* To Develop a show and model using the dataset
* I used images that has objects like table, door, kitchen, jacket
* This dataset is used to train the model so that we can identify the indoor activities described in the image 
* This is help us in track the activities of children and pets in home
* Model is trained using features from CNN and SIFT
* To make the model to tell caption for the given test images
* To compute the performance metrics of the model using BLEU.
### Step Followed:
* Pre-processing the dataset to generate lemma for the captions, splitting the dataset into train and test data.
* Extract the features from the train images and captions
* Train the model using CNN, SIFT and LSTM (features (CNN+SIFT)->relu->image embedding->dropout->LSTM)
* Save the model
* Generate captions for the test data and calculate the performance metrics of the model
### Code Implementation:
* Extracting features - CNN
![](https://github.com/Hiresh12/UMKC/blob/master/CS5542%20-%20Big%20Data%20Analytics%20and%20Apps/LAB4/Documents/1.png)

* SIFT Feature Extraction and store it in sift_feature.pkl file

![](https://github.com/Hiresh12/UMKC/blob/master/CS5542%20-%20Big%20Data%20Analytics%20and%20Apps/LAB4/Documents/2.png)

* Loading Captions and creating Vocabulary

![](https://github.com/Hiresh12/UMKC/blob/master/CS5542%20-%20Big%20Data%20Analytics%20and%20Apps/LAB4/Documents/3.png)

![](https://github.com/Hiresh12/UMKC/blob/master/CS5542%20-%20Big%20Data%20Analytics%20and%20Apps/LAB4/Documents/4.png)

* Develop Model

![](https://github.com/Hiresh12/UMKC/blob/master/CS5542%20-%20Big%20Data%20Analytics%20and%20Apps/LAB4/Documents/5.png)

* Generate Captions for the test data

![](https://github.com/Hiresh12/UMKC/blob/master/CS5542%20-%20Big%20Data%20Analytics%20and%20Apps/LAB4/Documents/6.png)

* Computing performance of the model

![](https://github.com/Hiresh12/UMKC/blob/master/CS5542%20-%20Big%20Data%20Analytics%20and%20Apps/LAB4/Documents/7.png)

### Sample Test images:

![](https://github.com/Hiresh12/UMKC/blob/master/CS5542%20-%20Big%20Data%20Analytics%20and%20Apps/LAB4/Documents/8.png)

### Sample Captions:

![](https://github.com/Hiresh12/UMKC/blob/master/CS5542%20-%20Big%20Data%20Analytics%20and%20Apps/LAB4/Documents/9.png)

### Performance of the model (BLEU):

![](https://github.com/Hiresh12/UMKC/blob/master/CS5542%20-%20Big%20Data%20Analytics%20and%20Apps/LAB4/Documents/10.png)