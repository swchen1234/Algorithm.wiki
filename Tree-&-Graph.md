# Tree

Tree is a special type of graphs, so the two usual techniques used to traverse a graph(DFS & BFS) are also applicable to trees.


## 1. Binary Search Tree

[Max Depth](https://leetcode.com/explore/interview/card/top-interview-questions-easy/94/trees/555/)

[Symmetric Tree](https://leetcode.com/explore/interview/card/top-interview-questions-easy/94/trees/627/)
Recursion over sym(left->left, right->right) && sym(left->right, right->left)

[Validate BST](https://leetcode.com/explore/interview/card/top-interview-questions-easy/94/trees/625/)
keep track of last visited node in order traverse; This can also be solved by InOrderTraverse and output a sorted array.

[Convert Sorted Array to BST](https://leetcode.com/problems/convert-sorted-array-to-binary-search-tree/description/)
Recursion by picking up the median element each time.

[Kth Smallest Element in a BST](https://leetcode.com/problems/kth-smallest-element-in-a-bst/description/)
In order traverse, each visit reduce the global count by one. If called often, add the count filed in the node.

[Inorder Successor in BST](https://leetcode.com/problems/inorder-successor-in-bst/description/)
This can be solved very succinctly by only updating the successor when searching left.

[Closest Binary Search Tree Value](https://leetcode.com/problems/closest-binary-search-tree-value/description/)
searched down the BST and compare the difference between target and node value for each node passed.

## 2. Binary Tree
[Lowest Common Ancestor of a Binary Tree](https://leetcode.com/problems/lowest-common-ancestor-of-a-binary-tree/description/)
If both left kid and right kid return itself, then return root; If one return, then return the one; stops when root equal either of the two given nodes or root is empty.

[Binary Tree Maximum Path Sum](https://leetcode.com/explore/interview/card/top-interview-questions-hard/118/trees-and-graphs/845/)
The maximal path is either from top to down path, or a path with highest node in the middle. During recursion, return the max path starting from the node, and update the maxValue = max(maxValue, path from the node, pathLeft + node->val + pathRight).

[Construct Binary Tree from Preorder and Inorder Traversal](https://leetcode.com/explore/interview/card/top-interview-questions-medium/108/trees-and-graphs/788/)
Solved it recursively by finding the root node in Inorder array, and break it to two halves.

[Flatten Binary Tree to Linked List](https://leetcode.com/problems/flatten-binary-tree-to-linked-list/description/)
not hard, but need to remember set the left tree to be NULL.

## 2. Queue Approach

[Binary Tree Level Order Traverse](https://leetcode.com/problems/binary-tree-level-order-traversal/description/)
Use a queue to keep track of the nodes each level.

## 3. Stack Approach

[Binary Tree In Order Traverse](https://leetcode.com/problems/binary-tree-inorder-traversal/description/)
The solution is very tricky, using a stack keep tracking of the nodes to be visited while doing in order traverse. Each time pop out a node, visit the root node and put the right node into the stack.

[Binary Search Tree Iterator](https://leetcode.com/problems/binary-search-tree-iterator/description/)
Use a stack to store the node to be returned next. This question is essentially the same as the previous one. 

[Binary Tree Zigzag Level Order Traversal](https://leetcode.com/problems/binary-tree-zigzag-level-order-
traversal/description/)
Each level pop out element from the old stack, push it to the new stack. Whether left or right kid first depends on the odd/even number of level.
```
public List<Integer> inorderTraversal(TreeNode root) {
    List<Integer> list = new ArrayList<>();
    if(root == null) return list;
    Stack<TreeNode> stack = new Stack<>();
    while(root != null || !stack.empty()){
        while(root != null){
            stack.push(root);
            root = root.left;
        }
        root = stack.pop();
        list.add(root.val);
        root = root.right;
        
    }
    return list;
}
```
* See (https://leetcode.com/problems/validate-binary-search-tree/discuss/32112/Learn-one-iterative-inorder-traversal-apply-it-to-multiple-tree-questions-(Java-Solution))

## 4. Use dummy node to hold the head of each level.

[Populating next right pointer in each level](https://leetcode.com/problems/populating-next-right-pointers-in-each-node/description/)

This can be solved very elegantly by iterating through each level, each time moving the parent in the top level, while connected the children at the next level until reach the each of the parent row, then the children's row become the parent row, and connect the next level grandchildren's row. Recursion approach also works.

[Populating Next Right Pointers in Each Node II](https://leetcode.com/problems/populating-next-right-pointers-in-each-node-ii/description/)
Very similar to the previous question. But I couldn't figure out a way to solve it recursively, since only BFS instead DFS is applicable here.

### corner cases handling
It is better to use treeNote *prev as the starting previous node, instead of INT_MIN, INT_MAX, otherwise, you will easily ends up writing long code fixing bugs.

[Validate BST](https://leetcode.com/explore/interview/card/top-interview-questions-easy/94/trees/625/)

## 5. Binary Index Tree & Segment Tree
Binary Index Tree use bit feature to store the sum up to index i. 
Segment Tree store the sum with range [i, j].

[Range Sum Query - Mutable](https://leetcode.com/problems/range-sum-query-mutable/description/)

[Range Sum Query 2D - Mutable](https://leetcode.com/problems/range-sum-query-2d-mutable/description/)
This is 2D vairants.

# Graph
## Shortest Path between two nodes

### bi-directional BFS

This is suitable for there is no edge length.
[Word Ladder](https://leetcode.com/explore/interview/card/top-interview-questions-hard/118/trees-and-graphs/842/)
Use Two Queues to store the frontier nodes of the two ends. In each iteration, only traverse the queue with less elements.

## Dijistra's Algo(also a greedy algo)

## Union Find

Two Steps:<br/>
1. ** Find ** Initiate the leader vector with each node pointing to itself, update the leader later.
2. ** Union** When meeting an edge connecting two groups, update the leader of the smaller group to be the leader of the other group.
The data structure can actually be further improved in a DSU structure through the following two optimization:(https://en.wikipedia.org/wiki/Disjoint-set_data_structure).

1) flatten the parent level during path find. ie. make the end point to the parent node directly.
2) when union two trees, make the parent of the other tree to be the higher parent among the tree. this is done by using a rank vector keep track of the height of the parent node.

[Friend Circle](https://leetcode.com/problems/friend-circles/description/)This problem can be solved both through DFS and Union-Find. When use DFS, use a visited node to keep track of node visited; When use Union-Find, initiate the group number to be the number of nodes, reduce the group number by one when doing union.

[Graph Valid Tree](https://leetcode.com/problems/graph-valid-tree/description/)
Solved using almost the same algo.

```

for edge in edges:
    r and c are the two end node of the edge.
    int xRoot = findTopLeader(r, leader);
    int yRoot = findTopLeader(c, leader);
    if xRoot == yRoot            
       return
 
   // x and y are not in same set, so we merge them
   if xRoot.rank < yRoot.rank
     xRoot, yRoot := yRoot, xRoot // swap xRoot and yRoot
 
   // merge yRoot into xRoot
   yRoot.parent := xRoot
   if xRoot.rank == yRoot.rank:
     xRoot.rank := xRoot.rank + 1


int findTopLeader(int x, vector<int> &leader){
   if leader[x] != x
     leader[x] := Find(leader[x])
   return leader[x]
}
```
## Topological Sort/DFS

[Course Schedule](https://leetcode.com/explore/interview/card/top-interview-questions-hard/118/trees-and-graphs/847/)
Keep on visited boolean list, and a current visited boolean list to keep track of nodes visited on the current search in DFS if visit a node already visited in the current path, then there is a cycle.

[Course Schedule II](https://leetcode.com/problems/course-schedule-ii/description/)
Similarly, use a visited boolean vector to keep track of nodes visited, and a current boolean vector to record the nodes on path. If meet the node on curr path during DFS, then a cycle is found. Otherwise, add node to the result when no adjacent visited hasn't not been visited;

This can also be solved via Kahn's algo, by only adding the nodes with no incoming nodes.

[Longest Increasing Path in a Matrix](https://leetcode.com/problems/longest-increasing-path-in-a-matrix/description/)
Go through each element find the shortest path starting from it and memorize it. 

[Alien Dictionary](https://leetcode.com/problems/alien-dictionary/description/)
Create node graph by comparing the character order of adjacent words, including node precede itself. Then simply apply topo sort on the created graph.

## Color Print Problems
[Number of Islands]
Traverse all nodes, when meet island, add cnt by one and paint all adjacent islands to zero. continue Traverse.

[Surrounded Regions](https://leetcode.com/explore/interview/card/top-interview-questions-hard/118/trees-and-graphs/843/)
Set all regions connected to the boarder to some temporary variables, then mark all remaining 0 to x, then turned the temporary ones back to 0.

## Solved By Hashing
[Clone Graph](https://leetcode.com/explore/interview/card/microsoft/31/trees-and-graphs/210/)
Solved the hash the mapping from original node to new node and dfs.
