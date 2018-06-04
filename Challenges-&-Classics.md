Leetcode #4
[Median of Two sorted array](https://leetcode.com/problems/median-of-two-sorted-arrays/description/)
(it is extrememly painful to get this question right, with so many corner cases. There is also a faster binary search version. Suggest to do it again, again....Honestly, I am even not sure if it is an DC solution.)

Leetcode #169
[Majority Element](https://leetcode.com/problems/majority-element/description/)
This is a divide and conquer classic, but can also be solved by a very smart O(n) approach. The approach is very similar to the buy stock problem, go through the list, keeping track of the current majority element and its count, but the number is different from the majority, reduce the cnt, otherwise, increase it. If the count reduce to zero, it means for all the elements we have visited, the majority takes half and the remaining element takes the same number totally. So we can forget about the previous elements visited and set count to zero. This can be proved through contradiction.
