# Day-23-Find-Odd-Numbers
Day 23/100 - Python Program to Print All Odd Numbers in a given Range

# Find Odd Numbers in a Range
A program to find and display all odd numbers within a user-defined range of integers.

## 📝 Description

This program prompts the user to input a starting value (`start`) and an ending value (`end`). It then iterates through all the numbers within that inclusive range to identify which ones are odd.

It accomplishes this by using a `for` loop and the modulo operator (`%`). For each number, it checks if dividing the number by 2 leaves a remainder (`num % 2 != 0`). If it does, the number is odd and is printed to the console on a single, continuous line.

---

## 🎯 Problem Statement

### Input:

* **Input 1:** An integer representing the starting value of the range (`start`).
* **Input 2:** An integer representing the ending value of the range (`end`).

### Output:

* A prefix string stating: "Odd numbers between [start] and [end] are:"
* Followed by the sequence of odd numbers found, printed on the next line (or same line depending on environment execution, but separated by spaces).

### Rules:

1. The program must accept two integer inputs from the user (`start` and `end`).
2. The program must first print the descriptive prefix string using the provided start and end values.
3. The program must use a loop to iterate from `start` up to `end` (inclusive).
4. Inside the loop, the program must evaluate the condition `num % 2 != 0` to filter out even numbers.
5. Numbers that meet this condition must be printed using the `end=" "` argument to ensure they remain on the same line separated by spaces.

---

## 💡 Examples

### Example 1

**Input:**

```
1
10

```

**Output:**

```
Odd numbers between 1 and 10 are:
1 3 5 7 9 

```

**Explanation:** The program iterates from 1 to 10. The numbers 1, 3, 5, 7, and 9 yield a remainder when divided by 2, so they are printed.

### Example 2

**Input:**

```
14
22

```

**Output:**

```
Odd numbers between 14 and 22 are:
15 17 19 21 

```

**Explanation:** The even numbers (14, 16, 18, 20, 22) are skipped, leaving only the odd numbers in the sequence.

### Example 3 (Negative Range)

**Input:**

```
-5
5

```

**Output:**

```
Odd numbers between -5 and 5 are:
-5 -3 -1 1 3 5 

```

**Explanation:** The modulo operator correctly identifies negative odd numbers as well (e.g., `-5 % 2` is non-zero).

### Example 4 (No odd numbers)

**Input:**

```
8
8

```

**Output:**

```
Odd numbers between 8 and 8 are:


```

**Explanation:** The range only contains the number 8. Since 8 is even, it is skipped. The output only displays the initial prefix string.

---

## 🚀 How to Use

1. **Clone this repository** (or save the script)
```bash
git clone https://github.com/adiaryaz/Day-23-Find-Odd-Numbers.git
cd find-odd-numbers

```


2. **Run the program**:
```bash
python main.py

```


Enter the start and end values when prompted to see the resulting sequence of odd numbers.
