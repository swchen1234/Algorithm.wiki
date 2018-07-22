# Implementation Design

This requires us to think about the optimal data structure behind a database, which mostly used to implement get and put.

[LRU Cache](https://leetcode.com/problems/lru-cache/description/)
This is implemented through a map<key, iterator of list> to store the map between key and its position in the list, and a list<pair<value, key> > to store the actual value. To realize only keeping most recent elements, the list is actually a double linked list and always push from front and pop from back if bigger than the capacity.

[Trie](https://leetcode.com/problems/implement-trie-prefix-tree/description/)
It is the classics of classics. Create a seperate TrieNode stuct,, containing TrieNode*[26] and a boolean variable indicating whether the end of a word or not. Done.