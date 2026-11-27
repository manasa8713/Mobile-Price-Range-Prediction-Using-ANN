# Mobile-Price-Range-Prediction-Using-ANN
Mobile Price Range Classification using Machine Learning and Deep Learning. Includes data preprocessing, EDA, Vanilla ANN, Keras Tuner hyperparameter optimization, and comparative evaluation of ML algorithms.

This project focuses on predicting the price range of mobile phones based on their technical specifications using Machine Learning and Deep Learning techniques.

The dataset contains various mobile phone features such as battery power, RAM, internal memory, camera specifications, screen resolution, connectivity, and other hardware attributes.

The objective is to build an effective classification model that categorizes mobile phones into one of four price ranges based on their specifications.

This project demonstrates an end-to-end Machine Learning workflow, from data exploration and preprocessing to model development, hyperparameter tuning, evaluation, and comparative analysis.

Problem Statement

To develop and evaluate a classification model that predicts the price range of a mobile phone using its technical features and specifications.

The target variable price_range consists of four classes:

0 – Low cost

1 – Medium cost

2 – High cost

3 – Very high cost

Project Objectives

Understand and analyse the mobile phone dataset.

Perform exploratory data analysis using statistical and visual techniques.

Identify important features influencing mobile price ranges.

Perform data preprocessing and feature preparation.

Build a Vanilla Artificial Neural Network (ANN).

Fine-tune the ANN architecture using Keras Tuner.

Compare ANN performance with traditional Machine Learning algorithms.

Evaluate models using appropriate classification metrics.

Document observations, insights, and final conclusions.

Technologies and Modules Used

Python

NumPy

Pandas

Matplotlib

Seaborn

TensorFlow

Keras

Keras Tuner

Scikit-learn

Project Workflow

1. Data Collection and Understanding

Import the mobile price classification dataset.

Understand the problem statement and target variable.

Examine the dataset structure, features, and data types.

2. Exploratory Data Analysis (EDA)

Perform statistical and non-visual analysis.

Analyse feature distributions and relationships.

Visualize patterns using plots and charts.

Identify important features and record observations.

3. Data Preprocessing

Check for missing values and duplicate records.

Analyse the distribution of the target classes.

Prepare the features and target variable.

Perform feature scaling where required.

Split the dataset into training and testing sets.

4. Vanilla ANN Model

Build a standard Artificial Neural Network using Keras.

Define input, hidden, and output layers.

Select suitable activation functions and optimizer.

Train the model and monitor its performance.

5. ANN Hyperparameter Tuning

Use Keras Tuner to optimize the ANN architecture.

Experiment with the number of hidden layers and neurons.

Tune relevant hyperparameters such as learning rate, batch size, and activation functions.

Identify the best-performing ANN configuration.

6. Machine Learning Model Comparison

Train and evaluate traditional Machine Learning classification algorithms.

Compare their performance with the Vanilla ANN.

Perform hyperparameter tuning where required.

Analyse the strengths and limitations of each model.

7. Model Evaluation

Evaluate the models using appropriate classification metrics, including:

Accuracy

Precision

Recall

F1-score

Confusion Matrix

Compare the results to identify the most suitable model for mobile price range classification.

8. Observations and Conclusion

Record observations from data exploration and preprocessing.

Analyse the performance of different models.

Compare traditional Machine Learning algorithms with ANN.

Summarize the effectiveness of hyperparameter tuning.

Present the final findings and conclusions.

Key Learning Outcomes

Understanding the complete Machine Learning classification workflow.

Applying data preprocessing and exploratory data analysis.

Developing a Vanilla ANN using TensorFlow and Keras.

Performing neural network hyperparameter optimization using Keras Tuner.

Comparing traditional Machine Learning algorithms with Deep Learning.

Evaluating classification models using appropriate metrics.

Writing and documenting a structured Machine Learning project report.

Conclusion

This project demonstrates the application of Machine Learning and Deep Learning techniques to a multi-class classification problem.

By implementing a Vanilla ANN, optimizing its architecture using Keras Tuner, and comparing its performance with traditional Machine Learning algorithms, the project provides practical experience in developing, fine-tuning, and evaluating classification models.

The final model selection is based on the actual evaluation results obtained during experimentation.
