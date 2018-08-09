# Math
[Count Primes](https://leetcode.com/explore/interview/card/top-interview-questions-easy/102/math/744/)
Mark out multipliers from the bottom up.

[Fraction to Recurring Decimal](https://leetcode.com/explore/interview/card/top-interview-questions-medium/113/math/821/)
This is an unpleasant experience.

[Largest Number](https://leetcode.com/explore/interview/card/top-interview-questions-hard/123/math/872/)
Intuitively, sort the element from big to small. But 9 will still be smaller than 12. A smart comparison function is compare s1 + s2 vs s2 + s1. Finally, handle the trailing zeros.

[Max Points On a Line](https://leetcode.com/explore/interview/card/top-interview-questions-hard/123/math/873/)
This is sort of brute force. compute the slopes of all pair from i = 1... N, j = i + 1, ...N. and store the slope : count in a hash map. In addition, needs to add the duplicate count in the cnt. 

# Others
## Bit Manipulation
[Number of 1 Bits](https://leetcode.com/explore/interview/card/top-interview-questions-easy/99/others/565/)
cnt += x&1 every time and x >> 1. 

[Hamming Distance](https://leetcode.com/explore/interview/card/top-interview-questions-easy/99/others/762/)
while(n) { n &=(n - 1); cnt++;}  can be used to count the number of bit 1 in n.


