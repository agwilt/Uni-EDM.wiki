### NAME
Eulerweg - check if an undirected graph is eulerian/connected, return Euler-cycle if it is

### USAGE
`Eulerweg graph_file`

### OUTPUT
 * If graph is disconnected: print number of components
 * If graph is connected but not eulerian: say so
 * If graph is connected and eulerian: print (newline-separated) list of nodes that form an Euler-cycle in graph

### EXAMPLE
`Eulerweg inst_euler_1` prints
 > Graph is disconnected, with 2 components. Also not very Eulerian.