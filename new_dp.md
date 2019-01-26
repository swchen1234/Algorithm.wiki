## 什么时候用?
* 求最大/小/优值
* 判断是否可行
* 统计方案个数

## 什么时候不用?
* 求具体方案， 而非统计方案个数
* input为set, 而非array
* 暴力解已经是多项式时间


## 八大类型
* 坐标型
* 接龙型
* 划分型/匹配型/背包型
* 区间型/树图型/博弈型(90%博弈型都为DP）

## 按状态分-两大类型
* 坐标型（dp[i] 表示以i结尾的值）
* 序列型（dp[i] 表示前i个的最大/优/trueOrFalse 值）

## 四要素：
state/function/initialization/answer
***

## 接龙型
若dp[i]无法用dp[j](j < i) 表示， dp[i]表示以i结尾的值； 否则，dp[i]表示前i个的最大/优/trueOrFalse 值。
[student-attendance-record-ii](https://leetcode.com/problems/student-attendance-record-ii/)

[continuous-subarray-sum](https://leetcode.com/problems/continuous-subarray-sum/)
[subarray-sum-equals-k](https://leetcode.com/problems/subarray-sum-equals-k/)

[Best Time to Buy and Sell Stocks](https://github.com/swchen1234/algorithm/wiki/Topics)

* Longest Common Subsequence 的变种(1d -> 2d, dp[i][j] represent the longest length obtained by A[:i] and B[:j]
[maximum-length-of-repeated-subarray](https://leetcode.com/problems/maximum-length-of-repeated-subarray/)
[largest-divisible-subset](https://leetcode.com/problems/largest-divisible-subset/)

## 划分型
dp[i][j] 代表在分别在s1, s2的划分点
[Scramble String](https://leetcode.com/problems/scramble-string/)

## 区间型
* 将数组区间用二位DP表示
[guess-number-higher-or-lower-ii](https://leetcode.com/problems/guess-number-higher-or-lower-ii/)

## 博弈型
[guess-number-higher-or-lower-ii](https://leetcode.com/problems/guess-number-higher-or-lower-ii/)