## XP roles and responsibilities
My XP roles in this project is researcher. As a research project, all of us should involve in the research. However, our task is challenging and it is not possible for us to finish it individually. Thus, pair programming and effective communication are the most important developing skills that we should have in order to finish our tasks.<br /> <br />
As a researcher, I need to try my best to fully understand the paper that we are required to research on - understanding black-box prediction via influence function. My responsibilities is to research on the code that provided by the author of the papers. Firstly, I should make sure the code could run on my personal laptop. Secondly, I should try to understand the overall structure of the code. Thirdly, I should put our own dataset into this program and observe it's output and learning efficiency and effectiveness.
## Weekly plan
| Week | Description | Evidence|
| --- | --- | --- |
| 1-2 |Get in touch with our client. <br />Learn basic knowledges of machine learning. <br />Project kick-off meeting.<br /> Read papers that provided by client| Articles that I read: <br />[Click here to view the article link](https://github.com/cruxyoung/5615_P03B/wiki/Articles-for-Machine-learning)<br /> Paper that I read: <br />[Click here to view the paper](https://arxiv.org/pdf/1703.04730.pdf)<br />Evidence that I finished an online course: <br />[Click here to view the picture](https://github.com/cruxyoung/5615_P03B/blob/ZixinCheng_demo/Evidence/Online%20course.png)|
| 3-4 |Prepare for first practical presentation and design presentation slides.<br />Try to use scikit-learn to implement some machine learning model. <br /> Download the code for paper "Understanding black box predictions via influence function" and run it.<br />|Slides that designed by me: <br /> [Click here to download presentation slides](https://github.com/cruxyoung/5615_P03B/tree/ZixinCheng_demo/Presentation%20slides) <br /> Code that implement a basic machine learning model:<br />[Click here to view code](https://github.com/cruxyoung/5615_P03B/blob/ZixinCheng_demo/RandomForest.py) <br /> [Click here to view dataset](https://github.com/cruxyoung/5615_P03B/blob/ZixinCheng_demo/Wholesale%20customers%20data.csv) <br />Code from the paper that modified by me to ensure it could be ran on our own laptop:<br />[Click here to view code](https://github.com/cruxyoung/5615_P03B/tree/ZixinCheng_demo/influence-release-master-working)|
| 5 | Prepare for presentation: demostration. <br /> Write individual and group report. <br />Understand the output of the program of that paper.|Presentation slides are designed by me: <br />[Click here to download presentation slides](https://github.com/cruxyoung/5615_P03B/tree/ZixinCheng_demo/Presentation%20slides)<br />Section "system structure" of the report is written by me: <br />[Click here to view system structure](https://github.com/cruxyoung/5615_P03B/wiki/System-structure)|
|6-8|Modify the code for paper "understanding black box predictions via influence function", to make sure it could load our own data. <br />|[Click here to view the modified code](https://github.com/cruxyoung/5615_P03B/blob/jie_packed/scripts/load_animals.py)|
|9-11|Put our own data to the modified program and observe the training effectiveness and efficiency. <br />Prepare for the customer deployment. <br />Last meeting with our customer to present the achievements. |[Click here to view the training model code](https://github.com/cruxyoung/5615_P03B/blob/jie_packed/scripts/rbf_test_fig.py)|
|12-13|Write final group report and final individual report <br /> Prepare for the final demonstration.|Presentation slides are designed by me: <br />[Click here to download presentation slides](https://github.com/cruxyoung/5615_P03B/tree/ZixinCheng_demo/Presentation%20slides)<br />Section "Evaluation" in the final report is written by me: <br />[Click here to view the final report](https://github.com/cruxyoung/5615_P03B/wiki/Final-Report)|
## Quality assurance
We wrote a unit test script to ensure the quality of our works. The unit test script code could be viewed here:<br />[Click here to view the unit test script](https://github.com/cruxyoung/5615_P03B/blob/jie_packed/unittest/test.py)<br />
The unit test code has four functions, the table below illustrates the effect for each function:

## Test script

| Function | Description  |
| --- | --- |

|test_load_data|Test whether our program could load external dataset correctly.|
|test_convert|Test whether our program could correctly convert the data from original data format to data format we defined.|
|test_cal_influence|Test the usability of influence function calculation module.|
|test_visualisation|Test the usability of data visualization function module.|
## Achievements
| Achievement | Description |
| --- | --- |
| Learned the basic knowledge of machine learning. | I have learnt some machine learning knowledges from this project, including basic concepts, training model structure and random forest. |
|Learned how to use scikit-learn|We are required to use scikit-learn to develop our training model. During the development process, I have got familiar with this machine learning framework and have ability to use it to develop some basic machine learning model. However, I still have no ability to develop a high-efficiency machine learning model.|
|Understood the paper "Understanding black box predictions via influence function" and able to modify the code that provided by user to create our own learning model.|Our major task is to modify the code that provided by the author of this paper. I did some research on these code and now have ability to use this code to create my own machine learning model.|
