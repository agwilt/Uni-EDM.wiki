## Types

```c
typedef long node_id;
```
 * type used to store node ids, e.g. in graph.nodes

```c
struct node {
	node_id num_n;
	node_id max_n;
	struct neighbour *neighbours;
};
```
 * Node (vertex) in a graph, only contains a list of neighbours, doesn't even know its own id ...

```c
struct neighbour {
	double weight;
	node_id id;
};
```
 * Each node saves a list of neighbours. Think of these as edges.

```c
struct graph {
	node_id num_nodes;
	node_id max_nodes;
	struct node *nodes;
	bool is_directed;
};
```
 * Graph has list of nodes, and knows if it's directed or not

## Functions


```c
struct graph graph_from_file(char const *filename, bool is_directed);
```
 * Creates new graph from a file in Vygen-format

```c
void graph_free(struct graph *G);
```
 * `free`s the entire graph, including all nodes, lists of neighbours, etc.

```c
node_id graph_remove_edge(struct graph *G, node_id x, node_id offset);
```
 * Remove the `offset`th neighbour of node x (also works for undirected graphs ...)

```c
node_id graph_add_nodes(struct graph *G, node_id n);
```
 * Add `n` nodes to graph *G

```c
void graph_add_edge(struct graph *G, node_id start, node_id end, double weight);
```
 * Add edge (start,end) or {start,end} to graph, with given weight

```c
void graph_print(struct graph *G);
```
 * Prints out number of vertices, list of edges

```c
int graph_zus_komp(struct graph *G);
```
 * Uses DFS to return number of connected components in G

### "Private" functions

```c
void node_add_neighbour(struct node *x, node_id y, double weight);
```
 * **DON'T USE DIRECTLY!**
 * Used by `graph_add_edge`, possibly twice

```c
node_id node_remove_edge(struct node *x, node_id offset); // WARNING: moves around edges
```
 * Again, **DON'T USE DIRECTLY!**

```c
long fast_atol(char **str);
```
 * Tailor-made function to speed up `graph_from_file`