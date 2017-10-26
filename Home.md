Twista is a Twitter streaming and analysis command line tool implemented in Python 3. It provides the following core features:

* to **crawl** HTML pages for Twitter accounts,
* to **record** Tweets (statuses, replies, retweets, replies) for a specified set of screennames,
* to **transform** collected chunks of tweets into a [NetworkX](https://networkx.github.io/) graph for follow up analysis of observed Twitter interactions using the Twista API,
* and to **query** this graph.