# Difference Between Highest and Lowest Frequency

**Platform:** GFG

**Topic:** Basic Hashing

**Link:** [GFG](https://www.geeksforgeeks.org/problems/difference-between-highest-and-lowest-occurrence4613/1)

## Approach

Build a frequency map. Scan its values to find maximum and minimum frequency, then return their difference.

## Java Solution

```java
class Solution {
    public int minMaxDifference(int[] nums) {
        Map<Integer, Integer> freq = new HashMap<>();
        for (int num : nums) {
            freq.put(num, freq.getOrDefault(num, 0) + 1);
        }

        int maxFreq = 0;
        int minFreq = Integer.MAX_VALUE;
        for (int count : freq.values()) {
            maxFreq = Math.max(maxFreq, count);
            minFreq = Math.min(minFreq, count);
        }
        return maxFreq - minFreq;
    }
}
```

## JavaScript Solution

```javascript
function minMaxDifference(nums) {
    const freq = new Map();
    for (const num of nums) freq.set(num, (freq.get(num) || 0) + 1);

    let maxFreq = 0;
    let minFreq = Infinity;
    for (const count of freq.values()) {
        maxFreq = Math.max(maxFreq, count);
        minFreq = Math.min(minFreq, count);
    }
    return maxFreq - minFreq;
}
```

## Complexity

Time: `O(n + u)`. Space: `O(u)`.

## Revision Points

Initialize the minimum from an actual frequency or `Integer.MAX_VALUE`; do not leave it at zero.

