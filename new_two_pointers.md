# 分类
* 前向型指针
   * 窗口型
   * 快慢型（linked list）
* 相向型


***
# 窗口型
## Sliding Window
[subarray-sum-equals-k](https://leetcode.com/problems/subarray-sum-equals-k/) 
`Note that since elements can be negative, two pointers does not work here.`

# 相向型
## Two Sums
[3 Sum ](https://leetcode.com/problems/3sum/description/)
`Approach #1: Backtracking. To remove duplicate, if the first element is the same as before, then skip the recursion, since it is already handled in the first case. (get TLE)`

`Approach #2: Two pointer, fix the first pointer, and two pointers in the right remaining subarray, until found the sum of the lo and hi matching the first element.`

`Approache #3: Hash. 假设a < b < c, for( b ) for ( c ), search -(a+b) in the hash.`

[Combination Sum II](https://leetcode.com/problems/combination-sum-ii/description/)
>Can be solved using both approaches above. 

[valid-triangle-number](https://leetcode.com/problems/valid-triangle-number/)
>Two Pointer: fix last element, move a, b.