Group: P03B - Analyse Customer Behaviour

| Name | Main Roles | Other Roles | Individual Report Link |
|:-----------|------------:|:------------:|:------------:|
| ZHILINWEI CHEN |      Manager |    Researcher             | <a href=''>zche4910</a> |
| XIN LI         |   Researcher |    Tester                 | <a href=''>xili9459</a> |
| JIE YANG       |        Coach |    Github Experts, Tester | <a href=''>jyan3010</a> |
| ZIXIN CHENG    |   Researcher |    Customer               | <a href='https://github.com/cruxyoung/5615_P03B/wiki/Final-Individual-Report:-Zixin-Cheng'>zche6686</a> |
| TIANCHEN MA    |   EX Experts |    Tracker                | <a href=''>tima3358</a> |
| LIU ZHE        |    Doomsayer |    Tester, Researcher     | <a href=''>zliu0098</a> |
| TONG LI        |      Tracker |    Structure Designer     | <a href=''>toli8451</a> |


# Introduction

## Client Requirements



## Design Structure

The structure of the whole project is as shown below:<br/><br/>
your_prefer_package_name/<br/>
|-- README.md<br/>
|-- __init__.py<br/>
|-- Influ.py<br/>
|-- influence/<br/>
|&nbsp;&nbsp;&nbsp;&nbsp; |-- smooth_hinge.py<br/>
|&nbsp;&nbsp;&nbsp;&nbsp;   |-- image_utils.py<br/>
|&nbsp;&nbsp;&nbsp;&nbsp;   |-- hessians.py<br/>
|&nbsp;&nbsp;&nbsp;&nbsp;   |-- genericNeuralNet.py<br/>
|&nbsp;&nbsp;&nbsp;&nbsp;   |-- inception_v3.py<br/>
|&nbsp;&nbsp;&nbsp;&nbsp;   |-- dataset.py<br/>
|&nbsp;&nbsp;&nbsp;&nbsp;   |-- __init__.py<br/>
|-- unittest/<br/>
|&nbsp;&nbsp;&nbsp;&nbsp;   |-- test.py<br/>
|-- scripts/<br/>
|&nbsp;&nbsp;&nbsp;&nbsp;   |-- data_transform.py<br/>
|&nbsp;&nbsp;&nbsp;&nbsp;   |-- rbf_test_fig.py<br/>
|&nbsp;&nbsp;&nbsp;&nbsp;   |-- load_animals.py<br/>
|&nbsp;&nbsp;&nbsp;&nbsp;   |-- rbf_test.py<br/>
|&nbsp;&nbsp;&nbsp;&nbsp;   |-- __init__.py<br/>
|-- source_datasets/<br/>
|&nbsp;&nbsp;&nbsp;&nbsp;   |-- supermarket_600.csv<br/><br/>
The final design of the project is very different from the beginning. Initially, we were planning on making a command line tool for easing the process of machine learning. But after several times of meeting and working together with our client, we realize that what they actually need is to get a tool which contains the method from the source code. This tool should also enable them to generate influence function diagram based on their own data. So instead of making a command line tool, we make a package which can be imported into the script of our client. The repository of source code is here: https://github.com/kohpangwei/influence-release/  
    
### Composition

The project contains four directories:<br/>
1 influence function: Our project is based on the source code of the paper. All the basic functions and implemented training models are stored in here.<br/>
2 unittest: The directory for storing test code. The test.py contains unittest code for all functions provided by Influ.<br/>
3 source_datasets: This stores the data set for the test. Any dataset in format of csv, txt or xslx is suitable.<br/>
4 scripts: The scripts for data transforming, training and visualization. 'rbf_test.py' contains all the core function for training the model and computing the influence. 'rbf_test_fig' read the training output and generated the influence function diagram. This script will be triggered automatically after finishing the training, but user can all this again by calling Influ.visualization() and can send the scale parameter to get a better result of view. <br/>

### Influ

And Influ.py is the entrance of the package, client can import this class and use it to generate influence function diagram on their data. Loading data and converting data is implemented in the class itself, the class will also have an attribute dataset which contains the loaded data. Influ provides these four methods:
+ load_data(filename)<br/>
Load the data from your dataset, please be noticed that due to the design, the value of your label should be 1 and 2.
The format of dataset can be csv, txt or xlsx

