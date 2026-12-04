

> [!info] 1. `input()` & Type Conversion
> - **`input(prompt)` ALWAYS returns a `str`**—even when the user types numbers (`"25"`).
> - Convert explicitly before doing math or numeric comparisons: `age = int(input("Age: "))` or `price = float(input("Price: "))`.
> - Clean user text immediately with `.strip()` (removes accidental leading/trailing spaces) and `.lower()` (for case-insensitive checks like `"yes"` vs `"YES"`).

> [!important] 2. `if`, `elif`, `else` & Indentation
> - **Indentation defines blocks:** Python uses **4 spaces** (no curly braces `{}`) after a colon `:` to group code inside a branch. Mixing tabs and spaces or misaligning lines causes an `IndentationError`.
> - **Top-to-bottom mutual exclusion:** In an `if` / `elif` / `else` chain, Python checks conditions from top to bottom, runs **only the FIRST `True` branch**, and skips all remaining `elif` and `else` blocks!
> - **Order matters:** Put the **most specific / strictest** condition first (e.g., check `score >= 90` before `score >= 60`, otherwise `95` matches `>= 60` first and never reaches `>= 90`).
> - **`if` vs `elif` trap:** Two consecutive `if` statements evaluate **independently** (both can run), whereas `if` + `elif` are mutually exclusive (at most one runs).

> [!example] 3. Comparison & Boolean Operators (`and`, `or`, `not`)
> - **Comparisons:** `==` (equal), `!=` (not equal), `<`, `<=`, `>`, `>=` (also supports chained comparisons like `18 <= age <= 65`).
> - **Operator Precedence (Highest $\to$ Lowest):** `not` $\to$ `and` $\to$ `or` (use parentheses `(...)` whenever mixing `and` and `or`!).
> - **Truth Tables:**
>   - `A and B` $\to$ `True` **only** if **both** `A` and `B` are truthy.
>   - `A or B` $\to$ `True` if **at least one** of `A` or `B` is truthy.
>   - `not A` $\to$ flips truthy to `False` and falsy to `True`.

> [!warning] 4. Short-Circuit Evaluation (Guard Pattern)
> - Python stops evaluating a boolean expression **the instant the final outcome is guaranteed**:
>   - **`False and <anything>`** $\to$ immediately stops and returns the left operand (`False` / falsy) without evaluating the right side!
>   - **`True or <anything>`** $\to$ immediately stops and returns the left operand (`True` / truthy) without evaluating the right side!
> - **Why exams love this (Guard Clauses):** Putting the safety check on the **left** prevents crashes on the right:
>   - `if count > 0 and (total / count) > 50:` (if `count == 0`, Python short-circuits and never divides by zero!).
>   - `if len(items) > 0 and items[0] == "A":` (never triggers `IndexError` on an empty list!).

> [!abstract] 5. Truthiness & Falsiness
> - **The Falsy Values (treated as `False` in `if`):**
>   - `False`, `None`
>   - Zero numbers: `0`, `0.0`
>   - Empty containers/strings: `""`, `[]`, `()`, `{}`, `set()`
> - **Everything else is Truthy** (including negative numbers like `-1`, `"False"`, `"0"`, and whitespace strings like `" "` unless stripped!).
> - **Check `None` with `is None`:** Use `if x is None:` rather than `if not x:` when you need to tell `None` apart from `0` or `""`.

> [!tip] 6. Clean Input Validation Pattern (Guard Clauses)
> - Validate bad input **early** and exit/reject before running main logic (avoids deep "arrow-head" nested `if`s):
> ```python
> raw = input("Enter age: ").strip()
> if not raw.isdigit():
>     print("Invalid: must be a positive whole number")
> else:
>     age = int(raw)
>     if age < 0 or age > 120:
>         print("Invalid age range")
>     else:
>         print(f"Valid age: {age}")
> ```

### Question 1 ([Assessment] Conditions: Making Decisions in Code)
Which indentation habit follows the lecture's advice and works in Python?

- Indent the first body line by four spaces and the next by two
- Mix tabs and spaces, since Python treats them as equal
- Leave one-line bodies unindented; Python indents them for you
- Use four spaces per level, the same way throughout the code ✅

![](../../00-Attachments/Pasted%20image%2020261204151157.png)

> [!info] Rule
> Python defines code blocks strictly by **consistent indentation**—every statement inside the same block must align at the exact same column, and the PEP 8 standard is **4 spaces per indentation level** throughout the entire file.

> [!example] Whiteboard / Trap Check
> - **Option 1** (`Indent the first body line by four spaces and the next by two`) immediately crashes with `IndentationError: unindent does not match any outer indentation level` because lines inside the same block must share the exact same indentation width.
> - **Option 2** (`Mix tabs and spaces, since Python treats them as equal`) is false—Python 3 explicitly forbids mixing tabs and spaces in the same block (`TabError: inconsistent use of tabs and spaces in indentation`).
> - **Option 3** (`Leave one-line bodies unindented; Python indents them for you`) triggers `IndentationError: expected an indented block` after a colon `:`.

