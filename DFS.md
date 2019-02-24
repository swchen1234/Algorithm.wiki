# 什么时候用？
* 给出所有方案
* 给出最优/长/trueOrFalse 方案（大部分与DP 结合）

* 怎么解决DFS？ 不是排列就是组合
* 复杂度怎么算？ O(答案个数 * 构造每个答案的时间复杂度)
* 非递归怎么办？ 必“背”程序

## DFS 实现：
* Iteratively -> 用STACK 实现
    > 只考preOrderTravese/permutation/expression expand/iterator (见[Tree](https://github.com/swchen1234/algorithm/wiki/Tree))

* Recurisively 
    1. Traverse( top -> down)
    2. DivideConquer( bottom -> up)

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
***

### 1.1 Just Recusion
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

### 1.2 Duplicated Value 
* In this situation, only need to sort the candidates first and no need to recurse the duplicates except the first appearance. The following elements are considered only if all previous same value have been added to the path. This is because the function skip the first appearance and contain the second (foo(candidates, firstAppearIdx + 1, temp, res), where temp doesn't contain the fist appearance) will be included in the function contains the first appearance and skip the second element(foo(candidates, firstAppearIdx + 1, temp, res), where temp contains the first appearance). If in the second level, the second element is not added to the temp, then it will be the same as the first case. 

[subsets-ii](https://leetcode.com/problems/subsets-ii/)
`if nums[i] == nums[i-1] and i > idx : continue`

[Combination Sum II](https://leetcode.com/problems/combination-sum-ii/description/)
[Permutations II](https://leetcode.com/problems/permutations-ii/description/)
>only insert element before the duplicated ones, once for(k) once k != 0 and nums[i] == temp[k-1] => break. consider insert [2] to [2,1], we will only insert at position 0. if position 1, [2, 2, 1] will be the same as position 0; if position 2, [2, 1, 2] will already be included when inserting 2 to [1, 2] at position 0.

[partition-to-k-equal-sum-subsets](https://leetcode.com/problems/partition-to-k-equal-sum-subsets/)`Can use binary to represent if ith has been included.`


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
见[BFS](https://github.com/swchen1234/algorithm/wiki/BFS)
[Reconstruct Iteneary](https://leetcode.com/problems/reconstruct-itinerary/description/)
(Famous Hierholzer's algorithm to solve Eularian Path, see wiki. Basically, find a valid path first until can no longer goes further, and find nodes with extra loop backward, add the loops to the path.)