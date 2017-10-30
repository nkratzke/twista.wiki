## How to load a graph

All recorded Twitter interactions are encoded in a graph. This graph can be build by recorded tweets using the `twista-build-graph.py` command. Such kind of a graph is stored in the Python serialization (pickle) format and can be loaded from file like that:

```Python
from twista.analysis import TwistaGraph
graph = TwistaGraph.load('graph.pickle')
```

This graph can be queried using the Twista API. In most cases, one of the first steps is to select the nodes or the edges of the graph.

## How to select nodes

All nodes of a graph can be accessed via the `nodes()` method. This returns a `TwistaList` which can be filtered by a lambda function. In the following case we select all nodes which belong to the political party SPD.

```Python
from twista.analysis import TwistaGraph
graph = TwistaGraph.load('graph.pickle')
nodes = graph.edges().filter(lambda n: n.category() == 'SPD')
```

## How to select edges

Like nodes, all edges of a graph can be accessed via the `edges()` method. This returns a `TwistaList` which can be filtered by a lambda function. In the following case we select all edges (Twitter interactions) taking place between nodes of different categories (for instance Twitter accounts of different political parties).

```Python
from twista.analysis import TwistaGraph
graph = TwistaGraph.load('graph.pickle')
nodes = graph.nodes()\
             .filter(lambda e: e.src_node().category() != e.dest_node().category())
```

## How to get a text corpus from all recorded Tweets

This might be an interesting use case for __natural language processing__ (NLP) experts, that are interested to retrieve a text corpus from a graph. This will return all texts of recorded tweets.

```Python
from twista.analysis import TwistaGraph
graph = TwistaGraph.load('graph.pickle')

for text in graph.corpus().unique():
    print(text + "\n")
```

Because a Tweet can be re-tweeted more than once, the content of re-tweeted Tweets might occur multiple times. So, for a redundancy free text corpus of Tweets it might be helpful to apply the `unique()` method to the result of the corpus.
This will generate a console output like this one:

```
RT @CDU_Brandenburg: Kreisreform? Keine Ahnung! Fragen und Ideen zur Erneuerung der SPD kann man an den designierten Generalsekretär... htt…

RT @kahrs: was macht merkel so?
Wie Gabriel und Schröder Steudtner freibekamen https://t.co/ywsXUWRXzS

...
```

## How to get a text corpus only from a subset of the graph

That is only slightly more complicated than to retrieve a complete text corpus. We only have to filter the graph. For instance, if we are only interested in getting the content of replies to nodes that have been labeled as 'SPD' (maybe because we are interested to investigate party-specific hate-speech phenomenons), than we could do the following:

```Python
from twista.analysis import TwistaGraph
graph = TwistaGraph.load('graph.pickle')

# NOW WITH A FILTER
reply_corpus = graph.corpus(of=lambda e: e.is_reply(), dest=lambda n: n.category() == 'SPD')
for text in reply_corpus:
    print(text)
```

This will return all texts of replies to nodes with a proximity to the party 'SPD'.