+ convert(feature, label)
'feature' is a list of the features you choose. 'label' is your chosen label.This method will convert your dataset into a format that can be read by tensorflow and it will generate a compressed file called 'fake_data' which will be later read.

+ cal_influe(test_idx, gamma)
This will start training and compute influence function and display the plot for visualization automatically.
test_idx: This is the test data you choose as a standard to compute the euclidean distance for visualization.
gamma: This is the parameter for rbf kernel.

+ visualization(scale)
This will generate the plot again if you are not satisfied with the automatically generated plot. The reason for this is because the default scale for x axis and y axis is both 0.03. If you want to have better view on the distribution, you can set the scale by yoursef.    

## Technical Superiority

### Tensorflow-gpu
In our project, we use tensorflow as the basic machine learning framework instead of scikit-learn, which is more complicated but the advantage is that tensorflow support not only CPU but also GPU. So with the help of CUDA platform and CNN kit from NVIDIA, the tensorflow could finish the training and influence function calculating in a much faster speed. 

## Potential Value of This Product

In our product, the core part is to analyse given data and get each data identity's influence to the final model. Influence can be positive or negative, in which positive means it make the machine learning model grow into correct result and negative means not. With this key functionality, there are several potential values for our product. 

For merchants, they can use this product to help them reappear success cases and avoid failed ones. By observing the analysis result, which is the influence function of each training data, merchants can easily find out what kinds of feature can make more positive influence on the final result and then use this data as guide of future work. Also, after knowing features of which have negative influence on the result, merchants can avoid these scenes by avoiding specific features.

In research domain, there is a variety of applications based on the result like creating training-set attacks to debugging models and fixing datasets which was mislabeled before. These applications are all based on the influence function which means bettering understanding model behavior by observing how the final model was derived from its training data. 


## Information Research and Literature

### Main Research

We try to learn and understand some of the several important machine learning model, and then choose what kind of model for analysis, in essence, each of the training model as a customer individual, and then the model analysis is the customer Of the analysis, in order to produce practical significance <sup>[1]</sup>. For this purpose, we have studied several machine learning models, including SVM and random forests. Because of the differences in these models, the main reason for determining the selected model depends on the specific data entered. First, SVM is a supervised learning model. For classification and regression analysis. Using SVM can help us divide our customers' data into two parts. Second, the naive Bayesian model needs to calculate the probability of each potential attribute, which can be used to analyse the weight of some training data. Another model we will use is called a random forest, consisting of a large number of decision trees. Under certain conditions, customer behaviour will be divided into multiple categories, so we need a decision tree to determine the different categories of different customers. 

Then, due to the original shortcomings of the decision tree, we can use a random forest to obtain a more reliable training model. Individual trees in a random forest will use the same machine learning model, but they will be trained by different data sets.

Later, we use the influence function to compare the results of the selected model label and the original training data to obtain the different weights of each attribute, representing the weight of each customer's behaviour <sup>[2]</sup>. The entire analysis process references and uses a published paper <sup>[3]</sup>. In order to put this theory into practice, we need to learn and summarise the technology-related information <sup>[4]</sup>.

### Software And Extreme Programming

For XP part, there are two main ways to use the methodology. The first way was by direct observation of the developers during the course of the project, and the second was by interviews with both the developers and the development management. The interviews with the developers gave a lot of information about attitudes towards different XP practices, while the interviews with the management gave information mostly about how the practices were being followed <sup>[5]</sup>. For this project, because we are our own management members, in the communication, we are good at discussing without too much problem. And the key is to communicate with customers. In order to meet the needs of communication with customers without errors, we have consulted our customers with our doubts from time to time, at the same time, we have meeting with client every two weeks, to ensure that the direction of implementation without misunderstanding.


## Evaluation

### Use of standard frameworks

Our program use scikit-learn as machine learning framework. This is a requirement that provided by our client. Moreover, we are required to research a paper – Understanding black-box predictions via Influence functions. The authors of this paper use tensorflow as machine learning framework. Thus, we also used tensorflow the simulate influence function in our program.

