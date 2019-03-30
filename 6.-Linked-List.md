# TIPS
* 链表结构变化题
    *     Dummy Node, 不必担心多余空间， 可以使code clean 很多。
    *     C++ Dummy 小技巧: 不需要用new, 用ListNode dummy; dummy.next = head
* 多注释， 多画图

***
## 学会拆分
[flatten-a-multilevel-doubly-linked-list](https://leetcode.com/problems/flatten-a-multilevel-doubly-linked-list/)
* Approach 1: Can be improved thru a stack 
* Approach 2: whenever see a child, insert the child list to the current level(no matter it has subchild list or not), and then move one step ahead.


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

3. Two pointers starts from the beginning same time. One pointer stops at some condition, while the other only go through the list one time.

[Plus One Linked List](https://leetcode.com/problems/plus-one-linked-list/description/)
It takes me a while to figure it right. the key point is have the toAdd pointer always precede the running pointer, until the running pointer hits the end. if running pointer meets 9, than toAdd pointer will stops before 9 starts and running pointer will end after 9 stops.

[Add Two Numbers II](https://leetcode.com/problems/add-two-numbers-ii/description/)
This is inspired by Plus One Linked List by keep tracking of the last not-9 position and current position. Of course, the problem needs to be start with count the difference of the two LL and swap them to make sure the first LL is always longer.

[rotate-list](https://leetcode.com/problems/rotate-list/)`快慢指针，使满指针指向newhead前一个`

## 2. dummy node trick
Nearly 90% of the linked list question is solved with this trick.
```       
// if needs to return dummy
ListNode* func(){
    ListNode *dummy = new ListNode(0); 
    ListNode *tail = dummy;
    '''
    return dummy->next;
}

// if doesn't need to return dummy
ListNode* func(){
    ListNode dummy(0); 
    ListNode *tail = &dummy;
    '''
    return dummy.next;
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

[partition-list](https://leetcode.com/problems/partition-list/)`Separate into a smaller LL and a bigger LL, then concatenate the two LL.`

## 4. Solved by Recursion
[Reverse Nodes in k-groups](https://leetcode.com/problems/reverse-nodes-in-k-group/)
Construct the reverse nodes at first k - 1 nodes and call func(kth node) recursively.