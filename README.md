# Ex.No.6 AI-Assisted Programming and Debugging

# Date:08/12/2026
# Register no: 212225220064
# Aim: Write and implement Python code that integrates with multiple AI tools to automate the task of interacting with APIs, comparing outputs, and generating actionable insights with Multiple AI Tools

#AI Tools Required:

# Explanation:
Experiment the persona pattern as a programmer for any specific applications related with your interesting area. 
Generate the outoput using more than one AI tool and based on the code generation analyse and discussing that. 
Learnerss generate

Python
C
Java
using AI.

Then

identify bugs
optimise code
explain complexity
generate unit tests
Finally compare manual coding versus AI-assisted coding. 
Deliverable

Code quality analysis.

# AI-Assisted Programming and Debugging

## 1. Title
AI-Assisted Programming and Debugging

## 2. Objective
To learn how to design effective prompts for AI tools to assist in programming tasks related to mini and final-year projects.

The main objective is to understand how AI tools can help with:
- Writing Python, C, and Java programs.
- Integrating programs with APIs.
- Identifying and fixing bugs.
- Optimizing code performance.
- Analyzing time and space complexity.
- Generating unit test cases.
- Comparing manual coding with AI-assisted coding.

## 3. Tools Used
- ChatGPT – AI-assisted code generation and debugging.
- Python – Programming language.
- C – Programming language.
- Java – Programming language.
- VS Code – Code editor.
- GitHub – Project documentation and version control.

## 4. Exercise Description

In this exercise, AI tools are used to generate programs in Python, C, and Java.

The generated programs are tested and analyzed to understand how AI assists developers in programming and debugging.

### Tasks Performed
1. Generate programs using AI.
2. Execute the generated programs.
3. Identify errors and bugs.
4. Debug and correct the programs.
5. Optimize the code.
6. Analyze time and space complexity.
7. Generate unit test cases.
8. Compare manual programming with AI-assisted programming.

## 5. AI-Assisted Code Generation

### A. Python Program

**Prompt:**
Write a Python program to find the largest number in a list. Explain the code step by step and provide its time complexity.

**Code:**
```python
numbers = [10, 25, 5, 40, 15]

largest = numbers[0]

for num in numbers:
    if num > largest:
        largest = num

print("Largest number:", largest)
```

**Output:**
```text
Largest number: 40
```

### B. C Program

**Prompt:**
Write a C program to find the largest of three numbers. Explain the logic and identify possible errors.

**Code:**
```c
#include <stdio.h>

int main() {
    int a = 10, b = 25, c = 15;

    if (a >= b && a >= c)
        printf("Largest number: %d", a);
    else if (b >= a && b >= c)
        printf("Largest number: %d", b);
    else
        printf("Largest number: %d", c);

    return 0;
}
```

**Output:**
```text
Largest number: 25
```

### C. Java Program

**Prompt:**
Write a Java program to check whether a number is even or odd. Explain the program and provide test cases.

**Code:**
```java
public class EvenOdd {
    public static void main(String[] args) {
        int number = 10;

        if (number % 2 == 0) {
            System.out.println("Even Number");
        } else {
            System.out.println("Odd Number");
        }
    }
}
```

**Output:**
```text
Even Number
```

## 6. Bug Identification and Debugging

AI tools can identify programming mistakes and suggest corrections.

**Example: Python Bug**

Incorrect code:
```python
a = 10
b = 0

print(a / b)
```

**Bug:** Division by zero causes a `ZeroDivisionError`.

**Corrected code:**
```python
a = 10
b = 0

if b != 0:
    print(a / b)
else:
    print("Cannot divide by zero")
```

**Output:**
```text
Cannot divide by zero
```

## 7. Code Optimization

Optimization improves code efficiency and reduces unnecessary operations.

**Example:**
```python
numbers = [10, 20, 30, 40, 50]

total = sum(numbers)

print("Total:", total)
```

Using Python's built-in `sum()` function makes the code shorter and easier to maintain.

## 8. Time and Space Complexity Analysis

| Program | Time Complexity | Space Complexity |
|---|---|---|
| Python – Largest Number | O(n) | O(1) |
| C – Largest of Three | O(1) | O(1) |
| Java – Even or Odd | O(1) | O(1) |

**Explanation:**
- O(1): Constant time complexity.
- O(n): Time increases with the input size.
- O(1) space: Uses constant extra memory.

## 9. Unit Testing

Unit testing checks whether a program produces the expected output for different inputs.

**Python Example:**
```python
def find_largest(numbers):
    return max(numbers)

assert find_largest([10, 20, 30]) == 30
assert find_largest([5, 2, 1]) == 5
assert find_largest([-5, -2, -10]) == -2

print("All test cases passed!")
```

**Output:**
```text
All test cases passed!
```

## 10. Manual Coding vs AI-Assisted Coding

| Comparison | Manual Coding | AI-Assisted Coding |
|---|---|---|
| Code Generation | Written manually | Generated using AI prompts |
| Time | May take more time | Usually faster |
| Debugging | Manual error detection | AI suggests corrections |
| Learning | Improves problem-solving | Helps understand concepts |
| Optimization | Requires manual analysis | AI suggests improvements |
| Accuracy | Depends on programmer | Requires verification |

## 11. Advantages of AI-Assisted Programming

1. Reduces programming time.
2. Helps beginners understand coding concepts.
3. Identifies errors and suggests solutions.
4. Generates test cases.
5. Suggests code optimization techniques.
6. Improves programming productivity.

## 12. Limitations of AI-Assisted Programming

1. AI may generate incorrect code.
2. Generated code may contain bugs.
3. AI-generated solutions require testing.
4. Complex programs may need manual corrections.
5. Developers must understand the generated code.

## 13. Result

Successfully generated Python, C, and Java programs using AI tools. Identified and corrected programming errors, optimized code, analyzed time and space complexity, and generated unit test cases.

The exercise demonstrated the advantages and limitations of AI-assisted programming compared with manual coding.

## 14. Conclusion

AI-assisted programming makes software development faster and easier. AI tools help programmers generate code, debug errors, optimize solutions, and create test cases. However, programmers must understand, verify, and test AI-generated code before using it in real-world projects.

**AI is a programming assistant, not a replacement for programming knowledge.**



# Result: The corresponding Prompt is executed successfully.
