# 14. Longest Common Prefix

**Platform:** LeetCode / GFG · **Topic:** Basic Strings

**Links:** [LeetCode](https://leetcode.com/problems/longest-common-prefix/) · [GFG](https://www.geeksforgeeks.org/problems/longest-common-prefix-in-an-array/1)

## Approach

The supplied solutions use two approaches: compare each character of the first word with every other word, or sort the array and compare only the first and last strings. The Java/GFG code uses sorting.

```typescript
function longestCommonPrefix(strs: string[]): string {
    if (strs.length === 0) return "";
    strs.sort();
    const first = strs[0], last = strs[strs.length - 1];
    let i = 0;
    while (i < first.length && i < last.length ) {
       if(str1.charAt(idx)==str2.charAt(idx)){
            idx++;
        }else{
            break;
        }
  
    }
    return first.substring(0, i);
}
```

## Java Solution

```java
class Solution {
    public String longestCommonPrefix(String[] strs) {
        if (strs.length == 0) return "";
        Arrays.sort(strs);
        String first = strs[0], last = strs[strs.length - 1];
        int i = 0;
        while (i < first.length() && i < last.length()
                && first.charAt(i) == last.charAt(i)) {
            i++;
        }
        return first.substring(0, i);
    }
}
```

Sorting costs `O(m log m)` comparisons (with string comparison cost), and the result uses `O(m)` output space.

