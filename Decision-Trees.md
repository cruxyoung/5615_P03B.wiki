Decision trees are a popular supervised learning method that like many other learning methods we've seen, can be used for both regression and classification.

**Controlling the Model Complexity of Decision Trees**

Scikit-learn enables we to control the model complexity of our decision trees with three key parameters. First, max depth control the maximum depth or the number of split points the decision can have and it's probably the most common parameter used to reduce tree complexity and thus reduce overfitting. The min samples leaf parameter is the threshold that controls what the minimum number of data instances has tobe in a leaf to avoid splitting it further. This setting also reduces treecomplexity. Finally, max leaf nodes limits the total number of nodes that are leaves of the tree.