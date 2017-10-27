1.2 Introduce Influence Function

In the context of this problem, the author draws on the technique of influence function in robust statistics to measure changes in model parameters. Specifically, using the influence function to study two questions, 

(1) is to add a perturbation to a sample data in the training set to observe the changes in the model parameters; 

(2) to add a sample to the tranining set To observe a change in the corresponding loss for a sample in the test set.

In this way, through the influence function can determine the training set of samples for the training of the algorithm model has no effect, how much impact is a good impact or bad influence.

For many researchers, the more concerned about the influence function can be used, how can I help me to modify my algorithm or experimental process, we first on the application of the scene for a brief introduction, mathematical proof and deduction on the back of the interpretation.

1.3 Influence Function

The article mainly provides four aspects of the application:

(1) use the influence function, to determine an algorithm model in the end to learn what information. In this paper, we first train a two classifier on SVM and CNN models, and then use influence function to calculate which training center images have a great influence on model parameters, and then we can judge the different levels of information The

(2) Security in Machine Learning is also the most popular research direction in the field of machine learning. The article suggests that the influence function can guide the training-attacks, which is different from Test-attacks. For the pictures in the test set, select one of the training sets or A few pictures, under the guidance of the influence function, the training set of selected pictures to be processed, almost visually invisible, but can be a large change in the model parameters of the new training data, and then the model will focus on the test Image miscarriage of justice. In this way, we can also guide us to involve some security mechanisms to enhance the safety of machine learning model.

(3) Debug domian mismatch, the article to test set and training set data distribution inconsistency, for example, how to use the influence function to find which samples have the greatest impact on the model parameters, the greatest impact on the data distribution, can help us check and correct us Design the database.

(4) to amend the data marked by the wrong; now marked the demand for data is growing, and whether it is expert mark, or the package of the package platform, are inevitably produce data marked wrong situation, we can also use affect function to find These are marked with incorrect data and are corrected.

1.4 Influence function

On the basis of the introduction of the influence function, the author spent considerable effort on how to efficiently calculate the influence function, through the use of second-order optimization (second-order optimization) some of the techniques, so influence function can be based on the existing depth of learning framework Quick calculation, the author has also open the relevant code.



2. Mathematical representation of the basic concepts of machine learning

As a child to engage in visual, the first reading of this Machine Learning article, minutes of child crying, and finally realized the weak foundation of mathematics. So here from scratch to learn some of the concept of the machine, from the perspective of statistics and probability of a simple complex, part of the expression from MIT 9.520 (link at the bottom) and Dr. Li Hang's statistical learning method.

2.1 Statistical learning definition

Learning is viewed as a generalization / inference problem from
usually small sets of high dimensional, noisy data.
We often say that the machine learning, in fact, is the statistical machine learning.


We have the following two points to note:

The joint data distribution \ mu (z) = p (x, y) is fixed and also unknown
Our objective is to obtain the conditional probability p (y | x), \ mu (z) = p (x, y) = p (y | x) \ cdot p (x)
2.2 generalization ability

The goal of machine learning is to be able to obtain a model that can make a correct prediction in a test set or future data by training in the training set, and we often use the term generalization to measure a model's test set or future Data on the ability to predict.

Back to the goal of the machine we just mentioned, we want to get a function f by training, given an input x, giving the result y. We define a hypothesis space of the model (Hypothesis Spach) \ mathcal {H}, which contains all the functions f, so our goal is to find \ mathcal {H}, the best performance prediction, the strongest generalization function f The Thus the loss function V (f (x), y) is defined as a measure of the predictive performance, and different loss functions are commonly used for Classification and Regression.

With Loss function, we can find the best model through it. Since the input and output of the model are random variables and satisfy the joint probability distribution p (x, y), we can get the expectation of the loss function. So we introduce another definition, empirical risk (IEE = According to the large number theorem, when the sample capacity tends to infinity, the empirical risk tends to expect the risk, so we use the empirical risk to approximate the expected risk.

2.3 ERM and SRM

Based on the above points, we can use ERM (Empirical Risk Minimization) strategy to determine the optimal model in the hypothesis space, loss function and training data. 

Through the above basic concepts, we see that the issue of supervision and learning becomes the optimization problem of ERM or SRM.