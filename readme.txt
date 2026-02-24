Hello everyone, I am Ali Khan. I am currently pursuing my Bachelor of Engineering in Artificial Intelligence and Data Science. I am very passionate about building practical AI solutions. Academically, I have maintained an overall CGPA of 9.13, and in my current semester, I scored a perfect 10 out of 10 SGPA.

This notebook is my submission for the AI, ML, Data Science Internship assignment at ParcelGuru. I chose the Issue Classifier NLP task because I really enjoy working with Natural Language Processing and finding ways to optimize real-world business operations.

Problem Definition 
Logistics platforms like ParcelGuru receive a massive volume of customer feedback and complaints daily. Manually reading and routing these issues to the correct department takes a lot of time. The main objective of this project is to build an automated text classification model that reads customer remarks and instantly categorizes them into specific issue types. This will help the support team resolve queries much faster and improve overall customer satisfaction.

Dataset Used 
I used an open-source Customer Support Dataset from Kaggle. The dataset contains real-world customer service interactions. For this assignment, I focused specifically on the text feedback and the category columns. Based on the data available, the model is trained to classify issues into categories like Order Related and Returns.

The NLP Pipeline 
I kept the pipeline very simple, clean, and highly explainable.
First, for text preprocessing, I converted all the text to lowercase, stripped out special characters and punctuation, and removed common English stopwords using the natural language toolkit library.
Second, for feature extraction, I used Term Frequency Inverse Document Frequency to convert the raw text into numerical vectors. I chose this method because it gives more weight to unique and meaningful words rather than just counting how many times a word appears.

Model Choice and Comparison 
As mentioned in the instructions, I avoided complex deep learning models and focused on practical machine learning.
For my primary model, I chose Logistic Regression. It is computationally light, easy to explain, and traditionally performs very well on text data.
For comparison, which was a bonus task, I also trained a Multinomial Naive Bayes classifier. While Naive Bayes is a great baseline for text classification, Logistic Regression generally handles complex customer sentences better.
+1

Evaluation Results 
The model was evaluated using a strict 80 to 20 train and test split to ensure there is no data leakage. You can run the evaluation cells below to see the real-time Accuracy, Precision, Recall, and F1 Scores, along with the confusion matrix I generated.

Error Analysis 
No model is perfect, and it is important to discuss where it fails. During testing, I noticed that text classifiers can struggle with mixed intents. If a customer says the delivery was late so they want to send it back, the model has to pick just one category, which can lead to misclassification. Also, sarcasm or implicit context can confuse simple models. Finally, heavy spelling mistakes or local slang might be ignored if those words are not in the model's vocabulary.

What I Would Improve With More Time 
Given more than 48 hours, I would scale this for a production environment in a few ways.
First, I would upgrade from basic word counts to a lightweight transformer model to better capture the actual meaning of the sentences.
Second, I would upgrade the system to predict multiple tags for a single review if a customer has more than one issue at the same time.
Third, I would wrap the inference function in a simple web application so it can be directly integrated into the ParcelGuru customer support dashboard.

Thank you for taking the time to review my code. I look forward to your feedback.