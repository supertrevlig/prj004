# Graph theory

Graph theory is a branch of mathematics that studies graphs, mathematical structures for modeling pairwise relations between objects.

A __graph__ is a pair *G* = (*V*, *E*), where *V* is a set of __vertices__ and *E* is a set of __pairs__ of distinct vertices; each such pair is called an __edge__. This defines a __simple graph__; we generalize to non-simple graphs below. 

The __order__ of a graph is its number of vertices, |*V*|, usually denoted by *n*.

The __size__ of a graph is its number of edges, |*E*|, usually denoted by *m*.

The vertices *u* and *v* of an edge are called the edge's __endpoints__. The edge joins *u* and *v*, and is __incident__ to them.

The __degree__ of a vertex *v*, denoted *deg*(*v*), is the number of edges __incident__ to *v*. An edge from a vertex to itself (a __loop__) is counted twice, so it contributes 2 to the degree of its vertex.

A vertex with degree 0 is called __isolated__.

In this document, an __empty graph__ is a graph with no edges, but it may have any number of vertices; the __null graph__ is the special case with no vertices.

An __undirected graph__ treats an edge as an unordered pair {*u*, *v*}: the relation is symmetric. 

A __directed graph__ (digraph) treats an edge as an ordered pair (*u*, *v*). The pair (*u*, *v*) is different from (*v*, *u*). 

When the orientation is irrelevant, we use *uv* to denote an edge. 

A __sparse graph__ has relatively few edges.

A __dense graph__ has close to the maximum number of edges possible.

A __weighted graph__ assigns a numerical value — a cost, distance, capacity, or strength — to each edge. An __unweighted graph__ does not.

Two edges with the same endpoints (and, in a directed graph, the same direction) are said to be __parallel__.

A __simple graph__ has no loops and no parallel edges. A __non-simple graph__ allows loops and/or parallel edges; its edge collection is a multiset rather than a set.

A __complete graph__ is a simple graph in which every pair of distinct vertices is joined by an edge. The complete graph on *n* vertices is denoted *Kₙ* and has *n*(*n* − 1)/2 edges; it is the densest simple graph on *n* vertices.

A __cyclic graph__ contains a cycle: a closed walk that returns to its starting vertex without repeating any other vertex. 

An __acyclic graph__ contains no cycles.

A __forest__ is an undirected acyclic graph. 

A __DAG__ is a directed acyclic graph.

An __embedded graph__ is a graph together with a placement on a surface such that edges meet only at vertices.

A __topological graph__ views the graph as a one-dimensional space — vertices joined by arcs — independent of any particular drawing. 

A __labeled graph__ assigns labels to vertices (and sometimes edges). An __unlabeled graph__ is considered only up to isomorphism, so renaming vertices does not change it. 

An __explicit graph__ stores its vertices and edges. An __implicit graph__ is defined by a rule that generates neighbors on demand. This is a representation distinction rather than a property of the abstract graph.


