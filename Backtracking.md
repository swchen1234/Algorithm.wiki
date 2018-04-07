# **Backtracking**

[backtracking](https://en.wikipedia.org/wiki/Backtracking) is a general algorithm for finding all (or some) solutions to some computational problems, notably constraint satisfaction problems, that incrementally builds candidates to the solutions, and abandons a candidate ("backtracks") as soon as it determines that the candidate cannot possibly be completed to a valid solution.

Classic backtracking problem includes [Eight Queen Puzzle](https://en.wikipedia.org/wiki/Eight_queens_puzzle) problem, where try to place eight queens on a chess board and no more than two queens share the same row, column and diagonal.

The best thing about backtracking is that there is a template to solve most of the questions, see below:
```C++
int foo(int n){
    vector<int> res;
    int cnt = 0;
    helper(n, cnt, res);
    return cnt;
}
void helper(int n, int cnt, vector<int> &res)
{
    if(n == 0){
        res.push_back(cnt);
        return;
    }
for(int j = 0; j < n; j++)
{
    ......
    helper(n - 1, j, res);
    ......
}
```

Several typical questions are encourtered:
1. find all sequences that match the certain criteria, for this kind of question, 

* modify the target value in each recursion, instead of keep both fixed target and temp target in the function signature.
* before the recursion, change the temp cache, but remember to change the temp cache back after the recursion. 

typical question:
leetcode #39 [combination sum](https://leetcode.com/problems/combination-sum/description/)

