[Jump Game](https://leetcode.com/articles/jump-game/)

[Jump Game](https://leetcode.com/problems/jump-game-ii/)
Addition to keeping the max frontier, also keep track of the level. At every level, propagate the next frontier element between last visited and current frontier, level++. Surprised to see it is labelled as hard.

[Remove Duplicate Letters](https://leetcode.com/problems/remove-duplicate-letters/description/)
Solution #1: solved by greedy algo + recursion. The idea is everytime, find the right most smallest letter within the range. if some letter no longer again appear, then it is considered out of the range.
Solution #2: solved by stack by making sure the stack always have the smallest lexicographical order; We walk through the array, if encounter future word which has is not in the current stack(this is done by use a separated visited array), then we add it to the current stack. To do so, if it has smaller lexicographical order than the top of the stack, and the stack top has future occurrences, then pop it out until either of the two conditions is not met. push in the element. 

[non-overlapping-intervals](https://leetcode.com/problems/non-overlapping-intervals/)
> sort the interval, only include the interval ends earlier.

[can-place-flowers](https://leetcode.com/problems/can-place-flowers/)

[minimum-domino-rotations-for-equal-row](https://leetcode.com/problems/minimum-domino-rotations-for-equal-row/)
> 多种方法，其中一种可以是two pass,分别判断翻到a[0], 或是b[0]的次数，取其较小者。
