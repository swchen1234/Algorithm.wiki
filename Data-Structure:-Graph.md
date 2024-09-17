## 理论
* 图的 BFS 时间复杂度： O（n + m) // n 为点数， m 为边数
* 矩阵的 BFS 时间复杂度： O(RC) // RC个点，2RC条边
* 模版（图的遍历）
```
q.append(node)
visited.add(node)
while q:
    node = q.popleft()
    for v in node.neighbours:
        if v not in visited:
            q.append(v)
            visited.add(v)
```

常见应用：
主要分为两类：图的遍历 和 简单图最短路径。 
### 1. 图的遍历
#### 1.1. DFS Traversal
#### 1.2. BFS LevelOrderTraversal
#### 1.3. Connected Component
#### 1.4. Topological Sort
   * 求所有拓扑排序 -> DFS
   * 求是否唯一拓扑排序 -> BFS queue中最多只有一个节点， 更易实现

   * 模版（拓扑排序）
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


### 2. 简单图最短路径
#### 2.1 Without Edge Length            
 * 最短路径 -> BFS, DP
 * 最长路径 -> DFS, DP

 * 模版（若要添加path）:
```
precedent= {}
...
while len(q) > 0:
{node = q.pop()
...
queue.append(newNode)  
precedent[newNode] = node
}
...
prev = target
while prev != board:
    prev = prec[prev]
    print prev
```

 * 加快速度 -> **bi-directional graph**
     * 1. Node that use two sets instead of queue, because it is easier for us to check if one node in one set is present in the other._
     * 2. One trick is always search the smaller set by swapping the two sets._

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

#### 2.2 With Edge Length            
* **Dijistra** \
    - 最快
    - 用heap存放已经访问过的点（距离，label)， 每次pop出最短点，更新其邻居的最短距离，放入heap中，知道访问到终点。 time O(E + V * logV).

* **BellFord** \
A slower classic algo is Bellford, where V - 1 iteration is run, each time, for each node, its adjacent node is updated by val(adjacent node) = min(val(adjacent node), val(node) + edge(node, adjacent node)).  It's more commonly used when the graph has negative edges. run time O(V * E).

## Problems
#### 2.1 DFS DFS traversal
[133. Clone Graph](https://leetcode.com/problems/clone-graph/)`dfs(node)返回clone后的node，同时将clone.neighbor = clone(n.neighbor). bfs也可以实现`\

#### 2.2 BFS level order Traversal

#### 2.3 Connected Compoenent

[bus-routes](https://leetcode.com/problems/bus-routes/)
>建立stop->bus map, 再以stop为queue element, bfs.

[shortest-bridge](https://leetcode.com/problems/shortest-bridge/)
> 先用dfs 找到一个岛， mark visited, 再用bfs, 找到连到1的unvisited的最短路径。

#### 2.3 Topological Sort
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
Create node graph by comparing the character order of adjacent words, including node precede itself. Then simply apply topo sort on the created graph.// 首先全部出现的char都需要有入度，防止后面一一对应的时候不能访问到. // 最后判断result和degree长度是否相同，说明其中有矛盾的节点出现。

[Minimum Height Tree](https://leetcode.com/problems/minimum-height-trees/description/)

[sequence-reconstruction](https://leetcode.com/problems/sequence-reconstruction/)
> Can treat the consecutive subsequence as a dependency relationship. Lots of corner cases, takes me a while.

#### 2.1 Shortest Path Without Edge

[Open the Lock](https://leetcode.com/problems/open-the-lock/description/)

[Word Ladder](https://leetcode.com/explore/interview/card/top-interview-questions-hard/118/trees-and-graphs/842/)

[Word Ladder II](https://leetcode.com/problems/word-ladder-ii/description/) 
>BFS find the shortest length first and record the length of each node to destination, and then use DFS to construct the path.
[minimum-genetic-mutation](https://leetcode.com/problems/minimum-genetic-mutation/)
>晚期的word ladder题， 记住给不要给每个字母创建邻居， 而是在bfs的搜素中，每个字符用26个字母replace， 看是否存在于候选中。

[the-maze](https://leetcode.com/problems/the-maze/)Simply find shortest path between two edges.

[Sliding Puzzle](https://leetcode.com/problems/sliding-puzzle/)
> The trick is serialize each pattern, and predefine the possible swaps for each 0 position, and then apply the traditional BFS.
[cut-off-trees-for-golf-event](https://leetcode.com/problems/cut-off-trees-for-golf-event/)
> 将树排序，每次用bfs找到下一棵树的距离。

#### 2.2 Shortest Path With Edge Length:
    * Dijistra
    * BellFord

[2812. Find the Safest Path in a Grid](https://leetcode.com/problems/find-the-safest-path-in-a-grid/)`1)用bfs找到每点到小偷的最短距离 2）值域二分法+BFS肯会导致TLE => 解决方法：dijistra， 用max heap记录Maxsafeness以及位置，同时仍用visited记录访问记录。`\


[Network Delay Time](https://leetcode.com/problems/network-delay-time/description/)

[k-similar-strings](https://leetcode.com/problems/k-similar-strings/)(需要optimize neighbour)

[the-maze-ii](https://leetcode.com/problems/the-maze-ii/)
>The naive BFS will timeout, need a heap to pop out the node with min distance from the start each time.

[Cheapest Flights Within K Stops](https://leetcode.com/problems/cheapest-flights-within-k-stops/)
> Can be solved with both BellFord and Dijistra, For Dijistra, the difficult past is the city pop out each may have a different stops, i.e. the cheapest cost is uniquely determinied by the (dest, stops), not just by destination. So we need a minCost table use (dest, stops) as the key.
> A follow up question from AirBnb, to output the shortest path, this is through maintain a precedent table, again, , the key is (dest, stops) pair for both Dijistra and bellford(I haven't think of a better way for bellford).