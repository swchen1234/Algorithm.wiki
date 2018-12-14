# **Backtracking**

[backtracking](https://en.wikipedia.org/wiki/Backtracking) is a general algorithm for finding all (or some) solutions to some computational problems, notably constraint satisfaction problems, that incrementally builds candidates to the solutions, and abandons a candidate ("backtracks") as soon as it determines that the candidate cannot possibly be completed to a valid solution.

Classic backtracking problem includes [Eight Queen Puzzle](https://en.wikipedia.org/wiki/Eight_queens_puzzle) problem, where try to place eight queens on a chess board and no more than two queens share the same row, column and diagonal.

The best thing about backtracking is that there is a template to solve most of the questions:


***

Several typical questions are encourtered:
## 1. find all sequences that match the certain criteria. The certain criteria can be:

### * sum value( [combination sum](https://leetcode.com/problems/combination-sum/description/))

### * the total length of subsequence([Combinations](https://leetcode.com/problems/combinations/description/))

### * match certain sequence
```C++
int foo(target){
    vector<int> temp;
    vector<vector<int> > res;
    helper(candidates, 0, target, temp, res);
    return res;
}
void helper(const vector<int> &candidates, int startIdx, int target
           vector<int> &temp, vector<vector<int> > &res)
{
    if(target == 0){
      res.push_back(temp);
      return;
    }
    res.push_back(temp);
    for(int i = 0; i < candidates.size(); i++)
    {
        ......
        temp.push_back(candidates[i]);
        helper(candidates, i+ 1, target - candidates[i], temp, res);
        temp.pop_back();
    }
}
```
_The key thing to remember is:_

* modify the target value in each recursion, instead of keep both fixed target and temp target in the function signature.
* before the recursion, change the temp cache, but remember to change the temp cache back after the recursion. 
* in a sorted candidates situation, if current candidate already exceed the target, stop the for loop immediately, since all later candidates also exceed the target.This will save a lot of time computation.

typical question:
leetcode #39 [combination sum](https://leetcode.com/problems/combination-sum/description/)
leetcode #46 [Permutation](https://leetcode.com/problems/permutations/description/)

This can be elegantly solved by swapping the current index element and later element, which definitely beat the way of insert and erase element from the previous construction.

leetcode #77 [Combinations](https://leetcode.com/problems/combinations/description/)
leetcode $46 [Permutation](https://leetcode.com/problems/permutations/description/)
Each iteration insert indexed element to all possible positions of temp, until index reaches the end.


leetcode #78 [Letter Combinations of a Phone Number](https://leetcode.com/problems/letter-combinations-of-a-phone-number/description/)

leetcode# 131 [Palindrome Partition](https://leetcode.com/problems/palindrome-partitioning/description/)

leetcode# 79  [word search](https://leetcode.com/problems/word-search/description/)<br/>
leetcode# 93 [Restore IP Address](https://leetcode.com/problems/restore-ip-addresses/description/)<br/>
leetcode# 51 [N Queens](https://leetcode.com/problems/n-queens/description/)<br/>
leetcode# 37 [Sudoku Solver](https://leetcode.com/problems/sudoku-solver/description/) (Here, the idx are two dimensional, and the element to try in the for loop is the number to be put at the position).<br/>
leetcode# 282 [Expression Add Operator] (https://leetcode.com/problems/expression-add-operators/description/)<br/>


leetcode 301 [Remove Invalid Parenthesis](https://leetcode.com/problems/remove-invalid-parentheses/description/) This problem seems no harder at all at first glance. But the key point is to find the minimal removal results. To do this, simply compare with the current minimal removal steps at eh end of backtracking and update is not enough. As it can potentially store all the possible results. A smart way to handle this is simply find result which only removes the extra parenthesis. For example, if we have two more ')' in the original expression, then when we not include one ')' in the path, then we are essentially reduce the extra right parenthsis by one. Oh the other hand, if we not include the non-extra parenthesis, than it is definitely not the optimal solution, and we can stop the search on the path immediately; Another issue we need to handle is the duplicates in the path, for the solution i submit, it is simply handled by a set. It is something to be further improved. It seems to me, not sure if it right, the reason why leftRem and rightRem are both kept, instead of one single number is to for early eliminiating. when two rem variables can stop immiediately when leftRem or rightRem goes negative, however, if just use one number, then the negative value simply means extra right and vise versa.<br/>

***

## 2. find all possible sequence, which means any search along the path is a valid result and need to be added to the final result. Typical question is find all subset. Here there is no target, so each search along the path is added to the result.

```C++
int foo(){
    vector<int> temp;
    vector<vector<int> > res;
    helper(candidates, 0, temp, res);
    return res;
}
void helper(const vector<int> &candidates, int startIdx, 
           vector<int> &temp, vector<vector<int> > &res)
{
    res.push_back(temp);
    for(int j = 0; j < n; j++)
    {
        ......
        temp.push_back(candidates[i]);
        helper(n - 1, j, res);
        temp.pop_back();
    }
}
```

typical question:
leetcode #78 [subset](https://leetcode.com/problems/subsets/description/)

***

## 3. Special case: candidates contain duplicate value. 
In this situation, only need to sort the candidates first and no need to recurse the duplicates except the first appearance. This is because the function skip the first appearance and contain the second (foo(candidates, firstAppearIdx + 1, temp, res), where temp doesn't contain the fist appearance) will be included in the function contains the first appearance and skip the second element(foo(candidates, firstAppearIdx + 1, temp, res), where temp contains the first appearance). If in the second level, the second element is not added to the temp, then it will be the same as the first case. 

typical Question:

leetcode #40 [Combination Sum II](https://leetcode.com/problems/combination-sum-ii/description/)
leetcode #47 [Permutations II](https://leetcode.com/problems/permutations-ii/description/)

[Subsets II](https://leetcode.com/problems/subsets-ii/)

## 4. Count the number of possible solutions.
Except the function api is changed to the following, everything else is the same.
```C++
    int helper(int n, int idx, vector<int> &temp)
    {
        if(i == n)
            return 1;
        int sum = 0;
        for(int i = idx; i < n; i++){
            if(...){
              // change temp
              sum += helper(n, idx+1, temp)
             // change temp back
            }
         }
         return sum;
    }
```
leetcode 52 [N-Queens II](https://leetcode.com/problems/n-queens-ii/description/)

## 5. Two dimension grid path search problem, which need to make sure the node is not visited twice. This can always be solved by mark the node temporary before the recursion and mark it back to the original value afterwards.

leetcode 19 [word search] (https://leetcode.com/problems/word-search/description/)
This looks very much like the color print problem solved by DFS. To me, it is almost brute force by matching the head and compare one by one.

leetcode # 212[word search II](https://leetcode.com/problems/word-search-ii/description/)This problem is solved by backtracking on trie. All the words are used to build a trie, while during the backtracking, each starting board value is compared with the trie, and backtracking if match; To avoid return duplicated words, once a word is find, remove the endOfWord label for this word in the trie.<br/>