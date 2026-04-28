# Python Dictionary (Easy Study Format)

Use this format for every entry:
- **Title/Comment** (what topic this is)
- **Code** (the Python code)
- **Definition** (plain meaning)
- **Example** (real use)

---

## A) Core Symbols

### 1) Assignment
- **Code:** `=`
- **Definition:** Store a value in a variable.
- **Example:** `name = "Henry"`

### 2) Equality Check
- **Code:** `==`
- **Definition:** Compare two values. Returns `True` or `False`.
- **Example:** `age == 18`

### 3) Not Equal
- **Code:** `!=`
- **Definition:** Check if values are different.
- **Example:** `status != "done"`

### 4) Greater / Less
- **Code:** `>`, `<`, `>=`, `<=`
- **Definition:** Compare numbers or comparable values.
- **Example:** `score >= 90`

### 5) Math Operators
- **Code:** `+`, `-`, `*`, `/`, `//`, `%`, `**`
- **Definition:** Add, subtract, multiply, divide, floor-divide, remainder, power.
- **Example:** `2 ** 3` gives `8`

### 6) Block Starter
- **Code:** `:`
- **Definition:** Starts an indented code block.
- **Example:** `if x > 0:`

### 7) Parentheses
- **Code:** `()`
- **Definition:** Call functions or group expressions.
- **Example:** `print("Hello")`

### 8) Brackets
- **Code:** `[]`
- **Definition:** Create list or access by index.
- **Example:** `nums = [10, 20, 30]`, `nums[0]`

### 9) Curly Braces
- **Code:** `{}`
- **Definition:** Create dictionary or set.
- **Example:** `user = {"name": "Henry"}`

### 10) Dot Access
- **Code:** `.`
- **Definition:** Access method or attribute.
- **Example:** `"hello".upper()`

### 11) Comment
- **Code:** `#`
- **Definition:** Python ignores text after this on that line.
- **Example:** `# this is a comment`

---

## B) Core Keywords

### 12) Condition Start
- **Code:** `if`
- **Definition:** Run code only if condition is true.
- **Example:** `if total > 0:`

### 13) Another Condition
- **Code:** `elif`
- **Definition:** Check another condition if previous was false.
- **Example:** `elif total == 0:`

### 14) Fallback
- **Code:** `else`
- **Definition:** Run when all previous conditions are false.
- **Example:** `else:`

### 15) Loop Over Items
- **Code:** `for`
- **Definition:** Repeat for each item.
- **Example:** `for n in nums:`

### 16) Loop By Condition
- **Code:** `while`
- **Definition:** Repeat while condition is true.
- **Example:** `while count < 5:`

### 17) Stop Loop
- **Code:** `break`
- **Definition:** Exit loop immediately.
- **Example:** `if done: break`

### 18) Skip One Turn
- **Code:** `continue`
- **Definition:** Skip rest of current loop iteration.
- **Example:** `if n < 0: continue`

### 19) Empty Placeholder
- **Code:** `pass`
- **Definition:** Do nothing (placeholder).
- **Example:** `if debug: pass`

### 20) Make Function
- **Code:** `def`
- **Definition:** Define a function.
- **Example:** `def greet(name):`

### 21) Send Back Value
- **Code:** `return`
- **Definition:** Output value from function.
- **Example:** `return x + y`

### 22) Make Class
- **Code:** `class`
- **Definition:** Define object blueprint.
- **Example:** `class User:`

### 23) Handle Errors
- **Code:** `try / except / finally`
- **Definition:** Run risky code and catch errors safely.
- **Example:** `try: x = int(text) except ValueError: x = 0`

### 24) Import Code
- **Code:** `import`, `from ... import ...`, `as`
- **Definition:** Bring external module/code into file.
- **Example:** `import math`, `from math import sqrt as s`

---

## C) Functions You Use Every Day

### 25) Output
- **Code:** `print(value)`
- **Definition:** Show value in terminal.
- **Example:** `print("Hello")`

### 26) User Input
- **Code:** `input("prompt")`
- **Definition:** Read keyboard input as text.
- **Example:** `name = input("Name: ")`

### 27) Length
- **Code:** `len(item)`
- **Definition:** Count number of elements/chars.
- **Example:** `len("python")` gives `6`

### 28) Type Check
- **Code:** `type(x)`, `isinstance(x, T)`
- **Definition:** Inspect or verify data type.
- **Example:** `isinstance(5, int)`

