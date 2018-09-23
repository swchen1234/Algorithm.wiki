## Pseudo - Code

```C++
DFS(node){
   if(!node)
       return;
   for(each in node adjacents){
      foo(each);
      visited[each] = true;
      if(visited[each] = false)         
         DFS(each);
    }
}
```
### 1. **Just Recursion.

_Although can be viewed as the stack implementation, it is much easier to realize through recursion. Remember to handle the duplicate visiting issue._

[Max Area of Island](https://leetcode.com/problems/max-area-of-island/description/)
(handle the duplicates through changing the original value to be zero.)

[Decode String](https://leetcode.com/problems/decode-string/description/)

[Matchsticks to Square](https://leetcode.com/problems/matchsticks-to-square/description/)
(This is actually solved by backtracking, NP complete. By adopting several tricks, NP problem can be solved much faster: 1. start from larger number first, so that those unqualified can be eliminated earlier. 2. avoid solving duplicated cases, for example, both sides have length 3, target length 5, then only need to add new element to one side and skip the similar operation for the second side. A related classic problem: (https://en.wikipedia.org/wiki/Partition_problem))

[Longest Increasing Path in a Matrix](https://leetcode.com/problems/longest-increasing-path-in-a-matrix/description/)
(Simply DFS recursion with memorization.)

[Walls and Gates](https://leetcode.com/problems/walls-and-gates/description/)
Can also be solved by DFS. The key is to start searching from gate. 

[Robot Room Cleaner](https://leetcode.com/problems/robot-room-cleaner/description/)
Simply DFS from the starting node while keep tracking of the visited status of node position relative to the starting point.

### 2. Tree problem.

[Path Sum](https://leetcode.com/problems/path-sum/description/)
[Path Sum II](https://leetcode.com/problems/path-sum-ii/description/)
(remember to check the leaf through if(!root->left && !root->right && sum == root->val) at the beginning of the recursion function.)

[Sum Root to Leaf Number](https://leetcode.com/problems/sum-root-to-leaf-numbers/description/)
(same approach)

[House Robber III](https://leetcode.com/problems/house-robber-iii/description/)
(the simple DFS problem can be improved with DP map<treenode*, int>, or can be further reduced with two value for each tree node.)<br/>
[Binary Tree Max Path Sum](https://leetcode.com/explore/interview/card/top-interview-questions-hard/118/trees-and-graphs/845/)
(This is a naive implementation of DFS on Tree. Only need to keep track of the maximal value seen so far. Two cases need to take care: 1. path make a turn at the root. 2. path start with the root.)</br>


### 3. change the organization of the tree

[Flatten Binary Tree to Linked List](https://leetcode.com/problems/flatten-binary-tree-to-linked-list/description/)
(This question really gives me a big headache when trying to correctly and concisely handle the null ptr in the recursion)

### 4. Clone Tree
[Clone Graph](https://leetcode.com/problems/clone-graph/description/)
(use a hash table to storing the old node corresponding to the new node)

### 5. Color Print Problems
Usually by finding the qualified point, and DFS surrounding neighbours. Sometimes, involving converting result to a temprary value and convert back, in order to prevent duplicate works(loop).

[Number of Islands](https://leetcode.com/problems/number-of-islands/description/)

[Pacific Atlantic](https://leetcode.com/submissions/detail/152967969/)
(This involves two colors, to prevent cycle, we can print one color first, and then the other.)

### 6. Topological Sort(Detect Cycle)
Use two vectors, one is to record the nodes already visited in current path, the other is to record all notes have visited.

[Course Schedule](https://leetcode.com/problems/course-schedule/description/) The problem can be solved through both DFS and BFS(Kahn's algo). In DFS, we maintain record both if the node has been visited or not, and if the node has been visited in the current path. We start from any arbitrary node, mark visited and currvisited at the same time, if we encounter some node has been visited in the current path, then we conclude there is a cycle. After all nodes in the current path is visited, then we find another node not been visited before, perform the same DFS search. Remember to set CurrentVisited to be false when we finish the DFS of the branch.<br/>
Another method is through BFS. This is more intuitive by starting find the node with no incoming edges first and reduce the incoming edge number of its neighbors, and so on... When we cannot find any node with no incomding edges and not all nodes have been visited, we conclude there is cycle. O(m + n).

[Course Schedule II](https://leetcode.com/problems/course-schedule-ii/discuss/59316/20+-lines-C++-BFSDFS-Solutions)
(same as above, except adding a path, after dfs the perequste, push back the dependent to the path.)

[Reconstruct Iteneary](https://leetcode.com/problems/reconstruct-itinerary/description/)
(Famous Hierholzer's algorithm to solve Eularian Path, see wiki. Basically, find a valid path first until can no longer goes further, and find nodes with extra loop backward, add the loops to the path.)