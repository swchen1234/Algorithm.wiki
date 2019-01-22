# 二分法
```
while( start + 1 < end ){
    mid = start + ( end - start ) / 2
    if(num[mid] == target) return mid
    else if(num[mid] > target) end = mid - 1 // 也可为 end = mid
    else if(num[mid] < target) start = mid + 1 // 也可为 end = mid
}
if(num[start] == target) return start
if(num[end] == target) return end
```
`(start + end + 1)/2, 结果偏右； (start + end)/2, 结果偏左。但两者都可能产生死循环， 解决方法 => while( start + 1 < end )`

## 常见分类
二分数组
二分没有终点的数组
没有明确的XXOO关系
二分值域

### 二分数组
[random-point-in-non-overlapping-rectangles](https://leetcode.com/problems/random-point-in-non-overlapping-rectangles/)

[smallest-rectangle-enclosing-black-pixels](https://leetcode.com/problems/smallest-rectangle-enclosing-black-pixels/)
`found lower bound and upper bound`

### 没有明确的XXOO关系
[find-minimum-in-rotated-sorted-array](https://leetcode.com/problems/find-minimum-in-rotated-sorted-array/)

`when not sure go left or right(especially duplicate), simply hi--`
[find-minimum-in-rotated-sorted-array-ii](https://leetcode.com/problems/find-minimum-in-rotated-sorted-array-ii/)

### 值域二分

[nth-magical-number](https://leetcode.com/problems/nth-magical-number/)
in this case, you need to return the lower bound instead of the mid. `To generalize, if multiple answer can meet the criteria function, just return the lower bound.`