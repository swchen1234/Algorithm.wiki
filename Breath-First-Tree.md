For Comparison between BFS and DFS, please see (https://www.geeksforgeeks.org/bfs-vs-dfs-binary-tree/). Essentially, 
* **DFS**
1. If we want to visit leaf first.
2. Implemented through stack, so the space cost is the maximal depth.
3. Time complexity is the same as BFS, O(n), since each node will be visited exactly once.
4. Usually using recursion, so function overhead can be big.


* **BFS**
1. If we want to visit from root first, and by level.
2. Implemented through queue, so the space cost is the maximal nodes per level.
3. Time complexity is the same as DFS, O(n), since each node will be visited exactly once.

### Pseudo-code for DFS:
```C++
queue<> q;
bool[] visit;
q.push(root);
foo(root);
visit[root] = true;

while(!q.empty()){
    node = q.front();
    q.pop();
    foo(node);
    visit[node] = true;
    for(adjacentNode in node){
        if(visit[adjacentNode] == false){
           foo(adjacentNode);
           q.push(adja`centNode);
       }
   }
```

### 1. Find Minimal Path between two points without edge weight
This kind of question can often be solved using bi-direction method, which reduce the time from O(e^d) to O(e^(d/2)), where e is the maximal edges connected to each node, d is the length of shortest path.

[Open the Lock](https://leetcode.com/problems/open-the-lock/description/)

### 2. Color Print
It can also be solved by DFS. For BFS, enqueue all the qualified nodes, after each pop out, enqueue surrounding nodes.

[0 1 Matrix](https://leetcode.com/problems/01-matrix/description/)
(It is really painful for me to get the answer right, the key thing is to enqueue all the 0 nodes and spread around.)

[Mineweeper](https://leetcode.com/problems/minesweeper/description/)
(This can be made less tedious by doing a for loop while find the surrounding eight points, only need to exclude the central one.)

[Is Graph Bipartitie?](https://leetcode.com/problems/is-graph-bipartite/description/)
(This is a variation of graph coloring problem, each time a different color if printed based on the previous node, so we need to maintain a list keeping track of the color of printed nodes.)

 
### 3. Find Minimal Path between two points with edge weight
The fastest approach is Dijkstra's algo, which keeps a priority_queue with the unvisited cloeset node at top. Each time, pop out the top one, update the length of its adjacent nodes, and push all of them into the queue, marked the poped out node visited. time O(E + V * logV).

A slower classic algo is Bellford, where V - 1 iteration is run, each time, for each node, its adjacent node is updated by val(adjacent node) = min(val(adjacent node), val(node) + edge(node, adjacent node)).  It's more commonly used when the graph has negative edges. run time O(V * E).

[Network Delay Time](https://leetcode.com/problems/network-delay-time/description/)

### 4. Topological Sort BFS
For these kind of problem, we first create map containing the starting points and its corresponding ending points. For Undirected Graph, only one map is enough; while for DAG, two maps are needed for ingoing map and outgoing maps.

Then we start with all points with no ingoing edges or only one edge, populating them into a queue, each time pop out an element, remove all edge connecting to this element(updating the map), if the connected element has one edge now, then populate into the queue, until the queue is empty.

[Minimum Height Tree](https://leetcode.com/problems/minimum-height-trees/description/)

### 5. Bidirectional BFS

This is Cool. The time complexity is reduced from O(k^d) to 2 * O(k ^ (d/2)).

#### Pseudo-code for Bi-Directional Search:
_1. Node that use two sets instead of queue, because it is easier for us to check if one node in one set is present in the other._

_2. One trick is always search the smaller set by swapping the two sets._


```C++
set<> start, end;
set<> visited;
start.insert(root);
end.insert(target);
visited[root] = true;
visited[target] = true;

while(!start.empty()){
    if(start.size() < end.size())
       swap(start, end);
    set<> temp;
    for(node in start){
        if(node in end)
           return;
        if(visited[node] == false)
             foo(each);
             visited[node] = true;
        }
    }
}
```

[Word Ladder](https://leetcode.com/explore/interview/card/top-interview-questions-hard/118/trees-and-graphs/842/)
Use Two Queues to store the frontier nodes of the two ends. In each iteration, only traverse the queue with less elements.

[Word Ladder II](https://leetcode.com/problems/word-ladder-ii/description/) This of course can be solved by two-way BFS. however, i had a hard time constructing the path, so I ends up solved it with one-way BFS and construct the path with backtracking.