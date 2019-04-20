# sweep line
[brick-wall](https://leetcode.com/problems/brick-wall/) 
>solved so simply even without sorting, just count how many brick stops at the interval

[interval-list-intersections](https://leetcode.com/problems/interval-list-intersections/)
> Can be solved even easily through two pointers and always moves the pointer ends earlier.
[my-calendar-i](https://leetcode.com/problems/my-calendar-i/)
> store a list of booked event, use bisect to search for the position of new events and check if overlap with previous event and next event.

[my-calendar-ii](https://leetcode.com/problems/my-calendar-ii/)
> keep a separate list of intervals storing those with already two booked.

[partition-labels](https://leetcode.com/problems/partition-labels/)
> Very smartly solved by storing the occurrence of last appearance for each character. The interval is added to the result iff the current index equals the end of the interval.

[merge-intervals](https://leetcode.com/problems/merge-intervals/)
> No need to use sweep line, sort array, go through the list and push interval to the result one by one, if interval[i].start < res[-1].end, then res[-1].end = max(res[-1].end, interval[i].end ).


# Convex Hull
Graham Scan O(nlgn) sorting, O(n)scan
```
def ccw(p, p1, p2):
    # test whether p-p2 is on the counter close wise side of p-p1
    return (p2[1] - p[1]) * (p1[0] - p[0]) - (p2[0] - p[0]) * (p1[1] - p[1])

def buildConvexHull(stones):
    if len(stones) == 0:
        return []
    # step 1: find lowest stone
    loid, lo = min(enumerate(stones), key=lambda x: x[1])
    print lo
    
    # step 2: sort by angle to lo
    toAdd = [s for s in stones if s != lo]
    toAdd.sort(cmp = lambda p1, p2: ccw(lo, p1, p2) * -1 )
    print toAdd
    
    # step 3: Add each one to the stack
    stk = deque([])
    stk.append(lo)
    stk.append(toAdd[0])
    for s in toAdd[1:]:
        while len(stk) >= 2 and ccw(stk[-2], stk[-1], s) <=  0:
            stk.pop()
        stk.append(s)
    return list(stk)
```