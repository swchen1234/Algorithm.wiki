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
