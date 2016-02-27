# Cypher Graph Queries for Python

Cypher is the graph query language used by Neo4J. It has aspects that are modeled after SQL, but its syntax is designed specifically for graphs. There is apparently an effort to make the language open source (http://opencypher.org), but to the best of my knowledge, there hasn't been much movement on it lately (2/2016).

Part of the success of Neo4J has to be due to its query language, which is called "Cypher". This language is very easy to learn, and quite intuitive. It would be really nice to able to use it to query arbitrary graph-like structures. That's what this project is all about. It provides a base class `CypherParserBaseClass`, which does all the work of parsing a Cypher query from a string into an AST-like object. It also extracts a list of all the conditions that have to be met for the query. If you want to use Cypher to search (e.g.) NetworkX graphs, then you define a class that contains a small number of simple methods that tell the parser how to do things like discover the class of a node, or check if an edge exists. The class you define will inherit `CypherParserBaseClass`, and therefore it will get all the necessary methods for searching the graph, modifying nodes, and so on. An example is provided which does this for NetworkX.

## Status of the project

I started work on this in Feb. 2016. As of now (also Feb. 2016), the project is still very young. It will parse `MATCH... RETURN` queries that require directed edges, classes for the vertices, and attributes of the vertices as well. The search method is brute-force and slow. My immediate aim is to get a basic, but perhaps inefficient, version of this working for a subset of the Cypher language. Then I will incrementally add more features of Cypher and make the code more efficient (using techniques from SEM-style finite model finders).

## Current status

This is a list of things that exist now:

1. Lex-ing of basic tokens, reserved words, variables, names, arrows, etc.
1. Yacc-ing of two types of queries (`MATCH... RETURN` and `CREATE... RETURN`).
1. Queries for nodes with or without directed edges connecting them, returning node names or attributes.
1. Creation of nodes and/or directed edges, with or without class names.
1. Continuous integration with Travis CI; builds triggered by commits and pull requests. Status of builds is displayed on the project's README.md page.
1. Beginning of unit tests.
1. Package build using `distutils`; pip-installable locally with `pip install .`.

## Roadmap

This is the rough and approximate order of features I'm planning on implementing:

| Feature        | Status           |
| :------------ |-------------:|
| Tokenization of basic types | Implemented |
| Parse  `MATCH... RETURN...` | Implemented |
| Parse `CREATE... RETURN...` | Implemented |
| Base class for parser | Functional |
| NetworkX subclass | Functional |
| Brute-force searching algorithm | Implemented |
| Sphinx class and method documentation | Started |
| Unit tests | Started |
| Parse `MATCH... WHERE... RETURN...` | Started |
| How-to recipes | Not started |
| Labeled edges | Implemented |
| Nested JSON documents in nodes | Implemented |
| Continuous integration system | Implemented |
| Parse `MERGE...` queries | Not started |
| Keypaths of JSON documents in `RETURN` statements | Implemented |
| Keypaths of JSON documents in `WHERE` statements | Started |

1. Parsing of (a subset of) Cypher queries into AST-like objects. Priority is on queries that `MATCH` and `RETURN` (using attributes, labeled edges, and directed edges), followed closely by simple `CREATE` queries.
1. Naive, brute-force search algorithm for `MATCH` queries (and later, for `MERGE` as well).
1. NetworkX class that inherits from `CypherParserBaseClass`, enabling Cypher queries within NetworkX.
1. Documentation, especially "How-To" recipes.
1. Unit tests after I settle on the right organization of the classes.
1. Incremental addition of the rest of Cypher.