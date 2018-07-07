1. Hash table 

2. two pointers from the two ends of the array, swapping elements when necessary, until they meet.

leetcode #75 [Sort Colors] (https://leetcode.com/problems/sort-colors/description/)

3. binary search. 

leetcode # 162 [Find Peak Element] (https://leetcode.com/problems/find-peak-element/description/)

leetcode #34 [Search for range] (https://leetcode.com/problems/search-for-a-range/description/)

leetcode # 300 [Longest Common Sequence](https://leetcode.com/problems/longest-increasing-subsequence/description/)
This question can be solved by DP in O(n^2), but can be solved more elegantly using binary search O(nLgn). This is done by maintaining an array of longest sequence, and update the element with smaller value or append larger element. 

_To prevent from overflow, few tricks can be used in Binary Search:_

1)
```
int mid = left + (right - left)/2;
```

instead of 
```
int mid = (left + right)/2;
```

2) use **long** instead of **int**.


4. Perform sorting on multi-dim array based on one dimension.
The code to compare in map / stl:
```
bool comparison(Interval &a, Interval &b){
    return a.start < b.start;
}
sort(intervals.begin(), intervals.end(), comparison);
``` 

leetcode #56[Merge Intervals] (https://leetcode.com/problems/merge-intervals/description/)

5. Binary Search Tree

[Count of Smaller Number After itself](https://leetcode.com/problems/count-of-smaller-numbers-after-self/description/)
This question can be solved through constructing a binary search, when visiting each node reversely. We add a count of left subtree size in the tree node. When inserting element backward, the number of smaller number after itself = size of left size subtree + size of root(1 if element is not duplicate) + count value of recursively visit the right sub tree.
It can also be solved through merge-sort style divide and conquer. 