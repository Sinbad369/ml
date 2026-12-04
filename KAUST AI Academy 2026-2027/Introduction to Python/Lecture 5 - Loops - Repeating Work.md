
## Lecture 5 – Loops: Repeating Work

> [!info] 1. `for` Loops Over Containers, `range()`, & `enumerate()`
> - **Iterating containers:** `for item in container:` visits elements directly (lists, tuples, sets, strings character-by-character). Looping over a `dict` (`for k in d:`) iterates over its **keys** by default; use `for k, v in d.items():` for key-value pairs.
> - **`range(start, stop, step)`:** Generates integers up to **`stop - 1`** (`stop` is always excluded!).
>   - `range(4)` $\to$ `0, 1, 2, 3`
>   - `range(1, 5)` $\to$ `1, 2, 3, 4`
>   - `range(10, 0, -3)` $\to$ `10, 7, 4, 1`
> - **`enumerate(iterable, start=0)`:** Yields `(index, value)` tuples cleanly without `range(len(...))`:
> ```python
> for i, name in enumerate(["Ali", "Sara"]):
>     print(i, name)   # 0 Ali, then 1 Sara
> ```

> [!important] 2. `while` Loops & Avoiding Infinite Loops
> - Repeats as long as the condition stays truthy—you **must update the loop variable** inside the body so the condition eventually becomes `False`.
> - **Infinite loop trap:**
> ```python
> # ❌ Bad (n never changes -> runs forever!)
> n = 3
> while n > 0:
>     print(n)
>
> # ✅ Good
> n = 3
> while n > 0:
>     print(n)
>     n -= 1
> ```

> [!example] 3. The Five Core Loop Patterns
> 1. **Sum (Accumulator):** Start `total = 0` **before** the loop, add `total += x` inside.
> 2. **Count:** Start `count = 0` **before** the loop, increment `count += 1` when condition matches.
> 3. **Find the Largest (Maximum):** Initialize `best = nums[0]` (not `0`, which fails if all numbers are negative!), update `if x > best: best = x`.
> 4. **Search (Flag + Early Exit):** Start `found = False`, set `found = True` and `break` as soon as target is found.
> 5. **Build a New List:** Start `result = []` **before** the loop, `result.append(...)` inside.

> [!warning] 4. `break`, `continue`, & Nested Loops
> - **`break`:** Immediately **exits the innermost loop** completely (skips all remaining iterations and any loop `else:` block).
> - **`continue`:** Immediately **skips the rest of the current iteration** and jumps to the next iteration of the innermost loop.
> - **Nested loops:** The inner loop runs **to completion** for every single iteration of the outer loop (`outer_count * inner_count` total steps).

> [!danger] 5. Silent Logic Bugs (Wrong Answer, Zero Errors)
> - **Resetting an accumulator inside the loop:** Putting `total = 0` or `result = []` *inside* the loop wipes it out on every step! Always initialize **above** the loop.
> - **Modifying a list while looping over it:** Calling `.remove()` or `.pop()` on a list inside `for x in nums:` shifts indices and **skips elements**—build a new list instead.
> - **Off-by-one errors with `range()`:** Writing `range(1, 5)` when you meant `1` through `5` inclusive (needs `range(1, 6)`).
> - **Forgetting to update a `while` counter before `continue`:** Placing `i += 1` *after* `continue` causes an infinite loop when `continue` triggers!

> [!tip] 6. List Comprehensions
> - Compact syntax for building a new list from an iterable:
> ```python
> # Transform + Filter: [expression for item in iterable if condition]
> evens_squared = [x * x for x in range(6) if x % 2 == 0]  # [0, 4, 16]
> ```


### Question 1 ([Assessment] Loops: Repeating Work)
In a nested loop, how does the inner loop run?

- Side by side with the outer loop, one step each
- Once in total, before the outer loop starts
- Once in total, after the outer loop has finished
- In full, once for every iteration of the outer loop ✅

![](../../00-Attachments/Pasted%20image%2020261204214218.png)

