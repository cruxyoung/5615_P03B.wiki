> Name: Zhilinwei Chen

> Sid: 460199771

> Unikey: zche4910

# Work Done

## XP Role

After week5, My role is manager and the other one is researcher. As a manager and tracker, I have planned the team in better way based on the experience of first five weeks. <a href='https://github.com/cruxyoung/5615_P03B/wiki/Weekly-Status-Report'>weekly status</a>

1. Update basic rules of each team members, such as attendance, document writing and communication frequency
Negotiate the group meeting time with client, which would depend on individual timeline (30 minus, Wednesday every week), 
2. Allocate and summarise tasks for each member every week, 
3. Conclude weekly status for whole group,
4. Analyse the risk and issues from feedback of each member every week,
5. Trade off the allocation of technology  and non technology tasks to each one, however, it is difficult to make everyone have similar programming task due to this research project.

## Summary of technical work done

Due to further research of the paper, I summaries some important summaries below, and more summaries are already posted in the git

1. True data marked in the wrong or very common, the check on the check is a big problem, here with the impact function to find the markup error. The idea is to find the training data that has the greatest impact on the model. 

<a href='https://github.com/cruxyoung/5615_P03B/wiki/Further-Summary-of-Influence-Function'>Further Summary of Influence Function 1</a>

<a href='https://github.com/cruxyoung/5615_P03B/wiki/Further-Summary-of-Influence-Function2'>Further Summary of Influence Function 2</a>

2. There is no test set for this problem, which is used directly to indicate the effect of the training sample. The experiment is carried out on the spam classification task, the artificial training will focus on 10% of the sample label flip, training the model, the impact of each sample calculation function, check the larger value of the function of the sample, so you can quickly find the label error Of the sample, to enhance the classification accuracy.

As for programming part, I use the matplotlib pyplot library, which provides a drawing API similar to matlat, and make matplotlib.pyplot collection of command-line functions to create our drawing result. At the same time, deal with  generation of confrontational samples for further manipulation of the data with coding pair, Jie.
I found that it was important to standardise some of the data before using the training data. Although the standardised data was not essential in this project, it would certainly be meaningful if the accuracy of the data was improved. Because of the limited time, we only updates a little bit.

### Other contribution - Research extracted and shared

The goal of the paper is to measure the loss of the function if we increase the value of the empirical risk function. The structural risk function is determined by the specific training data. When the function takes a smooth condition, then the measured value is the function, which affects the function.  In the second row of the formula is the Hessian matrix. We can see that the influence function is dependent on the specific model and training data.

First, the calculation efficiency is low. In order to influence the function effectively, we must construct the Hessian matrix of the empirical risk function and the inverse of the matrix. This is unacceptable for neural network models with several million parameters, especially the reverse process will be very slow.
The best way is that we do not explicitly find the inverse of the Hessian matrix, but by Hessian-vector products.

Second, it has non-smooth loss. When the first and second derivatives of the loss function do not exist, we can eliminate these non-smooth points and we find that we can still predict well. For example, here the smoothHinge model, when t = 0.001 can better meet the actual changes.

Third, it is difficult to find the global minimum. It assume that the global minimum, but sometimes we may just get a sub-minimum. In this case, Hessian may have a negative eigenvalue.

### XP - experience

Developers communicate with customers

This is similar to the traditional software engineering, in the usual development of the software process is also very focused on communication with customers, especially in the needs analysis, summary design and acceptance test, the developer and the customer is effective communication is not Less, that will directly affect whether a project can meet the requirements of customers.

Communication between developers

Extreme programming practice has a very important principle is to pair programming, this principle seems a bit strange. But this is not the case, our experience, the so-called pair programming is not a person in the programming for this project, is better that the other in the look, another person also plays a very important role, his brain is also running. The benefits of doing so may only be realised after practice, it can not only avoid some mistakes, but also through direct discussion to solve some problems prone to ambiguity.

Customer feedback on the deliveries

In the extreme programming a very important practice is to have a live customer, from the point of view can also see the importance of customer feedback. With the on-site customers, you can always make feedback on the software, to ensure that the "aim" in the process of continuous adjustment to ensure that the direction of the software forward. Moreover, the site customers can also developers in the development process encountered problems at any time to make feedback, so that developers can avoid due to their own subjective guess and the emergence of the error.