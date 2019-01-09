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


# Trie

适用情况：
* 适用于查找前缀
* 一个一个字母查找
* 节省空间

* Trie 和 hash的时间复杂度都为O(n), 但空间复杂度上trie要明显优于hash.

from collections import defaultdict
class TrieNode(object):
    def __init__(self, char, wordIdx):
        self.char = char
        self.wordIdx = wordIdx
        self.kids = defaultdict(TrieNode)
        
class WordFilter(object):
    def __init__(self, words):
        """
        :type words: List[str]
        """
        self.root = TrieNode('', -1) # -1 means not word end
        for i in xrange(len(words)):
            word = words[i]
            for k in xrange(len(word)):
                sufpre = word[k:] + ':' + word
                #print 'insert ', sufpre
                self.insert(sufpre, i)
            self.insert(':' + word, i)

    def insert(self, word, wordIdx):
        node = self.root
        for c in word:
            if c not in node.kids.keys():
                node.kids[c] = TrieNode(c, -1)
            node = node.kids[c]
            node.wordIdx = wordIdx
                
    def f(self, prefix, suffix):
        """
        :type prefix: str
        :type suffix: str
        :rtype: int
        """
        node = self.root
        search = suffix + ':' + prefix
        for c in search:
            if c not in node.kids.keys():
                return -1
            node = node.kids[c]
        return node.wordIdx

# Your WordFilter object will be instantiated and called as such:
# obj = WordFilter(words)
# param_1 = obj.f(prefix,suffix)