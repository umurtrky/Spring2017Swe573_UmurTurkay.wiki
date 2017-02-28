### This is just a draft version of requirements. It is going to be improved based on customer feedback.

# Functional Requirements

1. User shall login to/logout from the system.

    1.1 User shall login to the system by using their email and password.

    1.2 User shall be able to logout from the system.

    1.3. User shall be able to recover their password by answering his/her secret question.

2. User shall register to the system to use it.

    2.1. User shall enter a unique email address.

    2.2. User shall enter their password, first name, last name, date of birth.

    2.3. User shall select a secret question and enter an answer to be used in password recovery.

3. User shall be able to search for tweets containing a specific hashtag or a keyword.

    3.1 User shall be able to enter a keyword/hashtag to search.

    3.2 System shall bring results of search to the screen including the tweet, account name of the tweet and the date when the tweet is shared in the format like "30.05.2016 13:25:06".

4. System shall  be able to detect the sentiment of the tweets in a search result.

    4.1 System shall detect the sentiment of the tweet(s) selected among the search result by the user.

    4.2 System shall record the sentiment of the tweets if sentiment analysis is done.

5. User shall be able to see the tweets which he/she did sentiment analysis at any time.

    5.1 User shall be able to see the tweet history as a multi page table.

    5.2 User shall be able to search for tweets which has a specific keyword/hashtag in the history table.

# Nonfunctional Requirements

1. The system shall use Twitter API to fetch data.
2. The system shall be developed with Java.
3. The system shall be a web client application.
4. The system shall use [Stanford CoreNLP](http://stanfordnlp.github.io/CoreNLP/) for sentiment analysis.

