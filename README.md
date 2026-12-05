# Python Fundamentals · Assignments 01–03

Solved exercises from the Python module of a data analysis course: 85 questions covering variables, type conversion, operators, conditionals, loops, strings, functions, lambdas and the `math` module. Every notebook has been run and keeps its outputs, so the answers can be read on GitHub without running anything.

![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-notebooks-F37626?logo=jupyter&logoColor=white)
![Exercises](https://img.shields.io/badge/exercises-85-2A7F8E)

![Topic coverage](docs/images/topic_coverage.png)

## Contents

- [Assignments](#assignments)
- [Sample solutions](#sample-solutions)
- [What each assignment practises](#what-each-assignment-practises)
- [Running the notebooks](#running-the-notebooks)

## Assignments

| # | Notebook | Topics | Questions |
|---|---|---|---|
| 01 | [Variables, types, operators and conditionals](assignments/01_Variables_Types_Operators_Conditionals.ipynb) | Input/output, data types, type casting, arithmetic and comparison operators, `if / elif / else` | 37 |
| 02 | [Loops and strings](assignments/02_Loops_and_Strings.ipynb) | `for` and `while`, `break` / `continue`, nested loops, patterns, string methods, f-strings | 22 |
| 03 | [Functions, lambdas and math](assignments/03_Functions_Lambda_Math.ipynb) | Parameters and return values, default arguments, local vs global scope, `lambda`, `abs`, `pow`, `math` | 26 |

## Sample solutions

**Tiered electricity bill** (Assignment 01, conditionals)

```python
units = float(input("Enter electricity units: "))

if units <= 100:
    bill = units * 5
elif units <= 200:
    bill = (100 * 5) + ((units - 100) * 7)
else:
    bill = (100 * 5) + (100 * 7) + ((units - 200) * 10)

print("Electricity Bill =", bill, "Taka")
```

**Number pattern with nested loops** (Assignment 02)

```python
for x in range(1, 6):
    for y in range(1, x + 1):
        print(y, end="")
    print()
```

```
1
12
123
1234
12345
```

**Calculator function with input checks** (Assignment 03)

```python
def calculator(a, b, operator):
    if operator == "+":
        return a + b
    elif operator == "-":
        return a - b
    elif operator == "*":
        return a * b
    elif operator == "/":
        if b == 0:
            return "Cannot divide by zero"
        return a / b
    return "Invalid operator"

print(calculator(10, 5, "/"))   # 2.0
print(calculator(10, 0, "/"))   # Cannot divide by zero
```

## What each assignment practises

**01 · Variables, types, operators, conditionals.** Reading user input and converting it to the right type; unit conversions (km to m, Celsius to Fahrenheit, minutes to hours); simple interest, circle area and BMI formulas; grading, leap-year, vowel, triangle-validity and voting-eligibility checks; a four-operation calculator.

**02 · Loops and strings.** Sums, factorials and multiplication tables; even/odd ranges; star and number patterns; controlling loops with `break` and `continue`; counting vowels, consonants, digits and words; reversing strings and testing palindromes without built-ins; a password prompt that repeats until correct.

**03 · Functions, lambdas, math.** Writing functions that print versus functions that return; default parameters; finding the largest value without `max()`; grade calculator; how a local variable shadows a global one; one-line lambdas for add, multiply, even-check and max; `math.pi`, `ceil` and `floor`.

## Running the notebooks

```bash
pip install jupyter
jupyter notebook assignments/
```

Most exercises read from `input()`, so a cell waits for you to type a value when it runs. The notebooks were written in Google Colab and run there unchanged.

## Author

**Rubina Akter Nishi** · [GitHub](https://github.com/nishichowdhury1911-cyber)

## License

MIT License (see [LICENSE](LICENSE)).
