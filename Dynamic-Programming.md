Like recursion, the key point is to figure out the sub problem and cache the result during recursion.

1. Simple Recursion on a list, which can be simply adding a cache parameter in the function. The only different with recursion is checking if the queried element has already been cached, and put the result in the cache after each calculation.

[House Robber](https://leetcode.com/problems/house-robber/description/)

[Min Cost Climbing Stairs](https://leetcode.com/problems/min-cost-climbing-stairs/description/)

[Maximum Subarray](https://leetcode.com/problems/maximum-subarray/description/)
(it equals to dp[i] = A[i] + (dp[i-1] > 0? dp[i-1]: 0), where dp[i] represents the max subarray ending in A[i])

[Best Time to Buy Sell Stock](https://leetcode.com/problems/best-time-to-buy-and-sell-stock/description/)
(it equals to dp[i] = max(dp[i-1], prices[i] - minPrice), where dp[i] contains the max profit up to date i)