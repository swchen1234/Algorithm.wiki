### An useful summary


https://leetcode.com/problems/sum-of-two-integers/discuss/84278/A-summary:-how-to-use-bit-manipulation-to-solve-problems-easily-and-efficiently

```
Set union A | B
Set intersection A & B
Set subtraction A & ~B
Set negation ALL_BITS ^ A or ~A
Set bit A |= 1 << bit
Clear bit A &= ~(1 << bit)
Test bit (A & 1 << bit) != 0
Extract last bit A&-A or A&~(A-1) or x^(x&(x-1))
Remove last bit A&(A-1)
Get all 1-bits ~0
```
### Python op:
int -> binary : int('01110', 2)
binary -> int : bin(x)

***


`** i&(i-1) will set the last significant bit to be zero`
[counting-bits](https://leetcode.com/problems/counting-bits/)

`** mask = 0xff set all the last 32 bits to be 1.`
[repeated-dna-sequences](https://leetcode.com/problems/repeated-dna-sequences/) `Robin Karp 的变种`

[utf-8-validation](https://leetcode.com/problems/utf-8-validation/)
> use mask = 1>>7 + 1>>6 to fetch the first two significant bits in a 8 bit representation.

[single-number-ii](https://leetcode.com/problems/single-number-ii/)
> use a, b to record the xor of element appeared once and twice.
