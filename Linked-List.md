
## 1. [Two Pointer Techniques](https://leetcode.com/articles/two-pointer-technique/)

These kind of problems usually involve two pointers:

1. One slow-runner and the other fast-runner.

There is another variation to that:

2. One pointer starts from the beginning while the other pointer starts from the end.

[Palindrome Linked List](https://leetcode.com/explore/interview/card/top-interview-questions-easy/93/linked-list/772/)
Fast pointer moves two step, slow pointer reverse when moving. When the fast pointer reaches the end, the slow pointer will be in the middle. And the comparison two direction.

[Linked List Cycle](https://leetcode.com/explore/interview/card/top-interview-questions-easy/93/linked-list/773/)
return false when fast ptr reaches the end.

[Intersection of Two Linked Lists](https://leetcode.com/explore/interview/card/top-interview-questions-medium/107/linked-list/785/)
This is classics. Move the fast pointer to the start of slow pts, they are guaranteed to meet if there is intersection.


## 2. dummy node trick
Nearly 90% of the linked list question is solved with this trick.
```       
int func(){
    ListNode dummy(INT_MIN);
    *tail = &dummy;
    '''
    return dummy->next;
}
```
[Merge Two Sorted Lists](https://leetcode.com/problems/merge-two-sorted-lists/description/)

[Merge k Sorted Lists](https://leetcode.com/explore/interview/card/top-interview-questions-hard/117/linked-list/839/)
Use a heap to store the current ptr of all lists, each time pop out the smallest, and push the next element of smallest back to heap.

[Sort List](https://leetcode.com/explore/interview/card/top-interview-questions-hard/117/linked-list/840/)
Solved by merge sort obviously.

## 3. Solved by duplicate the linked list and separate out two lists
[Copy List With Random Pointer](https://leetcode.com/explore/interview/card/top-interview-questions-hard/117/linked-list/841/)
This can be solved smartly by duplicate nodes like nodeOld1 -> nodeNew1 -> nodeOld2 -> nodeNew2 ->..., so that easier to set up duplicate for both next ptr and random ptr. Then we just separate out the nodeOld and nodeNew.

[Odd Even List](https://leetcode.com/explore/interview/card/top-interview-questions-medium/107/linked-list/784/)