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

`````queue<>` q;```
````bool[] visit;````
````q.push(root);````
````foo(root);````
````visit[root] = true; ````

`while(!q.empty()){`
    `node = q.front();`
    `q.pop();`
    `foo(node);`
    `visit[node] = true;`
    `for(adjacentNode in node){`
        `if(visit[adjacentNode] == false){`
           `foo(adjacentNode);`
           `q.push(adja`centNode);`
       `}`
   `}`


## ### Find Minimal Path between two points
This kind of question can often be solved using bi-direction method, which reduce the time from O(e^d) to O(e^(d/2)), where e is the maximal edges connected to each node, d is the length of shortest path.

[Open the Lock](https://leetcode.com/problems/open-the-lock/description/)