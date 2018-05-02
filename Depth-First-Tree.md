
### 1. Although can be viewed as the stack implementation, it is much easier to realize through recursion. Remember to handle the duplicate visiting issue.

[Max Area of Island](https://leetcode.com/problems/max-area-of-island/description/)
(handle the duplicates through changing the original value to be zero.)

### 2. Tree problem.

[Path Sum](https://leetcode.com/problems/path-sum/description/)
[Path Sum II](https://leetcode.com/problems/path-sum-ii/description/)
(remember to check the leaf through if(!root->left && !root->right && sum == root->val) at the beginning of the recursion function.)