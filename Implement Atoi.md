## 01. Implement Atoi

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/implement-atoi/1)

### Problem Description

**Task:** Given a string s, convert it into a 32-bit signed integer (similar to the atoi() function) without using any built-in conversion functions.The conversion follows these rules:Ignore Leading Whitespaces: Skip all leading whitespace characters.Check Sign: If the next character is either '+' or '-', take it as the sign of the number. If no sign is present, assume the number is positive.Read Digits: Read the digits and ignore any leading zeros. Stop reading when a non-digit character is encountered or the end of the string is reached. If no digits are found, return 0.Handle Overflow: If the number exceeds the range of a 32-bit signed integer:Return 2³¹ − 1 (i.e., 2147483647) if it is greater than the maximum value.Return −2³¹ (i.e., -2147483648) if it is smaller than the minimum value.Return the final integer value.Examples:Input: s = "-123"

#### Examples

##### Example 1

- **Output:**
```text
2147483647Explanation: The converted number will be greater than 2³¹ – 1, therefore print 2³¹ – 1 = 2147483647.
```

##### Example 2

- **Input:**
```text
s = "-999999999999"
```
- **Output:**
```text
-12
```
- **Explanation:** Nothing is read after -12 as a non-digit character ‘g’ was encountered.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (1)

#### Solution 1 (C++)

- **Submitted:** 2026-11-25 18:25:37
- **Status:** Correct
- **Marks:** 4

```cpp
#include <cctype>
#include <climits>
#include <cmath>
#include <string>

class Solution {
  public:
    int myAtoi(std::string &s) {

        int i = 0;
        while (std::isspace(static_cast<unsigned char>(s[i])))
        {
            i++;
        }

        bool sign = true;
        if (s[i] == '+' || s[i] == '-')
        {
            if (s[i] == '-')
            {
                sign = false;
            }
            i++;
        }

        std::vector<int> numbers;
        bool limits = false;
        long long sum = 0;
        while (i < s.length() && std::isdigit(static_cast<unsigned char>(s[i])))
        {
            sum = sum * 10 + s[i] - '0';

            if (sum > INT_MAX)
            {
                return sign ? INT_MAX : INT_MIN;
            }
            else if (sum < INT_MIN)
            {
                return sign ? INT_MAX : INT_MIN;
            }
            i++;
        }

        return sign ? static_cast<int>(sum) : static_cast<int>(-sum);
    }
};
```

*Generated on: 2026. 11. 26. 오후 7:29:26*