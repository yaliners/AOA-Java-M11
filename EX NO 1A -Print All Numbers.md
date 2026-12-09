
# EX 1A Print All Numbers 
## DATE: 9.12.26
## AIM:
To Write a Java program that takes an integer input N from the user and prints all the numbers from 1 to N, separated by spaces, on a single line..

## Algorithm
1. Start the program.
2. Read the integer value N from the user.
3. Check whether N is less than or equal to 0. If yes, display an invalid input message.
4. Otherwise, use a for loop from 1 to N and print each number separated by a space.
5. Stop the program.  

## Program:
```
/*
Program to implement Reverse a String
Developed by: Sri Yaline R
Register Number: 212224040325
*/

import java.util.Scanner;

public class Main {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);

        int N = sc.nextInt();

        if (N <= 0) {
            System.out.println("Invalid input. N must be greater than 0.");
        } else {
            for (int i = 1; i <= N; i++) {
                System.out.print(i);
                if (i < N) {
                    System.out.print(" ");
                }
            }
        }
    }
}
```

## Output:
<img width="455" height="274" alt="image" src="https://github.com/user-attachments/assets/0339cd34-ae07-4b04-9445-4cd9bbc10420" />



## Result:
The program successfully print all the numbers from 1 to N. 
