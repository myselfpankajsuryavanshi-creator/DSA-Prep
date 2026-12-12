# Second Highest Occurring Element

**Platform:** TakeUForward

**Topic:** Basic Hashing

**Link:** [Problem](https://takeuforward.org/practice/dsa/second-highest-occurring-element)

## Approach

Create a frequency map, then scan its entries while tracking the highest and second-highest frequencies. Return the element associated with the second-highest frequency. Handle ties and missing second values according to the platform's required convention.

## Java Solution

```java
class Solution {
    public int secondHighestOccurring(int[] nums) {
        Map<Integer, Integer> freq = new HashMap<>();
        for (int num : nums) {
            freq.put(num, freq.getOrDefault(num, 0) + 1);
        }

        int highest = -1, secondHighest = -1;
        int highestNum = -1, secondHighestNum = -1;
        for (int key : freq.keySet()) {
            int count = freq.get(key);
            if (count > highest) {
                secondHighest = highest;
                secondHighestNum = highestNum;
                highest = count;
                highestNum = key;
            } else if (count > secondHighest && count < highest) {
                secondHighest = count;
                secondHighestNum = key;
            }
        }
        return secondHighestNum;
    }
}
```

## JavaScript Solution

```javascript
function secondHighestOccurring(nums) {
    const freq = new Map();
    for (const num of nums) freq.set(num, (freq.get(num) || 0) + 1);

    let highest = -1, secondHighest = -1;
    let highestNum = -1, secondHighestNum = -1;
    for (const [num, count] of freq) {
        if (count > highest) {
            secondHighest = highest;
            secondHighestNum = highestNum;
            highest = count;
            highestNum = num;
        } else if (count > secondHighest && count < highest) {
            secondHighest = count;
            secondHighestNum = num;
        }
    }
    return secondHighestNum;
}
```

## Revision Points

- Track frequency, not numeric value.
- Update the second-highest value before replacing the highest value.
- Time: `O(n + u)`; space: `O(u)`.

