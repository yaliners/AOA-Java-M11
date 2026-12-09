
# EX 1D Sorted Array using Divide and Conquer Approach.
## DATE: 9.12.26
## AIM:
To write a Java program to for given constraints.
Given two sorted arrays nums1 and nums2 of size m and n respectively, return the median of the two sorted arrays.

The overall run time complexity should be O(log (m+n)).

## Algorithm
1. Start the program and read the sizes and elements of the two sorted arrays.
2. Calculate the total number of elements in both arrays.
3. Use two pointers to compare elements and retrieve the smaller element while moving the corresponding pointer forward.
4. If the total number of elements is odd, find the middle element; otherwise, find the two middle elements and calculate their average.
5. Display the median of the two sorted arrays and stop the program.  

## Program:
```
/*
Program to implement Reverse a String
Developed by: Sri Yaline R
Register Number: 212224040325

import java.util.Scanner;

public class Solution {
    private int p1 = 0, p2 = 0;

    
    private int getMin(int[] nums1, int[] nums2) {
        if (p1 < nums1.length && p2 < nums2.length) {
            return nums1[p1] < nums2[p2] ? nums1[p1++] : nums2[p2++];
        } else if (p1 < nums1.length) {
            return nums1[p1++];
        } else if (p2 < nums2.length) {
            return nums2[p2++];
        }
        return -1; 
    }

    
    public double findMedianSortedArrays(int[] nums1, int[] nums2) {

    int total = nums1.length + nums2.length;

    if (total % 2 == 1) {
        for (int i = 0; i < total / 2; i++) {
            getMin(nums1, nums2);
        }
        return getMin(nums1, nums2);
    } else {
        for (int i = 0; i < total / 2 - 1; i++) {
            getMin(nums1, nums2);
        }

        int a = getMin(nums1, nums2);
        int b = getMin(nums1, nums2);

        return (a + b) / 2.0;
    }
}

    
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        Solution sol = new Solution();

        
        int m = sc.nextInt();
        int[] nums1 = new int[m];
        for (int i = 0; i < m; i++) {
            nums1[i] = sc.nextInt();
        }

        
        int n = sc.nextInt();
        int[] nums2 = new int[n];
        for (int i = 0; i < n; i++) {
            nums2[i] = sc.nextInt();
        }

        
        double median = sol.findMedianSortedArrays(nums1, nums2);
        System.out.println("Median of the two sorted arrays = " + median);
        
        sc.close();
    }
}
*/
```

## Output:

<img width="901" height="462" alt="image" src="https://github.com/user-attachments/assets/24522f82-1459-4865-93cb-688a4e0e4c4e" />


## Result:
The program successfully implemented and the expected output is verified.
