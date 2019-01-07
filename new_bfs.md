# 适用情况：
* Graph Traversal
    * LevelOrderTraversal
    * Connected Component
    * Topological Sort
* Shortest Path(仅限无向图， 且边长都相同）

最短路径 -> BFS, DP
最长路径 -> DFS, DP

几乎所有BFS都能用以下模板
```
from collections import deque
class Solution(object):
    def levelOrder(self, root):
        queue = deque([root])
        output = []
        if not root:
            return output
        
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

Bidirectional BFS
```
        sourceQueue.add(source);
        goalQueue.add(goal);

        while (!sourceQueue.isEmpty() || !goalQueue.isEmpty()) {
            BFSExplore(adjacencyList, sourceQueue, sourceParent);
            BFSExplore(adjacencyList, goalQueue, goalParent);

            int intersectingVertex = getIntersectingVertex(sourceParent, goalParent);

            if (intersectingVertex != -1) {
                // Both BFS has intersected, contruct and return the path
                return getPath(sourceParent, goalParent, intersectingVertex);
            }
        }
```

***

## Shortest Path
[k-similar-strings](https://leetcode.com/problems/k-similar-strings/)