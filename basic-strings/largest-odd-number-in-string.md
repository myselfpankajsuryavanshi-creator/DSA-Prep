# 1903. Largest Odd Number in String

**Platform:** LeetCode · **Link:** [Problem](https://leetcode.com/problems/largest-odd-number-in-string/)

## Approach

Scan from the last digit toward the beginning. The first odd digit found gives the longest prefix ending in an odd digit; return that prefix.

```typescript
function largestOddNumber(num: string): string {
    for (let i = num.length - 1; i >= 0; i--) {
        if (Number(num.charAt(i)) % 2 !== 0) return num.substring(0, i + 1);
    }
    return "";
}
```

## Java Solution

```java
class Solution {
    public String largestOddNumber(String num) {
        for (int i = num.length() - 1; i >= 0; i--) {
            if ((num.charAt(i) - '0') % 2 == 1) {
                return num.substring(0, i + 1);
            }
        }
        return "";
    }
}
```

**Complexity:** `O(n)` time, `O(1)` auxiliary space.

