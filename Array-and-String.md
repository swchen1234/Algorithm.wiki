These are probably the most frequent questions asked during an interview.

Technique to solve varys, often involved other data structure or algorithm, such as hash table, dynamic programming. Common techniques include following,

## 1. Two pointers
[3 sum](https://leetcode.com/problems/3sum/description/)

[Increasing Triplet](https://leetcode.com/problems/increasing-triplet-subsequence/description/)
This question can be solved extremely elegantly in O(n), by keep tracking of the minimum and second minimum element seen so far. It is nature to update the second largest element when going through the array, for updating the first element, it is not so obvious. The reason is that when the new element is smaller than the original first element, it won't change the second element if we update the first element(whether or not there is an increasing sequence will only be compared with the second element), and by doing so we can have a lower first element, so that a lower second element in the future.

Another thing to keep in mind is every time we compare <= instead of <, because we don't we want to have an element exact same as the first one to update the second element, and similar for the exact same second element.




