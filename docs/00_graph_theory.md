# Graph theory

Graph theory is a branch of mathematics that studies graphs, mathematical structures for modeling pairwise relations between objects.

A __graph__ is a pair *G* = (*V*, *E*), where *V* is a set of __vertices__ and *E* is a set of __pairs__ of distinct vertices; each such pair is called an __edge__. This defines a __simple graph__; we generalize to non-simple graphs below.

The __order__ of a graph is its number of vertices, |*V*|, usually denoted by *n*.

The __size__ of a graph is its number of edges, |*E*|, usually denoted by *m*.

The vertices *u* and *v* of an edge are called the edge's __endpoints__. The edge joins *u* and *v*, and is __incident__ to them.

Two vertices joined by an edge are __adjacent__.

The __degree__ of a vertex *v*, denoted *deg*(*v*), is the number of edges __incident__ to *v*. An edge from a vertex to itself (a __loop__) is counted twice, so it contributes 2 to the degree of its vertex.

![A five-node house-shaped graph with degree labels](00_graph_theory/01-anatomy.svg)

*Figure 1. A graph with five vertices and six edges. The degrees sum to 12 = 2m.*

A vertex with degree 0 is called __isolated__.

In this document, an __empty graph__ is a graph with no edges, but it may have any number of vertices; the __null graph__ is the special case with no vertices.

An __undirected graph__ treats an edge as an unordered pair {*u*, *v*}: the relation is symmetric.

A __directed graph__ (digraph) treats an edge as an ordered pair (*u*, *v*). The pair (*u*, *v*) is different from (*v*, *u*). In a directed graph, the degree of a vertex splits into __in-degree__ (edges entering *v*) and __out-degree__ (edges leaving *v*); the total degree is their sum.

When the orientation is irrelevant, we use *uv* to denote an edge.

![Two panels comparing an undirected and a directed graph](00_graph_theory/02-orientation.svg)

*Figure 2. The same connections, undirected and directed. In a digraph, (A, B) and (B, A) are different arcs.*

A __weighted graph__ assigns a numerical value — a cost, distance, capacity, or strength — to each edge. An __unweighted graph__ does not.

![Two panels comparing an unweighted and a weighted graph](00_graph_theory/03-weighted.svg)

*Figure 3. The same graph with and without edge weights. A weighted path costs the sum of its edge weights.*

Two edges with the same endpoints (and, in a directed graph, the same direction) are said to be __parallel__.

A __simple graph__ has no loops and no parallel edges. A __non-simple graph__ allows loops and/or parallel edges; its edge collection is a multiset rather than a set.

![Three panels showing a simple graph, a multigraph, and a pseudograph](00_graph_theory/04-simple-non-simple.svg)

*Figure 4. Simple graphs have neither loops nor parallel edges; multigraphs allow parallel edges; pseudographs also allow loops.*

A __sparse graph__ has relatively few edges.

A __dense graph__ has close to the maximum number of edges possible.

![A sparse graph beside the complete graph K5](00_graph_theory/05-sparse-dense.svg)

*Figure 5. A sparse graph and the complete graph K₅. Completeness is the extreme case of density.*

A __complete graph__ is a simple graph in which every pair of distinct vertices is joined by an edge. The complete graph on *n* vertices is denoted *Kₙ* and has *n*(*n* − 1)/2 edges; it is the densest simple graph on *n* vertices.

A __walk__ is a sequence of vertices in which consecutive vertices are joined by an edge. A walk that starts and ends at the same vertex is __closed__; a __path__ is a walk with no repeated vertices.

A __cyclic graph__ contains a cycle: a closed walk that returns to its starting vertex without repeating any other vertex. With this definition, a loop is a cycle of length 1, and a pair of parallel edges forms a cycle of length 2.

An __acyclic graph__ contains no cycles.

A graph is __connected__ if every pair of vertices is joined by a path.

A __forest__ is an undirected acyclic graph. A __tree__ is a connected forest.

A __DAG__ is a directed acyclic graph.

![A cycle, a tree, and a DAG side by side](00_graph_theory/06-cyclic-acyclic.svg)

*Figure 6. A cycle, a tree, and a directed acyclic graph (DAG). Only the cycle feeds back on itself.*

An __embedded graph__ is a graph together with a placement on a surface such that edges meet only at vertices.

A graph is __planar__ if it can be embedded in the plane. A __plane graph__ is a graph together with a particular plane embedding.

In this document, a __topological graph__ is the graph viewed as a one-dimensional space — vertices joined by arcs — independent of any particular drawing. Elsewhere, the term is also used for a drawing or an embedded graph.

![K4 drawn with a crossing and as a plane embedding with shaded faces](00_graph_theory/07-embedded.svg)

*Figure 7. The same graph K₄ drawn with a crossing and as a plane embedding. Only the right drawing is an embedding; the embedding adds faces.*

An __isomorphism__ is a bijection between the vertex sets of two graphs that preserves adjacency (and, in a multigraph, edge multiplicity).

A __labeled graph__ assigns labels to vertices (and sometimes edges). An __unlabeled graph__ is considered only up to isomorphism, so renaming vertices does not change it.

![The same cycle with labeled and unlabeled vertices](00_graph_theory/08-labeled.svg)

*Figure 8. The same cycle with and without vertex labels. An unlabeled graph is considered up to isomorphism.*

An __explicit graph__ stores its vertices and edges. An __implicit graph__ is defined by a rule that generates neighbors on demand. This is a representation distinction rather than a property of the abstract graph.
