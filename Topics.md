# Best Time to Buy Sell Stocks

[Best Time to Buy Sell Stocks I](https://leetcode.com/problems/best-time-to-buy-and-sell-stock/description/)
Can buy and sell only one time -> equal to maximal drawdown. keep track the minimal, compare the difference of the element minus minimal with the maxProfit so far. update the minimal when smaller minimal. Formed in DP way: dp[i] = max(dp[i - 1], max(0, diff))

[Best Time to Buy Sell Stocks II](https://leetcode.com/problems/best-time-to-buy-and-sell-stock-ii/description/)
Can buy and sell many time -> sum up all the positive difference. Formed in DP way: dp[i] = max(dp[i - 1], price[i] - minPrice).

[Best Time to Buy and Sell Stock with Cooldown](https://leetcode.com/problems/best-time-to-buy-and-sell-stock-with-cooldown/description/)
Must wait for one day before buy again -> solved by  DP. but if just use one dim cache, dp[i] cannot be derived from dp[i - 1], since the status of dp[i - 1], can be two types, either ends with hold or not holding. therefore, we used two caches array to keep track of max profit if the last status is hold or not, and the two array inter-update each other.

[Best Time to Buy and Sell Stock with Transaction Fee](https://leetcode.com/problems/best-time-to-buy-and-sell-stock-with-transaction-fee/description/)
Can trade multiple time but with fee -> The main difference with [Best Time to Buy Sell Stocks II] is that buy at day 0 and sell at day i is not longer the sum of each day's profit on a increasing sequence. Again it can be converted to two seuqnce 

[Best Time to Buy and Sell Stock III](https://leetcode.com/problems/best-time-to-buy-and-sell-stock-iii/description/)
Can trade at most two times -> Solved elegantly by using four status to represent the status, hence four dp array. 

[Best Time to Buy and Sell Stock IV](https://leetcode.com/problems/best-time-to-buy-and-sell-stock-iv/description/)
Can trade at most k times -> This is a generalization of the previous case, in which we have 2k status. So we can think up updating a 2D dp matrix with 2k rows and n cols. The update is done from left to right when reading the price along time. 

* A common trick among all the previous questions is use O(1) to only cache the current value and update. Since in updating both Hold[i] and notHold[i], it involves Hold[i-1] and notHold[i-1], a natural solution is cache the previous value, however a more smart way is start from the end where no other variable relies on it. For example, here update NotHold[i], first and Hold[i]. So that we can save the time storing the temp variable.
