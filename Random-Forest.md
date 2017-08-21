	• An ensemble of trees, not just one tree.
	• Widely used, very good results on many problems.
	• Sklearn.ensemble module:
		○ Classification: RandomForestClassifier
		○ Regression: RandomForestRegressor
	• One decision tree -> prone to overfitting
	• Many decision tree -> More stable, better generalization
Ensemble of trees should be diverse: introduce random variation into tree-building

## Each individual model might overfit to a different part of the data.
By combining different individual models into an sensemble, we can average out their individual mistakes to reduce the risk of overfitting while maintaining strong prediction performance. Random forests ara a typical example of the ensemble idea applied to decision trees.

This randomvariation during tree building happens in two ways. First, the data used to build each tree is selected randomly. Second,the features chosen in each split tests are also randomly selected. To create a random forest model you first decide on how many trees to build.

The Random Forest model is very sensitive to the max_features parameter.
	• Learning is quite sensitive to max_features.
	• Setting max_features = 1 leads to forests with diverse, and more complex trees.
	• Setting max_features = <close to number of features> will lead to similar forests with simpler trees.

Prediction Using Random Forests
	1. Make a prediction for every tree in the forest.
	2. Combine individual predictions
		a. Regression: mean of individual tree predictions.
		b. Classification:
			§ Each tree gives probability for each class.
			§ Probabilities averaged across trees.
			§ Predict the class with highest probability.

Pros:
	• Widely used, excellent prediction performance on many problem.
	• Doesn't reuqire careful normalization of features or extensive parameter tuning.
	• Like decision trees, handles a mixture of feature types.
	• Easily parallelized across multiple CPUs.
Cons:
	• The resulting models are often difficult for humans to interpret.
	• Like decision trees, random forests may not be a good choice for very high-dimensional tasks(e.g. text classifiers) compared to fast, accurate linear models.


## RandomForestClasifier Key Parameters
• n_estimators: number of trees to use in ensemble (default: 10).
	• Should be larger for larger datasets to reduce overfitting (but uses more computation).
• max_features: has a strong effect on performance. Influences the diversity of trees in the forest.
	• Default works well in practice, but adjusting may lead to some further gains.
• max_depth: controls the depth of each tree (default: None. Splits until all leaves are pure).
• n_jobs: How many cores to use in parallel during training.

Choose a fixed setting for the random_state parameter if you need reproducible results.