> [!tip] Mnemonic: "4 Spaces Per Floor, Plumb Straight Down!"
> Every colon `:` starts a new floor indented by **4 spaces**—every line on that floor must line up along the exact same vertical wall, with zero mixed tabs or shifting widths!

> [!example] Code Examples (Good vs. Crashes)
> **✅ Valid — Consistent 4 spaces per level:**
> ```python
> age = 20
> if age >= 18:
>     print("Access granted")    # 4 spaces
>     if age >= 21:
>         print("Full access")   # 8 spaces (4 + 4)
> ```
>
> **❌ Option 1 Trap — Shifting indent widths (`IndentationError`):**
> ```python
> if age >= 18:
>     print("Line 1")            # 4 spaces
>   print("Line 2")              # 2 spaces -> IndentationError!
> ```
>
> **❌ Option 3 Trap — Unindented body (`IndentationError`):**
> ```python
> if age >= 18:
> print("Line 1")                # 0 spaces -> IndentationError: expected an indented block!
> ```

> [!tip] Mnemonic: "4 Spaces Per Floor, Plumb Straight Down!"
> Every colon `:` starts a new floor indented by **4 spaces** (`Level 1 = 4`, `Level 2 = 8`)—every line on that floor must line up along the exact same vertical wall, with zero mixed tabs or shifting widths!


### Question 2 ([Assessment] Conditions: Making Decisions in Code)
The user presses Enter without typing anything, so `name` is an empty string. What does this code print?
```python
name = input("Name: ")
if len(name) > 0 and name[0] == "A":
    print("Starts with A")
else:
    print("Does not start with A")
```

- Nothing is printed
- Starts with A
- Does not start with A ✅
- An `IndexError` is raised

![](../../00-Attachments/Pasted%20image%2020261204151555.png)

> [!info] Rule
> **Short-circuit evaluation with `and`:** Python evaluates `left and right` from left to right and **stops immediately if the left side is `False`**, never running the right side:
> - When `name = ""`, `len(name) > 0` evaluates to `0 > 0` $\to$ **`False`**.
> - Because `False and <anything>` is guaranteed to be `False`, Python skips `name[0] == "A"` completely (preventing an `IndexError`) and jumps straight to the `else` branch, printing **`Does not start with A`**.

> [!example] Whiteboard / Trap Check
> - **Option 1** (`Nothing is printed`) ignores the `else:` block, which always runs whenever the `if` condition evaluates to `False`.
> - **Option 2** (`Starts with A`) would only print if `name` had at least one character starting with `"A"`.
> - **Option 4** (`An IndexError is raised`) is the classic trap—`""[0]` *would* raise an `IndexError` if evaluated, or if the order were reversed (`name[0] == "A" and len(name) > 0`), but putting `len(name) > 0` on the **left** guards the right side via short-circuiting!

> [!tip] Mnemonic: "`False and ...` Slams the Door Before the Right Side Runs!"
> Think of `len(name) > 0` as a security guard standing in front of `name[0]`: when `name` is empty (`False`), the guard locks the door immediately so Python never steps onto the `name[0]` landmine!


### Question 3 ([Assessment] Conditions: Making Decisions in Code)
Which line reads a whole number typed by the user so that it can be used in arithmetic?

- `n = input("Number: ")`
- `n = int("Number: ")`
- `n = int(input("Number: "))` ✅
- `n = input(int("Number: "))`

> [!info] Rule
> **`input(prompt)` ALWAYS returns a `str`**, even when the user types digits like `"42"`. Wrapping `input()` inside **`int(...)`** (`n = int(input("Number: "))`) converts that returned string into an integer (`int`) so it can be used directly in arithmetic (`n + 1`, `n * 2`, etc.).

> [!example] Whiteboard / Trap Check
> - **`n = input("Number: ")`** leaves `n` as a string (`"42"`), so arithmetic like `n + 1` raises a `TypeError`[cite: 19].
> - **`n = int("Number: ")`** never prompts the user and immediately crashes with `ValueError: invalid literal for int() with base 10: 'Number: '`[cite: 19].
> - **`n = input(int("Number: "))`** evaluates inside-out, calling `int("Number: ")` first and crashing with the exact same `ValueError` before `input()` ever runs[cite: 19].

> [!tip] Mnemonic: "Read First (`input`), Cast Second (`int`) — Inside-Out!"
> Python evaluates nested calls from the inside out: `input("Number: ")` catches the user's text first, then the outer `int(...)` transforms that text into a real number[cite: 19]!

