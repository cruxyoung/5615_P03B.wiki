> Unikey: xili9459.       
>SID: 460179430.

# 1. Team Role
My main role in our team is customer.  As a customer, I need to find out and define what the project is and how our team can implement it. I conclude and recorded some documents after discussion with our clients.
All of us also are researcher and tester because our project is a research project, we should do more research about this project and learn more related knowledge and technologies.

# 2. Contributions

##  2.1 The non-technical contribution

(1) I wrote down the background of our project “Sell more” to help our team more easily understand what the project is and why we need to develop this project. We found that we should study and understand a paper named “Understanding Black-box Predictions via Influence Functions”. This paper is the latest paper in the machine learning area which is hard to understand, so I spent much time to read it and find related materials. I concluded some notes about this paper.

(2) We had client meeting every two weeks in their company to report our process and discuss the problems we encountered. Meanwhile, we held group meeting every week except for Monday’s tutorial to discuss with each other and share our ideas or problems. Specially, we will make our code together every two weeks, because it is also the time to report to our clients. I also recorded and concluded the project tasks we need to implement and some new requirements from our clients.

(3) I recorded and concluded the user stories which can help our team understand the clients’ requirements. Before writing the user stories, we thought that we have 3 different types of users although we only need fulfill the system users’ requirements in our project. We also discuss the other possible user stories which are related to whole system. However, due to the further communication and discussion with our clients. We found out that we just need to fulfill those users who want to use influence function method to train their data. Thus, we modified some user stories. My team member Nelson helps me modify and perfect the user stories together.

(4) Before starting this project, I found and learned the different roles in Extreme Programming. Different roles have different responsibilities. As a customer in our team, I need to understand the roles of my team member so that I can communicate with them more efficiently. I also summarized some concept and understanding of user story before I collected and wrote user stories of our project.

(5) I also learned some test method and related knowledge. We discussed and write some test scrip together to finish our test phase.

(6) The paper “Understanding Black-box Predictions via Influence Functions” provides the ‘influence function’ as an approach to optimize the input data and debug the machine learning models. The author of this paper also provides the source code of this function on GitHub, I found the source code need to run in the tensor flow environment. So, I found and learned some materials about the tensor flow so that I can set up correct environment to run this source code.

(7) We compare 3 different machine learning models which are Random Forest, SVM, Naïve Bayes, then we decided to use the Random Forest model to address our problem. So, I learned the definition of Random Forest model and its source code, then trying to implement it.

##  2.2 The technical contribution

(8) I learned scikit-learn package by myself through watching and learning some related tutorials. I have tried to implement the ‘KNeighborsClassifier’ model. I found that the architecture is similar, we need to define what model to use at first, then model.fit(data) and run the machine learning, finally use the model.prediction() to predict the output value. 

(9) I downloaded the source code of the paper “Understanding Black-box Predictions via Influence Functions” and tried to run the source code. And we need to make it useful to our peoject.

(10) I learned 10 classic sci-kit case study.

(11) I learned the tensorflow by myself and watch the tutorial. I have installed the visualenv and created a visual environment for tensorflow. Additionally, I learned the basic usage of tensorflow module and knowed how to code the structure of tensorflow neural net. I learned the random forest and linear regression on the tensorflow module.

## 2.3 The list of contributions and evidence
The No. of the contributions is from (1) to (11), which is corresponding with the contributions above.

