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