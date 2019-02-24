## 1. Tree Traversal
## 2. Graph Traversal
* Graph BFS 和 Tree BFS的区别在于graph 可能多次访问某个node, 所以要hash visit.
    1) LevelOrderTraversal
    2) Connected Component
    3) Topological Sort
    4) Shortest Path(仅限无向图， 且边长都相同）
        a) Without Edge Length
            By Queue, the speed can be improved by using bi-directional graph
        b) With Edge Length
            * Dijistra
            * BellFord
            
The fastest approach is Dijkstra's algo, which keeps a priority_queue with the unvisited cloeset node at top. Each time, pop out the top one, update the length of its adjacent nodes, and push all of them into the queue, marked the poped out node visited. time O(E + V * logV).

A slower classic algo is Bellford, where V - 1 iteration is run, each time, for each node, its adjacent node is updated by val(adjacent node) = min(val(adjacent node), val(node) + edge(node, adjacent node)).  It's more commonly used when the graph has negative edges. run time O(V * E).

## 3. Others' Traversal

* 最短路径 -> BFS, DP
* 最长路径 -> DFS, DP

## 几乎所有BFS都能用以下模板
```
from collections import deque
class Solution(object):
    def levelOrder(self, root):
        queue = deque([root])
        output = []
        if not root:
            return output
        visited = [] // maintain visited if the path can go back.
        while len(queue) > 0:
            sz = len(queue)
            temp = []
            for i in xrange(sz):
                node = queue.popleft()
                if node.left:
                    queue.append(node.left)
                if node.right:
                    queue.append(node.right)                   
                temp.append(node.val)
            output.append(temp)

        return output
```
#### Improved Pseudo-code for Bi-Directional Search For Graph with Equal Edge Length:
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
    start = temp
}
```

***
## 1. Tree BFS
## 2. Graph BFS
### 1) Shortest Path Without Edge

[Open the Lock](https://leetcode.com/problems/open-the-lock/description/)

[Word Ladder](https://leetcode.com/explore/interview/card/top-interview-questions-hard/118/trees-and-graphs/842/)

[Word Ladder II](https://leetcode.com/problems/word-ladder-ii/description/) 
>BFS find the shortest length first and record the length of each node to destination, and then use DFS to construct the path.

### 2) Shortest Path With Edge Length:
    * Dijistra
    * BellFord

[Network Delay Time](https://leetcode.com/problems/network-delay-time/description/)

[k-similar-strings](https://leetcode.com/problems/k-similar-strings/)(需要optimize neighbour)