> [!info] Rule
> In a nested loop, the **inner loop runs completely from start to finish during every single iteration of the outer loop** (`total iterations = outer_count * inner_count`).

> [!example] Code Example (Good vs. Misconception)
> **✅ Actual Execution (`2 outer * 3 inner = 6 total runs`):**
> ```python
> for hour in range(2):          # Outer loop: 0, 1
>     for minute in range(3):    # Inner loop runs 0, 1, 2 in full each time!
>         print(hour, minute)
> # Output: (0,0), (0,1), (0,2), then (1,0), (1,1), (1,2)
> ```
>
> **❌ Option 1 Misconception ("Side by side / lockstep"):**
> - Stepping together (`(0,0)`, `(1,1)`) only happens with `zip()`, **never** with nested `for` loops.
>
> **❌ Options 2 & 3 Misconception ("Sequential / one after another"):**
> - Running once before or once after only happens when two `for` loops are unindented at the same level, not nested inside each other.

> [!tip] Mnemonic: "Hours Are the Outer Loop, Minutes Are the Inner Loop!"
> Before the hour hand moves forward by `1`, the minute hand has to complete a **full 60-minute lap**—every single hour!


### Question 2 ([Assessment] Loops: Repeating Work)
Which line, placed in the blank, makes this code print `Aisha 92` and then `Omar 78`?
```python
grades = {"Aisha": 92, "Omar": 78}
____________
    print(name, score)
```

- `for name in grades.items():`
- `for name, score in grades:`
- `for name, score in grades.keys():`
- `for name, score in grades.items():` ✅

![](../../00-Attachments/Pasted%20image%2020261204214557.png)

> [!info] Rule
> To unpack **both** the key (`name`) and value (`score`) on every iteration of a dictionary loop, you must call **`.items()`** (`for name, score in grades.items():`), which yields `(key, value)` pairs. Looping directly over `grades` or `grades.keys()` yields **only the keys** (`"Aisha"`, `"Omar"`).

> [!example] Code Examples (Good vs. Crashes)
> **✅ Good (`grades.items()` yields `(key, value)` pairs):**
> ```python
> grades = {"Aisha": 92, "Omar": 78}
> for name, score in grades.items():
>     print(name, score)   # Aisha 92, then Omar 78
> ```
>
> **❌ Option 1 Trap (`NameError: name 'score' is not defined`):**
> ```python
> for name in grades.items():
>     print(name, score)   # name becomes ("Aisha", 92), and score is never created!
> ```
>
> **❌ Options 2 & 3 Trap (`ValueError: too many values to unpack`):**
> ```python
> for name, score in grades:         # Yields "Aisha" (5 chars) -> tries to unpack 5 chars into 2 variables!
> for name, score in grades.keys():  # Same crash: yields only keys, not (key, value) pairs!
> ```

> [!tip] Mnemonic: "2 Variables Need `.items()` — 1 Variable Gets Only Keys!"
> If your `for` header unpacks **two** variables (`name, score`), you need **two** items per step—only `grades.items()` delivers `(key, value)` pairs!


### Question 3 ([Assessment] Loops: Repeating Work)
The programmer wanted to print only the final total. What does this code print?
```python
total = 0
for n in [1, 2, 3]:
    total += n
    print(total)
```

- `1`, `2` and `3`, one per line
- `6` only
- `1`, `3` and `6`, one per line ✅
- `6`, three times

![](../../00-Attachments/Pasted%20image%2020261204215221.png)

> [!info] Rule
> Because **`print(total)` is indented inside the `for` loop**, it runs on **every single iteration** instead of once at the end—printing the running cumulative sum after each element (`0+1 = 1`, `1+2 = 3`, `3+3 = 6`). To print only the final total (`6`), unindent `print(total)` to column `0` outside the loop.

> [!example] Code Examples (Good vs. Buggy Indentation)
> **❌ Buggy (`print(total)` indented inside loop $\to$ prints running totals):**
> ```python
> total = 0
> for n in [1, 2, 3]:
>     total += n
>     print(total)   # Runs 3 times: prints 1, then 3, then 6
> ```
>
> **✅ Good (`print(total)` unindented outside loop $\to$ prints final total only):**
> ```python
> total = 0
> for n in [1, 2, 3]:
>     total += n
> print(total)       # Runs once after loop finishes: prints 6
> ```

