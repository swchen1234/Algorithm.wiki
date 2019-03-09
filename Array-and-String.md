Technique to solve varys, often involved other data structure or algorithm, such as hash table, dynamic programming. Common techniques include following,

*** Tips from EPI ***
* Array problem often have simple solution using O(n) space, but there are subtler solution that use the array itself to reduce space complexity to O(1).
* Filling an array is slow => write value from the back.
* Integer represented in array => process from the back.
* It is very easy to make off-by-1, past-by-one mistake.
* Some time just allocate array of size n + 1 to simplify the indexing.

```
//Allocating and Instantiation an array and vector:
vector<int> A = {1, 2, 3}
array<int, 3> A = {1, 2, 3}

//Allocating and Instantiation an 2D array and vector:
vector<vector<int>> A = {{1,2},{3,4}, {5,6}}
array<array<int, 2>, 3> A = {{1,2},{3,4}, {5,6}}
```
******


## 1. hashing

[subarray-sum-equals-k](https://leetcode.com/problems/subarray-sum-equals-k/) 
`Note that since elements can be negative, two pointers does not work here.`

[Longest Consecutive Sequence](https://leetcode.com/problems/longest-consecutive-sequence/description/)
`Use a hash set to store all values, and only check from the beginning of the consecutive sequence(the previous value is not in the set). For each such value, we search the set consecutive until we cannot find consecutive, then this is the length of subsequence starting at this value.`

[number-of-matching-subsequences}(https://leetcode.com/problems/number-of-matching-subsequences/)

[Contains Duplicate](https://leetcode.com/problems/contains-duplicate/solution/)
[Intersection of Two Arrays II](https://leetcode.com/problems/intersection-of-two-arrays-ii/description/) 
Create elements in the first array to a hash, and decrease it when iterating the second array. This can also be solved using two pointers on the two sorted arrays.


[Two Sum](https://leetcode.com/problems/two-sum/description/)
This can be done straightforwardly in one pass.

[4Sum II)(https://leetcode.com/problems/4sum-ii/description/)
This is an extension of Two Sum. This time the hash table store the sum of A and B, instead of the one element.


[Valid Sodoku](https://leetcode.com/problems/valid-sudoku/description/)
Create three hashtable for row, col, and block. Iterate each node on the board, populate three hashtable, return false when it is already filled.

[Group Anagram](https://leetcode.com/problems/group-anagrams/description/)
This is straight forward in hash map, where the key can be the sorted anagram, or the count of each charactor, and the value is a list of all matching anagrams.

[Longest Consecutive Sequence](https://leetcode.com/problems/longest-consecutive-sequence/description/)
Use a hash set to store all values, and only check from the beginning of the consecutive sequence(the previous value is not in the set). For each such value, we search the set consecutive until we cannot find consecutive, then this is the length of subsequence starting at this value.

## 2. PreSum
[flip-string-to-monotone-increasing](https://leetcode.com/problems/flip-string-to-monotone-increasing/)
*Maximal subarray sum => Kadane's algo
```
sum = 0
for a in A:
    sum = a + max(sum, 0)
    ans = max(ans, sum)
```
[maximum-sum-circular-subarray/solution](https://leetcode.com/problems/maximum-sum-circular-subarray/solution/)

## 3. Simulation
[pour-water](https://leetcode.com/problems/pour-water/)`Hard to think of a way, and only by coding the scenario` 


## 1. Two pointers
[Remove Duplicate in Sorted Array](https://leetcode.com/problems/remove-duplicates-from-sorted-array/description/)
Simple two pointers, one read pointer & one write pointer is enough. No need for a prev element pointer.

[Move Zeros](https://leetcode.com/problems/move-zeroes/description/)There is a faster version of two pointers solution, that optimizing the case when there are a lot of zeros in the end already. We simply swap the write pointer and read pointer when the read pointer pointing to a non-zero element.


[3 sum](https://leetcode.com/problems/3sum/description/)
This is solved through the same way as two sum on sorted array using two pointer pointing to the range start and range end. To handle the extra element, we can fix the starting element first, and search qualified remaining two elements int he right part of the start elements.

[Container With Most Water](https://leetcode.com/problems/container-with-most-water/description/)
This also belongs to Skyline problems. One of the classics in Two Pointers, notice the height of the water is decided by the smaller of two walls, so in order to increase it, we need to replace the smaller wall by its next wall. 

## 4. Smart One Pass

[Best Time to Buy and Sell Stock II](https://leetcode.com/explore/interview/card/top-interview-questions-easy/92/array/564/) Just add the increments.

[Increasing Triplet Subsequence](https://leetcode.com/explore/interview/card/top-interview-questions-medium/103/array-and-strings/781/) Maintain two varialbe which always maintain the lowest and second lowest element seen so far. if an element is smaller than the lowest, just update it without change the second lowest element. Because when we decide if there is a qualified answer or not, we only compare it with the second lowest. The lowest is updated only to update the second lowest.

* This question can be solved extremely elegantly in O(n), by keep tracking of the minimum and second minimum element seen so far. It is nature to update the second largest element when going through the array, for updating the first element, it is not so obvious. The reason is that when the new element is smaller than the original first element, it won't change the second element if we update the first element(whether or not there is an increasing sequence will only be compared with the second element), and by doing so we can have a lower first element, so that a lower second element in the future.

Another thing to keep in mind is every time we compare <= instead of <, because we don't we want to have an element exact same as the first one to update the second element, and similar for the exact same second element.

[Basic Calculator II](https://leetcode.com/problems/basic-calculator-ii/description/)
This can be solved with a stack containing all elements to be added, when encounter a * or /, pop out the top, perform operation and push back to the stack. Can be further optimized by removing the stack.

[Sliding Window Maximum](https://leetcode.com/problems/sliding-window-maximum/description/)
This is solved super smart through deque, which only contains the potential maximal index in the deque. The front will pop out those passed by the moving window, while the back will pop out those smaller than the new element, since they will never become the max after seeing the new element. It can also be solved through multiset in C++ and heap.

[Longest Substring with At Most K Distinct Characters](https://leetcode.com/problems/longest-substring-with-at-most-k-distinct-characters/description/)
Again, using two pointers to represent sliding window. No need to use a set and a count vector to represent the unique elements. A count vector is enough. 

[find-all-duplicates-in-an-array](https://leetcode.com/problems/find-all-duplicates-in-an-array/) `Setting the number index by the element to be negative, when meet negative num, we know it has been set already. `


## 4. Rotation Problems

[Rotate Array](https://leetcode.com/explore/interview/card/top-interview-questions-easy/92/array/646/)
Four Approaches: 1) Burte Force, rotation k times. 2) Use Extra Array 3) Cyclic Rotation where each element is placed at right position exactly once. 4) Three times reverse.

[Rotate Image](https://leetcode.com/problems/rotate-image/description/)
First rotate up to down, then rotate along diagonal.

## 5. Subsequence Problem

For most substring problem, we are given a string and need to find a sub string of it which satisfy some restrictions. A general way is to use a hash map assisted with two pointers. The key idea is moving fast pointer to find a qualified substring, and move slow pointer to shrink the size. O(N)The template is given below

A very good summary can be found here: (https://leetcode.com/problems/minimum-window-substring/discuss/26808/Here-is-a-10-line-template-that-can-solve-most-'substring'-problems)
```
int findSubstring(string s){
        vector<int> map(128,0);
        int counter; // check whether the substring is valid
        int begin=0, end=0; //two pointers, one point to tail and one  head
        int d; //the length of substring

        for() { /* initialize the hash map here */ }

        while(end<s.size()){

            if(map[s[end++]]-- ?){  /* modify counter here */ }

            while(/* counter condition */){ 
                 
                 /* update d here if finding minimum*/

                //increase begin to make it invalid/valid again
                
                if(map[s[begin++]]++ ?){ /*modify counter here*/ }
            }  

            /* update d here if finding maximum*/
        }
        return d;
  }
```

[Longest Substring Without Repeating Characters](https://leetcode.com/problems/longest-substring-without-repeating-characters/description/) This is also solved through hash set to keep tracking of the characters and its index between starting pointer i and ending pointer j. Any time, if the a[j] is already contained in the hash set with index jj(i < jj < j), then we set the starting pointer from i to jj + 1, and compare the length (j - jj ) with maxRes. Meanwhile, we need to reset the index of a[j] in the hash set from jj to j. O(n)

[Longest Substring with At Least K repeating character](https://leetcode.com/problems/longest-substring-with-at-least-k-repeating-characters/)
I spent a while on this question. At first, I thought I just need to loop it first to find the invalid character, and then use two pointers + hash. But it cannot solve the case of 'aacbbbacb', k = 3, where 'a' is treated like a valid char, but in fact, it is not in substring 'bbacb'. Therefore, we need to count the appearance appearance of each substring split by the invalid char. We do it recursively by continuing splitting the string by the invalid char. Running Time is O(nlgn)?

Leetcode #76 [Minimum window substring](https://leetcode.com/problems/minimum-window-substring/description/)

## 6. Solved by Bit-manipulation

[Single Number](https://leetcode.com/explore/interview/card/top-interview-questions-easy/92/array/549/)
This can be solved through bit-manipulation in O(N) time and O(1) space by XOR.

## 7. Solved by setting flag in place and then change back

[Set Matrix Zero ](https://leetcode.com/problems/set-matrix-zeroes/description/)
This can solved by setting the first row M[0][j] and first col M[i][0] to zero if M[i][j] == 0, and then change the whole row/col int he second iteration. To distinguish M[0][0] == 0 is caused by first row or first col, we use an extra boolean to indicate if there any zero in the first row.

[Game of Life](https://leetcode.com/problems/game-of-life/description/)
Notice there are four starting and ending status combination, to avoid confusing the new status with old status. We encode the changing status to other number and change it back after we visit all nodes.

## 8. Solved by putting element at its right position
[First Missing Element](https://leetcode.com/problems/first-missing-positive/description/)
We iterate each element, if its not at right position, we put it, and put the newly swapped element at its right position, until we encounter an element already at its right position. Then we iterate the next element. No element will be moved twice, since if it is already at right position in previous cycle swap, then we just skip it.

[Rotate Array](https://leetcode.com/explore/interview/card/top-interview-questions-easy/92/array/646/)
Same idea also applied to rotate Array using cyclic rotation approach. Other elegant solution is done through two pointers in this chapter.

[Next Greater Element III](https://leetcode.com/problems/next-greater-element-iii/description/)
This is said to be equivalent to next_permutation(a STL function). I originally use a multiset to maintain the sorted order when visiting from the back. But no extra data structure is needed actually. The reason is that, the point is to find the first descreasing element from back to end, so all the visited elemnents are in increasing order. Once we find the first descreasing element, we swap it with the fist element bigger than it in the elements later than it. and the remaining is garuanteed to be in decreasing order, we just need to reverse it. Done!

## 9. Others
[Plus One](https://leetcode.com/problems/plus-one/description/)
This is really straightforward.

[Longest Palindromic Substring](https://leetcode.com/problems/longest-palindromic-substring/description/)
This can be solved 1) DP 2).find longest palindrom around each center(i = 1,... n).

[Palindrome Pairs](https://leetcode.com/problems/palindrome-pairs/description/)
Use a harsh table to store all words, then for each word i, remove its palindromic preffix, compare the reverse remaining with the hashtable, if exisit, add [j, i] to the result. Do similar thing for the suffix.

[Shortest Palindrome](https://leetcode.com/problems/shortest-palindrome/description/)
This is a hard problem, but can be solved in O(n) with KMP algo. The problem can be converted to find the longest palindrome starting from index 0, and add the reverse of the remaining to the front. How to find the longest palindrome? once we find the longest matching prefix of s and suffix of reverse s ending at the last element, then that is a palindrome. It can be solved by construct s + '#' + reverse_s, and use the KMP algo to construct the suffix/prefix matching table.

[Find the Closest Palindrome](https://leetcode.com/problems/find-the-closest-palindrome)
First find all the possible palindrome, by replicating the first half of the string, and 10^k +/- 1. Then find the candidate with the smallest distance.

[Product of Array Except Self](https://leetcode.com/problems/product-of-array-except-self/description/)
Each value corresponding to the product of its left accumulative and right accumulative, so one forward and one back ward pass is enough.

[Spiral Matrix](https://leetcode.com/submissions/detail/157593105/)
Four position boundary are used, top, down, left, right. First iterator outside circle, then second outside circle and so on. until top < down || left > right.

[Find the Duplicate Number](https://leetcode.com/explore/interview/card/top-interview-questions-hard/116/array-and-strings/834/)
This is actually a question looking for the start of the cycle. Famous Algo: Floyd Tortoise and Hare, where a hare and a tortoise pointer is used. when the two meet, move the hare to the beginning and let them move at the same speed until meets again.


[Longest Common Prefix](https://leetcode.com/problems/longest-common-prefix/)
This can be solved multiple approaches, including horizontal scan, vertical scan, Divide & Conquer, Binary Search, Trie. 

[Maximum Sum of 3 Non-Overlapping Subarrays](https://leetcode.com/problems/maximum-sum-of-3-non-overlapping-subarrays/description/)
The official solution sounds like brute force, but actually in O(n). The idea is very innovative, since the size of the subarray must be k, we can create left[] keep tracking of the best sum of k-size subarray up to index i. and similarly for right[], have these two arrays, we just need to search the middle k-size array within [k, windowSize - k], if the sum of it plus left[] and right[] smaller than the optimal so far, update it.

[one-edit-distance](https://leetcode.com/problems/one-edit-distance/)
