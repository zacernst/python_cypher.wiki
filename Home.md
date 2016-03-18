# Cypher Graph Queries for Python

Cypher is the graph query language used by Neo4J. It has aspects that are modeled after SQL, but its syntax is designed specifically for graphs. There is apparently an effort to make the language open source (http://opencypher.org), but to the best of my knowledge, there hasn't been much movement on it lately (3/2016).

Part of the success of Neo4J is due to its excellent query language, "Cypher". This language is very easy to learn, and quite intuitive. It would be really if we could use it to query arbitrary graph-like structures outside of the Neo4J framework. That's what this project is all about. I'm aiming to create a library that allows you to use Cypher queries against other graph structures, especially in-memory structures like NetworkX.

## Design strategy

In short, the strategy for this project is to create a base class `CypherParserBaseClass` that does the heavy lifting of parsing and executing Cypher queries. That class will be inherited by a child class which contains methods for doing very simple operations on graphs. For example, checking whether a node exists, or returning the edges connecting two nodes. Only the methods in the child class need to be customized for a specific graph implementation (e.g. NetworkX). All of the routines that execute queries call those methods to actually interface with the graph.

For now, I'm focusing on NetworkX as the graph implementation because it is widely used, and it's pretty straightforward to use. Accordingly, this code has a `CypherToNetworkx` class that inherits from `CypherParserBaseClass`. When it is instantiated, you can pass Cypher queries (as strings), and it will execute those queries, modifying the graph and/or returning matches as appropriate.

## Status of the project

I started work on this in Feb. 2016. As of now (March 2016), the project is still very young. It will parse `MATCH... RETURN` queries that require directed edges, classes for the vertices, and attributes of the vertices as well. It will also execute `CREATE... RETURN` queries, creating nodes and edges, either of which may have labels or documents (elements of these graphs can have arbitrary JSON-like documents as attributes). It can return nodes or attributes of nodes, as specified in the query.

The search method is brute-force and slow. My immediate aim is to get a basic, but inefficient, version of this working for a subset of the Cypher language. Then I will incrementally add more features of Cypher and make the code more efficient (using techniques from SEM-style finite model finders).

## Current status and roadmap

This is the rough and approximate order of features I'm planning on implementing. Note that "Implemented" means "I have a basic, working version of this".

| Feature        | Status           |
| :------------ |-------------:|
| Tokenization of basic types | Implemented |
| Parse  `MATCH... RETURN...` | Implemented |
| Parse `CREATE... RETURN...` | Implemented |
| Base class for parser | Implemented |
| NetworkX subclass | Implemented |
| Brute-force searching algorithm | Implemented |
| Sphinx class and method documentation | Started |
| Unit tests | Started |
| Parse `MATCH... WHERE... RETURN...` | Implemented |
| How-to recipes | Not started |
| Labeled edges | Implemented |
| Nested JSON documents in nodes | Implemented |
| Continuous integration system | Implemented |
| Parse `MERGE...` queries | Not started |
| Keypaths of JSON documents in `RETURN` statements | Implemented |
| Keypaths of JSON documents in `WHERE` statements | Implemented |
| Nested booleans in `WHERE` clauses | Implemented |
