# Valid Anagram

**Platform:** LeetCode / GFG · **Topic:** Basic Strings

**Links:** [LeetCode](https://leetcode.com/problems/valid-anagram/) · [GFG](https://www.geeksforgeeks.org/problems/anagram-1587115620/1)

## Approach

Reject unequal lengths. Increment counts for characters in `s` and decrement counts for characters in `t`; all counts must finish at zero.

```java
int[] freq = new int[26];
for (int i = 0; i < s.length(); i++) {
    freq[s.charAt(i) - 'a']++;
    freq[t.charAt(i) - 'a']--;
}
for (int count : freq) if (count != 0) return false;
return true;
```

## JavaScript Solution

```javascript
function isAnagram(s, t) {
    if (s.length !== t.length) return false;
    const freq = new Array(26).fill(0);
    const base = "a".charCodeAt(0);
    for (let i = 0; i < s.length; i++) {
        freq[s.charCodeAt(i) - base]++;
        freq[t.charCodeAt(i) - base]--;
    }
    return freq.every(count => count === 0);
}
```

**Complexity:** `O(n)` time, `O(1)` space for lowercase English letters.

