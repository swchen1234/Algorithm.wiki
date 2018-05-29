Tree is a special type of graphs, so the two usual techniques used to traverse a graph(DFS & BFS) are also applicable to trees.


1. Recursion 
[Max Depth](https://leetcode.com/explore/interview/card/top-interview-questions-easy/94/trees/555/)

[Symmetric Tree](https://leetcode.com/explore/interview/card/top-interview-questions-easy/94/trees/627/)

[Validate BST](https://leetcode.com/explore/interview/card/top-interview-questions-easy/94/trees/625/)

[Convert Sorted Array to BST](https://leetcode.com/problems/convert-sorted-array-to-binary-search-tree/description/)

2. Queue Approach

[Binary Tree Level Order Traverse](https://leetcode.com/problems/binary-tree-level-order-traversal/description/)

3. Stack Approach

[Binary Tree In Order Traverse](https://leetcode.com/problems/binary-tree-inorder-traversal/description/)

The solution is very tricky, using a stack keep tracking of the nodes to be visited while doing in order traverse. Each time pop out a node, visit the root node and put the right node into the stack.

4. Use dummy node to hold the head of each level.

[Populating next right pointer in each level](https://leetcode.com/problems/populating-next-right-pointers-in-each-node/description/)

This can be solved very elegantly by iterating through each level, each time moving the parent in the top level, while connected the children at the next level until reach the each of the parent row, then the children's row become the parent row, and connect the next level grandchildren's row.

### corner cases handling
It is better to use treeNote *prev as the starting previous node, instead of INT_MIN, INT_MAX, otherwise, you will easily ends up writing long code fixing bugs.

[Validate BST](https://leetcode.com/explore/interview/card/top-interview-questions-easy/94/trees/625/)