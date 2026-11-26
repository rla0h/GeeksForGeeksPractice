## 01. URLify String

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/urlify-a-given-string--141625/1)

### Problem Description

**Task:** Given a string s, replace all the spaces in the string with '%20'.Examples:Input: s = "i love programming"Output: "i%20love%20programming"

#### Examples

##### Example 1

- **Output:**
```text
"Mr%20Benedict%20Cumberbatch"
```
- **Explanation:** The 2 spaces are replaced by '%20'

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (1)

#### Solution 1 (C++)

- **Submitted:** 2026-11-26 15:54:22
- **Status:** Correct
- **Marks:** 1

```cpp
class Solution {
  public:
    string URLify(string &s) {
        // code here
        std::vector<string> answer;
        for (int i = 0; i < s.length(); i++)
        {
            if(std::isspace(static_cast<unsigned char>(s[i])))
            {
                answer.push_back("%20");
            }
            else{
                answer.push_back(string(1, s[i]));
            }
        }
        string a = "";
        for (string i : answer)
        {
            a += i;
        }
        
        return a;
        
    }
};
```

*Generated on: 2026. 11. 26. 오후 7:24:53*