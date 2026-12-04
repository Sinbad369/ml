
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


