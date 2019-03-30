# Hash
分为
* open heap (用链表形式存储）
* close heap （用array形式存储， 若已被站位，寻找下一个可用位置）

Rehashing 条件： 当size /capacity > 10% 时



# Heap
Heap 为统称， 而pq为heap 的完美二叉树实现， 用array实现， 每个位置对应heap中的位置

[merge-k-sorted-lists](https://leetcode.com/problems/merge-k-sorted-lists/)

[find-k-pairs-with-smallest-sums](https://leetcode.com/problems/find-k-pairs-with-smallest-sums/) `情侣配对题, 可以看成在一个二维递增矩阵中寻找前k大配对`

[minimum-area-rectangle](https://leetcode.com/problems/minimum-area-rectangle/)
>for each pair of rows, use hash map to store its largest columnidx so far.


***

# Stack

1. 用来记录当前信息
2. 用来进行翻转
3. 用来实现DFS

* 单调栈用来照左/右第一个比当前元素大/小的元素

1) 用来记录当前信息
[exclusive-time-of-functions](https://leetcode.com/problems/exclusive-time-of-functions/)

4) 单调栈用来照左/右第一个比当前元素大/小的元素 
[remove-k-digits](https://leetcode.com/problems/remove-k-digits/)
>the biggest number we can achieve by removing one element is by remove the first peak element(bigger than its right), hence we do it k times. can be optimized by only storing the value smaller than right, hence a monotonic increasing stack

[odd-even-jump](https://leetcode.com/problems/odd-even-jump/)
>it is easy to think of use an odd and even dp array to memorize. To find the deterministic next step for each step, brute force need to go through all the remaining elements, the trick is to use a hash map store the A[i]: i and sort by the A[i]. Now at index i odd step, we only need to find the minimal index with key larger than A[i]. Hence, we iterate the map from the smallest key, use a mono decreasing stack stack to store the unprocessed key, meaning we haven't find a larger index for the visited A[i]s, therefore the top(right) stores the minimal index so far.

[sum-of-subarray-minimums](https://leetcode.com/problems/sum-of-subarray-minimums/)
>This is equivalent to the problem find largest histogram, the idea is to use a increasing stack to keep track of the maximal span for each element

# Deque
* 由doubly linked list 来实现
[sliding-window-maximum](https://leetcode.com/problems/sliding-window-maximum/) `经典题：用单调减deque的好处是永远只存将来可能成为max的值`