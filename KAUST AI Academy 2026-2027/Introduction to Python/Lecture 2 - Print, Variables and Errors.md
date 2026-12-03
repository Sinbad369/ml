
> [!info] 1. `print()`, `sep`, and `end`
> - **`print(*objects, sep=' ', end='\n')`** displays items on screen:
>   - **`sep`** *(separator)*: Placed **between** multiple comma-separated arguments (default is a single space `' '`).
>     - `print("2026", "12", "04", sep="-")` $\to$ `2026-12-04`
>   - **`end`**: Placed at the **very end** after all items print (default is a newline `'\n'`).
>     - `print("Loading", end="...")` followed by `print("Done")` $\to$ `Loading...Done`

> [!important] 2. Variables, Types & Numeric Division
> - **Variables & Assignment (`=`):** `x = 10` binds the label `x` to the value `10` (no type declaration needed; dynamically typed).
>   - **Naming rules:** Letters, digits, and `_` only; cannot start with a digit; case-sensitive (`age` $\neq$ `Age`); cannot use reserved keywords (`if`, `for`, `class`, etc.).
> - **Core Data Types (`type(x)`):**
>   - `int`: Whole numbers (`5`, `-12`)
>   - `float`: Decimal numbers (`3.14`, `5.0`)
>   - `str`: Text inside quotes (`"hello"`, `'world'`)
>   - `bool`: `True` or `False` (capitalized!)
> - **The Classic Division Rule:**
>   - **True division (`/`):** **Always** returns a `float`, even when dividing evenly:
>     - `10 / 2` $\to$ `5.0` (`float`!)
>   - **Floor division (`//`):** Drops the decimal remainder (rounds down toward $-\infty$):
>     - `10 // 2` $\to$ `5` (`int`), `7 // 2` $\to$ `3` (`int`)
>   - **Modulo (`%`):** Remainder (`7 % 2` $\to$ `1`) | **Exponent (`**`):** Power (`2 ** 3` $\to$ `8`)

> [!example] 3. Strings: Indexing, Slicing, Methods & f-Strings
> - **Zero-Based Indexing & Negative Indexing** (for `s = "PYTHON"`):
>   - Forward: `s[0]` $\to$ `'P'`, `s[1]` $\to$ `'Y'`, `s[5]` $\to$ `'N'`
>   - Backward: `s[-1]` $\to$ `'N'` (last char), `s[-2]` $\to$ `'O'`
> - **Slicing (`s[start:stop:step]`):** Includes `start`, **excludes `stop`** (`stop` is exclusive!):
>   - `s[0:3]` $\to$ `'PYT'` (indices `0, 1, 2`)
>   - `s[:2]` $\to$ `'PY'` | `s[2:]` $\to$ `'THON'` | `s[::-1]` $\to$ `'NOHTYP'` (reversed)
> - **Common String Methods** *(strings are immutable—methods return a new string)*:
>   - `.lower()` / `.upper()` / `.title()`
>   - `.strip()` (removes leading/trailing whitespace)
>   - `.replace(old, new)` | `.split(sep)` (splits into a list)
> - **f-Strings (Formatted String Literals):** Prefix with `f` and embed expressions inside `{}`:
>   - `score = 95; print(f"Score: {score + 5}")` $\to$ `Score: 100`

> [!abstract] 4. Comparison Operators (`bool` Results)
> Evaluate to `True` or `False`:
> - `==` (equal to — **two** equals signs; `=` is assignment!)
> - `!=` (not equal to)
> - `<`, `>`, `<=`, `>=`

> [!warning] 5. Errors & Reading a Traceback
> - **How to read a Python Traceback:** **Start at the VERY LAST LINE first!**
>   - The **last line** tells you the **Error Type** and **exact message** (what went wrong).
>   - The lines above it show the **call stack / line number** (`File ..., line X`) pointing to *where* it happened.
> - **Common Error Types:**
>   - `SyntaxError`: Broken grammar/structure (missing `:`, unclosed `(`, missing quote) — caught before code runs.
>   - `NameError`: Using a variable/function name that hasn't been defined or is misspelled (`Print(5)`).
>   - `TypeError`: Operation on incompatible types (`"age: " + 20` or `len(5)`).
>   - `ValueError`: Right type, invalid value (`int("abc")`).
>   - `IndexError`: Sequence index out of range (`"hi"[5]`).
>   - `ZeroDivisionError`: Dividing by zero (`10 / 0`).



