# Isomorphic Strings

**Platform:** LeetCode / GFG · **Topic:** Basic Strings

**Links:** [LeetCode](https://leetcode.com/problems/isomorphic-strings/) · [GFG](https://www.geeksforgeeks.org/problems/isomorphic-strings-1587115620/1)

## Approach

Track the last index at which each character in each string appeared. At every position, both characters must have the same previous-occurrence pattern. The supplied Java/GFG solution uses arrays; JavaScript also includes map/set and last-seen-array variants.

```java
int[] lastS = new int[256], lastT = new int[256];
for (int i = 0; i < s.length(); i++) {
    char a = s.charAt(i), b = t.charAt(i);
    if (lastS[a] != lastT[b]) return false;
    lastS[a] = i + 1; lastT[b] = i + 1;
}
return true;
```

## JavaScript Solution

```javascript
function isIsomorphic(s, t) {
    const lastS = new Array(256).fill(0);
    const lastT = new Array(256).fill(0);
    for (let i = 0; i < s.length; i++) {
        const a = s.charCodeAt(i), b = t.charCodeAt(i);
        if (lastS[a] !== lastT[b]) return false;
        lastS[a] = i + 1;
        lastT[b] = i + 1;
    }
    return true;
}
```

**Complexity:** `O(n)` time, `O(1)` space for the fixed 256-character arrays.

