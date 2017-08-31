> unikey: xili9459.       SID: 460179430

# 1.Team Role
My main role in our team is customer. All of us also are researcher and tester because our project is a research project, we should do more research about this project and learn more related knowledge and technology.

# 2.Contributions

##  2.1 The non-technical contribution

### 2.1.1 The contribution as a customer
The main responsibility of a customer is to find out and define what project should our team to implement. Thus, I wrote some documents to define our project and make sure that what we did can satisfy clients’ requirements.

(1) I did some research and wrote the background of our project “Sell more” to help our team more easily understand what the project is and why we need to develop this project. 
https://github.com/cruxyoung/5615_P03B/wiki/Draft-of-Project-Background-and-tasks

(2) We have had 2 times client meeting in their company to talk about the project details. Meanwhile, we have got 4 times team meeting in first 2 weeks to discuss and define the problem and determine how to use models to address this problem. I record and concluded the project tasks we need to implement after these several communications with clients and our team members.
https://github.com/cruxyoung/5615_P03B/wiki/Draft-of-Project-Background-and-tasks

(3) I recorded and concluded the user stories which can help our team understand the clients’ requirements. Before writing the user stories, I stated the user roles in our project through communicating with our clients, we have 3 different types of users although we only need fulfill the system users’ requirements in our project. We also discuss the other possible user stories which are related to whole system. My team member Nelson helps me modify and perfect the user stories together.
https://github.com/cruxyoung/5615_P03B/wiki/User-Roles
https://github.com/cruxyoung/5615_P03B/wiki/User-Stories

### 2.1.2 The contribution as a researcher
Because our project is a research project, we should do a large amount of research before we start to implement it. So, I searched and learned the related knowledge.

(4) Before starting this project, I found and learned the different roles in Extreme Programming. Different roles have different responsibilities. As a customer in our team, I need to understand the roles of my team member so that I can communicate with them more efficiently. I also summarized some concept and understanding of user story before I collected and wrote user stories of our project.
https://www.tutorialspoint.com/extreme_programming/extreme_programming_roles.htm
https://github.com/cruxyoung/5615_P03B/wiki/What-is-a-user-story%3F

(5) Through communicating with clients, we knew that we should study and understand a paper named “Understanding Black-box Predictions via Influence Functions”. This paper is the latest paper in the machine learning area which is hard to understand, so I spent much time to read it and find related materials. I concluded some notes about this paper.
https://github.com/cruxyoung/5615_P03B/blob/Xin-Li_demo/Influence%20function.pdf

(6) The paper “Understanding Black-box Predictions via Influence Functions” provides the ‘influence function’ as an approach to optimize the input data and debug the machine learning models. The author of this paper also provides the source code of this function on GitHub, I found the source code need to run in the tensor flow environment. So, I found and learned some materials about the tensor flow so that I can set up correct environment to run this source code.
https://github.com/cruxyoung/5615_P03B/wiki/Tensorflow

(7) We compare 3 different machine learning models which are Random Forest, SVM, Naïve Bayes, then we decided to use the Random Forest model to address our problem. So, I learned the definition of Random Forest model and its source code, then trying to implement it.
http://scikit-learn.org/stable/modules/generated/sklearn.ensemble.RandomForestClassifier.html


##  2.2 The technical contribution

(8) Our clients told us to know and learn to use scikit-learn at first. I learned scikit-learn package by myself through watching and learning some related tutorials. I have tried to implement the ‘KNeighborsClassifier’ model. I found that the architecture is similar, we need to define what model to use at first, then model.fit(data) and run the machine learning, finally use the model.prediction() to predict the output value. 
https://github.com/cruxyoung/5615_P03B/blob/Xin-Li_demo/ScilearnTutorial.py

(9) I downloaded the source code of the paper “Understanding Black-box Predictions via Influence Functions” and tried to run the source code.
https://github.com/cruxyoung/5615_P03B/tree/Xin-Li_demo/influence-release/scripts

(10) I learned the tensorflow by myself and watch the tutorial. I have installed the visualenv and created a visual environment for tensorflow. Additionally, I learned the basic usage of tensorflow module and knowed how to code the structure of tensorflow neural net.
https://github.com/cruxyoung/5615_P03B/blob/Xin-Li_demo/TensorflowExample.py

## 2.3 The list of contributions and evidence

# 3.Challenges and solutions

## 3.1 Challenges
(a) We choose the Python language as the developing language, because it is the most popular language in machine learning. While I have not known about and never used this language, so it will be hard for me to learn machine learning at the beginning.

(b) I have some trouble on defining the project tasks and writing user stories of our project, because our project is a research project which could be focus on understanding the influence function paper.

## 3.2 Solutions
(a) I found a large amount of materials about the python language learning for beginners, I learned those materials carefully and make some notes about python basic knowledge.

(b) We got the regular meetings to discuss and record our questions, then try to communicate with our clients through email and meetings. Meanwhile, our tutor gave some useful advice for us to tackle these problems. After serval communication, we have a relatively clear concept of our project. 
https://github.com/cruxyoung/5615_P03B/blob/Xin-Li_demo/Python_Basic.pdf

# 5.Achievements
(a) I have known the problem and tasks of our project;

(b) I have been familiar with the scikit-learn and tensorflow;

(c) I have relatively understood the paper “Understanding Black-box Predictions via Influence Functions”.

# 6.Work Plan in the rest weeks
(a) Focus on the visualization of the output from model;

(b) Combine ‘influence function’ to our models to optimize the data analysis.