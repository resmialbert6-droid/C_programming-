<<<<<<< HEAD
My Journey into C Programming 

Learning C Programming Step by Step

I recently started learning C programming from the beginning. This repository is a place where I can save my practice programs, share the concepts I learn, and keep track of my progress as I gain more experience in programming.

 My Goals

- Learn C programming from the basic level.
- Develop  good  basic programming concepts.
- Improve my coding skills through regular practice.
- Create small projects using the concepts I learn everyday.
- Monitor my progress and become more advanced and  confident in programming.

 My Learning Roadmap

I am following a step-by-step approach to understand C programming and build a solid foundation.

1. Introduction to Programming

- Basics of C programming and program structure
- Syntax, keywords, and comments
- How programs are compiled and executed
- Displaying output and accepting input using "printf()" and "scanf()"

2. Variables, Data Types, and Operators

- Declaring and using variables and constants
- Different data types in C
- Type conversion and type casting
- Operators and expressions

3. Decision-Making and Loops

- Using "if", "else", and "switch" statements
- Understanding "for", "while", and "do-while" loops
- Working with nested loops
- Using "break" and "continue"

4. Functions in C

- Declaring and defining functions
- Passing arguments and returning values
- Understanding variable scope and lifetime
- Introduction to recursion

5. Arrays and Strings

- Working with one-dimensional and multidimensional arrays
- Storing and manipulating strings
- Using built-in string functions

6. Pointers and Memory Management

- Learning how pointers work
- Relationship between pointers and arrays
- Understanding pointer arithmetic
- Introduction to dynamic memory allocation

7. Structures and File Operations

- Working with structures, unions, and enumerations
- Reading data from files and writing data to files
- Learning basic file-handling techniques

8. Coding Practice and Mini-Projects

- Practicing different programming problems
- Developing small projects using C
- Improving logical thinking and problem-solving abilities
- Learning to write simple, clear, and organized code

 My Progress So Far

- Started learning the fundamentals of C programming 
- Wrote my first C program 
- Explored variables and data types
- Practiced accepting input from users
- Learned how to use conditional statements
- Completed my first mini-project

 Concepts I Have Practiced

- Displaying output using "printf()"
- Declaring and using variables
- Understanding format specifiers

As I continue learning, I will add more concepts and examples to this section .

 My Approach to Learning

I understand that learning programming takes time and practice. Instead of trying to learn everything at once, I want to focus on understanding each concept clearly and applying it through coding exercises. Every mistake is an opportunity to learn something new, and I hope to keep improving with every program I write.

This repository represents my progress from a beginner to a more confident C programmer, one step at a time.
=======
#include<stdio.h>
#include<string.h>
int main()  {
    
    char item[50] ="";
    float price = 0.0f;
    int quantity = 0;
    char currency = '$';
    float total = 0.0f;

    printf ("What item would you like to buy?:");
    fgets (item, sizeof(item), stdin );
    item[strlen(item)-1]='\0';

    printf ("What is the price for each?: ");
    scanf ("%f",&price);

    printf ("How many would you like?: ");
    scanf ("%d",&quantity);

    total = price * quantity;
     
    printf ("\nYou have bought %d %s/s\n",quantity,item);
    printf ("The total is: %c %.2f", currency , total);

    return 0;

}
>>>>>>> f16d69f (feat:add shopping cart.doc file)
