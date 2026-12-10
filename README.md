# Applied AI Solutions for Business and Technology<br>

**Ranga Sai Tiruvoipaty**<br>
Southwest Baptist University<br>
CIS-5523-HYB2C - Applied AI Solutions for Business and Technology<br>

---

## Reflection<br>

**What I learned across all modules**<br>
In this course I completed seven projects that took me from the basics of machine learning to neural networks and natural language processing. I started with a review of machine learning concepts and an end-to-end project, then moved on to classification with the MNIST dataset, Support Vector Machines on the Wine dataset, Decision Trees, Dimensionality Reduction, Artificial Neural Networks with Keras, and an NLP project that classifies SMS messages as spam or ham.<br>
The classification project showed me that an accuracy of around 90% can be misleading on an imbalanced dataset like MNIST, where only about 10% of the digits are 5s. Precision, recall, and F1-score gave me a clearer picture. My classifier for the digit 5 had a precision of 0.837 and a recall of 0.651, and for the digit 3 the precision was 0.911 and the recall was 0.655, with ROC-AUC scores around 0.96 for both.<br>
In the SVM project, LinearSVC scored about 91% on the raw wine data and about 97.7% after I scaled the features. After tuning C and gamma with RandomizedSearchCV, the kernelized SVM reached about 97.8% on the test set. In the Decision Trees project I learned about overfitting and built a Random Forest by hand from 1,000 trees trained on small subsets and combined with majority voting. In the Dimensionality Reduction project, PCA cut the training time of an SGDClassifier from 3 minutes 48 seconds to about 41 seconds, but it did not help a RandomForestClassifier, and t-SNE gave the clearest visualization of the MNIST digits compared with PCA, LLE, MDS, and LDA.<br>

**Skills I developed**<br>
- Data preprocessing: feature scaling, pipelines, and cleaning text by lowercasing and removing punctuation and stopwords before converting it to numbers with Bag-of-Words.<br>
- Model training and evaluation: cross-validation, confusion matrix, precision, recall, F1-score, ROC-AUC, and test set accuracy.<br>
- Model tuning: RandomizedSearchCV for the SVM, hyperparameter search for Decision Trees, and learning rate search, early stopping, and TensorBoard for neural networks.<br>
- Visualization: ROC curves, t-SNE and other dimensionality reduction plots, TensorBoard learning curves, and a chart of predictions for SMS test messages.<br>
- Tools: Python, NumPy, Pandas, Matplotlib, Scikit-learn, and TensorFlow/Keras.<br>

**How these projects prepare me for real-world ML tasks**<br>
These projects gave me practice with the full workflow of a machine learning task: understanding the data, preparing it, choosing a model, training it, tuning it, and judging the results with suitable metrics. The topics connect to real uses such as fraud detection, image recognition, forecasting, and spam filtering. My neural network reached about 97.7% accuracy on the MNIST test data and my SMS spam classifier reached about 98.3%, so I have hands-on experience building models that give useful results on real datasets.<br>

## AI Statement<br>

I used Generative AI tools, mainly Gemini, as a learning assistant during these projects. I used it to understand the assignment instructions and the code, and to get explanations of concepts such as the confusion matrix, precision and recall, SVM hyperparameters, PCA and t-SNE, perceptrons, early stopping, and text preprocessing. It also helped me with some code snippets, such as the code for classifying the digit 3. When I got errors, I used it to find the cause and debug them, and it helped me interpret my results, which I compared against my own notebook outputs. I ran and tested the code myself, wrote my own answers and reflections, and I am responsible for the work I submitted.<br>

## Projects Completed in This Course<br>

**Project 1 Chapter 1: Machine Learning Review**<br>
I reviewed the fundamentals of machine learning and worked through an end-to-end machine learning project on housing data. This covered exploring and visualizing the data, preparing it with pipelines, training several models, comparing them with cross-validation, and fine-tuning the best one with Grid Search and Randomized Search.<br>

**Project 2 Chapter 3: Classification**<br>
I trained binary classifiers on the MNIST dataset for the digits 5 and 3 and measured them with cross-validation, the confusion matrix, precision, recall, F1-score, and the ROC curve.<br>

**Project 3 Chapter 5: Support Vector Machines**<br>
I trained SVM models on the Wine dataset, compared LinearSVC with kernelized SVM, and tuned C and gamma with randomized search to reach about 97.8% test accuracy.<br>

**Project 4 Chapter 6: Decision Trees**<br>
I trained Decision Tree classifiers, tuned their hyperparameters, and built a Random Forest by hand from 1,000 trees using majority voting. I also wrote about overfitting and real-world uses such as weather forecasting and credit card fraud detection.<br>

**Project 5 Chapter 8: Dimensionality Reduction**<br>
I used PCA, LLE, MDS, LDA, and t-SNE on MNIST images and compared their speed and how clearly they separated the digits. I also tested how PCA affects training time and accuracy for different classifiers.<br>

**Project 6 Chapter 10: Artificial Neural Networks**<br>
I built and trained neural networks with Keras, found a good learning rate, used early stopping and TensorBoard, and wrote about how a perceptron works and the advantages and disadvantages of ANNs.<br>

**Project 7 Chapter 16: Natural Language Processing**<br>
I built an SMS spam classifier using text preprocessing, tokenization, Bag-of-Words with CountVectorizer, and a TensorFlow/Keras neural network that reached about 98.3% test accuracy. I also made a flowchart of the process and an interactive interface for testing messages.<br>

## Link to the Project Notebooks<br>

[Link to Project on Google](https://drive.google.com/drive/folders/1NWUaqHErfOrrqzDQKu6dF-5pH4FwkvfG?usp=sharing)<br>

---

## Conclusion<br>

Completing these seven projects was a valuable learning experience for me. Each assignment showed me a different machine learning technique, and doing the work myself helped me connect the theory from the chapters with real programming. I can now choose a suitable algorithm, prepare the data, train a model, and judge the results with metrics such as precision, recall, and F1-score along with accuracy.<br>
This course has increased my interest in Artificial Intelligence and how it can be used in business and technology. I look forward to using these skills in future projects and real-world work.<br>

**Thank you for visiting my AI for Business Learning Portfolio!**<br>
