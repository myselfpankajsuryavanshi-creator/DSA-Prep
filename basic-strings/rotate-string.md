# 796. Rotate String

**Platform:** LeetCode / GFG variation · **Topic:** Basic Strings

**Links:** [LeetCode](https://leetcode.com/problems/rotate-string/) · [GFG](https://www.geeksforgeeks.org/problems/check-if-string-is-rotated-by-two-places-1587115620/1)

## Platform Variations

LeetCode allows any number of left rotations. The supplied Java solution uses `(s + s).contains(goal)`. The JavaScript solution explicitly generates each rotation using reversal. GFG specifically checks clockwise or anti-clockwise rotation by two places, so it builds both candidates and compares them.

## Java Solution

```java
class Solution {
    public boolean rotateString(String s, String goal) {
        return s.length() == goal.length() && (s + s).contains(goal);
    }
}
```

## JavaScript Solution

```javascript
function rotateString(s, goal) {
    if (s.length !== goal.length) return false;
    for (let k = 0; k < s.length; k++) {
        if (s.slice(k) + s.slice(0, k) === goal) return true;
    }
    return false;
}
```

## JavaScript/TypeScript Solution — My Reversal Approach

This is the original approach: generate every rotation and create each rotation using three reversals.

```typescript
function rotateStringByReversal(s: string, goal: string): boolean {
    if (s.length !== goal.length) return false;
    if (s === goal) return true;

    for (let k = 0; k < s.length; k++) {
        const rotated = rotateStringByK(s, k);
        if (rotated === goal) return true;
    }
    return false;
}

function rotateStringByK(s: string, k: number): string {
    const chars = s.split("");
    const n = s.length;
    reverse(chars, 0, k);
    reverse(chars, k, n);
    reverse(chars, 0, n);
    return chars.join("");
}

function reverse(s: string[], left: number, right: number): void {
    let l = left;
    let r = right - 1;
    while (l < r) {
        const temp = s[l];
        s[l] = s[r];
        s[r] = temp;
        l++;
        r--;
    }
}
```

**Complexity:** concatenation/containment is typically `O(n)` to `O(n²)` depending on the library implementation; explicit rotation testing is `O(n²)` time and `O(n)` space.

