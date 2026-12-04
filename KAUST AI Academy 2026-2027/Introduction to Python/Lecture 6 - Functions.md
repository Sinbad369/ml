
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


