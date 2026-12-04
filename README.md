# Applied AI Solutions for Business and Technology<br>
# Kavya Sri Kasula<br>

# Reflection section<br>
# What you learned across all modules
In CIS 5523, I learnt how to take a machine learning problem and go from the raw data to a model that I can explain its outcomes. The California housing project taught me to explore the data before fitting a model. I was able to map median house values and plot them against median income, which helped me to understand geographic trends and connections between variables. In the MNIST digit classification assignment, I learned why accuracy might be a misleading metric when the class you are interested in is rare. The classifier was very accurate overall, but the recall demonstrated that it still missed a lot of the handwritten 5s.

From the Iris and Wine SVM exercises, I learnt about feature scaling and model settings and how they affect performance. From the decision tree assignment, I learned that a single tree can overfit, and that the predictions of multiple trees can be combined by majority voting to improve generalization. In my experience with PCA on MNIST, reducing the number of features has different effects on models. In my experiment, PCA allowed the SGD classifier to train faster and enhance accuracy, while Random Forest took longer to train and lost accuracy. The t-SNE exercise taught me how a 2D graphic may find patterns in high-dimensional data. These approaches were combined in the SMS spam project, from the raw messages to the text preprocessing, to the feature extraction, model training, and evaluation.

# Skills you developed (e.g., data preprocessing, model tuning, visualization)
These projects have been a great opportunity to gain more hands-on experience preparing data for use in machine learning. In the SMS spam project, I learned how to split the data into training and test sets, scale the numerical features, and represent text messages using Bag-of-Words and TF-IDF. I compared the settings of the models using cross-validation and randomized search, and tested the chosen model on data that the model has not seen during training. I made scatter plots and decision boundary plots to see how the model was distinguishing the classes. Confusion matrices showed me which classes the model confused. I also learned that accuracy, recall, F1, and ROC-AUC each tell me something different about how well a classifier does on the problem.

# How these projects prepare you for real-world ML tasks
These projects made me more aware of the business implications of errors in the models. In a spam filter, tagging a valid message as spam and not tagging a spam message as spam have different repercussions. I can use that same approach in my AI ops work when I’m assessing a model that classifies alarms or support tickets. Missing a crucial incident can delay a response, and too many false alarms can make it easier to miss significant notifications. I would start with a simple baseline, test the model on data it has never seen, and look at the kind of errors it produces before concluding that it is suitable to assist an operational decision.

# AI Statement (Write a paragraph on how you used Generative AI for these projects)
When I got stuck on some Python code or wanted a simpler explanation of a concept, I'd use ChatGPT. SVM project taught me how to scale data and how Randomized search can be used to get better model parameters. In the SMS spam project, I wondered how Bag-of-Words and TF-IDF convert text into numbers and how to interpret the confusion matrix. The code was run on Google Colab, and I validated the findings on my own. I also had ChatGPT enable me to articulate what I learnt for my reflection.

# Projects completed in this course:<br>
Project 1 Chapter 1: Machine Learning Review<br>
Project 2 Chapter 3: Classification<br>
Project 3 Chapter 5: Support Vector Machines<br>
Project 4 Chapter 6: Decision Trees<br>
Project 5 Chapter 8: Dimensionality Reduction<br>
Project 6 Chapter 10: Artificial Neural Networks<br>
Project 7 Chapter 16: Natural Language Processing<br>

# Link to the Project Notebooks:<br>
Chapter 1: Machine Learning Review: PDF attached<br>
Chapter 3: Classification: https://colab.research.google.com/drive/1Vvbg_lYnWe-_sx2wwLHQ34FWEnKXZWaW?usp=sharing<br>
Chapter 5: Support Vector Machines: https://colab.research.google.com/drive/1UnUKBwIqH8Z2-cgfKoxIkpjiVl23ycsz?usp=sharing<br>
Chapter 6: Decision Trees: https://colab.research.google.com/drive/1supiSB6KrkZhJsR_N6SYKgdVa4CM8jNH?usp=sharing<br>
Chapter 8: Dimensionality Reduction: https://colab.research.google.com/drive/1jTHes3Y2JQHlkAEbbWIhjOUWaxLY10M3?usp=sharing<br>
Chapter 10: Artificial Neural Networks: https://colab.research.google.com/drive/1HsNUflPVHDDZGM8BTncDZ7ajl3iaIcAk?usp=sharing<br>
Chapter 16: Natural Language Processing: https://colab.research.google.com/drive/1sL39FvSQvo0D_fqCrGT3eVAVKHsznUBx#scrollTo=70e9a285<br>
