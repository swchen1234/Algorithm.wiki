# 什么时候用？
* 给出所有方案
* 给出最优/长/trueOrFalse 方案（大部分与DP 结合）
90% DFS 都为排列组合(O(2^n))

### 实现：
* iteration -> 用STACK 实现
    > 只考preOrderTravese/permutation/expression expand/iterator
* recursion

***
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
### 1. Just Recursion.
1. Memorization can be added to if paths intersect.

https://leetcode.com/problems/flip-game-ii/

2. In this situation, only need to sort the candidates first and no need to recurse the duplicates except the first appearance. The following elements are considered only if all previous same value have been added to the path. This is because the function skip the first appearance and contain the second (foo(candidates, firstAppearIdx + 1, temp, res), where temp doesn't contain the fist appearance) will be included in the function contains the first appearance and skip the second element(foo(candidates, firstAppearIdx + 1, temp, res), where temp contains the first appearance). If in the second level, the second element is not added to the temp, then it will be the same as the first case. 

[subsets-ii](https://leetcode.com/problems/subsets-ii/)
`if nums[i] == nums[i-1] and i > idx : continue`

leetcode #40 [Combination Sum II](https://leetcode.com/problems/combination-sum-ii/description/)
leetcode #47 [Permutations II](https://leetcode.com/problems/permutations-ii/description/)
