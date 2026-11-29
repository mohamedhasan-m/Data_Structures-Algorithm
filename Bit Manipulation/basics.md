# Basic Problem of Bit Manipulation: 

---

## UnSet Kth Bit (Geeks For Geeks): 

<P>
  Difficulty: Basic
Given two numbers n and k, change the kth bit (1-based indexing, counted from the left) of n's binary representation to 0 if it is currently 1.

No changes is made in the following cases:

If kth bit is already 0
k exceeds the total number of bits in n
Examples:

Input: n = 13, k = 2
Output: 9
Explanation: Binary representation of 13 is 1101. the 2nd bit from the left is 1, so it becomes 0, giving 1001 = 9.
Input: n = 13, k = 6
Output: 13
Explanation: Binary representation of 13 is 1101, which only has 4 bits. there's no 6th bit from the left, so n is returned unchanged.
Constraints:
1 ≤ n ≤ 106
1 ≤ k ≤ 20
  
</P>

### Solution: 

```
class Solution {
  public:
    int replaceBit(int n, int k) {
                int bits = 0;
                int temp = n;
                
                while (temp > 0) {
                    bits++;
                    temp >>= 1;
                }

                if (k > bits)
                    return n;


                int pos = bits - k;

                return n & ~(1 << pos);
    }
};
```
---

## Swap Two Numbers (Geeks For Geeks): 

<P>
  Difficulty: Basic

  Given two numbers a and b, you need to swap their values so a holds the value of b and b holds the value of a.

Examples :

Input: a = 1 b = 2
Output: 2 1
Explanation: Initially a = 1 and b = 2, now a = 2 and b = 1.
Input: a = 6 b = 7  
Output: 7 6 
Explanation: Initially a = 6 and b = 7, now a = 7 and b = 6.
Constraints:

1 ≤ a, b ≤ 105
  
</P>

### Solution: 

```
#include <bits/stdc++.h>
using namespace std;

int main() {
    int a, b;
    cin >> a >> b;

    // code here
    a = a^b;
    b = a^b;
    a = a^b;

    cout << a << " " << b;
    return 0;
}
```
---


## Check Kth Bit(Geeks For Geeks): 

<P>
  Difficulty: Basic
  Given two positive integer n and  k, check if the kth index bit of n is set or not. A bit is called set if it is 1. 

Examples : 

Input: n = 4, k = 0
Output: false
Explanation: Binary representation of 4 is 100, in which 0th index bit from LSB is not set. So, return false.
Input: n = 4, k = 2
Output: true
Explanation: Binary representation of 4 is 100, in which 2nd index bit from LSB is set. So, return true.
Input: n = 500, k = 3
Output: false
Explanation: Binary representation of 500 is 111110100, in which 3rd index bit from LSB is not set. So, return false.
Constraints:

1 ≤ n ≤ 109
0 ≤ k ≤ 31
  
</P>

### Solution: 

```
class Solution {
  public:
    bool checkKthBit(int n, int k) {
        //  code here
        if((n>>k)&1){
            return true;
        }
        else{
            return false;
        }
    }
};
```
---

## Set Kth Bit (Geeks For Geeks): 

<P>
  Difficulty: Basic

  Given a number n and a value k. From the right, set the kth bit in the binary representation of n. The position of the Least Significant Bit(or last bit) is 0, the second last bit is 1 and so on. 

Examples:

Input: n = 10, k = 2
Output: 14
Explanation: Binary representation of the given number 10 is: 1 0 1 0, number of bits in the binary reprsentation is 4. Thus 2nd bit from right is 0. The number after changing this bit to 1 is: 14(1 1 1 0).
Input: n = 15, k = 3
Output: 15
Explanation: The binary representation of the given number 15 is: 1 1 1 1, number of bits in the binary representation is 4. Thus 3rd bit from the right is 1. The number after changing this bit to 1 is 15(1 1 1 1).
Constraints:
1 ≤ n ≤ 109
0 ≤ k < x, where x is the number of bits in the binary representation of n.


  
</P>

### Solution: 

```
class Solution {
  public:
    int setKthBit(int n, int k) {
        // Code here
        return n | (1<<k);
    }
};

```
---
## Toggle K bits (Code 360): 

<P>
  Difficulty: Easy 

  Problem statement
You are given a 32-bit integer ‘N’. Your task is to toggle the rightmost ‘K’ bits in the given integer and return the new integer.

