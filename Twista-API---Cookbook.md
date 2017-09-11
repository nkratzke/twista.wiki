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

spd_nodes = lambda n: n.category() == 'SPD'
nodes = graph.nodes().filter(spd_nodes)
```

# How to select edges

Like nodes, all edges of a graph can be accessed via the `edges()` method. This returns a `TwistaList` which can be filtered by a lambda function. In the following case we select all edges (Twitter interactions) which start in nodes belong to the political party CDU/CSU and end in nodes belonging to the party SPD.

```
from twista.analysis import TwistaGraph
graph = TwistaGraph.load('graph.pickle')
cdu_spd = lambda e: e.src_node().category() == 'CDU/CSU' and e.dest_node().category() == 'SPD'
nodes = graph.nodes().filter(cdu_spd)
```