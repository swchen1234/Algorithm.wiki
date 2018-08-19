* Best Time to Buy Sell Stocks

[Best Time to Buy Sell Stocks I](https://leetcode.com/problems/best-time-to-buy-and-sell-stock/description/)
Can buy and sell only one time -> equal to maximal drawdown. keep track the minimal, compare the difference of the element minus minimal with the maxProfit so far. update the minimal when smaller minimal.

[Best Time to Buy Sell Stocks II](https://leetcode.com/problems/best-time-to-buy-and-sell-stock-ii/description/)
Can buy and sell many time -> sum up all the positive difference

[Best Time to Buy and Sell Stock with Cooldown](https://leetcode.com/problems/best-time-to-buy-and-sell-stock-with-cooldown/description/)
Must wait for one day before buy again -> solved by  DP. but if just use one dim cache, dp[i] cannot be derived from dp[i - 1], since the status of dp[i - 1], can be two types, either ends with buy or sell. therefore, we used two caches array to keep track of max profit if the last status is sell or buy, and the two array inter-update each other.