| Schedule | No. | Description | Evidence Link |
|:-------------|:------------|:------------|:------------|
| week2-3 | (1); (2); (4). |1. Conclude the project background; <br />2. Define the project tasks;<br/> 3. Assign the group roles | <a href="https://github.com/cruxyoung/5615_P03B/wiki/Draft-of-Project-Background-and-tasks">View the project background;</a><br/><a href="https://github.com/cruxyoung/5615_P03B/wiki/Draft-of-Project-Background-and-tasks "> View the project tasks. </a><br/><a href="https://www.tutorialspoint.com/extreme_programming/extreme_programming_roles.htm"> View roles in XP;</a>
| week4-5 | (3); (9). | 1. Define and perfect the user roles; <br/>2. Run “influence function” source code; <br/>3. Write and update the user stories; <br/>4. Prepare and demonstrate the first demo| <a href="https://github.com/cruxyoung/5615_P03B/wiki/User-Roles"> View the user roles;</a><br/><a href="https://github.com/cruxyoung/5615_P03B/wiki/User-Stories"> View user stories of our project;</a><br/><a href="https://github.com/cruxyoung/5615_P03B/blob/Xin-Li_demo/Influence%20function.pdf"> View the study notes of influence function paper.</a>
| week6-9 | (6); (7); (8); (10); (11). | 1. Understand the tensorflow and run some examples; <br/>2. Learn the Radom Forest model; <br/>3. Learn the scikit-learn and implement “KNeighboursClassifier” model; <br/>4. Use the “Influence function” source code in our project.| <a href="https://github.com/cruxyoung/5615_P03B/wiki/Tensorflow"> View the tensorflow material;</a><br/><a href="http://scikit-learn.org/stable/modules/generated/sklearn.ensemble.RandomForestClassifier.html"> View the random forest material;</a><br/><a href="https://github.com/cruxyoung/5615_P03B/blob/Xin-Li_demo/TensorflowExample.py"> View the tensorflow example code;</a><br/><a href="https://github.com/cruxyoung/5615_P03B/blob/Xin-Li_demo/ScilearnTutorial.py"> View the scikit-learn code;</a><br/><a href="https://github.com/cruxyoung/5615_P03B/tree/Xin-Li_demo/influence-release/scripts"> View the Influence function code.</a><br/><a href="https://github.com/cruxyoung/5615_P03B/blob/Xin-Li_demo/linear_regression.py"> View the linear regression example.</a><br/><a href="http://www.baglom.com/b/10-scikit-learn-case-studies-examples-tutorials-cm572/y"> View the sci-kit use case I studied. </a>
|week10-11 |(5);|1. Deployment of client environment;<br/> 2. Do some tests in our project.|<a href="https://github.com/cruxyoung/5615_P03B/tree/master/scripts"> View the test scripts. </a>
|week12-13 | |1. The conclusion of the whole project; <br/> 2. Prepare the last presentation and demo | <a href="https://github.com/cruxyoung/5615_P03B/tree/ZixinCheng_demo/Presentation%20slides"> View the presentation slides. </a>

# 3. Challenges and solutions

## 3.1 Challenges
(a) It is hard to use Extreme Programming method to follow our project because it is a research project. While we tried to use this method to manage our group process and make our group member work together efficiently.

(b) I have some trouble on defining the project tasks and writing user stories of our project, because our project is a research project which could be focus on understanding the influence function paper.

## 3.2 Solutions
(a) I found a large amount of materials about the Extreme Programming method in practice. Although our project is a research project, it is also a software development project, we need to work it together and efficient communication with clients is necessary. Thus, the Extreme Programming method is indeed help us team work well finished and more efficiently.

(b) We got the regular meetings to discuss and record our questions, then try to communicate with our clients through email and meetings. Meanwhile, our tutor gave some useful advice for us to tackle these problems. After serval communication, we have a relatively clear concept of our project. 
<a href="https://github.com/cruxyoung/5615_P03B/blob/Xin-Li_demo/Python_Basic.pdf"> Click here to view the study notes of python.</a>


# 4. Achievements
(a) I have known how to define a project and the tasks of the project, which is important to start up a new project.

(b) I have been familiar with the scikit-learn and tensorflow;

(c) I have totally understood the paper “Understanding Black-box Predictions via Influence Functions”. Additionally, we learned some interesting math knowledge which can be used in program to make our results easily.

(d) I got a further understanding of the importance of team work and use Extreme Programming method in a software development.