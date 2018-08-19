* Best Time to Buy Sell Stocks

[Best Time to Buy Sell Stocks I](https://leetcode.com/problems/best-time-to-buy-and-sell-stock/description/)
Can buy and sell only one time -> equal to maximal drawdown. keep track the minimal, compare the difference of the element minus minimal with the maxProfit so far. update the minimal when smaller minimal. Formed in DP way: dp[i] = max(dp[i - 1], max(0, diff))

[Best Time to Buy Sell Stocks II](https://leetcode.com/problems/best-time-to-buy-and-sell-stock-ii/description/)
Can buy and sell many time -> sum up all the positive difference. Formed in DP way: dp[i] = max(dp[i - 1], price[i] - minPrice).

[Best Time to Buy and Sell Stock with Cooldown](https://leetcode.com/problems/best-time-to-buy-and-sell-stock-with-cooldown/description/)
Must wait for one day before buy again -> solved by  DP. but if just use one dim cache, dp[i] cannot be derived from dp[i - 1], since the status of dp[i - 1], can be two types, either ends with hold or not holding. therefore, we used two caches array to keep track of max profit if the last status is hold or not, and the two array inter-update each other.

[Best Time to Buy and Sell Stock with Transaction Fee](https://leetcode.com/problems/best-time-to-buy-and-sell-stock-with-transaction-fee/description/)
Can trade multiple time but with fee -> The main difference with [Best Time to Buy Sell Stocks II] is that buy at day 0 and sell at day i is not longer the sum of each day's profit on a increasing sequence. Again it can be converted to two seuqnce 