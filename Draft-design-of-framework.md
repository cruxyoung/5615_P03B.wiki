The framework consists of several parts including data set, models, influence function implementation and a command line interface which provides the user with a flexible way of doing machine learning and combining the influence function into it.

MODELS AND DATA SETS<br/>
According to the paper, the type of training model does not really matter in this case because all the training models will be treated as a black box. As a user we do not care what happened inside, so we decide to prepare a variety of models for user to choose. And the data sets are separately stored for reducing the size of the code

INFLUENCE FUCNTION<br/>
The implementation of influence function including computation and visualization are mostly realized so we can adapt from the source code of the paper. All these implementations will be stored in influence function. 

COMMAND LINE INTERFACE<br/>
For the command line interface, currently we separate the whole process of machine learning into many steps for the sake of flexibility. So we design this interface for to interact with the framework. 
The basic operation will be(could change later):
list
list all the available data sets in the store
fetch data_set_.txt
load the data from the target data set
print
print out all the columns
ml 3 4 5 6 0 
the number shown above stands for the index of columns which corresponds to the column(because some columns may have a very long name)

And finally the figure of input data sets and training results will pop up.


