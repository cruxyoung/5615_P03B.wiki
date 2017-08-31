Group: P03B

| Name | Main Roles | Other Roles | Individual Report Link |
|:-----------|------------:|:------------:|:------------:|
| ZHILINWEI CHEN |      Manager |    Tracker, Researcher    | <a href='#'>zche4910</a> |
| XIN LI         |     Customer |    Researcher, Tester     | <a href='#'>xili9459</a> |
| JIE YANG       |        Coach |    Demo and Poster, Tester| <a href='https://github.com/cruxyoung/5615_P03B/wiki/Individual-reprot:-Jie-Yang'>jyan3010</a> |
| ZIXIN CHENG    |   Researcher |    Structure Designer     | <a href='https://github.com/cruxyoung/5615_P03B/wiki/Individual-Report:-Zixin-Cheng'>zche6686</a> |
| TIANCHEN MA    |    Doomsayer |    Github Experts         | <a href='https://github.com/cruxyoung/5615_P03B/wiki/Individual-Report:-Tianchen-Ma'>...</a> |
| NELSON         |   EX Experts |    Tracker, Researcher    | <a href='#'>...</a> |
| TONG LI        |      Tracker |    Researcher             | <a href='#'>toli8451</a> |

# Introduction

## Project Background

Nowadays, understanding customers’ decision behavior is significant in different applications. In many cases, customers might not even be aware of their motivations or their behaviors. Understanding consumer behavior is essential for the success of any organization. Organizations want to analyze and understand consumers’ behavior in order to generate products that will be embraced and purchased, so they can sell more products and earn more profits.

Thus, we aim to collect customers’ data, then analyze and interpret them by using the machine learning models and generate some recommendations for customers’ optimal decision making, finally we need to visualize the output and interpretation to help people understand.

In order to improve the accuracy of the output from the machine learning model, we also use the influence function techniques. Because this technique can trace the machine learning model’s prediction and back to its training data, which can differentiate the data-set input and detect dataset errors. Thus, we can adjust and optimize the training data such as fix some mislabeled examples and debug some domain mismatch, which can optimize the machine learning model so that to improve the accuracy of predictions or recommendation of customers’ behaviors.

## Tasks Related

The main objective for us is to develop a system with Data input; (we can use some online data online as examples at first to testify system implementation);

Do research and understand machine learning models and their selection (the models could be Random Forest, SVM, Naïve Bayes);

Get the output from machine learning model, and the influence based model interpretation;

Visualization of these steps (especially model output and model interpretation), so that users can understand the model and output more easily;

Finally, integrate all these steps into a framework.

# System Overview From User's View

## User Roles

1. Normal customer: people who want to get more product recommendations and related information.
2. Organization: organizations which focus on selling more products to their customers.
3. System users: people who would like to use our system to analyze the data from customers. System users can understand the output and make use of it.

## User Stories

1. As a normal customer, I want to ensure my personal preference, so that I can learn about myself accurately and make right decision when I go shopping.
2. As a normal customer, I want to gain the goods recommendations generated from the model, so that I can view the related product information to help me decide what I should buy.
3. As an organization, we want to analyze consumers’ behavior, so that we can match customers' preference and goods.
4. As an organization, we want to easily understand the output from the machine learning model, so that we can use the result more efficiently.
5. As an organization, we want to differentiate the value of the data which are input in the machine learning model, so that we can optimize the input data.
6. As an organization, we want to improve the accuracy of product recommendations, so that we can attract more consumers and provide the most related products.
7. As an organization, we want to analyze the data of stock and sold products,so that we can arrange the stock more reasonably.
8. As a system user, I want to view all the data-set which I can use in the shell so that I can choose a data-set as input data.
9. As a system user, I want to fetch the data-set in the shell so that I can see the detailed information of this 10. As a system user, I want to choose the feathers and labels of the data-set I fetched before, so that I can do the machine learning for this data.
11. As a system user, I want to train the data, so that I can see the difference between train score and test score.
12. As a system user, I want filter all the valid data, so that we can improve the accuracy of the prediction.

## Fulfilment of Schedule From User's View

**Normal Customers' View**

users can see the simple pattern of the customer analysis diagram, and learn about the concepts and meanings of the goods recommendation which generated from the machine learning model. Normal customers begin to know why their behavior and motivation can be classified and regressed and realise how important about the data from their daily life.

**Organisation's View**

Organizations can see the simple pattern of the goods and customer analysis diagram. Organizations begins to realize the data collection of goods and customers is important. In the first stage, organization can distinguish the valid data from all data and understand the output from the machine learning model to see the result in a more efficient way. 

**System User's View**

 System users can run the source code and input some simple data. When they analyze the data,the schematics can be generated from the model. The influence function techniques can be partly used in the first version model. System users can filter the data which may affect the accuracy of the prediction and select the most representative data to input in the model. The rough reports and figures can be generated and can be understand by Normal customer and organization.

# Evaluation

## Details of Tests

**Acceptance Test Approach:**

This project is actually a research project, and therefore only a few structures of the program is fixed which includes the data input, output, machine learning and the visualization of all steps. The logic of applying the influence function to interpret the model is changing instantly during the process of studying the paper. So currently there is no acceptance test for that part.
In the loading data structures the main purpose is to enable framework to load data in different format ranging from xlsx, txt, csv so that the user will not get bothered with loading problem caused by different type. The quality is ensured by using the behave framework to create the acceptance.
To run the acceptance, simply run the behave in terminal, the feature of “data_input” should pass with three scenarios. All the data is normal, since the dataset we get from the client is in a decent format and no further data cleaning is needed.

