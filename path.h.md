## Types

```c
struct link { 
    node_id id;
    struct link *next;
}
```

## Functions

```c
struct link *path_prepend_link(node_id id, struct link *first);
```
 * create new link (with `malloc`), and prepend to existing link `first`
 * if `first == NULL`, this creates a new path

```c
struct link *path_add_link(node_id id, struct link *prev);
```
 * create a new link, append to link `prev`
 * if `prev == NULL`, this also creates a new path

```c
void path_print(struct link *first);
```
 * prints out entire path, one node_id per line