### 29) Convert Types
- **Code:** `int()`, `float()`, `str()`, `bool()`
- **Definition:** Change data from one type to another.
- **Example:** `int("42")` gives `42`

### 30) Useful Aggregates
- **Code:** `sum()`, `max()`, `min()`, `sorted()`
- **Definition:** Basic numeric/list operations.
- **Example:** `sum([1, 2, 3])` gives `6`

---

## D) Strings, Indexing, Slicing

### 31) Index
- **Code:** `text[0]`, `text[-1]`
- **Definition:** First and last character.
- **Example:** `"python"[0]` gives `"p"`

### 32) Slice
- **Code:** `text[a:b]`, `text[a:b:c]`
- **Definition:** Take part of sequence.
- **Example:** `"python"[1:4]` gives `"yth"`

### 33) Reverse
- **Code:** `[::-1]`
- **Definition:** Reverse sequence.
- **Example:** `"abc"[::-1]` gives `"cba"`

### 34) f-String
- **Code:** `f"Hello {name}"`
- **Definition:** Put variables inside text.
- **Example:** `f"Age: {age}"`

---

## E) Comprehensions (Simple Translation)

### 35) List Comprehension
- **Code:** `[result for item in collection]`
- **Definition:** Build a list in one line.
- **Example:** `squares = [x * x for x in range(5)]`

### 36) List Comprehension + Filter
- **Code:** `[result for item in collection if condition]`
- **Definition:** Build list and keep only matching items.
- **Example:** `evens = [x for x in range(10) if x % 2 == 0]`

### 37) Dict Comprehension
- **Code:** `{key: value for item in collection}`
- **Definition:** Build dictionary in one line.
- **Example:** `square_map = {x: x * x for x in range(5)}`

### 38) Set Comprehension
- **Code:** `{value for item in collection}`
- **Definition:** Build set in one line (unique items).
- **Example:** `{len(w) for w in ["hi", "python", "hi"]}`

---

## F) Functions and Classes (Must Know)

### 39) Default Parameter
- **Code:** `def add(a, b=0):`
- **Definition:** Use default value if argument missing.
- **Example:** `add(5)` uses `b=0`

### 40) Many Arguments
- **Code:** `*args`, `**kwargs`
- **Definition:** Accept many positional / named arguments.
- **Example:** `def f(*args, **kwargs):`

### 41) Constructor
- **Code:** `__init__(self, ...)`
- **Definition:** Runs when object is created.
- **Example:** `u = User("Henry")`

### 42) Parent Class Call
- **Code:** `super()`
- **Definition:** Access parent class behavior.
- **Example:** `super().__init__()`

---

## G) Errors and Debugging

### 43) Common Error Names
- **Code:** `SyntaxError`, `NameError`, `TypeError`, `ValueError`, `KeyError`, `IndexError`
- **Definition:** Most common Python runtime/parse errors.
- **Example:** `int("abc")` raises `ValueError`

### 44) Raise Error
- **Code:** `raise ValueError("message")`
- **Definition:** Throw your own error.
- **Example:** `if age < 0: raise ValueError("age invalid")`

### 45) Assertion
- **Code:** `assert condition`
- **Definition:** Crash if condition is false (for checks/tests).
- **Example:** `assert total >= 0`

---

## H) Files, JSON, Modules, Tools

### 46) Read File
- **Code:** `with open("a.txt", "r", encoding="utf-8") as f:`
- **Definition:** Open and close file safely for reading.
- **Example:** `data = f.read()`

### 47) Write File
- **Code:** mode `"w"` or `"a"`
- **Definition:** Overwrite or append file content.
- **Example:** `f.write("hello\n")`

### 48) JSON Read/Write
- **Code:** `json.load()`, `json.dump()`
- **Definition:** Convert JSON file <-> Python object.
- **Example:** `data = json.load(f)`

### 49) Main Entry Guard
- **Code:** `if __name__ == "__main__":`
- **Definition:** Run block only when file executed directly.
- **Example:** call `main()` inside this block.

### 50) Virtual Env + pip
- **Code:** `python -m venv .venv`, `.venv\Scripts\activate`, `pip install ...`
- **Definition:** Isolated project environment and package install.
- **Example:** `pip install requests`

### 51) Run Tests
- **Code:** `pytest`
- **Definition:** Execute test files.
- **Example:** `pytest -q`

---

## I) Quick Memory Cards

### 52) Memory Card
- **Code:** `=`
- **Definition:** store value
- **Example:** `x = 5`

