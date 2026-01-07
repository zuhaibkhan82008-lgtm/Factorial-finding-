Factorial Program in C
📌 Description
This program calculates the factorial of a given non-negative integer using the C programming language.
The factorial of a number n is the product of all positive integers less than or equal to n.
Formula:
n! = n × (n−1) × (n−2) × ... × 1
Example:
5! = 5 × 4 × 3 × 2 × 1 = 120
🛠️ Features
Accepts user input
Calculates factorial using iteration
Handles factorial of 0 correctly (0! = 1)
Simple and easy-to-understand code
💻 Program Code
#include <stdio.h>

int main() {
    int num;
    long long factorial = 1;

    printf("Enter a non-negative integer: ");
    scanf("%d", &num);

    if (num < 0) {
        printf("Factorial of a negative number does not exist.\n");
    } else {
        for (int i = 1; i <= num; i++) {
            factorial *= i;
        }
        printf("Factorial of %d is %lld\n", num, factorial);
    }

    return 0;
}
▶️ How to Compile and Run
Open a terminal or command prompt
Compile the program:
gcc factorial.c -o factorial
Run the program:
./factorial
🧪 Sample Output
Enter a non-negative integer: 5
Factorial of 5 is 120
⚠️ Notes
The program uses long long to handle larger factorial values.
Very large inputs may cause integer overflow.
Input should be a non-negative integer.
📚 Concepts Used
Loops (for)
Conditional statements (if-else)
Basic input/output
Variables and data types
📝 Author
Created for learning and demonstration purposes.
