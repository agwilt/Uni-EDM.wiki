## Functions
```c
bool graph_is_eulerian(struct graph *G);
```
 * checks if each node has an even number of neighbours, returns true if yes.

```c
struct link *graph_euler_cycle(struct graph *G, struct link *path);
```
 * assumes graph is connected and Eulerian, then returns a [[path|path.h]] containing the Euler-cycle (I think)
 * **Warning:** this removes all edges and effectively destroys the graph.