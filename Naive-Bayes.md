Naive Bayes model is also a very popular model of machine learning. 


The core function used in Naive Bayes is ![](http://scikit-learn.org/stable/_images/math/47537fc301bbf8971084f2ecbaa76658ad088235.png).


Naive Bayes model is called naive because informally, it makes the simplifying assumption that each feature of an instance is independent of all the others, which are x1 to xn in the function. In practice, of course, this is not often the case, features often are somewhat correlated. This naive simplifying assumption means on the one hand, that learning a Naive Bayes classifier is very fast. Because only simple per class statistics need to be estimated for each feature and applied for each feature independently. On the other hand, the penalty for this efficiency is that the generalisation performance of Naive Bayes Classifiers can often be a bit worse than other more sophisticated methods, or even linear models for classification.


[Naive Bayes Introduction (1)](https://en.wikipedia.org/wiki/Naive_Bayes_classifier)


[Naive Bayes Introduction (2)](https://www.coursera.org/learn/python-machine-learning/lecture/0XFms/naive-bayes-classifiers)