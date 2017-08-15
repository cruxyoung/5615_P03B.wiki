## UNDERSTANDING BLACK-BOX PREDICTIONS VIA INFLUENCE FUNCTION ##

All the information and thinking of the model learning are generated through continuous training, so you can query the extent to which a particular forecast is affected by a different data point.

If a particular training point does not exist or is weakly disturbed, such as fine-tuning a predictor function, the predicted confidence level will increase. Then the difference between the two predictive loss functions can represent the effect of the training point on the entire training after a training point.
 We know that the model is obtained through training data, and we write it into a formula and then know how the model will change after changing the training data, and we can better understand the predictions of the model by deviating from the training data. The influence function provides an efficient means for these things. 


## DISTILL THE KNOWLEDGE IN A NEURAL NETWORK ##

The distillation method can be used to migrate to small-scale models with fine-grained knowledge of large-scale training models to improve learning efficiency and to enhance the classification effect of instances that are prone to confusion in small-granularity tasks.

In short, is to train a complex network, and then directly use this network to train a simple network, for example a complex network is a teacher, and a simple network is a student.
For complex networks, the goal is to speak the probability of correct answers at the time of training, but there will be a side effect: the network assigns the probability to all the wrong answers, even if these probabilities are very small.