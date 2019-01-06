## hashing

[subarray-sum-equals-k](https://leetcode.com/problems/subarray-sum-equals-k/) 
`Note that since elements can be negative, two pointers does not work here.`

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

