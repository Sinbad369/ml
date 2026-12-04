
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


