Twista is a Twitter streaming and analysis command line tool implemented in Python 3. It provides the following core features:

1. to **crawl** HTML pages for Twitter accounts to identify Twitter accounts that should be observed,
2. to **record** Tweets (statuses, replies, retweets, replies) for a specified set of screennames,
3. to **transform** collected chunks of tweets into a [NetworkX](https://networkx.github.io/) graph for follow up analysis of observed Twitter interactions using the Twista API,
4. and to **query** this graph.