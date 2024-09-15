# Data Structure: Tree

### 基本概念：
* 图和树的区别在于图中有环 => 图需要用hashmap 记录已经访问过的点
* Tree 的二要素：
  * n个点， n-1条边
  * 所有点连通
* BST
  * 左子树中的值 < 根结点的值 < 右子树中的值

### 九章 考察形态归类：
1. 第一类 - 二叉树上求值，求路径 Maximum / Minimum / Average / Sum / Paths
2. 第二类 - 二叉树结构变化
3. 第二类 - 二叉搜索树 Binary Search Tree
        从定义出发：
            • 左子树都比根节点小
            • 右子树都不小于根节点


Tree is a special type of graphs, so the two usual techniques used to traverse a graph(DFS & BFS) are also applicable to trees.
### BFS 的实现： queue
### DFS 的实现： 
#### Iteratively
    Iteratively 的实现只考几类题， 其中包括BinaryTree的InOrder/PreOrder Traverse.
* 必备算法：Interative 版本的tree traversal
Iteratively 的实现只考几类题， 其中包括BinaryTree的InOrder/PreOrder Traverse

* inOrderTraverse
```
def inOrderTraverse(root):
    stk, res = [], []
    curr = root;
    while(curr || not stk.empty()):
        while(curr):
            stk.push(curr) 
            curr = curr.left
        curr = stk.pop()
        res.append(curr.val) // 只处理从stack pop出来的元素
        curr = curr.right
    return res;
```

* Pre-order Traversal
```
def preOrderTraverse(root):
    stk, res = [], []
    if(not root):
        return res
    res.push(root);
    while(not stk.empty()){
        curr = stk.pop()
        res.append(curr)
        if(curr.right):
            stk.push(curr.right)
        if(curr.left):
            stk.push(curr.left)
    }
    return res
```

#### Recurisively 
    1. Traverse( top -> down)
    2. DivideConquer( bottom -> up)

### Tricks:
1. Use dummy node to hold the head of each level.
2. It is better to use treeNote *prev as the starting previous node, instead of INT_MIN, INT_MAX, otherwise, you will easily ends up writing long code fixing bugs.



