
## 1. [Two Pointer Techniques](https://leetcode.com/articles/two-pointer-technique/)

These kind of problems usually involve two pointers:

1. One slow-runner and the other fast-runner.

There is another variation to that:

2. One pointer starts from the beginning while the other pointer starts from the end.

## 2. dummy node trick

```       
int func(){
    ListNode dummy(INT_MIN);
    *tail = &dummy;
    '''
    return dummy->next;
}
```
