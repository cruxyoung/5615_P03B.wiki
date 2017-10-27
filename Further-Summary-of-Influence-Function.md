First Part

Introduction to the overall work
Mathematical expression of basic concepts of machine learning

Second Part

Influence Function Algorithm (second order differential and strong convex conditions)
Influence Function (second order optimization technique)
HVPs
Conjecture Gradient Method
Stochastic estimation

Third Part

Influence Function extends to non-differentiable and non-convex models
Influence Application
Auxiliary understanding of the machine learning model in the end learned what
Training-Attacks for Neural Network Model
The distribution for the debug data set is consistent
Used to fix errors in the data set


1. Introduction to the overall work

The biggest highlight of this job is to face a lot of depth learning and computer vision researchers are very concerned about a problem, that is, for a deep neural network, why it can output such a prediction result (Why did it make this prediction?). In other words, we always thought it was Black-box depth of the neural network in the end from the training set in the end to learn what? The

More importantly, this article adopted a very rigorous and standardized machine learning research paradigm. I think this is why it was chosen as Best paper one of the important reasons, but also the big brother want to machine learning and computer vision research play a leading role, and now a lot of research only pay attention to the beautiful experimental data , While ignoring the discussion of the algorithm itself, such as many studies will avoid why the model and the network structure will work, of course, this is only my personal guess.

1.1 Ask a question

Back to the just mentioned paradigm of research, the first is that we all often say a topic, is to be able to mention a good question, while the problem refinement and decomposition, the author of the article in the Black-box problem background A counterfactual problem: since we decide that the model predicts the result of the model (or the weight), and the model's parameters depend on the chosen algorithm and data, then we can not go further What are the changes in the forecast by tracking changes in training data?

This article is more specific to the decomposition of the problem, the first step, if we put a training set of samples removed, then we re-training to get the new model to make the forecast will be what kind of change? The second step, if we only on the training set of a sample data for a small disturbance, then my new model parameters to bring the forecast results will be what kind of change? Why is it in two steps? In fact, the first step is the basis of the second step, in the subsequent part of the algorithm will interpret the details of the interpretation.

In addition to mentioning a good question, this article is also commendable in theoretical deduction and proof, first proposed in the secondary micro-and strong convex conditions of the proof, and then through a number of optimization techniques, the method will be extended to non- Differentiable and non - convex models. This gradual research approach is also commonly used in the field of machine learning routines.