The data visualization framework that we used called matplotlib. Although the most popular data visualization framework in data analysis field is d3.js, but we decide not to use it. The reason is that d3.js does not natively support python, and we are required to export all generated data to d3js script before the d3js script generation diagrams. Such operation will significantly influence the running performance of our program. Thus, we decide to use matplotlib, which is one of the most popular python data visualization framework, to visualize our data. 

The links below are the articles that we researched before we made this decision:

<a href='https://github.com/cruxyoung/5615_P03B/wiki/Are-there-any-python-libraries-that-compare-to-d3.js-in-the-variety-and-quality-of-data-visualizations-they-can-produce%3F'>Are-there-any-python-libraries-that-compare-to-d3</a>

<a href='https://groups.google.com/a/continuum.io/forum/#!topic/bokeh/xaGsrSc0nW4'>Deciding between Python Bokeh or d3,js for a project</a>

The data processing package that we used called pandas. Pandas is a data processing framework that designed for big data analysis, which is suitable for our project. Our program need to process a large amount (usually millions of lines) of data. Pandas provide a series of high-performance data processing APIs to ensure the high-effectiveness data-processing process. 

The links below are the articles that we researched before we decide to use pandas:

<a href='https://tomaugspurger.github.io/modern-4-performance.html'>modern-4-performance</a>

<a href='http://gouthamanbalaraman.com/blog/numpy-vs-pandas-comparison.html'>numpy-vs-pandas-comparison</a>

### Unit test

We wrote a unit <a href=”https://github.com/cruxyoung/5615_P03B/blob/master/unittest/test.py”>test script</a> to test the usability of our program. The unit test script contains four functions: 

- test_load_data: To test whether our program could load external dataset correctly.

- test_convert: To test whether our program could correctly convert the data from original data format to data format we defined.

- test_cal_influence: to test the usability of influence function calculation module.

- test_visualisation: to test the usability of data visualization function module.

### Acceptance test

Our program is not designed for general users; thus, it is not necessary for us to consider the user experience. We observed the relationship between training times and prediction accuracy. The testing result indicated there is a directly proportional relationship between these two elements. Thus, our training model has effect and it is acceptable.


# Reflection

## Group Processes

As an agile software development methodology, Extreme Programming can help us improve our project quality and to be responsive to clients’ changing requirements, which is the big differences and advantages compared with traditional waterfall development method. Additionally, this methodology indeed speeds up the process of our project development.

The problem we encountered in during Extreme Programming process is that it is hard to assign tasks clearly and reasonably to every member in our group. Moreover, it is hard to avoid a huge amount of duplication of codes due to the pair programming.

In hindsight, we would do tasks assignment differently and try to reduce much pair programming in our project because it will improve our working efficiency and avoid unnecessary repeated work.

As for Extreme Programming roles assignment, in order to improve teamwork quality, we assign the roles in a different way compared with Extreme Programming. We set up 7 different roles in our project which are Manager, Customer, Coach, Researcher, Doomsayer, Scrum Master and Tracker. While we did not just distribute each single role to each member, the fact is that every member in our group will have one main role and some other roles. 

<a href='https://github.com/cruxyoung/5615_P03B/wiki/0.-Group-Report1-P03B'>View the roles assignment detail.</a>

We thought that it will be better for us to be responsible for our staff, we can supervise with each other during the development process because we have different roles.
As for pair programming, it is a good way to handle problems quickly, but in our project, we found it will results in a large amount of duplication of codes. So, we conclude that not every task is suitable to using this programming way, we should analyze different conditions before using this method regarding to different tasks.

#### Reflections on group aspects as well as product and processes

1) technical achievements

Through this project, we got familiar with the machine learning and learned much about related knowledge, such as influence function, tensorflow. We understood how to set up a platform and use it to compare the input data, then analyze those date and finally, output the analysis result and visualize it to make our clients easier to understand.
Moreover, we know how to cooperate with clients and how to use Extreme Programming development method to implement our project efficiently.

2) group management

We defined the background and tasks of our project by frequent communications with our clients before implementing our development. Because we tried to avoid scope creep which will influence our entire project.  <a href='https://github.com/cruxyoung/5615_P03B/wiki/Draft-of-Project-Background-and-tasks'>view the project task definition</a> . Although we cannot think about all the conditions we may encounter and make some future plans in advance, it is a good way to reduce requirements changing, which will improve our efficiency a lot.

