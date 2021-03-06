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

The fetch_20newsgroups dataset contains Newspaper articles with 20 different newsgroups. **TfidfVectorizer** is used to convert the given raw data into feature vector. These technique is called Term Frequency-Inverse Document Frequency(TF-IDF). By default **TfidfVectorizer** uses the unigram. 

(a)When LinearSVC model is applied on the dataset, the model was able to achieve 85.3% accuracy which is 7% more than that of Naive Bayes model.

(b)When LinearSVC is applied on the feature vector which is a combination of both Unigram and bigram, the model is performing slightly better than the previous model. The accuracy is 85.7%.

(c)When LinearSVC is applied on the feature vector after removing stop words and also including combination of both Unigram and bigram, the model is performing better than the first model but not as good as second model. The variation is very small. The accuracy is 85.6%.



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

The content of the site can be obtained by making use of the **requests.get()** function. BeautifulSoup will be used to parse the html data. The Title of the page can be accessed by **bsObj.title.string**. The text is extracted from the paragraph and also from header using **bsObj.find_all()** function. The text is then stored into the **input.txt** file.

Tokenization is the process of splitting that given text data into tokens. Sentence tokenization and word tokenization are two methods that are available in tokenization.

Stemming converts the given word to its root word by following some predefined conditions. It doesn't take context of sentence into consideration. Lancaster Stemmer, Porter Stemmer and Snowball Stemmer are three variation of stemming. 

Lemmatization on the other hand converts given word to root word by taking the context into consideration (i.e First find POS and then applies normalization rules to convert the word into root word). The Lemmatization is slow when compared to stemming. The root word obtained by Lemmatization is accurate since it takes context into consideration.

The function **pos_tag()** returns Part of speech of the word in the corpus. The code **ne_chunk(pos_tag(word_tokens))** classifies the each word in the corpus to Name of the persons, Location, Organization. This is called Named Entity Recognition which is a subtask of information extraction. Trigram is a contiguous sequence of 3 words from a given sample of text.


Video link: [ICP7 Video Link](https://youtu.be/agehm0IRIX0)

Conclusion:

In these ICP7, I learned about the NLTK package which is very helpful in the NLP domain for doing tasks like cleaning and extracting feature vector from the raw text data. 

The challenge I come across is while training the data using SVC model which is taking very long time. The problem got resolved by using the LinearSVC model.
