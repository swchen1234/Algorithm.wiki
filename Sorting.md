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

[contains-duplicate-iii](https://leetcode.com/problems/contains-duplicate-iii/)
>each bucket stores [t * (i - 1), t * i], and maintaining a rolling buckets.

[minimum-time-difference](https://leetcode.com/problems/minimum-time-difference/)
>have a time to min function and have a 1440 buckets.

## 6. Heap Sort
[Kth Largest Element in an Array](https://leetcode.com/problems/kth-largest-element-in-an-array/discuss/)
Although famous for sorting by random partition.
