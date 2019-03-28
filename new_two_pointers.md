# 分类
* 前向型指针
   * 窗口型
   * 快慢型（linked list）
* 相向型


***
# 窗口型
```
j = 0
for i = 0 ... n:
    while j < n and 满足条件:
           更新答案；
           j++
     更新状态
```

## Sliding Window
[subarray-sum-equals-k](https://leetcode.com/problems/subarray-sum-equals-k/) 
`Note that since elements can be negative, two pointers does not work here.`
[Fruit into Basket](https://leetcode.com/problems/fruit-into-baskets/)

[permutation-in-string](https://leetcode.com/problems/permutation-in-string/)`用一个unmatchedCount优化做sliding window`

# 快慢型
[circular-array-loop](https://leetcode.com/problems/circular-array-loop/)

# 相向型
## Two Sums

* 法一: Two pointer, 先排序， 左右各一指针 (必须所有元素为正）
```
for i = 0 ... n:
    while j > i and 满足条件:
           更新答案；
           j--
     更新状态
```
* 法二: Hash. 

[3 Sum ](https://leetcode.com/problems/3sum/description/)
[Combination Sum II](https://leetcode.com/problems/combination-sum-ii/description/)
>Can be solved using both approaches above. 

[3sum-smaller](https://leetcode.com/problems/3sum-smaller/)
>Similar as 3 Sum, when meet criteria, all points between j and k are qualified(i<j<k).

[valid-triangle-number](https://leetcode.com/problems/valid-triangle-number/)
>Two Pointer: fix last element, move a, b.

## Dutch National Flag Problem

```
r, i, j = 0, 0, len(nums) - 1
while r <= j:
if nums[r] == 0:
    nums[r], nums[i] = nums[i], nums[r]
    i += 1
    r += 1
elif nums[r] == 2:
    nums[r], nums[j] = nums[j], nums[r]               
    j -= 1
else:
r += 1
```
【sort colors】(https://leetcode.com/problems/sort-colors/submissions/）