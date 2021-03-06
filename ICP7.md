Welcome to In-class Programming Assignment-7

Description: Getting to know about the NLTK package to solve Natural language problem. 

Objective: Solving the problem by gathering the text data from web by using web scraping. Preprocessing and cleaning the data using NLTK package like Tokenization, Stemming, Lemmatization, POS, Named Entity Recognition and TF-IDF.

Implementation:

1. Change the classifier in the given source code to
a. SVM and see how accuracy changes
b. Set the tfidf vectorizer parameter to use bigram and see how the accuracy changes TfidfVectorizer(ngram_range=(1,2))
c. Set tfidf vectorizer argument to use stop_words='English' and see how accuracy changes.

![Question1-1](https://github.com/VINEETHREDDYSHERI/Python-Deep-Learning/blob/main/ICPLab7/screenshots/Question1-1.png)

![Question1-2](https://github.com/VINEETHREDDYSHERI/Python-Deep-Learning/blob/main/ICPLab7/screenshots/Question1-2.png)


2. Extract the following web URL text using BeautifulSoupand save the result in a file “input.txt”. 
Apply the following on the “input.txt” file [Google Wiki](https://en.wikipedia.org/wiki/Google)

•Tokenization
•POS
•Stemming
•Lemmatization 
•Trigram
•Named Entity Recognition


![Question2-1](https://github.com/VINEETHREDDYSHERI/Python-Deep-Learning/blob/main/ICPLab7/screenshots/Question2-1.png)

![Question2-2](https://github.com/VINEETHREDDYSHERI/Python-Deep-Learning/blob/main/ICPLab7/screenshots/Question2-2.png)

![Question2-3](https://github.com/VINEETHREDDYSHERI/Python-Deep-Learning/blob/main/ICPLab7/screenshots/Question2-3.png)

![Question2-4](https://github.com/VINEETHREDDYSHERI/Python-Deep-Learning/blob/main/ICPLab7/screenshots/Question2-4.png)

![Question2-5](https://github.com/VINEETHREDDYSHERI/Python-Deep-Learning/blob/main/ICPLab7/screenshots/Question2-5.png)


Video link: 

Conclusion:

In these ICP7, I learned about the NLTK package which is very helpful in the NLP domain for doing tasks like cleaning and extracting feature vector from the raw text data. 

The challenge I come across is while training the data using SVC model which is taking very long time. The problem got resolved by using the LinearSVC model.
