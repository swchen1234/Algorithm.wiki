# 1. 二分法

### 模板
```
while( start + 1 < end ){
    mid = start + ( end - start ) / 2
    if(num[mid] == target) return mid
    else if(num[mid] > target) end = mid - 1 // 也可为 end = mid
    else if(num[mid] < target) start = mid + 1 // 也可为 end = mid
}
if(num[start] == target) return start
if(num[end] == target) return end
```
`(start + end + 1)/2, 结果偏右； (start + end)/2, 结果偏左。但两者都可能产生死循环， 解决方法 => while( start + 1 < end )`

## 常见分类
1. 二分数组
2. 二分没有终点的数组
3. 没有明确的XXOO关系
4. 二分值域


***

### 二分数组
[random-point-in-non-overlapping-rectangles](https://leetcode.com/problems/random-point-in-non-overlapping-rectangles/)

[smallest-rectangle-enclosing-black-pixels](https://leetcode.com/problems/smallest-rectangle-enclosing-black-pixels/)
`found lower bound and upper bound`

[First Bad Version](https://leetcode.com/explore/interview/card/top-interview-questions-easy/96/sorting-and-searching/774/)



### 没有明确的XXOO关系
[find-minimum-in-rotated-sorted-array](https://leetcode.com/problems/find-minimum-in-rotated-sorted-array/)

`when not sure go left or right(especially duplicate), simply hi--`
[find-minimum-in-rotated-sorted-array-ii](https://leetcode.com/problems/find-minimum-in-rotated-sorted-array-ii/)

leetcode # 162 [Find Peak Element](https://leetcode.com/problems/find-peak-element/description/)
Use Binary Search to find it in O(lgn). Every time we, compare mid with mid + 1, if mid +1 is bigger, we can imply that the peak is at right side, otherwise, it is at left side. This also works for monotonic series.

leetcode #34 [Search for range] (https://leetcode.com/problems/search-for-a-range/description/)
We first find the start of the range through binary search, this time, we only care about lo, and will only reset it when nums[mid] < target; in the second binary search, we only search on the right part of nums[lo], and only care about hi, which represent the end of the range. 

[Search in Rotated Sorted Array](https://leetcode.com/problems/search-in-rotated-sorted-array/description/)
Compare the mid with left and right, and decide which half is sorted. update hi or lo by comparing target with the two ends and mid.

[Search in Rotated Sorted Array II](https://leetcode.com/problems/search-in-rotated-sorted-array-ii/description/)
This is similar to the first one except duplicate values, which can be solved by checking if num[left] == num[mid] == num[right], if so, increase left until it no longer equals mid.

[Find Minimum in Rotated Sorted Array II](https://leetcode.com/problems/find-minimum-in-rotated-sorted-array-ii/description/) I spend almost an hour to make it right by considering all the six corner cases. However, it turns it can be solved so elegantly. The key point is only compare the right part, so that even when the sequence is strict increasing, we don't need special handling of it. And a more import key point is to just decrease hi when nums[mid] == nums[hi]. This will lead to O(n) in worst case, but cannot be avoided.

### 值域二分

[nth-magical-number](https://leetcode.com/problems/nth-magical-number/)
in this case, you need to return the lower bound instead of the mid. `To generalize, if multiple answer can meet the criteria function, just return the lower bound.`

Leetcode 378. [Find Kth smallest Element in a sorted Matrix](https://leetcode.com/problems/kth-smallest-element-in-a-sorted-matrix/description/) It can be solved used the algo described above.
# To Visit Again

***
leetcode # 300 [Longest Common Sequence](https://leetcode.com/problems/longest-increasing-subsequence/description/)
This question can be solved by DP in O(n^2), but can be solved more elegantly using binary search O(nLgn). This is done by maintaining an array of longest sequence, and update the element with smaller value or append larger element. 

Leetcode #4[Median of Two Sorted Array](https://leetcode.com/problems/median-of-two-sorted-arrays/description/)
This problem is very hard for me. The solution is tricky in the sense that some math is needed, as well as corner case handling. The idea is very smart, we stack the two array and chop them into left half and right half. We label the starting index of the right half of two arrays to be i, j separately. Two requirements need to be met: 1) size of left half equal to size of right half. 2) all elements in left half <= elements in right half. Acknowledging this, we start by setting i to be the middle of first array, when i is fixed, j is determined by ( m + n + 1) / 2 - i. So only search i is enough and this is done by binary search. if A[i - 1] > B[j], then we should have higher i and lower j. so i should be within the range of its right. and we continue search by setting i to be the middle of the range. until criteria is met.  


[Count of Smaller Number After itself](https://leetcode.com/problems/count-of-smaller-numbers-after-self/description/)
This question can be solved through constructing a binary search, when visiting each node reversely. We add a count of left subtree size in the tree node. When inserting element backward, the number of smaller number after itself = size of left size subtree + size of root(1 if element is not duplicate) + count value of recursively visit the right sub tree.
It can also be solved through merge-sort style divide and conquer. The reason starting reversely is that, if constructing tree from left to right, then each time there is small element comes in, the worst case is to update all the previous nodes, O(n^2). 
