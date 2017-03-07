### This is just a draft version of requirements. It is going to be improved based on customer feedback.

# Functional Requirements

1. User shall login to/logout from the system.

    1.1 User shall login to the system by using their username and password.

    1.2 User shall be able to logout from the system.

    1.3. User shall be able to recover their password by answering his/her secret question.

2. User shall register to the system to use it.

    2.1. User shall enter a unique username.

    2.2. User shall enter their password, first name, last name.

    2.3. User shall select a secret question and enter an answer to be used in password recovery.

3. System shall listen the Twitter API to find the tweets containing the search criteria(s) defined by the user.

    3.1 User shall be able to add a search criteria. 

    3.2 System shall listen the Twitter  API for the search criteria(s) until the user stops it.

4. System shall be able to display the sentiments of the tweets according to filters entered by the user.

    4.1 User shall be able to see the results as a multi page table including the tweet itself, account name which shares the tweet, hashtags in the tweet, links in the tweet, sentiment of the tweet, the date when the tweet is shared and search date.
        
        
        4.1.1 Dates shall be in the format like "30.05.2016 13:25:06".

    4.2 Users shall be able to filter the results according to the date when the tweet is shared, the search date, search criterias and hashtags.

# Nonfunctional Requirements

1. The system shall use Twitter API to fetch data.
2. The system shall be developed with Java.
3. The system shall be a web client application.
4. The system shall use [Stanford CoreNLP](http://stanfordnlp.github.io/CoreNLP/) for sentiment analysis.

