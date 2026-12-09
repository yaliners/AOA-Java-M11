
# EX 1C Valid Pairs using Brute Force Approach
## DATE: 9.12.26
## AIM:
To write a Java program to for given constraints.
Given an integer array nums and an integer k, return the number of pairs (i, j) where i < j such that |nums[i] - nums[j]| == k.

The value of |x| is defined as:

x if x >= 0.
-x if x < 0.

## Algorithm
1. Start the program and read the size n of the array.
2. Read n integer elements into the array and read the value k.
3. Initialize count = 0 to store the number of valid pairs.
4. Use two nested loops to compare each pair of elements. If the absolute difference between the     pair is equal to k, increment count.
5. Return and display count, then stop the program.   

## Program:
```
/*
Program to implement Reverse a String
Developed by: Sri Yaline R
Register Number: 212224040325

import java.util.Scanner;
public class CountPairsWithDifference {
    public static int countKDifference(int[] nums, int k) {
    int count = 0;

    for (int i = 0; i < nums.length; i++) {
        for (int j = i + 1; j < nums.length; j++) {
            if (Math.abs(nums[i] - nums[j]) == k) {
                count++;
            }
        }
    }

    return count;
    }
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        int n = sc.nextInt();
        int[] nums = new int[n];
        for (int i = 0; i < n; i++) {
            nums[i] = sc.nextInt();
        }
        int k = sc.nextInt();
        int result = countKDifference(nums, k);
        System.out.println(result);
        sc.close();
    }
}

*/
```

## Output:
<img width="408" height="405" alt="image" src="https://github.com/user-attachments/assets/0321c579-cbdd-4cfe-946c-28b919e25517" />



## Result:
The program successfully implemented and the expected output is verified.
