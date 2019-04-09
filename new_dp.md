## 什么时候用?
* 求最大/小/优值
* 判断是否可行
* 统计方案个数

## 什么时候不用?
* 求具体方案， 而非统计方案个数
* input为set, 而非array
* 暴力解已经是多项式时间


## 八大类型
* 坐标型（15%）
* 接龙型（30%）
* 划分型/匹配型/背包型
* 区间型/树图型/博弈型(90%博弈型都为DP）

## 按状态分-两大类型
* 坐标型（dp[i] 表示以i结尾的值）
* 序列型（dp[i] 表示前i个的最大/优/trueOrFalse 值）

## 四要素：
state/function/initialization/answer
***

## 1. 坐标型
[dungeon-game](https://leetcode.com/problems/dungeon-game/)`Move backward from lower right corner`

[out-of-boundary-paths](https://leetcode.com/problems/out-of-boundary-paths/)`不要double counting`
[minimum-falling-path-sum](https://leetcode.com/problems/minimum-falling-path-sum/)

***

## 2. 接龙型
若dp[i]无法用dp[j](j < i) 表示， dp[i]表示以i结尾的值； 否则，dp[i]表示前i个的最大/优/trueOrFalse 值。
[student-attendance-record-ii](https://leetcode.com/problems/student-attendance-record-ii/)

[continuous-subarray-sum](https://leetcode.com/problems/continuous-subarray-sum/)
[subarray-sum-equals-k](https://leetcode.com/problems/subarray-sum-equals-k/)

[Best Time to Buy and Sell Stocks](https://github.com/swchen1234/algorithm/wiki/Topics)
[unique-substrings-in-wraparound-string](https://leetcode.com/problems/unique-substrings-in-wraparound-string/)`Use a seperate count table recording the count of all possible substring ending in c, 以避免重复。 essentianlly, it is caching all the substring ending in c, since the length of the substring determine the substring uniquely, storing count is enough.`

[maximum-length-of-repeated-subarray](https://leetcode.com/problems/maximum-length-of-repeated-subarray/)
[largest-divisible-subset](https://leetcode.com/problems/largest-divisible-subset/)

[minimum-cost-for-tickets](https://leetcode.com/problems/minimum-cost-for-tickets/)
>dp[i]表示min cost to cover trips in days up to day i.

* 仅仅dp[i] 无法表示A[:i] 的状态， 用两个array分别表示extra status, 进一步的， 可只用两个current value 来代替数组.
[wiggle-subsequence](https://leetcode.com/problems/wiggle-subsequence/)
[longest-turbulent-subarray](https://leetcode.com/problems/longest-turbulent-subarray/)
>典型的拆成两个dp array, 再用两个当前状态优化dp array.
[minimum-swaps-to-make-sequences-increasing](https://leetcode.com/problems/minimum-swaps-to-make-sequences-increasing/)
>差拆前一对是否互换两张情况。

[new-21-game](https://leetcode.com/problems/new-21-game/)
>绿皮书解法， solved backward

[distinct-subsequences-ii](https://leetcode.com/problems/distinct-subsequences-ii/)
>Notice that the if not duplicates, the number of subsequenct up to index i, is simply the sum of all subsquence ends at j(j < i), equivalent to 2^i. When there is duplicates, it will be sum from k to i-1, where k = last appearance of s[i], so the result is 2 ^ dp[i-1] - dp[k - 1]. 

## 3. 划分型
dp[i][j] 代表在分别在s1, s2的划分点

[Scramble String](https://leetcode.com/problems/scramble-string/)`用三维DP即可表示两个字符串中的分别两个子串， 因为其长度相等， 最后个坐标可被推导， 所有n^4->n^3`

[palindrome-partitioning-ii](https://leetcode.com/problems/palindrome-partitioning-ii/)`用二维超时， 更好的方法是利用parlindome的性质， 在每个字符左右展开， 另外，用dp[i] 记录A[:i]最小切割次数`

[problems/largest-sum-of-averages](https://leetcode.com/problems/largest-sum-of-averages/)`dp[i][k]代表A[:i]分成k组最大平均`

## 4. 区间型
* 将数组区间用二位DP表示
[guess-number-higher-or-lower-ii](https://leetcode.com/problems/guess-number-higher-or-lower-ii/)

[Burst Ballon](https://leetcode.com/problems/burst-balloons/description/)
`Since the last ballon to be burst in the subarray is sure to adjacent to the the left and right end of the subarray, so it is better to think reversely : helper(left half) + helper(right half) + left end * last ballon * right end。`

[strange-printer](https://leetcode.com/problems/strange-printer/)`dp[i,j] = max(dp[i,k+1] + dp[k, j]) for all s[k] == s[i]`

[remove-boxes](https://leetcode.com/problems/remove-boxes/) `This is hard, I cannot even fully understand the solution.`

## 5. 匹配型
* 往往都是两个字符窜

Longest Common Subsequence 的变种(1d -> 2d, dp[i][j] represent the longest length obtained by A[:i] and B[:j]
[distinct-subsequences](https://leetcode.com/problems/distinct-subsequences/)
>dp[i][j] 表示length of match for s[:i], t[:j]. notice that for subsequence, it is more common to use dp[i][j] to record max value from all previous data, instead of val of s[i], t[j], if so, that means we have to go from k = i,i - 1, ... 0 to find update value, makes it O(n3).

## 6. 背包型
* find maximal value for the first i items, constrained by weight <= j. dp[i][j] = max(dp[i][j], dp[i-1][j-weight_i] + value_i)
* find minimal weight for the first i items, constrained by value >= j. dp[i][j] = min(dp[i][j], dp[i-1][j-value_i] + weight_i)

[partition-equal-subset-sum](https://leetcode.com/problems/partition-equal-subset-sum/)`dp[i][j]表示我们是否可以在前i个数找到序列和为j`
[tallest-billboard](https://leetcode.com/problems/tallest-billboard/)`不是很懂`
[partition-equal-subset-sum](https://leetcode.com/problems/partition-equal-subset-sum/)`dp[i][j]表示能否用前i个数来的到和j`

***
## 7. 博弈型
[guess-number-higher-or-lower-ii](https://leetcode.com/problems/guess-number-higher-or-lower-ii/)

[can-i-win](https://leetcode.com/problems/can-i-win/)`use DFS + cache to memorize the win-loss prob of each state`
[stone-game](https://leetcode.com/problems/stone-game/)`straightforward`