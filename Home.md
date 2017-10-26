Twista is a Twitter streaming and analysis command line tool implemented in Python 3. The most common workflow how to use Twista might be the following one:

1. To **crawl** HTML pages for Twitter accounts to identify Twitter accounts that should be observed,
2. To **record** Tweets (statuses, replies, retweets, replies) for a specified set Twitter accounts (screennames),
3. To **transform** collected chunks of tweets into a [NetworkX](https://networkx.github.io/) graph for follow up analysis of observed Twitter interactions using the Twista API,
4. (Maybe to enrich this graph with additional data necessary for analysis. Such kind of additional data might graph metrics like [HITS](https://en.wikipedia.org/wiki/HITS_algorithm), [pagerank](https://en.wikipedia.org/wiki/PageRank), [centrality measures](https://en.wikipedia.org/wiki/Centrality), or [lemmatisation](https://en.wikipedia.org/wiki/Lemmatisation) of Tweet texts, and more ...)
5. And finally, to **query** this resulting graph.

