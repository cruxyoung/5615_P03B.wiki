# Group reflections and conclusions
## Challenge
l   The data of label training have expensive cost  
l   The deep and large-scale models are difficult to train  
l   The large-scale distributed computation is complex  
l   The algorithms of black box learning have limitations  
l   The personal intelligence has huge gap with swarm intelligence  
## Limitation
SVM  
For each mapping function F in the high dimension, there have no suitable methods to determine F, which is the key function. So for those general problems, SVM just turn the difficulty of complexity of high dimensional space into the difficulty of finding key function. Besides, even if the key function has been decided, we need to figure out the quadratic programming while solving the problem of key function, which requires a large amount of storage space. This is also a limitation of SVM.  
Random Forests  
Random forests have been proved that had overfitting problem dealing with classifications or regression problems which have serious noise features. In addition, for data which attributes have different values, the attributes which have more kinds of values will have more impact on random forests, so the attributes weights of random forests on this kind of data are not responsible.  
Naïve Bayes  
1.  The probability of test classification which does not have characteristic is 0, which should ignore it directly.
2.  The calculated probability results can be compared with size, but there is no physical meaning while the weight after tricking has.
3. Naïve Bayes set up based on conditional independence hypothesis, but in real situation, it is very difficult to be completely independent.

## Gantt Chart
![](https://github.com/cruxyoung/5615_P03B/blob/Tong_demo/Img/Gantt%20Chart%201.png)
![](https://github.com/cruxyoung/5615_P03B/blob/Tong_demo/Img/Gantt%20Chart%202.png)