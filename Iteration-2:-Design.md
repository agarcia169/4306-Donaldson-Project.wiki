# Requirements:

## Donaldson Twitter Analysis

## 1. Team Info:

Team Name: D.O.N.A.L.D.S.O.N   T.W.I.T.T.E.R   A.N.A.L.Y.S.I.S

- Alex Garcia
- Adebolanle Balogun
- Joel King

## 2. Vision Statement: 

A program that grabs Tweets from the official Twitter accounts of companies that do business with Donaldson, and analyzes them for mentions of powertrain alternatives to internal combustion engines. The program can provide that data in aggregate or by company, possibly in a manner indicating chronology and/or positive/negative tone.

## 3. Feature List: 

- Save a list of company Twitter handles (by Twitter unique ID#).

- Retrieve and store Tweets per Twitter handle.

- Search for Tweets for mentions of alternative powertrains.

- Show Historical mentions of powertrain tech by company

- See overall global mentions of selected powertrain

- See all or selection of powertrain mentions by percentage

- Analyze sentiment of mentioned powertrain, provide analyzed data.

## 4. UML Use Case Diagram: Improved use case model from the previous iterations.

![](https://github.com/agarcia169/4306-Donaldson-Project/blob/main/images/useCaseModel3.drawio.svg)

## 5. Key use-cases: Improved list of key use cases from the previous iteration.

#### Adding a company:

User requests the ability to add a company to the database. Program requests both company name (required/not-null) and Twitter handle (required/not-null) to be input via keyboard, or via a file it reads in, permitting multiple companies to be added at once. The program verifies that each handle is valid and not already in the database under the retrieved ID and presents information from that account (bio/description, perhaps) and asks to confirm this is the correct account. If confirmed, company is added to database for later use. No further analysis occurs at this time.

***

#### Selecting companies, date range, powertrains:

A user either selects companies from a command-prompt menu or uploads a CSV containing companies to be selected.

A user can also select a date range, and/or powertrains.

This selection persists until changed, and can be used in multiple steps (such as updating tweets a specific date range of tweets, analyzing tweets, then displaying information about those tweets such as powertrain info, all separate steps).

#### Pulling down a company's tweets for analysis:

Company/date/powertrain selection occurs as above. User asks program to query for new Tweets, possibly by count, possibly by date range, or other alternatives. Program asks for confirmation, with warnings on how this request will impact the Tweet caps. Both quarter-hourly and monthly caps are involved in this. If the user confirms the action, [this API interface](https://developer.twitter.com/en/docs/twitter-api/tweets/timelines/api-reference/get-users-id-tweets#tab2) is queried.

Note: this pulls down all relevant data for analysis and storage in the database. No further requests that impact the monthly cap should be required?

***

#### Display data

Dumps CSV containing powertrain mentions, labeled by time or other methods of categorization. May be as a simple CSV for use in whatever program Donaldson deems fit? This avoids locking them into whatever poor UI we would likely settle on.

## 6. Sequence Diagrams: Key use-cases explained as sequence diagrams (a few of them) to identify key components of the system.

![](https://github.com/agarcia169/4306-Donaldson-Project/blob/main/images/AddCompanySequence%20v1.drawio.svg)

![](https://github.com/agarcia169/4306-Donaldson-Project/blob/main/images/Selecting%20Companies%20in%20DataBase.drawio.svg)

![](https://github.com/agarcia169/4306-Donaldson-Project/blob/main/images/MovingTweetsIntoDB.drawio.svg)

## 7. Architecture:

Process architecture (repository-esque):
![image](https://github.com/agarcia169/4306-Donaldson-Project/blob/main/images/architecture2.drawio.svg)

Using NLTK framework. Particularly VADER. Maybe others.
Using TweePy to access Twitter.
Likely using MySQL.

## 8. UML Class diagram(s):

- You don't need the fanciest class diagrams but we do expect appropriate use of associations, including the multiplicity (0..n, 2, *, etc) and whole-part (diamond) annotations; use the proper arrow for inheritance; and, include fields not otherwise shown in the diagram as well as methods (no getters/setters, just meaty stuff) in the class box. Check this reference [design lecture notes](http://pl.cs.jhu.edu/oose/lectures/design.shtml#uml). Give examples and list the features of UML you need to use.
- The diagram(s) should be reasonably complete in that associations and actions (aka methods) alluded to in the use-cases/storyboards should be shown in the diagram.
- Keep the diagrams from becoming so big and the edges so tangled that it is not readable. An unreadable diagram is a useless diagram. For instance, don't include obvious stuff like getter/setter methods.
- Consider diagramming each package/component separately so there are many small diagrams instead of one large diagram.

(this first picture is showing a database that is currently not in use)

![](https://github.com/agarcia169/4306-Donaldson-Project/blob/main/images/database.drawio.svg)

Database structure relationships

![](https://github.com/agarcia169/4306-Donaldson-Project/blob/main/images/relationships.drawio.svg)

(current)

![](https://github.com/agarcia169/4306-Donaldson-Project/blob/main/images/UML%20class%20diagram_3.drawio.png)
## 9. Initial code:

- For this iteration the goals are to get everyone with a good development environment, getting familiar with the development stack you are using, and writing initial code.
- If you want to write some prototyping code to test some library or framework you are using, put it in a special spot in your Github repository, for example in a prototyping/ directory.
- You are required to have at least something there, including a hundred (or more) lines of original code. Please add a sentence or two to the wiki under this heading describing your initial implementation.
- All members of the group need to be able to have the dev stack stood up on their own development platform.
- Everyone will also need to make at least one commit to the GitHub repo for the group. If it is just a line in the readme so be it, but you need to have checked out the repo on your own computer and made the change there, don't just use the GitHub interface to edit.

[https://github.com/agarcia169/4306-Donaldson-Project/blob/main/prototyping/sentimentTest.py](https://github.com/agarcia169/4306-Donaldson-Project/blob/main/prototyping/sentimentTest.py) (Mostly not original code. Taken from NLTK example, with their test sentences replaced with tweets. Used this code to verify everyone has everything NLTK-related set up on their machine.)

[https://github.com/agarcia169/4306-Donaldson-Project/blob/main/prototyping/keyGetTest.py](https://github.com/agarcia169/4306-Donaldson-Project/blob/main/prototyping/keyGetTest.py) (Testing TweePy functionality.)

```python
from configparser import RawConfigParser
import tweepy
config = RawConfigParser()
config.read('../config/api_keys.cfg')

#API_KEY = config.get('twitter','api_key')
#API_KEY_SECRET = config.get('twitter','api_key_secret')
BEARER_TOKEN = config.get('twitter','bearer_token')

client = tweepy.Client(BEARER_TOKEN)
thisUser = client.get_user(username="AGCO_Power")
#thisUser = client.get_user(id=1148529339203543040)
print(thisUser)
```

[https://github.com/agarcia169/4306-Donaldson-Project/blob/main/prototyping/testConnect.py](https://github.com/agarcia169/4306-Donaldson-Project/blob/main/prototyping/testConnect.py) (Used to test MySQL connectivity. Significant chunks are not original code.)

```python
import mysql.connector
from mysql.connector import errorcode
from configparser import RawConfigParser
# RawConfigParser is used because certain keys from Twitter use % signs,
# which the regular parser interprets non-literally.
config = RawConfigParser()

server_file_location = '../config/server.cfg'
# An example file for server.cfg. Note the lack of spaces between = signs.
# [mysql]
# username=example
# password=example
# host=example
# database=example
# port=example
api_key_file_location = '../config/api_keys.cfg'
# An example file for api_keys.cfg. Note the lack of = signs. 
# [twitter]
# API_KEY=example
# API_KEY_SECRET=example
# BEARER_TOKEN=example

config.read(server_file_location)
config.read(api_key_file_location)

API_KEY = config.get('twitter','api_key')
API_KEY_SECRET = config.get('twitter','api_key_secret')
BEARER_TOKEN = config.get('twitter','bearer_token')
USER= config.get('mysql','username')
DATABASE = config.get('mysql','database')
HOST = config.get('mysql','host')
PASSWORD = config.get('mysql','password')
PORT = config.get('mysql','port')

try:
  cnx = mysql.connector.connect(user=USER,
                                host=HOST,
                                password=PASSWORD,
                                port=PORT,
                                database=DATABASE)
except mysql.connector.Error as err:
  if err.errno == errorcode.ER_ACCESS_DENIED_ERROR:
    print("Something is wrong with your user name or password")
    print(err)
  elif err.errno == errorcode.ER_BAD_DB_ERROR:
    print("Database does not exist")
  else:
    print(err)
else:
  print("WOOOO! We connected!")
  cnx.close()
```

https://github.com/agarcia169/4306-Donaldson-Project/blob/main/prototyping/Iteration2.py

```python
#This is most of the example code
#from https://www.nltk.org/howto/sentiment.html

from nltk.classify import NaiveBayesClassifier
from nltk.corpus import subjectivity
from nltk.sentiment import SentimentAnalyzer
from nltk.sentiment.util import *
import tweepy
import json

from configparser import RawConfigParser
# RawConfigParser is used because certain keys from Twitter use % signs,
# which the regular parser interprets non-literally.
config = RawConfigParser()

server_file_location = '../config/server.cfg'
# An example file for server.cfg. Note the lack of spaces between = signs.
# [mysql]
# username=example
# password=example
# host=example
# database=example
# port=example
api_key_file_location = '../config/api_keys.cfg'
# An example file for api_keys.cfg. Note the lack of = signs. 
# [twitter]
# API_KEY=example
# API_KEY_SECRET=example
# BEARER_TOKEN=example

config.read(api_key_file_location)

BEARER_TOKEN = config.get('twitter','bearer_token')

client = tweepy.Client(BEARER_TOKEN)
thisUser = client.get_user(username='Honda')
#thisUser = client.get_user(id=1148529339203543040)
# 1st method for pulling tweets thisUser2 = client.user_timeline(1148529339203543040,1570812262394302467,1570812262394302467,50,2)

#print(thisUser2)

#---------------------------------------------------------


# Get User's Tweets

# This endpoint/method returns Tweets composed by a single user, specified by
# the requested user ID

#user_id = 17341358
#print(thisUser.data.id)
#response = client.get_users_tweets(user_id)

response = client.get_users_tweets(thisUser.data.id, max_results=10)
# By default, only the ID and text fields of each Tweet will be returned
#for tweet in response.data:
#print(tweet.id)
#print(tweet.text)
sentences = []
for tweet in response.data: 
    sentences.append(tweet.text)

sentences.append(client.get_tweet(1582288435288502272).data.text)
sentences.append(client.get_tweet(1581917582101458944).data.text)

# By default, the 10 most recent Tweets will be returned
# You can retrieve up to 100 Tweets by specifying max_results

from nltk.sentiment.vader import SentimentIntensityAnalyzer

from nltk import tokenize
#lines_list = tokenize.sent_tokenize(paragraph)
#sentences.extend(lines_list)
for sentence in sentences:
    sid = SentimentIntensityAnalyzer()
    print(sentence)
    ss = sid.polarity_scores(sentence)
    for k in sorted(ss):
        print('{0}: {1}, '.format(k, ss[k]), end='')
    print()
```

## 10. Project Timeline:
Gannt Chart:
(https://docs.google.com/spreadsheets/d/1jEJSRBGxjxI4JhSFftpiE_FTMSXZFAIm43WYuJ2ljNY/edit#gid=0)

GitHub Projects: 
https://github.com/users/agarcia169/projects/2

![image](https://user-images.githubusercontent.com/79353261/196582421-80e734f9-4b03-4d3c-b301-03abecb4b524.png)
