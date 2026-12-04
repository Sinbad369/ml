
> [!info] 1. Defining (`def`), Parameters, & Arguments
> - **`def name(parameters):`** defines a reusable function block—**defining a function does NOT run it** until you call `name(arguments)`.
> - **Parameters vs. Arguments:**
>   - **Parameters** are the placeholder variable names in the `def` header (`def greet(name):`).
>   - **Arguments** are the actual values passed in at call time (`greet("Aisha")`).

> [!important] 2. `return` vs. `print` (The #1 Assessment Trap)
> - **`print(x)`** only displays text on screen for humans—it hands **nothing** back to your code.
> - **`return x`** sends a value back to the caller so you can store it (`ans = add(2, 3)`), combine it, or pass it to another function.
> - **Implicit `None`:** Any function without a `return` statement (or with a bare `return`) automatically returns **`None`**.
> - **Multiple return values:** `return low, high` packs values into a **tuple** `(low, high)` that can be unpacked: `a, b = get_bounds(nums)`.
> ```python
> def show_double(n):
>     print(n * 2)      # Displays 10, returns None!
>
> x = show_double(5)    # x is None! (x + 1 -> TypeError)
>
> def double(n):
>     return n * 2      # Sends 10 back to caller
>
> y = double(5)         # y is 10! (y + 1 -> 11)
> ```

> [!danger] 3. Why `scores = scores.sort()` Loses Your List
> - **In-place mutating methods** (`list.sort()`, `list.append()`, `list.reverse()`) modify the list directly and **return `None`**.
> - Assigning `scores = scores.sort()` overwrites your `scores` variable with **`None`**!
> ```python
> # ❌ Bad (wipes out your list!)
> scores = [88, 95, 72]
> scores = scores.sort()   # scores is now None!
>
> # ✅ Good (call .sort() by itself, OR use sorted())
> scores.sort()            # Mutates scores in place -> [72, 88, 95]
> ordered = sorted(scores) # Returns a NEW sorted list without touching original
> ```

> [!example] 4. Positional, Keyword, & Default Arguments
> - **Positional arguments:** Matched by order (`power(2, 3)` $\to$ `base=2, exp=3`).
> - **Keyword arguments:** Matched by parameter name (`power(exp=3, base=2)`). Positional arguments must always come **before** keyword arguments in a call!
> - **Default arguments:** Optional parameters with fallback values (`def greet(name, msg="Hi"):`). In `def`, parameters with defaults must come **after** required parameters.
> - **Mutable default trap:** Never write `def add(item, items=[]):`—the same default list is shared across every call! Use `items=None` instead.

> [!warning] 5. Passing Lists (Mutability) & Local Scope
> - **Passing a list passes a reference to the SAME list object:**
>   - Mutating it inside the function (`items.append(99)` or `items[0] = 99`) **changes the caller's list** too!
>   - Reassigning the parameter name (`items = [1, 2]`) only rebinds the local variable and leaves the caller's list untouched.
> - **Local Scope:** Variables created inside a function (including parameters) exist **only while that function runs** and disappear when it returns.
>   - Reading a global variable inside a function works, **assigning** to it (`count = count + 1`) creates a local variable and raises **`UnboundLocalError`** unless passed in as a parameter and returned.

> [!tip] 6. Composing Small, Single-Job Functions
> - Each function should do **one focused job**, take inputs via **parameters**, and hand output back via **`return`** (keep `print()` at the outer caller level so helpers stay reusable and testable).


### Question 1 ([Assessment] Functions)
In this recursive function, what is the job of the lines `if n == 1:` and `return 1`?
```python
def factorial(n):
    if n == 1:
        return 1
    return n * factorial(n - 1)
```

- They are optional and only make the function run faster
- They check that `n` is a valid number before it is used
- They make the function return `1` for every value of `n`
- They stop the function from calling itself forever ✅

![](../../00-Attachments/Pasted%20image%2020261204221004.png)

> [!info] Rule
> Every recursive function needs a **base case** (`if n == 1: return 1`)—a stopping condition that returns a known answer directly without making another recursive call. Without a base case, `factorial(n)` keeps calling `factorial(n - 1)` indefinitely (`1`, `0`, `-1`, `-2`...) until Python crashes with `RecursionError: maximum recursion depth exceeded`.

> [!example] Call Stack Trace (`factorial(4)`)
> **✅ With Base Case (`stops at n == 1 and unwinds`):**
> ```python
> factorial(4)
>   -> 4 * factorial(3)
>     -> 3 * factorial(2)
>       -> 2 * factorial(1)
>         -> returns 1        # Base case stops recursion!
>       -> 2 * 1 = 2
>     -> 3 * 2 = 6
>   -> 4 * 6 = 24
> ```
>
> **❌ Without Base Case (`infinite recursion -> RecursionError`):**
> ```python
> def broken_factorial(n):
>     return n * broken_factorial(n - 1)   # Never stops -> crashes!
> ```

> [!tip] Mnemonic: "Base Case = The Brakes on Recursion!"
> A recursive function without `if n == 1: return 1` is a car with no brakes—it keeps calling itself downhill forever until it crashes (`RecursionError`)!


### Question 2 ([Assessment] Functions)
What does this code print? (Each option lists the printed lines in order.)
```python
def check_age(age):
    if age < 0:
        return "Not a valid age"
    return "Age accepted"
print(check_age(-3))
print(check_age(0))
```

- `Age accepted` and `Age accepted`
- `Age accepted` and `Not a valid age`
- `Not a valid age` and `Not a valid age`
- `Not a valid age` and `Age accepted` ✅

![](../../00-Attachments/Pasted%20image%2020261204221203.png)

> [!info] Rule
> **`return` immediately exits the function** (acting as an early exit / guard clause)—if `age < 0` is `True`, Python returns `"Not a valid age"` right away and never reaches the second `return`. Also note strict `< 0`: `0 < 0` is `False`!

> [!example] Call-by-Call Trace
> - **`check_age(-3)`:** `-3 < 0` is `True` $\to$ immediately executes `return "Not a valid age"` and exits $\to$ prints **`Not a valid age`**.
> - **`check_age(0)`:** `0 < 0` is `False` $\to$ skips the `if` block and reaches `return "Age accepted"` $\to$ prints **`Age accepted`**.
> - **Boundary Trap (`Option 3`):** Treating `0` as `< 0` (confusing `< 0` with `<= 0`) would falsely give `"Not a valid age"` twice.

> [!tip] Mnemonic: "`return` Exits on the Spot — And `0` Is Not `< 0`!"
> Once a `return` executes, the function is done immediately—and since `0` is not strictly less than `0`, the second call sails right past the `if` guard to `"Age accepted"`!


### Question 3 ([Assessment] Functions)
In a Colab notebook, cell 1 defines a function `total` and cell 2 calls it. In a fresh session, a student runs only cell 2. What happens?

- Cell 2 raises a `NameError` ✅
- Cell 2 runs but prints `None`
- Cell 2 works, because cell 1 is above it in the notebook
- Colab runs cell 1 first on its own, then cell 2

![](../../00-Attachments/Pasted%20image%2020261204221337.png)

> [!info] Rule
> **Notebooks execute cells strictly in the order you run them—NOT automatically from top to bottom.** `def total(...):` binds the name `total` in Python's memory **only when cell 1 is actually executed**. In a fresh session where cell 1 has never been run, calling `total(...)` in cell 2 raises `NameError: name 'total' is not defined`.

> [!example] Whiteboard / Trap Check
> - **Cell 2 runs but prints `None`:** False—`None` is returned when a defined function lacks a `return` statement, whereas calling an undefined name crashes immediately with `NameError`.
> - **Cell 2 works, because cell 1 is above it in the notebook:** Classic notebook trap—visual position on the page means nothing to the Python kernel until you explicitly run cell 1 (or click **Run all**).
> - **Colab runs cell 1 first on its own, then cell 2:** False—clicking Run on a single cell executes *only* that cell.

> [!tip] Mnemonic: "Code on Screen ≠ Code in Memory — Run `def` Before You Call It!"
> Until cell 1 is executed, Python doesn't know `total` exists—calling it in cell 2 immediately triggers `NameError: name 'total' is not defined`!


### Question 4 ([Assessment] Functions)
What does this code print?
```python
def reset(items):
    items = []
data = [1, 2, 3]
reset(data)
print(data)
```

- `[1, 2, 3]` ✅
- `None`
- `[]`
- It raises a `NameError`

> [!info] Rule
> **Reassigning a parameter (`items = []`) only rebinds the local variable inside the function—it does NOT modify the caller's list (`data`).** Both `items` and `data` initially point to `[1, 2, 3]`, then `items = []` points `items` to a brand-new empty list while `data` remains untouched as `[1, 2, 3]`.

> [!example] Rebinding (`=`) vs. In-Place Mutation (`.clear()`)
> **✅ Actual Code (Rebinding `=` leaves `data` unchanged):**
> ```python
> def reset(items):
>     items = []         # Rebinds local 'items' only; caller's 'data' still points to [1, 2, 3]
> data = [1, 2, 3]
> reset(data)            # Returns None, which is ignored here
> print(data)            # Prints [1, 2, 3]
> ```
>
> **⚠️ Trap Comparison (Why `None` and `[]` are wrong):**
> - **`None` (Option 2 Trap):** `reset(data)` *returns* `None`, so `print(reset(data))` would print `None`—but the code calls `reset(data)` on its own line and then runs `print(data)`!
> - **`[]` (Option 3 Trap):** Would only print `[]` if the function mutated the shared list in place via `items.clear()` instead of reassigning `items = []`.

> [!tip] Mnemonic: "`items = []` Gives the Local Label a New Box; `items.clear()` Empties the Shared Box!"
> Reassignment (`=`) never changes what `data` points to outside the function—so `print(data)` still prints **`[1, 2, 3]`**!


![](../../00-Attachments/Pasted%20image%2020261204221611.png)


### Question 5 ([Assessment] Functions)
Which definition makes `result = greet("Aisha")` store the string `"Hello Aisha"` in `result`?

- `def greet(name): print("Hello " + name)`
- `def greet(name): print("Hello " + name)` followed by `return`
- `def greet(name): return "Hello " + name` ✅
- `def greet(name): "Hello " + name`

![](../../00-Attachments/Pasted%20image%2020261204221842.png)

> [!info] Rule
> To store a function's output in a variable (`result = greet("Aisha")`), the function must explicitly send the value back with **`return`**. Without a `return <value>` statement, Python automatically returns **`None`**.

> [!example] Whiteboard / Trap Check
> - **Option 1 (`print("Hello " + name)`):** Displays `"Hello Aisha"` on screen, then implicitly returns `None` $\to$ `result` becomes `None`.
> - **Option 2 (`print(...)` + bare `return`):** A bare `return` with no expression also returns `None` $\to$ `result` becomes `None`.
> - **Option 4 (`"Hello " + name` alone):** Evaluates the string and immediately discards it (functions do *not* implicitly return their last expression in Python) $\to$ `result` becomes `None`.

> [!tip] Mnemonic: "No `return` = `None` Returned!"
> `print()` shows text to the user, and a bare expression gets thrown away—only **`return "Hello " + name`** hands the string back to be saved in `result`!


### Question 6 ([Assessment] Functions)
One function named `process` computes the average of a list of marks, picks a letter grade, and prints a full report. What is the recommended improvement?

- Add more parameters so it can handle every case
- Rename it `process_all` so the name covers each job
- Keep one function, so all the code stays in one place
- Split it into smaller functions that each do one job ✅

![](../../00-Attachments/Pasted%20image%2020261204222010.png)

> [!info] Rule
> **Single Responsibility / Composing Small Functions:** Each function should perform **one clear, well-named task** and `return` its result—making individual pieces easy to read, test, debug, and reuse independently without dragging along unrelated `print()` side effects.

> [!example] Code Refactoring (Good vs. Monolithic)
> **❌ Bad (One giant `process` function doing 3 unrelated jobs):**
> ```python
> def process(marks):
>     avg = sum(marks) / len(marks)
>     grade = "A" if avg >= 90 else "B"
>     print(f"Avg: {avg}, Grade: {grade}")   # Tied to printing; can't reuse avg or grade alone!
> ```
>
> **✅ Good (Three focused, reusable functions composed together):**
> ```python
> def compute_average(marks):
>     return sum(marks) / len(marks)
>
> def get_letter_grade(avg):
>     return "A" if avg >= 90 else "B"
>
> def print_report(marks):
>     avg = compute_average(marks)
>     grade = get_letter_grade(avg)
>     print(f"Avg: {avg}, Grade: {grade}")
> ```

> [!tip] Mnemonic: "One Function = One Verb!"
> Vague names like `process` or `process_all` are a red flag that a function is doing too much—split it into focused helpers (`compute_average`, `get_letter_grade`, `print_report`) so each piece does **one job** cleanly!


### Question 7 ([Assessment] Functions)
What does this code print?
```python
def describe(name, city, age):
    print(name, city, age)
describe("Sara", age=20, city="Abha")
```

- `Sara Abha 20` ✅
- It raises a `TypeError`
- It raises a `SyntaxError`
- `Sara 20 Abha`

![](../../00-Attachments/Pasted%20image%2020261204222144.png)

> [!info] Rule
> **Mixing positional and keyword arguments:** Positional arguments come first and bind left-to-right (`"Sara"` $\to$ `name`), while keyword arguments match parameters **by name in any order** (`age=20` $\to$ `age`, `city="Abha"` $\to$ `city`). Then `print(name, city, age)` prints the parameters in the order listed inside `print(...)`: **`Sara Abha 20`**.

> [!example] Call Binding & Trap Check
> - **Parameter binding at call time:**
>   - `"Sara"` (1st positional) $\to$ `name = "Sara"`
>   - `age=20` (keyword) $\to$ `age = 20`
>   - `city="Abha"` (keyword) $\to$ `city = "Abha"`
> - **`Sara 20 Abha` (Option 4 Trap):** Confuses the order passed in `describe(...)` with the order printed in `print(name, city, age)`.
> - **`SyntaxError` / `TypeError` (Options 2 & 3 Traps):** Only occurs if a positional argument comes *after* a keyword argument (`describe(age=20, "Sara", "Abha")`) or a parameter is assigned twice.

> [!tip] Mnemonic: "Positional Fills Left-to-Right First; Keywords Match Names in Any Order!"
> Because `city="Abha"` and `age=20` are matched by name, `print(name, city, age)` still outputs **`Sara Abha 20`**!


### Question 8 ([Assessment] Functions)
A built-in function such as `round()` can be used as a “black box”. What does a user need to know to use such a function?

- The exact lines of code written inside the function
- What it takes in, what it returns, and what it does ✅
- The names of the variables used inside the function
- How many times the function has been called so far

![](../../00-Attachments/Pasted%20image%2020261204222352.png)

> [!info] Rule
> **Black-box abstraction:** To call a function, you only need to know its **interface**—**what inputs (arguments) it expects, what output (`return` value) it produces, and what behavior/purpose it performs**. Internal implementation details (the exact lines of code and local variable names inside the body) are hidden and irrelevant to the caller.

> [!example] Black-Box Interface in Practice (`round()`)
> **✅ What you need to know (the contract/interface):**
> ```python
> # Inputs: a number (and optional ndigits)
> # Behavior: rounds the number to the given precision
> # Output: returns the rounded number
> price = round(3.14159, 2)   # -> 3.14 (works without ever seeing round's C source code!)
> ```
>
> **❌ Distractor Traps:**
> - **Exact lines of code / internal variable names (Options 1 & 3):** Violate abstraction—internal code and local variables live in local scope and can change completely without breaking callers as long as inputs/outputs stay the same.
> - **How many times it has been called (Option 4):** Irrelevant—pure functions like `round()` depend only on the arguments passed into the current call.

> [!tip] Mnemonic: "Black Box = Inputs In, Behavior Inside, Output Out!"
> You don't need to open the hood to drive a car—just know what goes in (parameters), what it does, and what comes back (`return`)!


### Question 9 ([Assessment] Functions)
What does this code print?
```python
def average(a, b, c):
    return (a + b + c) / 3
print(round(average(88, 92, 79), 1))
```

- `86.3` ✅
- `86`
- `259`
- `86.33`

![](../../00-Attachments/Pasted%20image%2020261204222601.png)

> [!info] Rule
> **Nested function calls evaluate from the inside out:**
> 1. `average(88, 92, 79)` sums the three numbers (`88 + 92 + 79 = 259`) and divides by `3`, returning `86.33333333333333`.
> 2. `round(number, 1)` rounds that float to **1 decimal place** (`ndigits=1`), returning **`86.3`**.
> 3. `print(...)` outputs **`86.3`**.

> [!example] Step-by-Step Trace & Trap Check
> - **Inner call (`average(88, 92, 79)`):** `(88 + 92 + 79) / 3 = 259 / 3 = 86.3333...`
> - **Outer call (`round(86.3333..., 1)`):** Second argument `1` specifies 1 digit after the decimal point $\to$ **`86.3`**.
> - **Distractor Traps:**
>   - `86` would happen only if the `, 1` argument were omitted (`round(86.3333...)` rounds to the nearest integer).
>   - `259` forgets the `/ 3` division inside `average()`.
>   - `86.33` would happen only if the second argument were `2` (`round(..., 2)`).

> [!tip] Mnemonic: "Evaluate Inside Out — And Check `round`'s Second Argument!"
> `average()` hands `86.333...` straight into `round(..., 1)`, which trims it to **1 decimal place** (`86.3`)!

### Question 10 ([Assessment] Functions)
What does this code print? (Each option lists the printed lines in order.)
```python
message = "global message"
def show():
    message = "local message"
    print(message)
show()
print(message)
```

- `local message` and `global message` ✅
- `local message` and `local message`
- `global message` and `global message`
- `global message` and `local message`

![](../../00-Attachments/Pasted%20image%2020261204222758.png)

> [!info] Rule
> **Local scope vs. global scope (LEGB rule):** Assigning `message = "local message"` inside `show()` creates a **brand-new local variable** that shadows the global `message` only while `show()` is running—leaving the outer global `message` completely untouched.

> [!example] Execution Order & Scope Trace
> - **`show()` runs first:**
>   1. Creates a local variable `message = "local message"`.
>   2. `print(message)` resolves `message` in local scope first $\to$ prints **`local message`**.
>   3. `show()` exits and destroys its local scope.
> - **`print(message)` runs second (at module level):**
>   - Reads the untouched global variable $\to$ prints **`global message`**.
> - **Distractor Traps:**
>   - `local message` and `local message` would only happen if `global message` were explicitly declared inside `show()`.
>   - `global message` and `local message` reverses the execution order (`show()` is called *before* the outer `print(message)`).

> [!tip] Mnemonic: "What Happens in `show()` Stays in `show()`!"
> Assigning `message = ...` inside a function creates a temporary local variable that vanishes when the function ends—leaving the outer global `message` untouched!


