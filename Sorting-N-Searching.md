# Sorting
## 1. Hash table 


## 2. Perform sorting on multi-dim array based on one dimension.
The code to compare in map / stl:
```
bool comparison(Interval &a, Interval &b){
    return a.start < b.start;
}
sort(intervals.begin(), intervals.end(), comparison);
``` 

[Merge Intervals](https://leetcode.com/explore/interview/card/top-interview-questions-medium/110/sorting-and-searching/803/)
This is not as hard as it seems. Not even using divide and conquer. Just sort the element by the first value, and visit each element one by one. if the next start is smaller than the current end, then update end. otherwise, create new interval.

[Meeting Rooms II](https://leetcode.com/problems/meeting-rooms-ii/description/)
Use a min heap to keep track the open rooms and each meeting end time.


## 3. Tri-Partition Problem
This is the famous [Dutch Flag Problem](https://en.wikipedia.org/wiki/Dutch_national_flag_problem), by keeping the lower, upper and curr pointer. All elements on the left of lower and right of upper has been visited and positioned, what is left to do is swap(lower, curr) if curr < mid; swap(lower, upper) if curr > mid; else curr++.

[Wiggle Sort II](https://leetcode.com/problems/wiggle-sort-ii/description/) I spent almost two half days on this question, still cannot understand the solution using the tri-partition method. To be further investigated.
* In C++, the data structure to keep track of a sorted rolling window is through "multiset", which is implemented through a self-balanced tree(Red Black Tree).

leetcode #75 [Sort Colors](https://leetcode.com/problems/sort-colors/description/)two pointers from the two ends of the array, swapping elements when necessary, until they meet.

## 4. Merge Sort
[Merge Sorted Array](https://leetcode.com/explore/interview/card/top-interview-questions-easy/96/sorting-and-searching/587/)


## 5. Bucket Sort
[Top K Frequent Elements](https://leetcode.com/problems/top-k-frequent-elements/discuss/81623/Simple-C++-solution-using-hash-table-and-bucket-sort)
First, create the hash table with element as the key, and count as the value; then convert it to a second hash table(bucket), with count as key. Then reversely visit the bucket add element to the res one by one, until the size is k.

[Sort Characters By Frequency](https://leetcode.com/problems/sort-characters-by-frequency/description/)
Create the character-freq map, and then create freq-chars map. Read map from largest to smallest, append to new string.

## 6. Heap Sort
[Kth Largest Element in an Array](https://leetcode.com/problems/kth-largest-element-in-an-array/discuss/)
Although famous for sorting by random partition.

# Searching
## 1. binary search. 

[First Bad Version](https://leetcode.com/explore/interview/card/top-interview-questions-easy/96/sorting-and-searching/774/)

leetcode # 162 [Find Peak Element](https://leetcode.com/problems/find-peak-element/description/)
Use Binary Search to find it in O(lgn). Every time we, compare mid with mid + 1, if mid +1 is bigger, we can imply that the peak is at right side, otherwise, it is at left side. This also works for monotonic series.

leetcode #34 [Search for range] (https://leetcode.com/problems/search-for-a-range/description/)
We first find the start of the range through binary search, this time, we only care about lo, and will only reset it when nums[mid] < target; in the second binary search, we only search on the right part of nums[lo], and only care about hi, which represent the end of the range. 

[Search in Rotated Sorted Array](https://leetcode.com/problems/search-in-rotated-sorted-array/description/)
Compare the mid with left and right, and decide which half is sorted. update hi or lo by comparing target with the two ends and mid.

[Search in Rotated Sorted Array II](https://leetcode.com/problems/search-in-rotated-sorted-array-ii/description/)
This is similar to the first one except duplicate values, which can be solved by checking if num[left] == num[mid] == num[right], if so, increase left until it no longer equals mid.

[Find Minimum in Rotated Sorted Array II](https://leetcode.com/problems/find-minimum-in-rotated-sorted-array-ii/description/) I spend almost an hour to make it right by considering all the six corner cases. However, it turns it can be solved so elegantly. The key point is only compare the right part, so that even when the sequence is strict increasing, we don't need special handling of it. And a more import key point is to just decrease hi when nums[mid] == nums[hi]. This will lead to O(n) in worst case, but cannot be avoided.

leetcode # 300 [Longest Common Sequence](https://leetcode.com/problems/longest-increasing-subsequence/description/)
This question can be solved by DP in O(n^2), but can be solved more elegantly using binary search O(nLgn). This is done by maintaining an array of longest sequence, and update the element with smaller value or append larger element. 

Leetcode #4[Median of Two Sorted Array](https://leetcode.com/problems/median-of-two-sorted-arrays/description/)
This problem is very hard for me. The solution is tricky in the sense that some math is needed, as well as corner case handling. The idea is very smart, we stack the two array and chop them into left half and right half. We label the starting index of the right half of two arrays to be i, j separately. Two requirements need to be met: 1) size of left half equal to size of right half. 2) all elements in left half <= elements in right half. Acknowledging this, we start by setting i to be the middle of first array, when i is fixed, j is determined by ( m + n + 1) / 2 - i. So only search i is enough and this is done by binary search. if A[i - 1] > B[j], then we should have higher i and lower j. so i should be within the range of its right. and we continue search by setting i to be the middle of the range. until criteria is met.  

**_To prevent from overflow, few tricks can be used in Binary Search:_**

1)
```
int mid = left + (right - left)/2;
```

instead of 
```
int mid = (left + right)/2;
```

2) use **long** instead of **int**.

3) use 
```
while(hi - lo > 1e-6){} 
```
instead of 

```
while(hi > lo){}
```
to avoid stuck at hi == lo (see https://leetcode.com/problems/minimize-max-distance-to-gas-station/)

## 2. Binary Search Tree

[Count of Smaller Number After itself](https://leetcode.com/problems/count-of-smaller-numbers-after-self/description/)
This question can be solved through constructing a binary search, when visiting each node reversely. We add a count of left subtree size in the tree node. When inserting element backward, the number of smaller number after itself = size of left size subtree + size of root(1 if element is not duplicate) + count value of recursively visit the right sub tree.
It can also be solved through merge-sort style divide and conquer. The reason starting reversely is that, if constructing tree from left to right, then each time there is small element comes in, the worst case is to update all the previous nodes, O(n^2). 


## 3. Binary Search on Range
Besides binary Search on index, we can also perform binary search on range. The lo, hi are set to be the lowest of the array, and highest number of the array. mid is the average of the two. For example, if we want to find kth element, we can count the number of elements smaller than mid, and compare with k. if smaller than k, than we set lo = mid. Otherwise, we set hi = mid, and repeat until lo >= hi.

Leetcode 378. [Find Kth smallest Element in a sorted Matrix](https://leetcode.com/problems/kth-smallest-element-in-a-sorted-matrix/description/) It can be solved used the algo described above.

## 4. Line Search
[Search a 2D Matrix II](https://leetcode.com/explore/interview/card/top-interview-questions-medium/110/sorting-and-searching/806/)
Starting from upper right corner, searching down and left until find.
