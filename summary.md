# Searching
 ## Binary Search
* template
```
while (start + 1) < end:
    mid = start + (end - start) / 2
    if(f(mid) == target) end = mid
    elif(f(mid) > target) end = mid - 1
    elif(f(mid) < target) start = mid + 1
}

//start, end point to different value and check if they qualifies for each
return start if f(start) == target else end
```
1. double ended
2. no ending
3. no obvious OOXXX relatinship 
4. binary value search
***