We set up a Gantt Chart to plan and supervise our process, <a href='https://github.com/cruxyoung/5615_P03B/wiki/Draft-of-Group-reflections-and-conclusions'>View the Gantt Chart</a>. We tried our best to follow the plan, while it always be some unexpected things happen, so we communicate with clients as more as poosible and perfect the plan with the project developing.

Additionally, we set up regular client meeting and group meeting throughout all the project. The client meeting is held every 2 weeks, we will conclude the updated process of our project and some confused questions so that we can communicate these with our client. The group meeting is held every week, group members can communicate with each other and discuss some potential problems. However, sometimes the meeting time is hard to coordinate because our group has 7 members and we have different classes. Thus, we decide that we have to hold the meeting regularly to make our project in process, if someone cannot attend on time, we will get second supplement online meeting to ensure every member in our group in process.

3) Methodology followed

Agile software development methodology-Extreme Programming. The whole development process is following this methodology.
Make a Gantt Chart to plan and manage our project development.
Continuous process rather than batch, we had a large amount of small releases with continuous integration to improve our implement quality. Clients will give us some improvement advice on our releases and we will implement soon together to meet clients’ requirements.


## Extreme Programming Feedback

We have seven members and eleven XP roles including seven main roles in our group, everyone in the group has a main role and several sub roles to support others, roles allocation has shown in the beginning.

<b>Manager</b>: As a manager, he should schedule the team in several parts, form meeting and makes sure the meeting process is followed. Actually, out leader did great job with this role. We set up a meeting within group every Monday in the tutorial for programing feedback, and a meeting with our clients at Wednesday every fortnight to report our progress to the clients. Except that, the tasks have been allocated to every member accurately and timely so that everyone can finish its own work efficiently.

<b>Customer</b>: The customer takes charge of user stories and some functional tests. In our project, finding out and defining what project should be implemented. Our customer wrote some documents to define the project and make sure that what we did can satisfy clients ‘requirements.

<b>Coach</b>: The coach aims to guide team members and help them when they have trouble with coding and programing. In our project, our coach learns how to use the scikit-learn and then transfer the tutorial into a little demo for other group members to understand the library quicker. And for some team members with no experience of coding in python, our coach provides help to them.

<b>Researcher</b>: The researcher should search for files and resources for group members to help them understanding and implementing the project easily. In our project, most of us play a role as a researcher because it is a research project and one of the important tasks for us is understanding the papers which given by our clients.

<b>Doomsayer & GitHub experts</b>: The doomsayer exists and points out when we are in big trouble. It is not a big project with our team so the doomsayer actually did not has change to make contribution. However, the doomsayer in our team also play as a GitHub expert. For the reason that most of us did not have experiences using GitHub, the GitHub expert undertakes the main part of works dealing with GitHub.

<b>Scrum master</b>: The scrum master is the facilitator for an agile development team. He manages the process for how information is exchanged. In our project, our scrum master explained XP to every group member during every meeting. When scrum master noticed that the working mode was out of XP, he reminded teammates and improved that together.

<b>Tracker</b>: The tracker should follow every meeting and asks each programmer how he’s doing, takes action if things seems to be going off track. In our project, the tracker asked for progress feedback at the meeting every Monday. If some programmer meets trouble in coding, we asked help from coach and other programmer or plan to meet with our clients to discuss with them.


# References

[1] Shrikumar, A., Greenside, P., Shcherbina, A., and Kun- daje, A. Not just a black box: Learning important fea- tures through propagating activation differences

[2] Adler, P., Falk, C., Friedler, S. A., Rybeck, G., Scheideg- ger, C., Smith, B., and Venkatasubramanian, S. Auditing black-box models for indirect influence.

[3] Koh, P. and Liang, P. (2017). Understanding Black-box Predictions via Influence Functions. [online] PMLR. Available at: http://proceedings.mlr.press/v70/koh17a.html.

[4] OpenAI Blog. (2017). Attacking Machine Learning with Adversarial Examples.

[5] Daniel, K. Introducing Extreme Programming - An Experience Report.