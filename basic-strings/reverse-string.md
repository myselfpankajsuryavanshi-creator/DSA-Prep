# 344. Reverse String

**Platform:** LeetCode / GFG · **Topic:** Basic Strings

**Links:** [LeetCode](https://leetcode.com/problems/reverse-string/) · [GFG](https://www.geeksforgeeks.org/problems/reverse-a-string/1)

## Approach

Use `left` and `right` pointers. Swap both characters, then move inward until they meet. The array is modified in place.

## Java Solution

```java
class Solution {
    public void reverseString(char[] s) {
        int left = 0, right = s.length - 1;
        while (left < right) {
            char temp = s[left];
            s[left] = s[right];
            s[right] = temp;
            left++;
            right--;
        }
    }
}
```

## JavaScript Solution

```javascript
var reverseString = function(s) {
    let left = 0, right = s.length - 1;
    while (left < right) {
        let temp = s[left]; s[left] = s[right]; s[right] = temp;
        left++; right--;
    }
};
```

**Complexity:** `O(n)` time, `O(1)` extra space.