> [!tip] Mnemonic: "Indented `print()` = Live Running Commentary; Unindented `print()` = Final Scoreboard!"
> Keeping `print(total)` indented inside the loop makes Python announce the score after **every** play (`1`, `3`, `6`) instead of waiting until the game ends (`6`)!


### Question 4 ([Assessment] Loops: Repeating Work)
When this code runs, how many times does `print(value)` run, and how many times does `print()` run?
```python
grid = [[1, 2, 3], [4, 5, 6]]
for row in grid:
    for value in row:
        print(value)
    print()
```

- `6` and `1`
- `6` and `6`
- `3` and `2`
- `6` and `2` ✅

![](../../00-Attachments/Pasted%20image%2020261204215417.png)

> [!info] Rule
> **Indentation determines which loop owns each statement:**
> - `grid` has **2 rows** (`[1, 2, 3]` and `[4, 5, 6]`), so the outer loop (`for row in grid:`) runs **2 times**.
> - `print(value)` is indented **8 spaces** (inside the inner loop `for value in row:`), so it runs for every item in every row: $2 \times 3 =$ **`6` times**.
> - `print()` is indented **4 spaces** (inside the outer loop, *after* the inner loop finishes), so it runs once per row: **`2` times**.

> [!example] Code Examples (Indentation Scope Comparison)
> **✅ Actual Code (`6` and `2`):**
> ```python
> for row in [[1, 2, 3], [4, 5, 6]]:   # Runs 2 times
>     for value in row:               # Runs 3 times per row (6 total)
>         print(value)                # 8 spaces -> runs 6 times
>     print()                         # 4 spaces -> runs 2 times (once per row)
> ```
>
> **❌ Trap Variations (`6 and 1` vs `6 and 6`):**
> ```python
> # 6 and 1: print() at 0 spaces (outside both loops -> runs once at very end)
> # 6 and 6: print() at 8 spaces (inside inner loop -> runs after every single number)
> ```

> [!tip] Mnemonic: "Count the Indentation Columns: 8 Spaces = Per Cell (`6`), 4 Spaces = Per Row (`2`), 0 Spaces = Once (`1`)!"
> `print(value)` lives 2 levels deep (runs for all 6 numbers), while `print()` lives 1 level deep (runs once after each of the 2 rows)!


### Question 5 ([Assessment] Loops: Repeating Work)
A program must keep asking for a password until the user types the correct one. Which loop fits this task best?

- A `while` loop, since the number of tries is not known ✅
- A nested `for` loop, one level per attempt
- A `for` loop over `range(3)`, one pass per attempt
- A `for` loop over the characters of the password

![](../../00-Attachments/Pasted%20image%2020261204215520.png)

> [!info] Rule
> Use a **`while` loop** for **indefinite / condition-controlled repetition**—when you do not know in advance how many attempts or iterations it will take before a condition becomes `True` (`password == "secret"`). Use a `for` loop when iterating over a fixed collection or known count.

> [!example] Code Examples (Good vs. Bad Loop Choice)
> **✅ Good (`while` loop — runs until condition is met, whether 1 try or 50):**
> ```python
> password = ""
> while password != "secret123":
>     password = input("Enter password: ")
> print("Access granted!")
> ```
>
> **❌ Bad (`for` loop over `range(3)` — Option 3 Trap):**
> ```python
> for attempt in range(3):
>     password = input("Enter password: ")
> # Stops after 3 tries even if the user hasn't entered the right password yet!
> ```
>
> **❌ Bad (`for` loop over password characters — Option 4 Trap):**
> ```python
> for ch in "secret123":
>     # Loops 9 times over 's', 'e', 'c'... instead of prompting until correct!
> ```

> [!tip] Mnemonic: "Unknown Tries $\to$ `while`; Known Count or Container $\to$ `for`!"
> You can't predict whether a user gets their password right on try #1 or try #12, so a condition-driven **`while`** loop is the exact right tool!


