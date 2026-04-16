🔹 Train-Test Split

Train-test split is a fundamental concept in machine learning used to evaluate the performance of a model. It involves dividing the dataset into two subsets:

Training Set: Used to train the model. The model learns patterns and relationships from this data.
Testing Set: Used to evaluate the model’s performance on unseen data.

Typically, the dataset is split in ratios like 80:20 or 70:30, where the larger portion is used for training and the smaller for testing.

This approach helps ensure that the model generalizes well and does not simply memorize the training data (a problem known as overfitting). By testing the model on new data, we can better understand how it will perform in real-world scenarios.

In Python, this is commonly implemented using train_test_split from the sklearn.model_selection module.
