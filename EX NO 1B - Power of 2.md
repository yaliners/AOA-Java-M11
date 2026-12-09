
# EX 1B Power of 2
## DATE:9.12.26
## AIM:
To write a Java program to for given constraints.Given an integer n, return true if it is a power of two. Otherwise, return false.

An integer n is a power of two, if there exists an integer x such that n == 2x.

## Algorithm
1. Start the program.
2. Read an integer n from the user.
3. Check whether n is greater than 0 and (n & (n - 1)) == 0.
4. If the condition is true, return true; otherwise, return false.
5. Display the result and stop the program.  

## Program:
```
/*
Program to implement Reverse a String
Developed by: Sri Yaline R
Register Number: 212224040325

import java.util.Scanner;

public class Solution {

    public boolean isPowerOfTwo(int n) {
     if (n>0 && (n&(n-1))==0)
     {
         return true;
     }
     return false;
     
    }

    public static void main(String[] args) {
        Scanner scanner = new Scanner(System.in);
        Solution sol = new Solution();
        int n = scanner.nextInt();

        boolean result = sol.isPowerOfTwo(n);
        System.out.println(result);

        scanner.close();
    }
}

*/
```

## Output:

<img width="414" height="320" alt="image" src="https://github.com/user-attachments/assets/44e90f9a-abe7-481c-bc3a-cacddf1a00b1" />


## Result:
The program successfully implemented and the expected output is verified.
