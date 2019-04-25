# Math
[Count Primes](https://leetcode.com/explore/interview/card/top-interview-questions-easy/102/math/744/)
Mark out multipliers from the bottom up.

[Fraction to Recurring Decimal](https://leetcode.com/explore/interview/card/top-interview-questions-medium/113/math/821/)
This is an unpleasant experience.

[Evaluate Reverse Polish Notation](https://leetcode.com/explore/interview/card/top-interview-questions-medium/114/others/823/)
Use a stack to do the work.

[Largest Number](https://leetcode.com/explore/interview/card/top-interview-questions-hard/123/math/872/)
Intuitively, sort the element from big to small. But 9 will still be smaller than 12. A smart comparison function is compare s1 + s2 vs s2 + s1. Finally, handle the trailing zeros.

[Max Points On a Line](https://leetcode.com/explore/interview/card/top-interview-questions-hard/123/math/873/)
This is sort of brute force. compute the slopes of all pair from i = 1... N, j = i + 1, ...N. and store the slope : count in a hash map. In addition, needs to add the duplicate count in the cnt. 

[Sparse Matrix Multiplication](https://leetcode.com/problems/sparse-matrix-multiplication/discuss/)
This is surprisingly easier than my approach. No need to compress the matrix first, since we only care about speed here, not memory usage. So simply, we just notice that if A[i][j] != 0, it must contribute to the calculation of res[i][k] (k = 0, ..., col).

[valid-square](https://leetcode.com/problems/valid-square/)
>check if four sides equal and two diagonals equal.

# Others
## Bit Manipulation
[Number of 1 Bits](https://leetcode.com/explore/interview/card/top-interview-questions-easy/99/others/565/)
cnt += x&1 every time and x >> 1. 

[Hamming Distance](https://leetcode.com/explore/interview/card/top-interview-questions-easy/99/others/762/)
while(n) { n &=(n - 1); cnt++;}  can be used to count the number of bit 1 in n, since n &=(n - 1) clear the last 1 in n.

[Reverse Bits](https://leetcode.com/explore/interview/card/top-interview-questions-easy/99/others/648/)
n >> 1; and reverse << 1 at the same time.

[Sum of Two Integers](https://leetcode.com/explore/interview/card/top-interview-questions-medium/114/others/822/)
a ^ b represent sum of a, and b without carry; (a & b) << 1 represent carry of sum. repeat until carry is zero.

## Other Others
[Majority Elements](https://leetcode.com/explore/interview/card/top-interview-questions-medium/114/others/824/)
This equals to draw line x-y panel, if same as current majority cnt++, else cnt--; when cnt < 0, reset majority.

[Task Scheduler](https://leetcode.com/explore/interview/card/top-interview-questions-medium/114/others/826/)
This is also majority count problem. The least steps is mostly decided by the count of the element appears most, lower bounded by the number of tasks(this happens when if count other than majority dominate cooldown). Also, when there is tie of majority element, the last line of task needs to handle it specifically.

[Finding Celebrity](https://leetcode.com/problems/find-the-celebrity/description/)
The key point is to realize that there can be at most one celebrity. Acknowledging this, find the potential celebrity candidate, and verify whether it is a real celebrity. To find the potential celeb, no need to create the bool array, only maintain one celb candidate is enough, iterate i = 1...n, when find knows(celb, i), replace celb with i, continue the i ieration without reset i.

# The power of Mod
mod can be applied any time before or after +/-/*/pow//(to be confirmed)

[Super Pow](https://leetcode.com/problems/super-pow/)


# Combinatorial

[3sum-with-multiplicity](https://leetcode.com/problems/3sum-with-multiplicity/)

# gcd

[water-and-jug-problem](https://leetcode.com/problems/water-and-jug-problem/)
> The problem can be solved using following theorem.
* We can always find a and b to satisfy ax + bx = d where d = gcd(x, y)

# BrainTeaser
[swap-adjacent-in-lr-string](https://leetcode.com/problems/swap-adjacent-in-lr-string/)
> Can thing of L as people moving left, R as people moving right, they cannot cross each other. Use two pointers to compare element from left to right, skip x.