## Test Conclusion

The current acceptance test can make sure that the data input has met the requirement of clients. But there are still lots of challenges:

1. As stated previously, the project is not like a traditional web development. We do not get the clear user story in every sprint so that it is difficult to define an acceptance test.
2. The framework is basically a command line tool. And the acceptance test framework we use, behave, is actually designed for web development. Currently, we did not find a proper tool in mock the data input to the command line. So more research on the test framework is needed

# System Structure

![structure](https://github.com/cruxyoung/5615_P03B/blob/Max_demos/Img/structure.jpeg)

The diagram above illustrated the overall system structure of our machine learning model. To establish a thorough machine learning model, we have two types of datasets. One is training data, contains question (called ‘feature’) and answer (called ‘label’). We use training dataset to train the machine learning model. The another one is predicting data, contains only question (called ‘label’), the machine learning model need to predict the label based on what it learnt from training data. Then, we treat the predicting result as training dataset to train the machine learning model again. We also use matplotlib to visualize the predicting result to make sure end users are able to understand the predicting result.

# Development Tools

**Tools**:

PyCharm (Mac version and Microsoft version)
PyCharm is a very powerful IDE build for Python project. In our project, it will be used as the main IDE to build the project.

**Sublime Text (Mac version and Microsoft version)**:

Sublime Text is a lightweight source code editor with lots of powerful plug-ins, it will be used when minor modifications needed in the project code or when there is needs to check source codes from other relevant projects 

**Language**:

Python
Python is one of the most popular programming languages used in machine learning and data analysis area. It will also be used as the main language used in our project.

**Source code management**:

Git, Github
Git is the one of the most popular version control system. It is very powerful and convenient to use. Github is a website built based on Git and is used for distributed version control when a project is built by multiple developer, which is suitable for our project.

**Packages (Python)**:

Data analysis
Pandas, numpy, seaborn;
Graphical data
Matplotlib;
Machine learning
Sklearn, tenserflow;

# Information Research

Initially, to understand several important machine learning models, before any real actions taken. Based on the purpose of this project, we have researched for several machine learning models, including SVM (Support Vector Machine), Naïve Bayes and Random Forest. Due to the difference of these models, the main reason to decide the chosen model depends on the specific data entered. First of all, SVM (Support Vector Machine), is a kind of supervised learning model. It is used for classification and regression analysis.  
Using SVM could help us separate the customers’ data into two huge. Second, the Naïve Bayes model need to calculate the possibility of each potential attributes, which could be used for analysing the weight of some training data. Another model we will use is called Random Forest, which consist of massive decision trees. In the certain condition, customer behaviour will be labelled into numerous categories, so we need the decision trees to decide the various classes of different customers. And then, we could get a more reliable trained model by using Random Forest because of the original drawback of the decision trees.  The individual tree in one Random Forest will use the same machine learning model, but they will be trained by different dataset.

Then, we will use the influence function to compare the result labels of chosen model and the original training data, to fetch the different weight of each attributes. The analyzation process referenced a published paper <sup>[1]</sup>. To put the theory of this paper into practice, we need to learn and sum up technology-related informations, including using scikit-learn package, using Tensorfolw, attacking machine learning with adversarial examples <sup>[2]</sup>.

# Reflections and Conclusions

## Challenge

- The data of label training have expensive cost
- The deep and large-scale models are difficult to train
- The large-scale distributed computation is complex
- The algorithms of black box learning have limitations
- The personal intelligence has huge gap with swarm intelligence

## Limitation

**SVM**
For each mapping function F in the high dimension, there have no suitable methods to determine F, which is the key function. So for those general problems, SVM just turn the difficulty of complexity of high dimensional space into the difficulty of finding key function. Besides, even if the key function has been decided, we need to figure out the quadratic programming while solving the problem of key function, which requires a large amount of storage space. This is also a limitation of SVM.

**Random Forests**
Random forests have been proved that had overfitting problem dealing with classifications or regression problems which have serious noise features. In addition, for data which attributes have different values, the attributes which have more kinds of values will have more impact on random forests, so the attributes weights of random forests on this kind of data are not responsible.

**Naïve Bayes**
1. The probability of test classification which does not have characteristic is 0, which should ignore it directly.
2. The calculated probability results can be compared with size, but there is no physical meaning while the weight after tricking has.
3. Naïve Bayes set up based on conditional independence hypothesis, but in real situation, it is very difficult to be completely independent.

# Project Plan

**Gantt chart**

![plan_gantt1](https://github.com/cruxyoung/5615_P03B/blob/Max_demos/Img/gantt1.jpeg)
![plan_gantt1](https://github.com/cruxyoung/5615_P03B/blob/Max_demos/Img/gant2.jpeg)

**References**

`[1] Koh, P. and Liang, P. (2017). Understanding Black-box Predictions via Influence Functions. [online] PMLR. Available at: http://proceedings.mlr.press/v70/koh17a.html.`

`[2] OpenAI Blog. (2017). Attacking Machine Learning with Adversarial Examples. [online] Available at: https://blog.openai.com/adversarial-example-research`