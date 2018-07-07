Union Find

Two Steps:<br/>
1. ** Find ** Initiate the leader vector with each node pointing to itself, update the leader later.
2. ** Union** When meeting an edge connecting two groups, update the leader of the smaller group to be the leader of the bigger group.

[Friend Circle](https://leetcode.com/problems/friend-circles/description/)This problem can be solved both through DFS and Union-Find. When use DFS, use a visited node to keep track of node visited; When use Union-Find, initiate the group number to be the number of nodes, reduce the group number by one when doing union.

```
for edge in edges:
    r and c are the two end node of the edge.
    int rl = findTopLeader(r, leader);
    int cl = findTopLeader(c, leader);
    if(rl != cl){
        leader[rl] = leader[cl];
        group--;
    }

int findTopLeader(int idx, vector<int> &leader){
   while(leader[idx] != idx)
        idx = leader[idx];
    return idx;
}
```