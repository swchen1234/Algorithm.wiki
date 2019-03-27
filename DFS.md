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

## 1. Combination/Permutation
### 1.1 find all sequences that match the certain criteria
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

[delete-node-in-a-bst](https://leetcode.com/problems/delete-node-in-a-bst/)`Classic Approach to remove node in BST, 3 cases.`
[find-leaves-of-binary-tree](https://leetcode.com/problems/find-leaves-of-binary-tree/)
> Recursion/BackTracking

leetcode 52 [N-Queens II](https://leetcode.com/problems/n-queens-ii/description/)

[binary-tree-longest-consecutive-sequence](https://leetcode.com/problems/binary-tree-longest-consecutive-sequence/)

### 1.2 find all possible sequence 

* which means any search along the path is a valid result and need to be added to the final result. Typical question is find all subset. Here there is no target, so each search along the path is added to the result.

leetcode #78 [subset](https://leetcode.com/problems/subsets/description/)

leetcode #39 [combination sum](https://leetcode.com/problems/combination-sum/description/)
leetcode #46 [Permutation](https://leetcode.com/problems/permutations/description/)

This can be elegantly solved by swapping the current index element and later element, which definitely beat the way of insert and erase element from the previous construction.

leetcode #77 [Combinations](https://leetcode.com/problems/combinations/description/)
leetcode $46 [Permutation](https://leetcode.com/problems/permutations/description/)
Each iteration insert indexed element to all possible positions of temp, until index reaches the end.


leetcode #78 [Letter Combinations of a Phone Number](https://leetcode.com/problems/letter-combinations-of-a-phone-number/description/)

leetcode# 131 [Palindrome Partition](https://leetcode.com/problems/palindrome-partitioning/description/)

leetcode# 79  [word search](https://leetcode.com/problems/word-search/description/)<br/>
leetcode# 93 [Restore IP Address](https://leetcode.com/problems/restore-ip-addresses/description/)<br/>
leetcode# 51 [N Queens](https://leetcode.com/problems/n-queens/description/)<br/>
leetcode# 37 [Sudoku Solver](https://leetcode.com/problems/sudoku-solver/description/) (Here, the idx are two dimensional, and the element to try in the for loop is the number to be put at the position).<br/>
leetcode# 282 [Expression Add Operator] (https://leetcode.com/problems/expression-add-operators/description/)<br/>


leetcode 301 [Remove Invalid Parenthesis](https://leetcode.com/problems/remove-invalid-parentheses/description/) This problem seems no harder at all at first glance. But the key point is to find the minimal removal results. To do this, simply compare with the current minimal removal steps at eh end of backtracking and update is not enough. As it can potentially store all the possible results. A smart way to handle this is simply find result which only removes the extra parenthesis. For example, if we have two more ')' in the original expression, then when we not include one ')' in the path, then we are essentially reduce the extra right parenthsis by one. Oh the other hand, if we not include the non-extra parenthesis, than it is definitely not the optimal solution, and we can stop the search on the path immediately; Another issue we need to handle is the duplicates in the path, for the solution i submit, it is simply handled by a set. It is something to be further improved. It seems to me, not sure if it right, the reason why leftRem and rightRem are both kept, instead of one single number is to for early eliminiating. when two rem variables can stop immiediately when leftRem or rightRem goes negative, however, if just use one number, then the negative value simply means extra right and vise versa.<br/>


[partition-to-k-equal-sum-subsets](https://leetcode.com/problems/partition-to-k-equal-sum-subsets/)`Can use binary to represent if ith has been included.`

[Cracking the Safe](https://leetcode.com/problems/cracking-the-safe/)
>It can be proved the problem is a eular path problem, while equivalent to DFS. Treat every node as a combination, and the the neighbouring nodes are the same (n-1)suffix of fromNode = (n-1)prefix of ToNode. We just need to visit all nodes.


### 2 Duplicated Value 
* In this situation, only need to sort the candidates first and no need to recurse the duplicates except the first appearance. The following elements are considered only if all previous same value have been added to the path. This is because the function skip the first appearance and contain the second (foo(candidates, firstAppearIdx + 1, temp, res), where temp doesn't contain the fist appearance) will be included in the function contains the first appearance and skip the second element(foo(candidates, firstAppearIdx + 1, temp, res), where temp contains the first appearance). If in the second level, the second element is not added to the temp, then it will be the same as the first case. 

[subsets II](https://leetcode.com/problems/subsets-ii/)`if nums[i] == nums[i-1] and i > idx : continue`

[Combination Sum II](https://leetcode.com/problems/combination-sum-ii/description/)

[Permutations II](https://leetcode.com/problems/permutations-ii/description/) `only insert element before the duplicated ones, once for(k) once k != 0 and nums[i] == temp[k-1] => break. consider insert [2] to [2,1], we will only insert at position 0. if position 1, [2, 2, 1] will be the same as position 0; if position 2, [2, 1, 2] will already be included when inserting 2 to [1, 2] at position 0.`


### 3. Two Dim matrix DFS
见[BFS](https://github.com/swchen1234/algorithm/wiki/BFS)

leetcode 19 [word search] (https://leetcode.com/problems/word-search/description/)
This looks very much like the color print problem solved by DFS. To me, it is almost brute force by matching the head and compare one by one.

leetcode # 212[word search II](https://leetcode.com/problems/word-search-ii/description/)This problem is solved by backtracking on trie. All the words are used to build a trie, while during the backtracking, each starting board value is compared with the trie, and backtracking if match; To avoid return duplicated words, once a word is find, remove the endOfWord label for this word in the trie.<br/>

[number-of-distinct-islands](https://leetcode.com/problems/number-of-distinct-islands/)`用tuple of points along the path 记录dfs的路径， 相同形状的岛应该有相同的路径`

### 4. Topological Sort(Detect Cycle)
见[BFS](https://github.com/swchen1234/algorithm/wiki/BFS)
[Reconstruct Iteneary](https://leetcode.com/problems/reconstruct-itinerary/description/)
(Famous Hierholzer's algorithm to solve Eularian Path, see wiki. Basically, find a valid path first until can no longer goes further, and find nodes with extra loop backward, add the loops to the path.)