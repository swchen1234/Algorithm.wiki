### Like recursion, the key point is to figure out the sub problem and cache the result during recursion.Typically, two prerequisites can help us identify an dp problem:
1. overlapping sub-problems.
* This can be solved by recursion, but in dp, it is always solved through either of the two following
    1) top down(Memorization)

       缺点： overhead of function calls
    2) bottom up(keep expanding the array)

       缺点： will also calculate unnecessary sub-problems.

_       *** Notice that dp[* i], dp[i-1] can always been set to one variable, so that the memory is reduced from O(n) to O(1).***_
![comparison](algorithm/Tabulation-vs-Memoization-1.png)
(https://github.com/swchen1234/algorithm/blob/master/Tabulation-vs-Memoization-1.png)(Tabulation vs Memorization)


2. the optimal solution is a combination of optimal solution of sub-problems.

### 1. finding optimal set / counting ways on an array. The sub problem is typically solved by setting dp[i] = the answer ends/starts at index i, dp[i] = functionn(dp[i-1], ..). 



[House Robber](https://leetcode.com/problems/house-robber/description/)
dp[i] = max(dp[i-1], dp[i-2] + nums[i]);

[Min Cost Climbing Stairs](https://leetcode.com/problems/min-cost-climbing-stairs/description/)
dp[i] = cost[i] + min(dp[i-1], dp[i-2])

[Maximum Subarray](https://leetcode.com/problems/maximum-subarray/description/)
(it equals to dp[i] = A[i] + (dp[i-1] > 0? dp[i-1]: 0), where dp[i] represents the max subarray ending in A[i])

[Best Time to Buy Sell Stock](https://leetcode.com/problems/best-time-to-buy-and-sell-stock/description/)
(it equals to dp[i] = max(dp[i-1], prices[i] - minPrice), where dp[i] contains the max profit up to date i)

[Climbing Stairs](https://leetcode.com/problems/climbing-stairs/description/)
(Basically, it equals to Fibonacci, where dp[i] = dp[i-1] + dp[i-2])

[Arithmetic Series](https://leetcode.com/problems/arithmetic-slices/description/)
(if(difference with the previous == diff between prev and prev prev) dp[i] = dp[i-1] + 1)