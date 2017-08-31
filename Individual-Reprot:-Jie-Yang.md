Unikey: jyan3010<br/>
1. Contributions<br/>
In the first sprint, as a couch I have mainly done the work listed as below:<br/>
1.1 Technical contribution<br/>

| No.  | Task Name | Link Evidence |
| --- | ---| --- |
| 1 | Write the first demo framework  | https://github.com/cruxyoung/5615_P03B/tree/Jie_demos  |
| 2 | Create the wiki about the current structure design of the framework|https://github.com/cruxyoung/5615_P03B/wiki/Draft-design-of-framework  |
| 3 | Create the unit test for the framework  | https://github.com/cruxyoung/5615_P03B/tree/Jie_demos/unittest  | 
| 4 | Create the acceptance test for the framework   | https://github.com/cruxyoung/5615_P03B/tree/Jie_demos/features  | 

Description:<br/>
1.	For the demo, the main work is to create a framework to simplify the whole process of the machine learning. So in the framework, user only need to input some simple commands to load the data, choose the feature, see the visualization and proceed the machine learning. The whole framework is built based on scikit-learn and several models from this library is used.<br/>
2.	For the wiki page of design, it introduces the basic structure of the framework to the other group members so that they know how to use the framework and further do more improvement and development on it<br/>
3.	Unit test is created for making sure the quality of data input.<br/>
4.	Acceptance test is created for assessing if the current code can correctly finish the task stated in the user story<br/>

1.2 Non-technical contribution<br/>

| No.  | Task Name | Link Evidence |
| --- | ---| --- |
|1|Communicate with the author of the given paper|https://github.com/cruxyoung/5615_P03B/wiki/Reply-from-the-author-of-the-paper-about-how-to-run-the-code|
|2|Study the paper|N/A|
|3|Set up the environment for running the source code of paper|N/A|

Description:<br/>
1.	When learning the paper, the first problem we met and probably the most serious one is that the environment is not compatible to windows. So I communicate to the author for the help. The author is also very kind and reply with a docker for us to use.<br/>
2.	The paper we got is a latest paper published in the last month. When facing such a newest research, I spent many times try to understand the logic and the knowledge of machine learning.<br/>
3.	Before communicating with the author, setting up the environment is very annoying and consumed me lots of time.<br/>

2 Individual reflections<br/>
2.1	Version control<br/>
The version control is done by git. And for hosting the code, we use github to store the source code. The reason of not using bitbucket is simply because bitbucket does not offer free usage if a team has more than six group members. Version control is very important when many people are contributing to a same repo at the same time. We could do better if we release the finished version at each stage to the master branch and then we could have a more official log of the version.<br/>
2.2 XP<br/>
As a coach in XP programming process, I learn how to use the scikit-learn first and transfer the tutorial into a little demo for other group members to understand the library quicker. And for some team members with no experience of coding in python, I provide the help to them.<br/>
2.3	Challenges<br/>
In the last sprint, during the development, the most important challenge is that none of us has any experience in machine learning before. So when learning the paper, I face many formulas those I do not the meaning. But to finish the final use story in which we are required to apply the paper to our framework, I have to understand the meaning and learning how to use it and implement it in the code. So I focus on another user story that requires us to integrate a framework and develop the current one to reduce the work amount in the next several sprints.<br/>
2.4	Achievements<br/>
To the team, I contribute a framework and some wikis and documents, which is not so much but can have a good effect to the team. Later they do not need to integrate the code by themselves and can start to work on my framework.
To myself, I learnt lots of theories of machine learning and how to use those libraries like scikit-learn, numpy and pandas in my code. Also by studying the paper, I have got a chance to get in touch of the latest research.<br/>
2.5	Future work<br/>
In the next several weeks, I will start to generally apply the influence function into our current framework, which requires me at least understand how to use the source code. So I will spend many time on debugging source code and try to adjust the function to make it compatible to our training data. And luckily the code of computing influence function and the corresponded training model is given in the code. So I will start from make the input training data in the same format as the one given in the paper. <br/>


