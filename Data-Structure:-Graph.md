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
#### 1.1. LevelOrderTraversal
#### 1.2. Connected Component
#### 1.3. Topological Sort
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
The fastest approach is Dijkstra's algo, which keeps a priority_queue with the unvisited cloeset node at top. Each time, pop out the top one, update the length of its adjacent nodes, and push all of them into the queue, marked the poped out node visited. time O(E + V * logV).

* **BellFord** \
A slower classic algo is Bellford, where V - 1 iteration is run, each time, for each node, its adjacent node is updated by val(adjacent node) = min(val(adjacent node), val(node) + edge(node, adjacent node)).  It's more commonly used when the graph has negative edges. run time O(V * E).

