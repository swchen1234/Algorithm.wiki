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

### Pseudo-code for Bi-Directional Search:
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

### Find Minimal Path between two points
This kind of question can often be solved using bi-direction method, which reduce the time from O(e^d) to O(e^(d/2)), where e is the maximal edges connected to each node, d is the length of shortest path.

[Open the Lock](https://leetcode.com/problems/open-the-lock/description/)

### Color Print
It can also be solved by DFS. For BFS, enqueue all the qualified nodes, after each pop out, enqueue surrounding nodes.

[0 1 Matrix](https://leetcode.com/problems/01-matrix/description/)
(It is really painful for me to get the answer right, the key thing is to enqueue all the 0 nodes and spread around.)