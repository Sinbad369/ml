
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

### Question 1 ([Assessment] Print, Variables and Errors)
Running `report.py` shows this traceback. Which line of the traceback tells you *what* went wrong?

- The line that repeats the code `print(...)`
- The first line, which starts with `Traceback`
- The line that names the file and the line number
- The last line, which starts with `TypeError` ✅

![](../../00-Attachments/Pasted%20image%2020261204010045.png)

> [!info] Rule
> A Python traceback prints in chronological call order (`most recent call last`), which means you should always read it **bottom-up**:
> - **Last line (`TypeError: can only concatenate str (not "int") to str`):** Tells you **what** went wrong—the exact exception type and error description.
> - **Middle lines (`File "report.py", line 2...` and `print(...)`):** Tell you **where** it happened—the file name, line number, and offending code snippet.

> [!example] Whiteboard / Trap Check
> - **Option 1** (`The line that repeats the code print(...)`) shows the exact expression that crashed (`where`), not the error diagnosis (`what`).
> - **Option 2** (`The first line, which starts with Traceback`) is just a standard header announcing that an unhandled exception occurred.
> - **Option 3** (`The line that names the file and the line number`) locates the crash site (`report.py`, line 2), not the cause of the crash.

> [!tip] Mnemonic: "Read a Traceback Like a Murder Mystery — Start at the Ending!"
> The **last page (bottom line)** names the killer (`TypeError`) and the motive (`can only concatenate str...`), while the **middle lines** are just the crime-scene address (`File "report.py", line 2`)!


### Question 2 ([Assessment] Print, Variables and Errors)
Which expression turns `7.9` into the whole number `8`?

- `str(7.9)`
- `float(7.9)`
- `round(7.9)` ✅
- `int(7.9)`

![](../../00-Attachments/Pasted%20image%2020261204010144.png)

> [!info] Rule
> - **`round(x)`** rounds a floating-point number to the **nearest whole integer**: `round(7.9)` $\to$ `8`.
> - **`int(x)`** **truncates** (chops off everything after the decimal point toward zero) without rounding: `int(7.9)` $\to$ `7`.

> [!example] Whiteboard / Trap Check
> - **`str(7.9)`** converts the number into the text string `'7.9'`, not a whole number.
> - **`float(7.9)`** keeps it as the floating-point decimal `7.9`.
> - **`int(7.9)`** is the classic trap—it slices off `.9` and returns `7`, *not* `8`.

> [!tip] Mnemonic: "`int()` Takes a Chainsaw to the Decimal; `round()` Uses a Scale"
> `int(7.9)` blindly saws off `.9` leaving `7`, whereas `round(7.9)` weighs how close `7.9` is to `8` and tips it up to `8`!


### Question 3 ([Assessment] Print, Variables and Errors)
Given `course = "python fundamentals"`, which call returns `"Python Fundamentals"`?

- `course.upper()`
- `course.lower()`
- `course.title()` ✅
- `course.strip()`

![](../../00-Attachments/Pasted%20image%2020261204010248.png)

> [!info] Rule
> **`.title()`** converts the **first character of every word** in a string to uppercase and all remaining letters to lowercase: `"python fundamentals".title()` $\to$ `"Python Fundamentals"`.

> [!example] Whiteboard / Trap Check
> - **`course.upper()`** shouts the entire string in ALL CAPS: `"PYTHON FUNDAMENTALS"`.
> - **`course.lower()`** leaves every character lowercase: `"python fundamentals"`.
> - **`course.strip()`** only trims whitespace (spaces, tabs, newlines) from the start and end—it doesn't touch capitalization at all.

> [!tip] Mnemonic: "Book Cover `.title()` Capitalizes Every Word"
> Like printing a book title on a cover, `.title()` puts a capital letter at the front of **every word** (`Python Fundamentals`), whereas `.upper()` yells the whole sentence!


### Question 4 ([Assessment] Print, Variables and Errors)
`int("42")` gives `42`, but `int("hello")` raises an error. Why?

- The text `"hello"` is not a whole number ✅
- The text must be stored in a variable first
- Words can be converted only with `float()`
- `int()` accepts only text written in single quotes

![](../../00-Attachments/Pasted%20image%2020261204010441.png)

> [!info] Rule
> Type conversion with **`int()`** only works on a string when the characters inside represent a valid **whole number** (such as `"42"` or `"-7"`). Passing non-numeric text like `"hello"` raises a **`ValueError`** because Python cannot parse letters into an integer.

> [!example] Whiteboard / Trap Check
> - **Option 2** (`The text must be stored in a variable first`) is false—`int("42")` works directly on a string literal without a variable, and `x = "hello"; int(x)` still fails with the exact same `ValueError`.
> - **Option 3** (`Words can be converted only with float()`) is false—`float("hello")` also raises a `ValueError` because words aren't numbers.
> - **Option 4** (`int() accepts only text written in single quotes`) is false—Python treats `'42'` and `"42"` identically.

