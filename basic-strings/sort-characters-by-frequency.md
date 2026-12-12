# Sort Characters by Frequency

**Platform:** LeetCode · **Topic:** Basic Strings

**Link:** [LeetCode](https://leetcode.com/problems/sort-characters-by-frequency/)

## Approach

Count every character in a `Map`. Repeatedly scan the map for the highest count, append that character repeated by its count, and delete it.

```typescript
function frequencySort(s: string): string {
    const map = new Map<string, number>();
    for (const ch of s) map.set(ch, (map.get(ch) ?? 0) + 1);
    let result = "";
    while (map.size > 0) {
        let maxChar = "", maxCount = 0;
        for (const [ch, count] of map) {
            if (count > maxCount) { maxChar = ch; maxCount = count; }
        }
        result += maxChar.repeat(maxCount);
        map.delete(maxChar);
    }
    return result;
}
```

## Java Solution

```java
class Solution {
    public String frequencySort(String s) {
        Map<Character, Integer> map = new HashMap<>();
        for (char ch : s.toCharArray()) {
            map.put(ch, map.getOrDefault(ch, 0) + 1);
        }

        StringBuilder result = new StringBuilder();
        while (!map.isEmpty()) {
            char maxChar = 0;
            int maxCount = 0;
            for (char ch : map.keySet()) {
                if (map.get(ch) > maxCount) {
                    maxChar = ch;
                    maxCount = map.get(ch);
                }
            }
            result.append(String.valueOf(maxChar).repeat(maxCount));
            map.remove(maxChar);
        }
        return result.toString();
    }
}
```

**Complexity:** `O(n + u²)` time with repeated scans, `O(u)` auxiliary space, where `u` is the number of unique characters.