## Problems
### 1. Binary Search Tree
#### 1.1 Solved By Iteration
[530. Minimum Absolute Difference in BST](https://leetcode.com/problems/minimum-absolute-difference-in-bst/)`can be solved by DFS, but easier to be solved iteratively`\
[230. Kth Smallest Element in a BST](https://leetcode.com/problems/kth-smallest-element-in-a-bst/)`can be solved by DFS, but easier to be solved iteratively`\
[98. Validate Binary Search Tree](https://leetcode.com/problems/validate-binary-search-tree/)`can be solved by DFS, but easier to be solved iteratively`\

#### 1.2 Solved by Divide & Conquer
[105. Construct Binary Tree from Preorder and Inorder Traversal](https://leetcode.com/problems/construct-binary-tree-from-preorder-and-inorder-traversal/)`由preorder第一个元素为root， idx = inorder.index(root), 将inorder 分为左右两部分`\
[106. Construct Binary Tree from Inorder and Postorder Traversal](https://leetcode.com/problems/construct-binary-tree-from-inorder-and-postorder-traversal/)`同上`\


#### 1.3 Solved By others
[116. Populating Next Right Pointers in Each Node](https://leetcode.com/problems/populating-next-right-pointers-in-each-node/)
> 逐层遍历，链接curr所在层的下一层，curr.left.next = curr.right, curr.right.next = curr.next.left, 因为是perfect tree, 所以每一层的head必为上一层head.left.
[117. Populating Next Right Pointers in Each Node II](https://leetcode.com/problems/populating-next-right-pointers-in-each-node-ii/)
> 因为不再是perfect tree，所以需要在每层第一个节点出现时设head,以及设置prev变量，每次出现node.left或node.right时，与prev相连


#### 1.4 Morris Traversal
For any kind of tree traversal, we always have the easiest of solutions which is based on recursion. Next, we have a custom stack based iterative version of the same solution. Finally, we want a tree traversal that doesn't use any kind of additional space at all. There is a well known tree traversal out there that doesn't use any additional space at all. It's known as Morris Traversal, space O(1), time O(n).

```
void inorderMorrisTraversal(TreeNode *root) {
 2     TreeNode *cur = root, *prev = NULL;
 3     while (cur != NULL)
 4     {
 5         if (cur->left == NULL)          // 1.
 6         {
 7             printf("%d ", cur->val);
 8             cur = cur->right;
 9         }
10         else
11         {
12             // find predecessor
13             prev = cur->left;
14             while (prev->right != NULL && prev->right != cur)
15                 prev = prev->right;
16 
17             if (prev->right == NULL)   // 2.a)
18             {
19                 prev->right = cur;
20                 cur = cur->left;
21             }
22             else                       // 2.b)
23             {
24                 prev->right = NULL;
25                 printf("%d ", cur->val);
26                 cur = cur->right;
27             }
28         }
29     }
30 }
```

[114. Flatten Binary Tree to Linked List](https://leetcode.com/problems/flatten-binary-tree-to-linked-list/)`利用morris traversal,不断的将现在节点的左孩子 设为现在节点的右孩子， 现在节点原来的右孩子连接到原来左子树的最右。`\



[Max Depth](https://leetcode.com/explore/interview/card/top-interview-questions-easy/94/trees/555/)

[Symmetric Tree](https://leetcode.com/explore/interview/card/top-interview-questions-easy/94/trees/627/)
Recursion over sym(left->left, right->right) && sym(left->right, right->left)

[Validate BST](https://leetcode.com/explore/interview/card/top-interview-questions-easy/94/trees/625/)
keep track of last visited node in order traverse; This can also be solved by InOrderTraverse and output a sorted array.

[Convert Sorted Array to BST](https://leetcode.com/problems/convert-sorted-array-to-binary-search-tree/description/)
Recursion by picking up the median element each time.

[Kth Smallest Element in a BST](https://leetcode.com/problems/kth-smallest-element-in-a-bst/description/)
In order traverse, each visit reduce the global count by one. If called often, add the count filed in the node.(from JiuZhang, 在 TreeNode 中增加一个 counter，代表整个树的节点个数, 也可以用一个 HashMap<TreeNode, Integer> 来存储某个节点为代表的子树的节点个数在增删查改的过程中记录不断更新受影响节点的 counter, 在 kthSmallest 的实现中用类似 Quick Select 的算法去找到 kth smallest element, 时间复杂度为 O(h)，h 为树的高度。

[Inorder Successor in BST](https://leetcode.com/problems/inorder-successor-in-bst/description/)
> [Freq Question]. This can be solved very succinctly by only updating the successor when searching left. 九章算法提供了一个分治的做法，十分简洁：用recursion: 分为三种情况：
* root <= p: 在右子树找， 要是找不到，就返回none, 上一层recursion 会处理
* root > p : 现在左子树找，要是找到，就是了；要是找不到， 也不可能在上一层，就返回 root

[split-bst](https://leetcode.com/problems/split-bst/)
> Recursion and iteration both works.

[range-sum-of-bst](https://leetcode.com/problems/range-sum-of-bst/)
> Recursion and iteration both works.

[Closest Binary Search Tree Value](https://leetcode.com/problems/closest-binary-search-tree-value/description/)
searched down the BST and compare the difference between target and node value for each node passed.

[closest-binary-search-tree-value-ii](https://leetcode.com/problems/closest-binary-search-tree-value-ii/)
>在查找target过程中，维持个predecessor/successor stack. for _ in k: pop出两者中离目标值更近对点，将其左孩子在pop至successor(对于predecessor反之）。



### 2. Binary Tree
### 0) Recursion Approach
[Lowest Common Ancestor of a Binary Tree](https://leetcode.com/problems/lowest-common-ancestor-of-a-binary-tree/description/)
If both left kid and right kid return itself, then return root; If one return, then return the one; stops when root equal either of the two given nodes or root is empty.

[Binary Tree Maximum Path Sum](https://leetcode.com/explore/interview/card/top-interview-questions-hard/118/trees-and-graphs/845/)
The maximal path is either from top to down path, or a path with highest node in the middle. During recursion, return the max path starting from the node, and update the maxValue = max(maxValue, path from the node, pathLeft + node->val + pathRight).

[Construct Binary Tree from Preorder and Inorder Traversal](https://leetcode.com/explore/interview/card/top-interview-questions-medium/108/trees-and-graphs/788/)
Solved it recursively by finding the root node in Inorder array, and break it to two halves.

[Flatten Binary Tree to Linked List](https://leetcode.com/problems/flatten-binary-tree-to-linked-list/description/)
not hard, but need to remember set the left tree to be NULL.

[count-complete-tree-nodes/](https://leetcode.com/problems/count-complete-tree-nodes/) Simply recursion.

[boundary-of-binary-tree](https://leetcode.com/problems/boundary-of-binary-tree/)

[count-univalue-subtrees](https://leetcode.com/problems/count-univalue-subtrees/)
> Simply Recursion

[construct-binary-tree-from-preorder-and-postorder-traversal](https://leetcode.com/problems/construct-binary-tree-from-preorder-and-postorder-traversal/)
> the tree constructed is not unique.

[all-nodes-distance-k-in-binary-tree](https://leetcode.com/problems/all-nodes-distance-k-in-binary-tree/)
>Do again!! find level of target for each node, if smaller than K, add N-K level of the nodes in the other branch. 

[find-duplicate-subtrees]https://leetcode.com/problems/find-duplicate-subtrees/)
> Serialize the tree when traversing, compare the node serialization with the hashed value.

[binary-tree-upside-down](https://leetcode.com/problems/binary-tree-upside-down/)
> Both iteratively or recursively.

[distribute-coins-in-binary-tree](https://leetcode.com/problems/distribute-coins-in-binary-tree/)
> recursion, count the absolute excess coin count for each node.

[Find Leaves of Binary Tree](https://leetcode.com/problems/find-leaves-of-binary-tree/)
>similiar to the algo of find height recursively, only by replacing the setting distanceToLeaf from bottom up.

### 1). Queue Approach

[Binary Tree Level Order Traverse](https://leetcode.com/problems/binary-tree-level-order-traversal/description/)
Use a queue to keep track of the nodes each level.

[Populating next right pointer in each level](https://leetcode.com/problems/populating-next-right-pointers-in-each-node/description/)

This can be solved very elegantly by iterating through each level, each time moving the parent in the top level, while connected the children at the next level until reach the each of the parent row, then the children's row become the parent row, and connect the next level grandchildren's row. Recursion approach also works.

[Populating Next Right Pointers in Each Node II](https://leetcode.com/problems/populating-next-right-pointers-in-each-node-ii/description/)
Very similar to the previous question. But I couldn't figure out a way to solve it recursively, since only BFS instead DFS is applicable here.

[closest-leaf-in-a-binary-tree](https://leetcode.com/problems/closest-leaf-in-a-binary-tree/)
>Convert it to a undirected graph, and find nearest node with degree <= 1 from the starting point. (I solved the problem with the approach similar to [all-nodes-distance-k-in-binary-tree](https://leetcode.com/problems/all-nodes-distance-k-in-binary-tree/), by visiting every node and track the level of the target and level of the leaf, but it is error prone. The official solution is much easier.)

[largest-bst-subtree](https://leetcode.com/problems/largest-bst-subtree/
>decide api of recursion return the size, min, max of each subtree.

### 2). Stack Approach(Iterative Approach)

[Binary Tree In Order Traverse](https://leetcode.com/problems/binary-tree-inorder-traversal/description/)
The solution is very tricky, using a stack keep tracking of the nodes to be visited while doing in order traverse. Each time pop out a node, visit the root node and put the right node into the stack.

[Binary Search Tree Iterator](https://leetcode.com/problems/binary-search-tree-iterator/description/)
Use a stack to store the node to be returned next. This question is essentially the same as the previous one. 

[Binary Tree Zigzag Level Order Traversal](https://leetcode.com/problems/binary-tree-zigzag-level-order-
traversal/description/)
Each level pop out element from the old stack, push it to the new stack. Whether left or right kid first depends on the odd/even number of level.

[Path Sum](https://leetcode.com/problems/path-sum/description/)
[Path Sum II](https://leetcode.com/problems/path-sum-ii/description/)
(remember to check the leaf through if(!root->left && !root->right && sum == root->val) at the beginning of the recursion function.)

[Sum Root to Leaf Number](https://leetcode.com/problems/sum-root-to-leaf-numbers/description/)
(same approach)

[House Robber III](https://leetcode.com/problems/house-robber-iii/description/)
(the simple DFS problem can be improved with DP map<treenode*, int>, or can be further reduced with two value for each tree node.)<br/>
[Binary Tree Max Path Sum](https://leetcode.com/explore/interview/card/top-interview-questions-hard/118/trees-and-graphs/845/)
(This is a naive implementation of DFS on Tree. Only need to keep track of the maximal value seen so far. Two cases need to take care: 1. path make a turn at the root. 2. path start with the root.)</br>

[Flatten Binary Tree to Linked List](https://leetcode.com/problems/flatten-binary-tree-to-linked-list/description/)
(This question really gives me a big headache when trying to correctly and concisely handle the null ptr in the recursion)

[maximum-width-of-binary-tree](https://leetcode.com/problems/maximum-width-of-binary-tree/)
>用 left child of A[i] = A[i] * 2, right child of A[i] = A[i] * 2 + 1, 来进行每个node的编号， 这样就不会出现collision. 图形上相当于一个下三角型。

            