### 53) Memory Card
- **Code:** `==`
- **Definition:** compare values
- **Example:** `x == 5`

### 54) Memory Card
- **Code:** `def`
- **Definition:** define function
- **Example:** `def work():`

### 55) Memory Card
- **Code:** `for`
- **Definition:** repeat over items
- **Example:** `for i in items:`

### 56) Memory Card
- **Code:** `if`
- **Definition:** decision
- **Example:** `if ok:`

---

## J) Important Libraries

### 57) OS Tools (Standard Library)
- **Code:** `import os`
- **Definition:** Work with files, folders, and environment variables.
- **Example:** `os.getenv("PATH")`

### 58) System + Python Runtime Info (Standard Library)
- **Code:** `import sys`
- **Definition:** Access Python runtime settings and arguments.
- **Example:** `sys.version`

### 59) Paths Made Easy (Standard Library)
- **Code:** `from pathlib import Path`
- **Definition:** Safer, cleaner path and file operations.
- **Example:** `Path("data.txt").exists()`

### 60) JSON (Standard Library)
- **Code:** `import json`
- **Definition:** Convert between Python objects and JSON text/files.
- **Example:** `json.loads('{"x": 1}')`

### 61) Dates and Time (Standard Library)
- **Code:** `from datetime import datetime`
- **Definition:** Create and format dates/times.
- **Example:** `datetime.now()`

### 62) Math Functions (Standard Library)
- **Code:** `import math`
- **Definition:** Math helpers like square root, ceiling, constants.
- **Example:** `math.sqrt(25)`

### 63) Random Values (Standard Library)
- **Code:** `import random`
- **Definition:** Random choices, random numbers, shuffling.
- **Example:** `random.randint(1, 10)`

### 64) Statistics Basics (Standard Library)
- **Code:** `import statistics`
- **Definition:** Mean, median, and other basic statistics.
- **Example:** `statistics.mean([2, 4, 6])`

### 65) Regular Expressions (Standard Library)
- **Code:** `import re`
- **Definition:** Pattern matching in text.
- **Example:** `re.findall(r"\d+", "a1 b22")`

### 66) HTTP Requests (Third-Party)
- **Code:** `import requests`
- **Definition:** Send web requests (GET, POST, etc.) easily.
- **Example:** `requests.get("https://api.github.com")`

### 67) Data Tables (Third-Party)
- **Code:** `import pandas as pd`
- **Definition:** Work with tables/dataframes for analysis.
- **Example:** `pd.read_csv("sales.csv")`

### 68) Numerical Computing (Third-Party)
- **Code:** `import numpy as np`
- **Definition:** Fast arrays and numeric operations.
- **Example:** `np.array([1, 2, 3])`

### 69) Plotting Charts (Third-Party)
- **Code:** `import matplotlib.pyplot as plt`
- **Definition:** Create line, bar, and other charts.
- **Example:** `plt.plot([1, 2, 3], [2, 4, 8])`

### 70) Statistical Plots (Third-Party)
- **Code:** `import seaborn as sns`
- **Definition:** Better default statistical visualizations.
- **Example:** `sns.histplot(data=values)`

### 71) Machine Learning (Third-Party)
- **Code:** `from sklearn.model_selection import train_test_split`
- **Definition:** Tools for model training, testing, metrics.
- **Example:** `train_test_split(X, y, test_size=0.2)`

### 72) Web Framework (Third-Party)
- **Code:** `from flask import Flask`
- **Definition:** Build small web APIs/apps quickly.
- **Example:** `app = Flask(__name__)`

### 73) Modern Fast API Framework (Third-Party)
- **Code:** `from fastapi import FastAPI`
- **Definition:** Build fast APIs with type hints.
- **Example:** `app = FastAPI()`

### 74) Image Processing (Third-Party)
- **Code:** `from PIL import Image`
- **Definition:** Open, edit, and save images.
- **Example:** `Image.open("photo.png")`

### 75) Testing Framework (Third-Party)
- **Code:** `import pytest`
- **Definition:** Write and run automated tests.
- **Example:** `pytest -q`

### 76) Install a Library
- **Code:** `pip install library_name`
- **Definition:** Download and install a third-party package.
- **Example:** `pip install requests`

### 77) Standard vs Third-Party
- **Code:** `import json` vs `import requests`
- **Definition:** Standard library comes with Python; third-party is installed with `pip`.
- **Example:** `json` works immediately, `requests` needs install first.
