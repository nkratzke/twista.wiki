## Introduction

Twista is a Twitter streaming and analysis command line tool implemented in Python 3. It provides a toolsuite to record public Twitter streams in a standardized and reproducible way. These recorded Twitter streams can be provided as datasets for data scientists and other kind of researchers. The most common workflow how to use Twista might be the following one:

1. To **crawl** HTML pages for Twitter accounts to identify accounts that should be observed.
2. To **record** Tweets (statuses, replies, retweets, replies) for a specified set Twitter accounts (screennames).
3. To **transform** collected chunks of tweets into a [NetworkX](https://networkx.github.io/) graph for follow up analysis of observed Twitter interactions using the Twista API.
4. *(Maybe to enrich this graph with additional data necessary for analysis. Such kind of additional data might be  graph metrics like [HITS](https://en.wikipedia.org/wiki/HITS_algorithm), [pagerank](https://en.wikipedia.org/wiki/PageRank), [centrality measures](https://en.wikipedia.org/wiki/Centrality), or [NLP](https://en.wikipedia.org/wiki/Natural_language_processing) processing outcomes like [POS-tagging](https://en.wikipedia.org/wiki/Part-of-speech_tagging), [lemmatisation](https://en.wikipedia.org/wiki/Lemmatisation) of Tweet texts, and more ...)*
5. And finally, to **query** this resulting graph.

These steps are supported by a set of command line tools and a graph processing API.

- **Crawling** is supported via the `twista-crawl.py` command.
- **Recording** is supported via the `twista-record.py`command.
- **Graph building** is supported via the `twista-build-graph.py`command.
- **Enriching the graph** with additional computable attributes is supported via the `twista-enrich-graph.py`command.
- And **querying** the resulting graph is done via a special graph API supporting a functional style of programming.

These commands and the workflow are explained using a simple example. Imagine you would want to record Tweets from and interactions with politicians to get insights into political discussions on social media networks. Just to have an example, we want to record Twitter interactions with politicians of the two largest parties of Germany, the conservative *CDU/CSU* and the social democratic *SPD*. Obviously, other target groups would work as well.

## Install Twista

Currently the lastet version of Twista can be only installed the following way:

```SH
git clone https://github.com/nkratzke/twista.git 
cd twista
python3 setup.py install
```

## 1st STEP: Crawling for Twitter Accounts

Your first task would be to identify relevant Twitter accounts to follow. The `twista-crawl.py` command is intended to support this task in a reproducible and automatized way. The command takes two arguments:

- `--crawl`: a JSON file that encodes web pages, that should be crawled for Twitter screennames.
- `--out`: a JSON file that is written by this command. This file contains all found Twitter screennames. 

A typical file that encodes the to be crawled websites may look like so:

```JSON
{
    "CDU/CSU": [
        { 
          "url": "https://www.cducsu.de/abgeordnete", 
          "follow_depth": 0 
        }
    ],
    "SPD": [
        { 
          "url": "http://www.spdfraktion.de/abgeordnete/alle?wp=19&view=grid&old=19", 
          "follow_depth": 0 
        }
    ]
}
```

The following shell command will take this `crawl.json` file as crawling input and will search for all Twitter accounts that are referenced in the provided `url`s. The `followed_depth` declaration indicates how many link depths should be followed when crawling the `url`. A `followed_depth` of 0 says, that only the provided `url` is crawled and no follow-up links are followed. Provided `url`s must be categorized in order to group found Twitter accounts. In our case, we categorize the `urls` using the party names. Doing so, all found Twitter accounts are categorized according to their party.

```SH
> twista-crawl.py --crawl crawl.json --out follow.json
```

This will create a file `follow.json` that contains all found Twitter screennames. And these Twitter screennames are categorized according to the categories provided in the `crawl.json` file. The (for readability shortened) result may look like so:

```JSON
{
   "CDU/CSU": [
      "JoWadephul",
      "HPFriedrichCSU",
      "groehe",
   ],
   "SPD": [
      "CPetryMdB",
      "MdB_Ulrike_Bahr",
      "sigmargabriel"
   ]
}
```

This `follow.json` file is necessary to start the recording.

## 2nd STEP: Recording a Public Twitter Stream

The `twista-record.py` command uses this `follow.json` to record Tweets that are related to these accounts. But to record the Twitter stream, necessary Twitter access credentials must be provided. Therefore, you have to create an application via the [apps.twitter.com](https://apps.twitter.com/) endpoint. To get these access credentials it is recommended to follow the official Twitter [documentation](https://developer.twitter.com/en/docs/basics/authentication/guides/access-tokens) *(it is not necessary to provide an existing Website or Callback URL, Twista will work fine without this data)*.

- `--follow`: The following file generated by `twista-crawl.py`.
- `--key`: The Twitter API consumer key.
- `--secret`: The Twitter API consumer secret.
- `--token`: The Twitter API access token.
- `--token_secret`: The Twitter API access token secret.

The recording can be started like that:

```SH
twista-record.py \
  --follow follow.json \
  --key <CONSUMER_KEY> \
  --secret <CONSUMER_SECRET> \
  --token <ACCESS TOKEN> \
  --token_secret <ACCESS TOKEN SECRET>
```

Then you will see a command line output indicating that Twista is identifying Twitter IDs of the screennames.

```
Identifying user AndiScheuer as id 50315139
Identifying user matthiasbartke as id 3376953843
Identifying user poschmann as id 34253515
Identifying user thomashitschler as id 292151515
...
```

After finishing this step, `twista-record.py` will start to record all Tweets related to these identified accounts. The current Tweets will be printed to console as feedback for the operator the recording is working. However, the Tweets will also be recorded into files. `twista-record.py` stores up to 1000 consecutive Tweets into one chunk. Each of these chunk of Tweets get a random UUID.

```
chunk-3e26b689-c4ff-43d0-8323-891b618cbc31.json
```

Every 1000 Tweets a new chunk file is generated and stored to disk. This will also happen if data connection problems occur. So, already recorded Tweets are never lost. In these cases, a chunk file may contain less than 1000 Tweets. In case of errors, Twista will automatically try to establish a new connection to the Twitter Streaming API, so that unattended recording is possible. 

> Twista has been used to record tweets during the German Federal Election Campaigns of 2017. Over four months 10 GB of data were recorded without any operator interaction!

Right now, recording can only be stopped via operator interaction sending a SIGKILL signal to the recording process. This can be done via console using 'CTRL-C' or 'CTRL-Z'.
 
## 3rd STEP: Building a Graph from Recorded Tweets

If you have finished recording (or while recording) it is possible to process these collected chunks of Tweets and render a graph from it. This can be done, using the `twista-build-graph.py` command. It takes the following arguments:

- `--input`: A pattern to select input chunks. Defaults to 'chunk-*.json'. Important: The pattern must be provided as string!
- `--out`: The output file for the graph. Stored as NetworkX binary file. So, the pickle extension is recommended.
- `--start-date`: Optional! But if set, only Tweets after this start date will be considered for the graph. The date must be provided in this format `YYYY-MM-DD`.
- `--end-date`: Optional! But if set, only Tweets before this start date will be considered for the graph. The date must be provided in this format `YYYY-MM-DD`.

We can build a graph using this command.

```SH
> twista-build-graph.py --input 'chunk-*.json' --out graph.pickle
```

This will build the graph and store it in `graph.pickle`. The following output will be printed to console while this process.

```
Building graph ... This may take some time ...
Loading: 100%|██████████████████████████████| 2/2 [00:00<00:00, 23.63it/s]
Storing graph. This may take some time ...
Type: MultiDiGraph
Number of nodes: 104
Number of edges: 96
Average degree:   0.9231
```

> **Warning!** Depending on the amount of recorded Tweets it can take some time, to render and store the graph to disk. Twista has been used to record over four months Tweets of the German Federal Election Campaigns of 2017. To process the 10 GB of Twitter raw data resulted in graph of about 300 MB in size and took (depending on the machine) approximately 10 or 15 minutes.

> This dataset is open access and available here: [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.835735.svg)](https://doi.org/10.5281/zenodo.835735)


## (Optional) 4th STEP: Enriching the Graph with Additional Computable Attributes

For analysis it might be necessary to have additional attributes in the graph. Therefore, the graph can be enriched with the following attributes.

- `--hits` Calculates the [HITS](https://en.wikipedia.org/wiki/HITS_algorithm) metric (hub, authority) for each node (Twitter account)
- `--pagerank` Calculates the [pagerank](https://en.wikipedia.org/wiki/PageRank) metric for each node
- `--degree-centrality` Calculates the in-degree, and out-degree [centrality](https://en.wikipedia.org/wiki/Centrality) for each node
- `--betweenness-centrality` Calculates the betweenness centrality for each node
- `--lemmatize` lemmatizes all Tweet texts using part-of-speech tagging (Treetagger)
- `--propagate-tags` labels an initial set of nodes and propagate these labels along retweeting edges

This graph enriching is demonstrated using the `--propagate-tags` option. Imagine, we want to know, which re-tweeter re-tweets what political party? This can be done, using the `--propagate-tags` option. Remember, in step 1 we crawled for politicians of specific parties and get a `follow.json` file. Exactly this file can be used to label the graph. Each screenname in `follow.json` is searched in the graph, the corresponding node is labeled with the category encoded in `follow.json` (this was the party of the politician). And then every re-tweeting edge is followed and the label is propagated to re-tweeting nodes.

```SH
twista-enrich-graph.py --input graph.pickle --propagate-tags follow.json --out labeled-graph.pickle 
```

This will generate some output like this one here:

```
Initial tagging pernstberger with tag SPD
Initial tagging sibyllepfeiffer with tag CDU/CSU
...
Tag propagating round 1
Processing nodes:  18%|████████                               | 60/329 [00:59<04:26,  1.01it/s]
```

After this operation, each node has a `category()` method, that can be called to determine, what labels this account is re-tweeting predominantly (in case of parties, what party preferences this account might have). You can also call the `categoryp()` method, to get a relative distribution of re-tweeted labels - which can be particulary useful if the account is not re-tweeting stringently.

## 5th STEP: Analyzing the Graph using the Twista-API ([THERE IS AN API-COOKBOOK](wiki/Twista-API---Cookbook))

Twista provides an Python API to analyze the graph. Twista can be used alongside data analytic frameworks like [Jupyter Notebook](http://jupyter.org/). The basic process for analysis of a Twista graph is 

1. to load the graph,
2. select nodes or edges of interest, 
3. and to process these entities according to the question of interest.

For instance, if we want select the TOP-5 most retweeted Twitter accounts, we could write the following.

```Python
from twista.analysis import TwistaGraph
graph = TwistaGraph.load('graph.pickle')

top = graph.edges()\
           .filter(lambda e: e.is_retweet())\
           .frequencies(
              on=lambda e: e.src_node().screenname,
              top=5
           )

print(top)
```

which would return a dictonary mapping screennames to the amount of recorded retweets:

```
{'beatrix_vstorch': 13, 'joanacotar': 7, 'georg_pazderski': 6, 'bystronafd': 6, 'joerg_meuthen': 4 }
```

If we are furthermore interested by whom these TOP accounts are influenced we could do something like this:

```Python
nodes = graph.nodes().filter(lambda n: n.screenname in top.keys())
for node in nodes:
    influenced = set(node.in_edges().map(lambda e: e.src_node().screenname))
    print("User " + node.screenname)
    print("is influenced by " + str(influenced))
    print("")
```

which would produce an output like this here:

```
User joerg_meuthen
is influenced by {'nf_freiheit', 'halmacker'}

User afdimbundestag
is influenced by {'mirapi_nrw'}

User bystronafd
is influenced by {'medienarbeiter'}

User joanacotar
is influenced by {'medienarbeiter'}

User beatrix_vstorch
is influenced by {'kranzmarkus', 'karl___martell', 'uwebecher', 'otto5699', 'atombe5'}
```

A more in depth introduction for the Twista API will be provided [here](wiki/Twista-API---Cookbook)