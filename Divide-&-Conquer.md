## A typical Divide and Conquer algorithm solves a problem using following three steps.

1. Divide: Break the given problem into subproblems of same type.
2. Conquer: Recursively solve these subproblems
3. Combine: Appropriately combine the answers _(This is usually the most challenging part.)_


***

### 1. Array/Matrix Problem

[Matrix Search II](https://leetcode.com/problems/search-a-2d-matrix-ii/description/)

For Merge Sort, the worst time is 6n(log2_n + 1).

[Majority Element] (https://leetcode.com/problems/majority-element/description/)

1. Perform on Array, variants of merge sort, where the combination go through the all elements through two pointers in both halfs and return a sorted array.

[Count of Smaller Number](https://leetcode.com/problems/count-of-smaller-numbers-after-self/description/)<br/>
This is solved elegantly by Divide-Conquer, which can also be solved through BST. In DC approach, we take a similar merge sort style algo, sort both the left and right part in increasing order, and merge the two. During the merge, if all elements in left is smaller than right, than means no smaller number after itself. However, when we add an element x in left, while there is still elements remained in right part to be added, then means all these remaining elements are bigger than x, and we increase the count of the x by the number of remaining elements in the right part.

[Count of inversion in an array](coursera assignment)

[Count of Range Sum](https://leetcode.com/problems/count-of-range-sum/description/)

[Skyline problem](https://leetcode.com/problems/the-skyline-problem/description/)

[Reverse Pairs](https://leetcode.com/problems/reverse-pairs/description/)

[beautiful-array](https://leetcode.com/problems/beautiful-array/)
> This hard for me. The key point is to realize if all left part are odd beautiful-array, and all right part is even beautiful array, it remains to be beautiful after concatenation. To construct the left/right part, we need to shrink down the range N to N/2, utilizing the fact that if A is beautiful then A*2 + k is still beautiful. The code can be solved elegantly from a bottom up approach. This is discussion is helpful.https://leetcode.com/problems/beautiful-array/discuss/186679/C%2B%2BJavaPython-Odd-%2B-Even-Pattern-O(N).

2. Perform on Linked List

[Merge k sorted list](https://leetcode.com/problems/merge-k-sorted-lists/description/)

3. perform on lists of list

[Median of Two sorted array](https://leetcode.com/problems/median-of-two-sorted-arrays/description/)
(it is extrememly painful to get this question right, with so many corner cases. There is also a faster binary search version. Suggest to do it again, again....Honestly, I am even not sure if it is an DC solution.)