> [!tip] Mnemonic: "`int()` Unwraps Digits Inside Quotes, Not Letters"
> Think of quotes around `"42"` as gift-wrapping paper around an actual integer—`int()` rips off the paper to reveal `42`, whereas unwrapping `"hello"` reveals letters instead of a number (`ValueError`)!

### Question 5 ([Assessment] Print, Variables and Errors)
Given `phone = "050-123-4567"`, which expression gives `"050 123 4567"`?

- `phone.replace(" ", "-")`
- `phone.replace("-", "")`
- `phone.replace("-", " ")` ✅
- `phone.strip()`

![](../../00-Attachments/Pasted%20image%2020261204010535.png)

> [!info] Rule
> **`str.replace(old, new)`** scans the entire string and swaps **every** occurrence of the substring `old` with `new`, returning a brand-new string:
> `"050-123-4567".replace("-", " ")` $\to$ `"050 123 4567"`.

> [!example] Whiteboard / Trap Check
> - **`phone.replace(" ", "-")`** has the arguments backwards—since there are no spaces in `"050-123-4567"`, it returns `"050-123-4567"` unchanged.
> - **`phone.replace("-", "")`** replaces hyphens with an **empty string** (zero characters), squishing the digits together into `"0501234567"`.
> - **`phone.strip()`** only trims whitespace from the outer edges of a string—it never removes characters inside the middle.

> [!tip] Mnemonic: "`replace(target_to_evict, new_tenant)` — Out With the Old, In With the New!"
> Read the arguments left-to-right like moving day: kick out `"-"` first, move `" "` in second (`""` leaves an empty lot `"0501234567"`, while `" "` leaves a breathing space `"050 123 4567"`)!



### Question 6 ([Assessment] Print, Variables and Errors)
What does this code print?
```python
word = "programming"
print(word[-4:])
```

- `mming`
- `min`
- `ming` ✅
- `ing`

![](../../00-Attachments/Pasted%20image%2020261204011009.png)

> [!info] Rule
> Negative indexing counts backward from the end of the string starting at `-1` (the very last character). When a slice leaves the stop index blank (`word[-4:]`), Python starts at index `-4` and runs **all the way through the final character**, returning the **last 4 characters**:
> - `word[-4]` = `'m'`
> - `word[-3]` = `'i'`
> - `word[-2]` = `'n'`
> - `word[-1]` = `'g'`
> - Result: `"ming"` (4 characters total)

> [!example] Whiteboard / Trap Check
> - **`mming`** (`word[-5:]`) grabs the last **5** characters (both `m`s) instead of 4.
> - **`min`** (`word[-4:-1]`) stops *before* `-1`, chopping off the final `'g'`.
> - **`ing`** (`word[-3:]`) grabs only the last **3** characters instead of 4.

> [!tip] Mnemonic: "`s[-N:]` = Exact Last $N$ Characters"
> An open-ended negative slice `[-4:]` simply slices off a **4-character tail** straight through the end of the string—count 4 letters back from the end of `"programming"` (`m-i-n-g`) to get `"ming"`!


### Question 7 ([Assessment] Print, Variables and Errors)
Given `age = 20`, which line prints `Next year: 21`?

- `print(f"Next year: {age} + 1")`
- `print(f"Next year: {age + 1}")` ✅
- `print("Next year: {age + 1}")`
- `print(f"Next year: age + 1")`

![](../../00-Attachments/Pasted%20image%2020261204011210.png)

> [!info] Rule
> An **f-string** (`f"..."`) evaluates any valid Python expression placed **inside curly braces `{...}`** at runtime and inserts the computed result directly into the string:
> `age = 20` $\implies$ `f"Next year: {age + 1}"` evaluates `20 + 1` inside `{}` and produces `"Next year: 21"`.

> [!example] Whiteboard / Trap Check
> - **`print(f"Next year: {age} + 1")`** only evaluates `{age}` (`20`) and treats `+ 1` outside the braces as literal plain text, printing `Next year: 20 + 1`.
> - **`print("Next year: {age + 1}")`** is missing the leading `f` prefix, so Python treats `{age + 1}` as literal text and prints `Next year: {age + 1}`.
> - **`print(f"Next year: age + 1")`** has no curly braces `{}` around `age + 1`, so Python prints `Next year: age + 1` literally.

> [!tip] Mnemonic: "`f` Turns On the Live-Wire; `{ }` Is the Outlet!"
> Without `f` in front, the string has no power; without `{ }` wrapping the whole math expression (`{age + 1}`), anything left outside stays dead plain text!


### Question 8 ([Assessment] Print, Variables and Errors)
What does this code print? (Each `print` gives one line of output.)
```python
name = "Aisha"
print("Hi", name, "!")
print(f"Hi {name}!")
```

