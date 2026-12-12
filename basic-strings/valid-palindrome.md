# Valid Palindrome

**Platform:** LeetCode / GFG  
**Topic:** Basic Strings  
**Links:** [LeetCode](https://leetcode.com/problems/valid-palindrome/) · [GFG](https://www.geeksforgeeks.org/problems/palindrome-string0817/1)

## 1. Problem

Check whether a string is a palindrome after considering only letters and digits and ignoring case.

Example: `A man, a plan, a canal: Panama` → `true`.

## 2. Java Solution

```java
class Solution {
    public boolean isPalindrome(String s) {
        StringBuilder str = new StringBuilder();
        for (int i = 0; i < s.length(); i++) {
            char ch = s.charAt(i);
            if (Character.isLetterOrDigit(ch)) {
                str.append(Character.toLowerCase(ch));
            }
        }
        String original = str.toString();
        String reversed = str.reverse().toString();
        return original.equals(reversed);
    }
}
```

## 3. Java Complexity

- **Time Complexity:** `O(n)`
- **Space Complexity:** `O(n)`

## 4. TypeScript/JavaScript Solution

```javascript
class Solution {
    isPalindrome(s) {
        let str="";
        let revstr="";
        for(let i=0; i<s.length; i++ ){
                let char = s.charAt(i);
                let status = isCharacter(char);
                if(status){
                    char = char.toLowerCase();
                    str=str+char;
                    revstr=char+revstr;
                }
        }
        //console.log("str: "+str);
        //console.log("revstr: "+revstr);
        return str==revstr;
    }
}

function isCharacter(ch){
    return (
        (ch>='a' && ch<='z') || 
        (ch>='A' && ch<='Z') ||
        (ch>='0' && ch<='9')
        );
}
```

## 5. TypeScript/JavaScript Complexity

- **Time Complexity:** `O(n)`
- **Space Complexity:** `O(n)`

## 6. Revision Points

- Ignore punctuation and spaces.
- Convert letters to lowercase before comparing.
- The existing two-pointer version is available at [`two-pointer/125-valid-palindrome.md`](../two-pointer/125-valid-palindrome.md).