For Example :
If ‘N’ = 12 and ‘K’ = 2:
The binary representation of 12 is ‘1100’, after toggling rightmost 2 bits, it becomes ‘1111’ i.e. 15. Hence, the answer is 15. 
Detailed explanation ( Input/output format, Notes, Images )
Constraints:
1 <= T <= 10
1 <= N <= 10^9
1 <= K <= 31

Time Limit: 1 sec
Sample Input 1:
2
21 3
40 4
Sample Output 1:
18
39
Explanation For Sample Input 1:
In example 1, the binary representation of 21 is '10101'. After toggling rightmost 3 bits, it becomes ‘10010’ which is equal to 18.
In example 2, the binary representation of 40 is ‘101000’. After toggling rightmost 4 bits, it becomes ‘100111’ which is equal to 39.
Sample Input 2:
2 
20 2
85 5
Sample Output 2:
23
74
Explanation For Sample Input 2:
In example 1, the binary representation of 20 is '10100'. After toggling rightmost 2 bits, it becomes ‘10111’ which is equal to 23.
In example 2, the binary representation of 85 is ‘1010101’. After toggling rightmost 5 bits, it becomes ‘1001010’ which is equal to 74.
</P>

### Solution: 

```
#include <bits/stdc++.h>
using namespace std;

int toggleKBits(int n, int k) {
    int mask = (1 << k) - 1;
    return n ^ mask;
}
```
---

## Set Rightmost Unset Bit (Geeks For Geeks): 

<P>
  Difficulty: Basic
Set Rightmost Unset Bit

Given a non-negative integer n, set the rightmost unset bit (0) in the binary representation of n to 1.

If all bits in the binary representation of n are already set (1), then add a new bit 1 to the left.

Examples:

Input: n = 6
Output: 7
Explanation:
The binary representation of 6 is 110.
The rightmost unset bit is 0, so after setting it:
110 → 111
Therefore, the answer is 7.

Input: n = 15
Output: 31
Explanation:
The binary representation of 15 is 01111.
The rightmost unset bit is the leading 0, so after setting it:
01111 → 11111
Therefore, the answer is 31.

Constraints:
1 <= n <= 10^9

Expected Complexity:
Time: O(1)
Space: O(1)
  
</P>

### Solution: 

```
class Solution {
public:
    int setBit(int n) {
        return n | (n + 1);
    }
};
```
---
## Power of Two (Leetcode. 231): 

<P>
  Difficulty: Easy 

  Given an integer n, return true if it is a power of two. Otherwise, return false.

An integer n is a power of two, if there exists an integer x such that n == 2x.

 

Example 1:

Input: n = 1
Output: true
Explanation: 20 = 1
Example 2:

Input: n = 16
Output: true
Explanation: 24 = 16
Example 3:

Input: n = 3
Output: false
 

Constraints:

-231 <= n <= 231 - 1
 

Follow up: Could you solve it without loops/recursion?
</P>

### Solution: 

```
class Solution {
public:
    bool isPowerOfTwo(int n) {
        if (n > 0 && (n & (n - 1)) == 0) {
            return true;
        }
        else {
            return false;
        }
    }
};
```

```
class Solution {
public:
    bool isPowerOfTwo(int n) {
        return n > 0 && (n & (n - 1)) == 0;
    }
};
```
---
## Count Set Bits (Geeks For Geeks): 

<P>
  Difficulty: Easy 

  Given a positive integer n. Return the count of set bits in its binary equivalent.

Examples:

Input: n = 6
Output: 2
Explanation: 
<img width="241" height="204" alt="image" src="https://github.com/user-attachments/assets/71833984-cda0-4bf8-ac7a-267aea81a08a" />

Binary representation is '110', so the count of the set bit is 2.
Input: n = 8
Output: 1
Explanation: 
<img width="299" height="204" alt="image" src="https://github.com/user-attachments/assets/c602bbec-b2bc-4fd6-ad4e-56ce518d33bb" />

Binary representation is '1000', so the count of the set bit is 1.
Input: n = 3
Output: 2
Explanation:
<img width="198" height="204" alt="image" src="https://github.com/user-attachments/assets/730b2a34-9bf0-4026-93f7-fa0f85a5409b" />

Binary representation is '11', so the count of the set bit is 2.
Constraints:

1 ≤ n ≤ 109
</P>

### Solution: 

```
class Solution {
  public:
    int setBits(int n) {
        // Code here
        int cnt = 0;
        while(n != 0){
            n = n & (n-1);
            cnt++;
        }
        return cnt;
    }
};
```
---
