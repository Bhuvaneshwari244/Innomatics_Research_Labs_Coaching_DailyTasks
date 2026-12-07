# 🐍 Innomatics Research Labs – Python Coaching Daily Tasks

![Python](https://img.shields.io/badge/Python-3.x-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?style=for-the-badge&logo=jupyter&logoColor=white)
![Google Colab](https://img.shields.io/badge/Google-Colab-F9AB00?style=for-the-badge&logo=googlecolab&logoColor=black)
![Programming](https://img.shields.io/badge/Programming-Python-blue?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Learning%20%26%20Practice-success?style=for-the-badge)

**Key Skills:** Python Programming | Conditional Statements | Loops | Functions | Strings | Lists | Tuples | Sets | Dictionaries | Operators | Higher-Order Functions | Problem Solving | Jupyter Notebook

---

## 📌 About This Repository

This repository contains my daily Python programming tasks and practice exercises completed as part of the **Innomatics Research Labs Coaching Program**.

The main objective of this repository is to strengthen Python programming fundamentals through hands-on coding exercises, practice questions, and problem-solving activities.

It covers essential Python concepts, including variables, operators, conditional statements, loops, functions, string manipulation, and built-in data structures.

Each notebook focuses on practicing specific concepts and applying them to programming problems.

## 🎯 Learning Objectives

- Understand Python syntax and programming fundamentals.
- Work with variables, data types, and operators.
- Apply conditional statements to solve logical problems.
- Use loops to perform repetitive operations.
- Understand loop control and jump statements.
- Create reusable functions and understand function arguments.
- Manipulate strings using built-in methods.
- Work with lists, tuples, sets, and dictionaries.
- Understand slicing and data structure operations.
- Explore higher-order functions.
- Improve logical thinking and problem-solving skills.

## 🗂️ Topics Covered

### 1. Python Fundamentals

Python is a high-level, interpreted, general-purpose programming language known for its readable syntax and wide range of applications.

**Core concepts:**
- Variables and constants
- Data types
- Type conversion
- Input and output
- Comments and indentation
- Basic syntax

**Example:**

```python
name = "Python"
version = 3

print("Language:", name)
print("Version:", version)
```

### 2. Operators

Operators are symbols or keywords used to perform operations on variables and values.

| Operator Type | Operators | Purpose |
|---|---|---|
| Arithmetic | `+`, `-`, `*`, `/`, `%`, `//`, `**` | Mathematical operations |
| Comparison | `==`, `!=`, `>`, `<`, `>=`, `<=` | Compare values |
| Logical | `and`, `or`, `not` | Combine conditions |
| Assignment | `=`, `+=`, `-=`, `*=`, `/=` | Assign and update values |
| Membership | `in`, `not in` | Check membership |
| Identity | `is`, `is not` | Check object identity |
| Bitwise | `&`, `|`, `^`, `~`, `<<`, `>>` | Bit-level operations |

**Example:**

```python
a = 10
b = 5

print(a + b)
print(a > b)
print(a == b)
print(a % b)
```

### 3. Conditional Statements

Conditional statements execute different blocks of code depending on whether a condition is true or false.

**Types:**
- `if`
- `if-else`
- `if-elif-else`
- Nested if statements

**Example:**

```python
marks = 85

if marks >= 90:
    print("Grade A")
elif marks >= 75:
    print("Grade B")
elif marks >= 50:
    print("Grade C")
else:
    print("Fail")
```

**Practical applications:** Grade calculation, eligibility checking, decision-making systems, and validation.

### 4. Loops

Loops execute a block of code repeatedly.

**Types:**

| Loop | Description |
|---|---|
| `for` loop | Iterates over a sequence or iterable |
| `while` loop | Executes while a condition remains true |

**For loop example:**

```python
for i in range(1, 6):
    print(i)
```

**While loop example:**

```python
i = 1

while i <= 5:
    print(i)
    i += 1
```

**Important concepts:**
- `range()`
- Nested loops
- Iteration
- Loop conditions
- Infinite loops

### 5. Loop Control and Jump Statements

Loop control statements change the normal execution of loops.

| Statement | Purpose |
|---|---|
| `break` | Terminates the loop |
| `continue` | Skips the current iteration |
| `pass` | Acts as a placeholder |
| `else` with loops | Executes when the loop finishes normally without a `break` |

**Example:**

```python
for i in range(1, 6):
    if i == 3:
        continue

    if i == 5:
        break

    print(i)
```

### 6. Functions

A function is a reusable block of code designed to perform a specific task.

**Types and concepts:**
- Built-in functions
- User-defined functions
- Functions with and without arguments
- Functions with return values
- Default arguments
- Keyword arguments
- Positional arguments
- Variable-length arguments
- Lambda functions
- Recursive functions

**Example:**

```python
def add_numbers(a, b):
    return a + b

result = add_numbers(10, 20)

print(result)
```

**Lambda example:**

```python
square = lambda x: x * x

print(square(5))
```

### 7. Higher-Order Functions

Higher-order functions are functions that accept other functions as arguments or return functions.

**Important functions:**

| Function | Purpose |
|---|---|
| `map()` | Applies a function to every item in an iterable |
| `filter()` | Selects items that satisfy a condition |
| `reduce()` | Combines iterable elements into a single result |
| `sorted()` | Returns a sorted list |
| `zip()` | Combines multiple iterables |
| `enumerate()` | Returns index-value pairs |

**Example:**

```python
numbers = [1, 2, 3, 4, 5]

squares = list(map(lambda x: x ** 2, numbers))

print(squares)
```

**Filter example:**

```python
numbers = [1, 2, 3, 4, 5, 6]

even_numbers = list(filter(lambda x: x % 2 == 0, numbers))

print(even_numbers)
```

### 8. String Manipulation

A string is a sequence of characters enclosed in single, double, or triple quotes.

**Important string methods:**

| Method | Purpose |
|---|---|
| `lower()` | Converts to lowercase |
| `upper()` | Converts to uppercase |
| `title()` | Converts to title case |
| `capitalize()` | Capitalizes the first character |
| `strip()` | Removes leading and trailing whitespace |
| `replace()` | Replaces a substring |
| `split()` | Splits a string into a list |
| `join()` | Joins iterable elements into a string |
| `find()` | Finds the position of a substring |
| `count()` | Counts occurrences |
| `startswith()` | Checks the starting characters |
| `endswith()` | Checks the ending characters |

**Example:**

```python
text = "python programming"

print(text.upper())
print(text.title())
print(text.replace("python", "Java"))
print(text.split())
```

### 9. List Operations and Methods

A list is an ordered, mutable collection that allows duplicate elements.

**Important list methods:**

| Method | Purpose |
|---|---|
| `append()` | Adds an element at the end |
| `extend()` | Adds multiple elements |
| `insert()` | Inserts an element at a position |
| `remove()` | Removes a specified element |
| `pop()` | Removes and returns an element |
| `sort()` | Sorts the list |
| `reverse()` | Reverses the list |
| `index()` | Returns the index of an element |
| `count()` | Counts occurrences |
| `copy()` | Creates a shallow copy |
| `clear()` | Removes all elements |

**Example:**

```python
numbers = [10, 20, 30]

numbers.append(40)
numbers.insert(1, 15)
numbers.remove(20)

print(numbers)
```

### 10. List Slicing

List slicing extracts a portion of a list using index positions.

**Syntax:**

```python
list_name[start:stop:step]
```

**Example:**

```python
numbers = [10, 20, 30, 40, 50, 60]

print(numbers[1:4])
print(numbers[:3])
print(numbers[::2])
print(numbers[::-1])
```

**Applications:** Extracting elements, reversing sequences, selecting ranges, and manipulating data.

### 11. Tuples

A tuple is an ordered, immutable collection that allows duplicate elements.

**Important methods:**
- `count()`
- `index()`

**Example:**

```python
values = (10, 20, 30, 20)

print(values[0])
print(values.count(20))
print(values.index(30))
```

**Key difference:** Lists are mutable, whereas tuples are immutable.

### 12. Sets

A set is an unordered collection of unique elements.

**Important set methods:**

| Method | Purpose |
|---|---|
| `add()` | Adds an element |
| `update()` | Adds multiple elements |
| `remove()` | Removes an element; raises an error if absent |
| `discard()` | Removes an element without raising an error if absent |
| `pop()` | Removes and returns an arbitrary element |
| `clear()` | Removes all elements |
| `union()` | Combines sets |
| `intersection()` | Returns common elements |
| `difference()` | Returns elements in one set but not the other |
| `symmetric_difference()` | Returns elements present in either set, but not both |

**Example:**

```python
set_a = {1, 2, 3, 4}
set_b = {3, 4, 5, 6}

print(set_a.union(set_b))
print(set_a.intersection(set_b))
print(set_a.difference(set_b))
```

### 13. Dictionaries

A dictionary stores data in key-value pairs. It is mutable and maintains insertion order in modern Python.

**Important dictionary methods:**

| Method | Purpose |
|---|---|
| `keys()` | Returns dictionary keys |
| `values()` | Returns dictionary values |
| `items()` | Returns key-value pairs |
| `get()` | Retrieves a value safely |
| `update()` | Updates dictionary entries |
| `pop()` | Removes a specified key |
| `popitem()` | Removes the last inserted item |
| `setdefault()` | Returns a value or inserts a default |
| `copy()` | Creates a shallow copy |
| `clear()` | Removes all entries |

**Example:**

```python
student = {
    "name": "Alex",
    "age": 22,
    "course": "Python"
}

print(student.keys())
print(student.values())
print(student.get("name"))

student["age"] = 23

print(student)
```

## 📂 Repository Structure

The repository contains the following notebooks and practice files:

```text
Innomatics_Research_Labs_Coaching_DailyTasks/
│
├── 1/
├── Conditional_Statement_Task1.ipynb
├── Conditional_Statements_Task3.ipynb
├── Day2_Task.ipynb
├── Dictionary_Methods_Task.ipynb
├── For_Loop.ipynb
├── For_else_Jump_Statements_Tasks.ipynb
├── Functions_task.ipynb
├── Higher_order_functions_task.ipynb
├── List_Methods.ipynb
├── List_Slicing.ipynb
├── List_based_Revised_questions.ipynb
├── List_based_Revised_questions.zip
├── Operators_to_data_Structures.ipynb
├── Python_Loop_Control_Statements_Practice_Tasks.ipynb
├── String_Conditional_Statements.ipynb
├── String_Methods.ipynb
├── Tuple_Set_methods.ipynb
├── While Loop_pen&paper.pdf
├── While_loop_task.ipynb
└── list_based_revised_questions.py
```

## ⚙️ Tools Used

- **Python:** Programming language used for implementing concepts and solving exercises.
- **Jupyter Notebook:** Writing and executing Python code interactively.
- **Google Colab:** Cloud-based environment for notebook execution.
- **Visual Studio Code:** Code editing and Python development.
- **Git & GitHub:** Version control and project hosting.

## 🚀 How to Access and Run

**1. Clone the repository**

```bash
git clone https://github.com/Bhuvaneshwari244/Innomatics_Research_Labs_Coaching_DailyTasks.git
```

**2. Navigate to the repository**

```bash
cd Innomatics_Research_Labs_Coaching_DailyTasks
```

**3. Install Jupyter Notebook**

```bash
pip install notebook
```

**4. Launch Jupyter Notebook**

```bash
jupyter notebook
```

**5. Open any `.ipynb` file and execute the cells.**

Alternatively, upload the notebooks to Google Colab and run them online.

## 📈 Learning Outcomes

By completing these daily tasks, I strengthened my understanding of:

- Python syntax and programming fundamentals.
- Conditional logic and decision-making.
- Iteration using `for` and `while` loops.
- Loop control and jump statements.
- Function creation and code reusability.
- String manipulation and built-in methods.
- List operations and slicing techniques.
- Tuple and set operations.
- Dictionary methods and key-value handling.
- Higher-order functions and functional programming concepts.
- Logical thinking and problem-solving.

## 🌟 Conclusion

This repository represents my continuous learning and hands-on practice in Python programming through the Innomatics Research Labs Coaching Program.

By solving daily coding exercises and revisiting important concepts, I am building a strong foundation in Python that supports my further learning in Data Analytics, Data Science, and Machine Learning.

## 👩‍💻 Author

**Bhuvaneshwari Rebba**

Python | Data Analytics | Data Science | Machine Learning

- **GitHub:** [Bhuvaneshwari244](https://github.com/Bhuvaneshwari244)
- **Repository:** [Innomatics Research Labs – Coaching Daily Tasks](https://github.com/Bhuvaneshwari244/Innomatics_Research_Labs_Coaching_DailyTasks)

---

⭐ If you find this repository helpful, feel free to explore the notebooks and practice the exercises.

**Thank you to Innomatics Research Labs for providing a learning environment to strengthen my Python programming skills!**
