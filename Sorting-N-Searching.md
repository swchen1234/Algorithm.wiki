1. Hash table 

2. two pointers from the two ends of the array, swapping elements when necessary, until they meet.

leetcode #75 [Sort Colors] (https://leetcode.com/problems/sort-colors/description/)

3. binary search. 

leetcode # 162 [Find Peak Element] (https://leetcode.com/problems/find-peak-element/description/)

leetcode #34 [Search for range] (https://leetcode.com/problems/search-for-a-range/description/)

4. Perform sorting on multi-dim array based on one dimension.
The code to compare in map / stl:
```
bool comparison(Interval &a, Interval &b){
    return a.start < b.start;
}
sort(intervals.begin(), intervals.end(), comparison);
``` 



leetcode #56[Merge Intervals] (https://leetcode.com/problems/merge-intervals/description/)