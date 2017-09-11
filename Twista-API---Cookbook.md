# How to load a graph

```
from twista.analysis import TwistaGraph
graph = TwistaGraph.load('graph.pickle')
```

# How to select nodes

All nodes of a graph can be accessed via the `nodes()` method. This returns a `TwistaList` which can be filtered by a lambda function. In the following case we select all nodes which belong to the political party SPD.

```
from twista.analysis import TwistaGraph
graph = TwistaGraph.load('graph.pickle')
nodes = graph.nodes().filter(lambda n: n.category() == 'SPD')
```

# How to select edges

to be done ...