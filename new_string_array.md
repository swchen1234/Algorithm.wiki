## hashing

[subarray-sum-equals-k](https://leetcode.com/problems/subarray-sum-equals-k/) 
`Note that since elements can be negative, two pointers does not work here.`

[Longest Consecutive Sequence](https://leetcode.com/problems/longest-consecutive-sequence/description/)
`Use a hash set to store all values, and only check from the beginning of the consecutive sequence(the previous value is not in the set). For each such value, we search the set consecutive until we cannot find consecutive, then this is the length of subsequence starting at this value.`

[number-of-matching-subsequences}(https://leetcode.com/problems/number-of-matching-subsequences/)


## PreSum
[flip-string-to-monotone-increasing](https://leetcode.com/problems/flip-string-to-monotone-increasing/)
*Maximal subarray sum => Kadane's algo
```
sum = 0
for a in A:
    sum = a + max(sum, 0)
    ans = max(ans, sum)
```
[maximum-sum-circular-subarray/solution](https://leetcode.com/problems/maximum-sum-circular-subarray/solution/)

## Simulation
[pour-water](https://leetcode.com/problems/pour-water/)`Hard to think of a way, and only by coding the scenario` 