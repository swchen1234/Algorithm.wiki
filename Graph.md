# Graph

Most Graph problems are solved by DFS or BFS, while the remainings use other techniques.

1. ## Shortest Path between two nodes

### bi-directional BFS

This is suitable for there is no edge length.
[Word Ladder](https://leetcode.com/explore/interview/card/top-interview-questions-hard/118/trees-and-graphs/842/)
Use Two Queues to store the frontier nodes of the two ends. In each iteration, only traverse the queue with less elements.

2. ## Dijistra's Algo(also a greedy algo)

3. ## Topological Sort
** Kahn algo(recommended)
** DFS

[Course Schedule](https://leetcode.com/explore/interview/card/top-interview-questions-hard/118/trees-and-graphs/847/)
Keep on visited boolean list, and a current visited boolean list to keep track of nodes visited on the current search in DFS if visit a node already visited in the current path, then there is a cycle.

[Course Schedule II](https://leetcode.com/problems/course-schedule-ii/description/)
Similarly, use a visited boolean vector to keep track of nodes visited, and a current boolean vector to record the nodes on path. If meet the node on curr path during DFS, then a cycle is found. Otherwise, add node to the result when no adjacent visited hasn't not been visited;

This can also be solved via Kahn's algo, by only adding the nodes with no incoming nodes.

[Longest Increasing Path in a Matrix](https://leetcode.com/problems/longest-increasing-path-in-a-matrix/description/)
Go through each element find the shortest path starting from it and memorize it. 

[Alien Dictionary](https://leetcode.com/problems/alien-dictionary/description/)
Create node graph by comparing the character order of adjacent words, including node precede itself. Then simply apply topo sort on the created graph.

4. ## Color Print Problems
[Number of Islands]
Traverse all nodes, when meet island, add cnt by one and paint all adjacent islands to zero. continue Traverse.

[Surrounded Regions](https://leetcode.com/explore/interview/card/top-interview-questions-hard/118/trees-and-graphs/843/)
Set all regions connected to the boarder to some temporary variables, then mark all remaining 0 to x, then turned the temporary ones back to 0.

5. ## Solved By Hashing
[Clone Graph](https://leetcode.com/explore/interview/card/microsoft/31/trees-and-graphs/210/)
Solved the hash the mapping from original node to new node and dfs.
