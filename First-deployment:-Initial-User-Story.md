# Interpreting user models

### Parameters
'supermarket.csv' stores the data of purchase amount of users in five shops, distance from users home to shops and etc. It also indicates which shop is used by the user. So based on these user data, we are aiming to indicate which shop the user will use in the future and explain their behaviour to view which data will have the most critical influence on the final decision of user.

### Training
In the source code of the paper, the input training data is image so it is difficult to change the training data to ours directly. In order to avoid the difference in data format, we pack our data into the same format as the source code).The code for transforming data is in [https://github.com/cruxyoung/5615_P03B/blob/Jie_demos/scripts/data_transform.py](https://github.com/cruxyoung/5615_P03B/blob/Jie_demos/scripts/data_transform.py). And since using RBF kernel will lead to many adjustment on parameters, the framework now is not as flexible as before. In the training, we use the preprocessed data and user now will not be able to choose the features by themselves. 

### Interpreting
It is difficult to interpret a user model initially since it can only be done by doing lots of the questionnaire. Questionnaire always consume lots of time and money and the correctness of returned data is not all trustful. But with the help of influence function. We can not only train the model and make it indicate the users decision, but also find out their behaviour pattern by putting the attention on data sets those have the largest influence on the training result. In our project, it is done by using the smooth hinge to compute the influence function. The result of experiment is shown in 
 [https://github.com/cruxyoung/5615_P03B/wiki/The-relationship-between-influence-and-Euclidean-distance-based-on-own-'supermarket.csv'-set](https://github.com/cruxyoung/5615_P03B/wiki/The-relationship-between-influence-and-Euclidean-distance-based-on-own-'supermarket.csv'-set).  

### Code Usage
To view the computation of influence function, you can start from main.py and input influ_fig when required to input a command.
Or you can also run the[ rbf_test.py](https://github.com/cruxyoung/5615_P03B/blob/Jie_demos/scripts/rbf_test.py)

### Running Environment
* sklearn
* pandas
* numpy
* scipy
* tensorflow
* keras
* spacy
* h5py
* Matplotlib
* Seaborn
