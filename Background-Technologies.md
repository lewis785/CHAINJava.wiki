## Semantic Matching

In cases like the Semantic Web, it may be useful to collate or integrate information from multiple sources. However,
this data may not be readily compatible due to differences in structure; this diversity of knowledge is referred to as
semantic heterogeneity.
Given two graph-like structures e.g. relational database schemas and lightweight ontologies, semantic matching
is an operator that produces matched pairs of nodes from each related by semantic content.

Use cases for semantic matching:
* Resource discovery
* Data integration
* Query translation 
* Data migration
* Peer to peer networks 
* Agent communication
* Merging schema and ontology

In a filesystem, semantic matching could be used to pair two folders named ‘car’ and ‘vehicle’. WordNet 4 , a
lexical database for the English language could be used to relate these nodes by the fact they are synonyms.

### S-Match
S-Match is a framework for semantic matching algorithms; it works on lightweight ontologies, where each node
is labelled by a natural language sentence. These sentences are translated into a logical formula, according to the
node’s semantic meaning and position in the graph. Finally, S-Match uses these formulas to return a set of semantic
correspondences between nodes of the two given graphs.
Structure Preserving Semantic Matching
Structure Preserving Semantic Matching (SPSM) 5 compares two structures as a whole, giving an overall similarity
score, and also scores between corresponding nodes determining similarity. This can be utilised when comparing
data sources to find appropriate datasets to integrate with others. Once these similar data sources have been
determined, SPSM can be further used to find correlations within the datasets based on a similar structure and
content.

CHAIn leverages SPSM by providing a source and target schema to the SPSM binary. The results are then
parsed and utilised in the program when it repairs the provided query.

## WordNet

WordNet is a large lexical database of English containing over 150,000 unique strings. It is essentially like a
thesaurus but with a few differences, making it a very useful tool for things such as computational linguistics and
natural language processing. Strings in WordNet are ordered into synsets. Synsets are groups of synonyms and
are how WordNet searches for similar words. WordNet is made up of over 117,000 synsets, which are interlinked
through the semantics of the words, creating a network of meaningfully related words. Each synset contains a
“gloss” which is a brief definition of the synonyms inside, as well as a couple of sentences showing the context in
which the words would be used.

WordNet has a clever way of disambiguating the semantics of words with multiple meanings by putting them
in close proximity within the network to other words with similar meanings. This means that a word may appear
twice in the network, but in each case it will have a different meaning based on the words in its synset and the
words in close proximity to it.

Hierarchical relationships are also part of the WordNet network. A super-subordinate relation (also called
hyperonymy or hyponymy) is when a word is said to be a type of or an instance of another word. For example,
Donald Trump is an instance of a president, which is a type of person. Verb synsets can also be hierarchical in terms
of increasing specificity of characterising an event. For example whisper is more specific than talk which is more
specific than communicate. Another way words can be related in the network is through antonymy. Antonyms are
direct opposites, such as high and low. Semantically similar words are said to be “indirect antonyms” of the direct
opposite of the word.

In terms of the CHAIn project, WordNet is used to find a list of related terms in situations where a table name
match is not found in the target database. Using the synsets of WordNet this can be an extremely powerful and
useful tool in this situation. It can provide a wide range of possible words which can be searched for in the target
database, giving a much higher chance of producing a matching schema which is needed to successfully run a query.

## MySQL Connector & JDBC
MySQL provides connectivity for client applications developed in the Java programming language with MySQL Connector/J, a driver that implements the Java Database Connectivity (JDBC) API.

MySQL Connector/J is a JDBC Type 4 driver. The Type 4 designation means that the driver is a pure Java implementation of the MySQL protocol and does not rely on the MySQL client libraries.

For more information, see [here](https://dev.mysql.com/doc/connector-j/5.1/en/connector-j-overview.html).