- Line 1: `Hi Aisha !` Line 2: `Hi Aisha!` ✅
- Line 1: `HiAisha!` Line 2: `Hi Aisha!`
- Line 1: `Hi Aisha !` Line 2: `Hi Aisha !`
- Line 1: `Hi Aisha!` Line 2: `Hi Aisha!`

![](../../00-Attachments/Pasted%20image%2020261204011342.png)

> [!info] Rule
> - **Comma-separated `print()` arguments (`print(a, b, c)`):** Automatically insert the default separator `sep=' '` (one space) **between every comma-separated item**:
>   `print("Hi", "Aisha", "!")` $\to$ `Hi` + `' '` + `Aisha` + `' '` + `!` = `Hi Aisha !`
> - **f-strings (`f"Hi {name}!"`):** Only include the exact spaces you explicitly type inside the quotes—since there is no space between `{name}` and `!`, it prints `Hi Aisha!`.

> [!example] Whiteboard / Trap Check
> - **Option 2** (`Line 1: HiAisha!`) forgets that `print()` separates comma arguments with `' '` by default (you would only get `HiAisha!` if you passed `sep=""`).
> - **Option 3** (`Line 2: Hi Aisha !`) falsely adds a space before `!` in the f-string even though `{name}!` has none.
> - **Option 4** (`Line 1: Hi Aisha!`) misses the automatic space `print()` injects between `name` and `"!"`.

> [!tip] Mnemonic: "Commas Drop Spacebars; f-Strings Print Exactly What You Type"
> Every `,` inside `print(...)` stamps a default `' '` space onto the page (even right before `"!"`), whereas `f"..."` is a WYSIWYG stencil—no typed space means no printed space!


### Question 9 ([Assessment] Print, Variables and Errors)
What does this code print?
```python
print("A", "B", sep="-", end="!")
print("C")
```

- `A-B!` on one line and `C` on the next line
- `A-B-!C` on one line
- `A-B!C` on one line ✅
- `A-B-C!` on one line

![](../../00-Attachments/Pasted%20image%2020261204011546.png)

> [!info] Rule
> - **`sep="-"`** places `"-"` **between** the arguments (`"A"` and `"B"`), producing `A-B`.
> - **`end="!"`** replaces Python's default newline (`\n`) at the very end of the first `print()` with `"!"`—because there is **no newline**, the next `print("C")` continues immediately on the **exact same line**: `A-B!C`.

> [!example] Whiteboard / Trap Check
> - **Option 1** (`A-B!` on one line and `C` on the next line) is the classic trap—setting `end="!"` **overrides** the default `end="\n"`, so Python does *not* jump to a new line before printing `"C"`.
> - **Option 2** (`A-B-!C` on one line) wrongly treats `end="!"` as another positional argument instead of a keyword option, putting a second `"-"` before `"!"`.
> - **Option 4** (`A-B-C!` on one line) merges both `print()` calls as if `"C"` were passed inside the first `print("A", "B", "C", sep="-", end="!")`.

> [!tip] Mnemonic: "`end` Replaces the Enter Key!"
> Normally `print()` hits **Enter (`\n`)** when it finishes; setting `end="!"` swaps the Enter key for an `!` key, leaving the cursor glued right after `!` on the same line for `C`!


### Question 10 ([Assessment] Print, Variables and Errors)
Running this program shows the traceback below. What does the traceback tell you?
```python
Name = "Aisha"
age = 20
print(name, age)
```

- Line 2 needs quotation marks around the `20`
- Line 3 cannot print a string and an int together
- Line 3 uses `name`, but only `Name` was created ✅
- Line 1 is wrong, because names cannot start with a capital

![](../../00-Attachments/Pasted%20image%2020261204011814.png)

> [!info] Rule
> Python variable names are **strictly case-sensitive** (`Name` and `name` are two completely separate identifiers). Reading the bottom line of the traceback (`NameError: name 'name' is not defined. Did you mean: 'Name'?`) shows that line 3 tried to look up lowercase `name`, which was never assigned—only capitalized `Name` exists.

> [!example] Whiteboard / Trap Check
> - **Option 1** (`Line 2 needs quotation marks around the 20`) is false—`20` is a valid integer (`int`) without quotes, and line 2 ran without any error.
> - **Option 2** (`Line 3 cannot print a string and an int together`) confuses `print(a, b)` with `+` string concatenation—comma-separated arguments inside `print()` happily accept mixed types (`str` and `int`).
> - **Option 4** (`Line 1 is wrong, because names cannot start with a capital`) is false—capital letters are completely legal in variable names (though lowercase `snake_case` is the style convention).

> [!tip] Mnemonic: "Python Labels Have Case-Sensitive Locks — `Name` $\neq$ `name`"
> Think of variable names like password-protected lockers: storing `"Aisha"` inside locker `Name` (capital `N`) leaves locker `name` (lowercase `n`) completely empty, triggering a `NameError` when line 3 tries to open it!


