## 1. Tree Traversal
## 2. Graph Traversal
* Graph BFS 和 Tree BFS的区别在于graph 可能多次访问某个node, 所以要hash visit.
    #### 1) LevelOrderTraversal
    #### 2) Connected Component
    #### 3) Topological Sort
           ** 求所有拓扑排序 -> DFS
           ** 求是否唯一拓扑排序 -> BFS queue中最多只有一个节点
    #### 4) Shortest Path(仅限无向图， 且边长都相同）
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

Topological Sort Template:
```
        outcoming = {i: [] for i in range(numCourses)}
        indegree = [0] * numCourses
        for pair in prerequisites:
            indegree[pair[0]] += 1 # 存每个点须要多少prerequisite
            # 存每个prerequisite, 可以有哪些孩子，从而没pop出一个prerequisite， 其所有孩子的indgree减1.
            outcoming[pair[1]].append(pair[0]) 

        lst = []
        queue = [i for i in range(numCourses) if degree[i] == 0]
        while queue:
            noincoming = queue[0]
            for outnode in outcoming[noincoming]:
                degree[outnode] -= 1
                if degree[outnode] == 0:
                    queue.append(outnode)
            lst.append(noincoming)
```

***
## 1. Tree BFS
## 2. Graph BFS
### 1) Graph BFS level order Traversal
### 2) Connected Compoenent

[Clone Graph](https://leetcode.com/explore/interview/card/microsoft/31/trees-and-graphs/210/)
Solved the hash the mapping from original node to new node and dfs.

[bus-routes](https://leetcode.com/problems/bus-routes/)
>建立stop->bus map, 再以stop为queue element, bfs.

[shortest-bridge](https://leetcode.com/problems/shortest-bridge/)
> 先用dfs 找到一个岛， mark visited, 再用bfs, 找到连到1的unvisited的最短路径。

### 3) Topological Sort
** Kahn algo(recommended)
** DFS

[Course Schedule](https://leetcode.com/explore/interview/card/top-interview-questions-hard/118/trees-and-graphs/847/)
Keep on visited boolean list, and a current visited boolean list to keep track of nodes visited on the current search in DFS if visit a node already visited in the current path, then there is a cycle.

[Course Schedule II](https://leetcode.com/problems/course-schedule-ii/description/)
Similarly, use a visited boolean vector to keep track of nodes visited, and a current boolean vector to record the nodes on path. If meet the node on curr path during DFS, then a cycle is found. Otherwise, add node to the result when no adjacent visited hasn't not been visited;

This can also be solved via Kahn's algo, by only adding the nodes with no incoming nodes.

[Longest Increasing Path in a Matrix](https://leetcode.com/problems/longest-increasing-path-in-a-matrix/description/)
Go through each element find the shortest path starting from it and memorize it. 

[Alien Dictionary](https://leetcode.com/problems/alien-dictionary/description/)
Create node graph by comparing the character order of adjacent words, including node precede itself. Then simply apply topo sort on the created graph.

[Minimum Height Tree](https://leetcode.com/problems/minimum-height-trees/description/)

[sequence-reconstruction](https://leetcode.com/problems/sequence-reconstruction/)
> Can treat the consecutive subsequence as a dependency relationship. Lots of corner cases, takes me a while.

### 4.1) Shortest Path Without Edge

[Open the Lock](https://leetcode.com/problems/open-the-lock/description/)

[Word Ladder](https://leetcode.com/explore/interview/card/top-interview-questions-hard/118/trees-and-graphs/842/)

[Word Ladder II](https://leetcode.com/problems/word-ladder-ii/description/) 
>BFS find the shortest length first and record the length of each node to destination, and then use DFS to construct the path.
[minimum-genetic-mutation](https://leetcode.com/problems/minimum-genetic-mutation/)
>晚期的word ladder题， 记住给不要给每个字母创建邻居， 而是在bfs的搜素中，每个字符用26个字母replace， 看是否存在于候选中。

[the-maze](https://leetcode.com/problems/the-maze/)Simply find shortest path between two edges.


### 4.2) Shortest Path With Edge Length:
    * Dijistra
    * BellFord

[Network Delay Time](https://leetcode.com/problems/network-delay-time/description/)

[k-similar-strings](https://leetcode.com/problems/k-similar-strings/)(需要optimize neighbour)

[the-maze-ii](https://leetcode.com/problems/the-maze-ii/)
>The naive BFS will timeout, need a heap to pop out the node with min distance from the start each time.

## 3. Others' BFS
### 1) Color Print Problems
[Number of Islands]
Traverse all nodes, when meet island, add cnt by one and paint all adjacent islands to zero. continue Traverse.

[Surrounded Regions](https://leetcode.com/explore/interview/card/top-interview-questions-hard/118/trees-and-graphs/843/)
Set all regions connected to the boarder to some temporary variables, then mark all remaining 0 to x, then turned the temporary ones back to 0.

[0 1 Matrix](https://leetcode.com/problems/01-matrix/description/)
(It is really painful for me to get the answer right, the key thing is to enqueue all the 0 nodes and spread around.)

[Mineweeper](https://leetcode.com/problems/minesweeper/description/)
(This can be made less tedious by doing a for loop while find the surrounding eight points, only need to exclude the central one.)

[Is Graph Bipartitie?](https://leetcode.com/problems/is-graph-bipartite/description/)
(This is a variation of graph coloring problem, each time a different color if printed based on the previous node, so we need to maintain a list keeping track of the color of printed nodes.)





