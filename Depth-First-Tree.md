
### 1. Although can be viewed as the stack implementation, it is much easier to realize through recursion. Remember to handle the duplicate visiting issue.

[Max Area of Island](https://leetcode.com/problems/max-area-of-island/description/)
(handle the duplicates through changing the original value to be zero.)

### 2. Tree problem.

[Path Sum](https://leetcode.com/problems/path-sum/description/)
[Path Sum II](https://leetcode.com/problems/path-sum-ii/description/)
(remember to check the leaf through if(!root->left && !root->right && sum == root->val) at the beginning of the recursion function.)

[Sum Root to Leaf Number](https://leetcode.com/problems/sum-root-to-leaf-numbers/description/)
(same approach)

### 3. change the organization of the tree

[Flatten Binary Tree to Linked List](https://leetcode.com/problems/flatten-binary-tree-to-linked-list/description/)
(This question really gives me a big headache when trying to correctly and concisely handle the null ptr in the recursion)

### 4. Clone Tree
[Clone Graph](https://leetcode.com/problems/clone-graph/description/)
(use a hash table to storing the old node corresponding to the new node)