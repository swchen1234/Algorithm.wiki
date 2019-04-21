# Union Find
* 原生操作：判断两个元素是否在同一群体， 合并多个群体
* 派生操作：
    * 返回当前点所在群体的元素个数 
           <br/>`添加一个size array， 合并时只需更新parent size, 因为只关心parent size`
    * 返回当前共有多少个群体
           <br/>`添加一个count变量， 合并时只需count--`

```
    def countComponents(self, n, edges):
      """
        self.parents = [i for i in xrange(n)]
        self.count = n
        for edge in edges:
            self.union(edge[0], edge[1])
        return self.count               
        
    def union(self, a, b):
        roota = self.find(a)
        rootb = self.find(b)
        if roota != rootb :
            self.parents[roota] = rootb
            self.count -= 1
        
    def find(self, a):
        if self.parents[a] == a:
            return a
        self.parents[a] = self.find(self.parents[a]) # path compression, s.t. future find takes O(1)
        return self.parents[a]
```

***

[number-of-connected-components-in-an-undirected-graph](https://leetcode.com/problems/number-of-connected-components-in-an-undirected-graph/)

[Friend Circle](https://leetcode.com/problems/friend-circles/description/)This problem can be solved both through DFS and Union-Find. When use DFS, use a visited node to keep track of node visited; When use Union-Find, initiate the group number to be the number of nodes, reduce the group number by one when doing union.

[Graph Valid Tree](https://leetcode.com/problems/graph-valid-tree/description/)
Solved using almost the same algo.

[longest-consecutive-sequence](https://leetcode.com/problems/longest-consecutive-sequence/)
`Union the index of the array, although can also be solved using a simple hashing trick by only searching from the beginning of the sequence.`

[most-stones-removed-with-same-row-or-column](https://leetcode.com/problems/most-stones-removed-with-same-row-or-column/)
>take rownum and colnum are seperate elements, and each point connects its row and col. 


# Trie

适用情况：
* 适用于查找前缀
* 一个一个字母查找
* 节省空间

* Trie 和 hash的时间复杂度都为O(n), 但空间复杂度上trie要明显优于hash.

```
from collections import defaultdict

class TrieNode(object):

    def __init__(self, char, wordIdx):
        self.char = char ## 可有可无
        self.wordEnd= wordEnd
        self.kids = defaultdict(TrieNode)
        
class WordFilter(object):
    def __init__(self, words):
        self.root = TrieNode('', False)

    def insert(self, wordx):
        node = self.root
        for c in word:
            if c not in node.kids.keys():
                node.kids[c] = TrieNode(c, False)
            node = node.kids[c]
        node.wordEnd = True
                
    def find(self, word):
        node = self.root
        for c in word:
            if c not in node.kids.keys():
                return False
            node = node.kids[c]
        return node.wordEnd

    def startWith(self, word):
        node = self.root
        for c in word:
            if c not in node.kids.keys():
                return False
            node = node.kids[c]
        return True
```

[word-abbreviation](https://leetcode.com/problems/word-abbreviation/)
>groups words by their greediest abbreviation, for group with more than one element, build a trie, and for each word within the group, search from root until the count of subtree is one.  O(n) time and space.

[word-squares](https://leetcode.com/problems/word-squares/)
>DFS + use trie to find possible words with given prefix.

***


# Binary Index Tree 
Binary Index Tree use bit feature to store the sum up to index i. 
* 又名：Fenwick Tree 中文名：树状数组 简写：BIT
基于“前缀和”信息来实现——
Log(n) 修改任意位置值
Log(n) 查询任意区间和

```
getPrefixSum(16) = BIT[16]
getPrefixSum(15) = BIT[15] + BIT[14] + BIT[12] + BIT[8] 
getPrefixSum(14) = BIT[14] + BIT[12] + BIT[8] 
getPrefixSum(13) = BIT[13] + BIT[12] + BIT[8]
更改了A[1]，受到影响的是 BIT[1], BIT[2], BIT[4], BIT[8], BIT[16] ... 
更改了A[5]，受到影响的是 BIT[5], BIT[6], BIT[8], BIT[16] ... 
更改了A[9]，受到影响的是 BIT[9], BIT[10], BIT[12], BIT[16] 
```

** BIT[0]不存信息，BIT[1] 存的是nums[0]的信息， 所以无论是update还是prefixSum, BIT index都从i+1开始。
```
    def _getLowBit(self, i):
        return i & (-i)
    
    def update(self, i, val):
        j = i + 1
        diff = val - self.nums[i]
        self.nums[i] = val
        while j < len(self.bit):
            self.bit[j] += diff
            j += self._getLowBit(j)

    def getPrefix(i):
        res = 0
        k = i + 1
        while k >= 1:
            res += self.bit[k]
            k -= self._getLowBit(k)
        return res      
  
    def sumRange(self, i, j):
        return getPrefix(j) - getPrefix(i - 1)
```

[Range Sum Query - Mutable](https://leetcode.com/problems/range-sum-query-mutable/description/)

[Range Sum Query 2D - Mutable](https://leetcode.com/problems/range-sum-query-2d-mutable/description/)
This is 2D vairants.
> bit[i][j]记录第i行，构建的bit的第j index的指。 所以当计算从原点开始直至i，j所组成的长方形的和时， 分别将每行bit至index j的和相加。

[count-of-smaller-numbers-after-self](https://leetcode.com/problems/count-of-smaller-numbers-after-self/)
> self.bits[i] stores how many the count of items <= i, traverse from back, count the prefix sum of bit[:nums[i]], and then update val by 1.

***
# Segment Tree
* Segment Tree store the sum with range [i, j].
* 线段树（Segment Tree）特别万能, 基本不考，但是如果能掌握，可以一口气解决一大堆问题.
* 线段树是基于分治法实现的，可以作为很好的分治法的练习