### Question 6 ([Assessment] Loops: Repeating Work)
What happens when this code is run?
```python
for i in range(3)
    print(i)
```

- It prints `0`, then stops with an error
- A `SyntaxError`, and nothing is printed ✅
- `0 1 2 3` is printed, one number per line
- `0 1 2` is printed, one number per line

![](../../00-Attachments/Pasted%20image%2020261204215643.png)

> [!info] Rule
> Every compound header statement in Python (`for`, `while`, `if`, `elif`, `else`, `def`) **must end with a colon (`:`)** (`for i in range(3):`). Because Python compiles the entire file into bytecode **before running line 1**, a missing colon raises `SyntaxError: expected ':'` immediately and **nothing is printed**.

> [!example] Code Examples (Good vs. Crashes)
> **❌ Bad (`for i in range(3)` missing `:` $\to$ `SyntaxError` before anything runs):**
> ```python
> for i in range(3)
>     print(i)   # SyntaxError: expected ':' (prints NOTHING)
> ```
>
> **✅ Good (`for i in range(3):` with `:` $\to$ prints `0`, `1`, `2`):**
> ```python
> for i in range(3):
>     print(i)   # Prints 0, 1, 2 (one per line)
> ```

> [!tip] Mnemonic: "Check the Colon First, Count `range()` Second!"
> Always scan the end of `for ...` for the trailing colon `:` before tracing `range(3)`—without `:`, Python refuses to execute even the first iteration!


### Question 7 ([Assessment] Loops: Repeating Work)
You want the loop variable `i` to take the values `1, 2, . . . , 10`, including `10`. Which loop header is right?

- `for i in range(10):`
- `for i in range(0, 10, 1):`
- `for i in range(1, 11):` ✅
- `for i in range(1, 10):`

![](../../00-Attachments/Pasted%20image%2020261204215803.png)

> [!info] Rule
> **`range(start, stop)` is half-open `[start, stop)`**—it includes `start` and stops at **`stop - 1`** (`stop` is always excluded). To start at `1` and include `10`, you must set `start = 1` and `stop = 11` (`range(1, 11)`).

> [!example] Code Examples (Good vs. Off-By-One Traps)
> **✅ Good (`range(1, 11)` $\to$ `1, 2, 3, 4, 5, 6, 7, 8, 9, 10`):**
> ```python
> for i in range(1, 11):
>     print(i)   # Starts at 1, stops right before 11 (includes 10)
> ```
>
> **❌ Option 4 Trap (`range(1, 10)` $\to$ stops at `9`!):**
> ```python
> for i in range(1, 10):
>     print(i)   # Prints 1..9 — leaves out 10!
> ```
>
> **❌ Options 1 & 2 Trap (`range(10)` and `range(0, 10, 1)` $\to$ `0..9`):**
> ```python
> for i in range(10):
>     print(i)   # Starts at 0 and stops at 9 (both wrong!)
> ```

> [!tip] Mnemonic: "`stop` Is a Brick Wall — Add `+ 1` to Include the Last Number!"
> `range(1, 11)` walks from `1` up to the `11` brick wall and stops at `10`!

### Question 8 ([Assessment] Loops: Repeating Work)
You want only the odd numbers from a list `nums`. Which approach is the safe one?

- Loop over `nums` and use `continue` to drop each even `n`
- Loop over `nums` and append each odd `n` to a new empty list ✅
- Loop over `nums` and call `nums.remove(n)` for each even `n`
- Loop over `nums` and `break` right after each `nums.remove(n)`

![](../../00-Attachments/Pasted%20image%2020261204215946.png)

> [!info] Rule
> **Never mutate (add/remove items from) a list while iterating over it.** Removing an element shifts all subsequent items left by one index while Python's internal loop index keeps advancing—causing it to **silently skip elements**. The safe pattern is to initialize a new list (`odds = []`) before the loop and `.append()` matching items into it.

