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
1. ** memorization can be added to if paths intersect.

https://leetcode.com/problems/flip-game-ii/

2. ** duplication can be handled by only considering the first element in the duplicated sequence. The following elements are considered only if all previous same value have been added to the path. 

`if nums[i] == nums[i-1] and i > idx : continue`
[subsets-ii](https://leetcode.com/problems/subsets-ii/)