> [!example] Code Examples (Good vs. Silent Skip Bug)
> **✅ Good (Build a new list — visits every element safely):**
> ```python
> nums = [2, 4, 3, 5]
> odds = []
> for n in nums:
>     if n % 2 != 0:
>         odds.append(n)
> # odds == [3, 5]
> ```
>
> **❌ Bad (`nums.remove(n)` while looping — Option 3 Trap):**
> ```python
> nums = [2, 4, 3, 5]
> for n in nums:
>     if n % 2 == 0:
>         nums.remove(n)   # Removes 2 -> 4 shifts to index 0, loop moves to index 1 (3)!
> # nums == [4, 3, 5] -> 4 was silently skipped!
> ```
>
> **❌ Option 1 & 4 Traps:**
> - **`continue` alone** only skips the rest of the loop body—it does not modify or build any list unless paired with `.append()`.
> - **`break` after `remove(n)`** exits the entire loop after removing just the *first* even number.

> [!tip] Mnemonic: "Don't Saw Off the Branch You're Standing On — Collect Into a New Basket!"
> Mutating `nums` mid-loop shifts the floor under Python's feet and skips neighbors; always `.append()` into a fresh `odds = []` list!


### Question 9 ([Assessment] Loops: Repeating Work)
Which line builds the same list as this loop?
```python
squares = []
for n in numbers:
    squares.append(n * n)
```

- `squares = [for n in numbers: n * n]`
- `squares = [n * n for n in numbers]` ✅
- `squares = {n * n for n in numbers}`
- `squares = [n in numbers for n * n]`

![](../../00-Attachments/Pasted%20image%2020261204220216.png)

> [!info] Rule
> **List comprehension syntax:** `[expression for item in iterable]` uses square brackets `[]` with the **output expression first** (`n * n`), followed immediately by `for n in numbers` (with **no colon**).

> [!example] Whiteboard / Trap Check
> - **`squares = [for n in numbers: n * n]`** raises a `SyntaxError`—the expression (`n * n`) must come *before* `for`, and comprehensions never use a colon `:`.
> - **`squares = {n * n for n in numbers}`** uses curly braces `{}`, which builds a **`set`** (unordered, removes duplicates) instead of a `list`.
> - **`squares = [n in numbers for n * n]`** reverses the `for ... in ...` order, raising a `SyntaxError`.

> [!tip] Mnemonic: "What to Keep Goes First (`[n * n]`), Where It Comes From Goes Second (`for n in numbers`)!"
> Square brackets `[]` guarantee a **list**, and putting the value `n * n` up front without a colon gives `[n * n for n in numbers]`!


### Question 10 ([Assessment] Loops: Repeating Work)
What does this code print?
```python
for n in [3, 5, 7]:
    if n % 2 == 0:
        print("even found")
        break
else:
    print("no even number")
```

- `no even number`, once ✅
- `even found`, once
- `no even number`, three times
- Nothing is printed

![](../../00-Attachments/Pasted%20image%2020261204220439.png)

> [!info] Rule
> **`for / else` in Python:** Notice `else:` is aligned at column `0` with `for`, **not** indented under `if`! A loop's `else:` block runs **once at the very end** if and only if the loop finished normally **without hitting `break`**:
> - `n = 3`: `3 % 2 == 0` is `False`
> - `n = 5`: `5 % 2 == 0` is `False`
> - `n = 7`: `7 % 2 == 0` is `False`
> - Because `break` never ran, Python executes the `else:` block once and prints **`no even number`**.

> [!example] Whiteboard / Trap Check
> - **`even found`, once** would only happen if the list contained an even number (e.g., `[3, 4, 7]`), which would print `"even found"`, trigger `break`, and **skip** the `else:` block completely.
> - **`no even number`, three times** is the classic indentation trap—that would only happen if `else:` were indented 4 spaces under `if n % 2 == 0:` instead of aligned with `for`.
> - **Nothing is printed** is false—because `break` never executes, the loop's `else:` block is guaranteed to run once.

> [!tip] Mnemonic: "`for / else` = 'Else If No `break` Happened'!"
> Think of `else:` aligned with `for` as a fallback detector for search loops: if `break` never rescued you early, `else:` runs **once** at the finish line!



