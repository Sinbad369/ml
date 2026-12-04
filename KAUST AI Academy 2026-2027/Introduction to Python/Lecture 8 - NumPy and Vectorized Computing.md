

> [!info] 1. NumPy Arrays (`ndarray`) vs. Python Lists
> - **Why faster & smaller:** Stores elements in **contiguous memory blocks** of a single fixed C data type (`dtype`), eliminating per-element Python object overhead and running math in compiled C loops (**vectorization**).
> - **The trade-off (what you give up):**
>   - **Homogeneous `dtype`:** Every element must have the same type (mixing `int` and `float` upcasts all to `float`; mixing in a `str` turns everything into strings).
>   - **Fixed size:** Appending (`np.append`) allocates a brand-new copy instead of fast in-place resizing like `list.append()`.
> - **Core attributes & creation:**
>   - `arr.shape` (tuple of dimensions, e.g. `(3, 4)`), `arr.ndim` (number of axes), `arr.size` (total elements), `arr.dtype` (e.g. `int64`, `float64`, `bool`).
>   - Creators: `np.array([1, 2, 3])`, `np.zeros((2, 3))`, `np.ones((2, 3))`, `np.arange(0, 10, 2)`, `np.linspace(0, 1, 5)`.

> [!important] 2. 2-D Indexing, Views vs. Copies, & Boolean Masks
> - **2-D Indexing (`arr[row, col]`):** Use a single bracket with a comma—`arr[1, 2]` (row 1, col 2), `arr[:, 0]` (entire col 0), `arr[0, :]` (entire row 0). Avoid chained `arr[1][2]`.
> - **Views vs. Copies (Major Silent Bug Trap!):**
>   - **Basic slicing (`b = a[1:3]`) returns a VIEW:** `b` shares the exact same underlying memory buffer as `a`—modifying `b[0] = 99` **mutates `a` too**!
>   - **Fancy indexing (`a[[0, 2]]`), boolean masking (`a[a > 5]`), and `a.copy()` return a COPY:** Modifying them does **not** affect `a`.
> - **Boolean Masks (Filtering without loops):**
>   - `mask = arr > 10` creates a `bool` array; `arr[mask]` extracts matching elements.
>   - **Compound conditions MUST use `&` (and), `|` (or), `~` (not) WITH parentheses:** `arr[(arr > 5) & (arr < 20)]` (Python `and`/`or`/`not` raise `ValueError: The truth value of an array... is ambiguous`).

> [!warning] 3. Element-Wise Arithmetic, Broadcasting, & `axis`
> - **Element-wise math:** `+`, `-`, `*`, `/`, `**` operate element-by-element (`np.array([1, 2]) + np.array([3, 4])` $\to$ `array([4, 6])`—NOT concatenation like lists!).
> - **Broadcasting rules:** NumPy aligns shapes **from right to left**. Two dimensions are compatible if:
>   1. They are **equal**, OR
>   2. One of them is **`1`** (or missing on the left, e.g., scalar `( )` or 1-D `(3,)` with 2-D `(2, 3)`). Otherwise $\to$ `ValueError: operands could not be broadcast together`.
> - **What `axis` really means (the dimension that gets COLLAPSED):**
>   - `axis=0` $\to$ collapses **rows** (operates **down** each column $\to$ one result per column).
>   - `axis=1` $\to$ collapses **columns** (operates **across** each row $\to$ one result per row).
>   - `axis=None` (default) $\to$ collapses everything into a single scalar.

> [!example] 4. Reshaping, Random Numbers, & Matrix Multiplication
> - **Reshaping:** `arr.reshape(2, 6)` changes shape without copying data when possible (total elements must match!). Use **`-1`** to let NumPy infer one dimension automatically (`arr.reshape(3, -1)`). `arr.ravel()` (view) / `arr.flatten()` (copy) convert to 1-D.
> - **Modern Random API (`np.random.default_rng`):**
>   ```python
>   rng = np.random.default_rng(seed=42)
>   rng.integers(0, 10, size=(2, 3))   # Random ints in [0, 10)
>   rng.random((2, 3))                 # Uniform floats in [0.0, 1.0)
>   rng.normal(loc=0, scale=1, size=5) # Normal distribution
>   ```
> - **Element-wise `*` vs. Matrix Multiplication `@`:**
>   - `A * B` $\to$ element-by-element (Hadamard) product (shapes must broadcast).
>   - `A @ B` (or `np.matmul(A, B)`) $\to$ true linear-algebra dot/matrix product (`(m, k) @ (k, n) -> (m, n)`).

> [!tip] 5. Silent Bugs to Watch Out For
> - **Slice mutation:** `sub = arr[:2]; sub[:] = 0` overwrites `arr`! Use `.copy()` when you want an independent slice.
> - **Integer `dtype` truncation:** Assigning a float into an integer array (`a = np.array([1, 2]); a[0] = 3.9`) silently truncates to `3`!
> - **1-D shape `(n,)` vs. 2-D column `(n, 1)` / row `(1, n)`:** A 1-D array `(3,)` has no orientation until reshaped (`arr[:, None]` or `arr.reshape(-1, 1)`).
> - **Fixed-length string truncation:** `a = np.array(["cat", "dog"])` gets dtype `<U3`—assigning `a[0] = "elephant"` silently truncates it to `"ele"`!


### Question 1 ([Assessment] NumPy and Vectorized Computing)
A model stores 10 million weights as floats. When the extra precision is not needed, why does the lecture suggest `float32` over `float64`?

- It allows the array to grow with `append` later on
- It can hold larger numbers than `float64` without overflow
- It uses half the memory and is the standard type on GPUs ✅
- It stores decimals exactly, so no rounding errors occur

![](../../00-Attachments/Pasted%20image%2020261205010016.png)

> [!info] Rule
> **`float32` (4 bytes / 32 bits) uses exactly half the RAM/VRAM of `float64` (8 bytes / 64 bits)**—cutting 10 million weights from ~80 MB down to ~40 MB—and is the native, high-throughput floating-point format optimized for **GPUs** and deep learning frameworks.

> [!example] Memory Footprint & Distractor Traps
> - **Memory calculation for 10,000,000 weights:**
>   - `float64`: $10{,}000{,}000 \times 8\text{ bytes} = 80\text{ MB}$
>   - `float32`: $10{,}000{,}000 \times 4\text{ bytes} = 40\text{ MB}$ (half the memory, twice the memory-bandwidth efficiency!)
> - **Distractor Traps:**
>   - **Option 1 (`append` later on):** NumPy arrays have fixed size regardless of `dtype`—changing `float64` to `float32` does not make them dynamically resizable.
>   - **Option 2 (hold larger numbers without overflow):** Backwards—`float64` has *more* exponent bits ($\approx 1.8 \times 10^{308}$ max) than `float32` ($\approx 3.4 \times 10^{38}$ max), so `float32` overflows *sooner*, not later.
>   - **Option 4 (stores decimals exactly):** Both `float32` and `float64` are binary IEEE-754 floating-point types—neither represents base-10 decimals like `0.1` exactly.

> [!tip] Mnemonic: "32 Bits = Half of 64 Bits = Half the RAM & Built for GPUs!"
> Dropping from `float64` to `float32` cuts memory in half (`4 bytes` vs. `8 bytes`) and matches the native speed of **GPUs**!


### Question 2 ([Assessment] NumPy and Vectorized Computing)
Which data is a better fit for a Python list than for a NumPy array?

- A record holding a name, an email address and an age ✅
- One million sensor readings that all need rescaling
- A 1000 by 1000 grid of pixel brightness values
- A table of exam marks to be averaged per subject

![](../../00-Attachments/Pasted%20image%2020261205010209.png)

> [!info] Rule
> **Heterogeneous mixed-type records fit Python `list`s (or `dict`s), while large, homogeneous numeric grids/series fit NumPy `ndarray`s:**
> - A **Python `list`** holds references to arbitrary, mixed Python types (`["Aisha", "aisha@example.com", 21]`) without forcing type conversion.
> - A **NumPy array** requires a single uniform `dtype` across every element—putting strings and an integer into `np.array(...)` upcasts the integer `21` into the string `"21"` (`dtype='<U17'`), breaking numeric operations!

> [!example] Why the Other Options Belong in NumPy
> - **Option 1 (`["Aisha", "aisha@example.com", 21]`):** Mixed `str` + `int` record $\to$ better in a Python `list` (or `dict`).
> - **Option 2 (One million sensor readings to rescale):** Large 1-D homogeneous numeric array $\to$ vectorized math (`readings * scale`) in NumPy is orders of magnitude faster than a Python loop.
> - **Option 3 (1000 × 1000 grid of pixel brightness values):** 2-D numeric image matrix (`shape=(1000, 1000)`) $\to$ textbook NumPy use case.
> - **Option 4 (Table of exam marks averaged per subject):** 2-D numeric matrix averaged along `axis=0` (`marks.mean(axis=0)`) $\to$ built directly for NumPy.

> [!tip] Mnemonic: "Mixed Types = Python `list`; Uniform Numbers = NumPy Array!"
> Name (`str`), email (`str`), and age (`int`) mix different data types—making a **Python list** the natural fit!


### Question 3 ([Assessment] NumPy and Vectorized Computing)
What does this print?
```python
import numpy as np
mid = np.array([60, 81])
fin = np.array([70, 90])
avg = (mid + fin) / 2
print(avg[0], avg.dtype)
```

- `65 float64`
- `65.0 int64`
- `65 int64`
- `65.0 float64` ✅

![](../../00-Attachments/Pasted%20image%2020261205010701.png)

> [!info] Rule
> **True division (`/`) in NumPy ALWAYS promotes integer arrays to `float64`—even when the numbers divide evenly!** Just like standard Python (`130 / 2` $\to$ `65.0`), the `/` operator performs floating-point division across the entire array (`[65.0, 85.5]`), turning `avg` into a `float64` array so `avg[0]` prints as **`65.0`** and `avg.dtype` is **`float64`**.

> [!example] Step-by-Step Array Trace & Distractor Traps
> - **`mid` and `fin`:** Both start as `int64` arrays (`[60, 81]` and `[70, 90]`).
> - **`mid + fin`:** Element-wise addition $\to$ `array([130, 171])` (still `int64`).
> - **`(mid + fin) / 2`:** True division `/` upcasts the entire result array to `float64` $\to$ `array([65.0, 85.5])`.
> - **`print(avg[0], avg.dtype)`:** Outputs **`65.0 float64`**.
> - **Distractor Traps:**
>   - **`65 int64` (your selected option):** Would only happen if floor division `//` were used (`(mid + fin) // 2` $\to$ `array([65, 85])` with `dtype=int64`).
>   - **`65 float64` / `65.0 int64`:** Impossible combinations—a `float64` scalar prints with its trailing `.0` (`65.0`), and an `int64` scalar cannot store `.0`.

> [!tip] Mnemonic: "Single Slash `/` Always Makes `float64` — Even for `130 / 2`!"
> Because NumPy arrays must hold one uniform `dtype` and `171 / 2` is `85.5`, true division `/` turns the whole array into **`float64`**, making `avg[0]` print as **`65.0`**!


### Question 4 ([Assessment] NumPy and Vectorized Computing)
Doubling one million numbers takes far less time with a NumPy array than with a list comprehension over a list. What is the main reason?

- The array compresses its numbers, so there is less data to read and process
- Its numbers share one type and sit side by side in memory, run over by one C loop ✅
- NumPy splits the Python loop across all CPU cores without being told to
- The array keeps a separate pointer to every number, so each one can be found directly

![](../../00-Attachments/Pasted%20image%2020261205011001.png)

> [!info] Rule
> **Vectorization = Homogeneous `dtype` + Contiguous Memory + Compiled C Loop:**
> - All elements in a NumPy array share a **single fixed data type** (`dtype`) and sit **side by side in one contiguous block of RAM** (CPU cache-friendly, zero pointer-chasing, zero per-element type checks).
> - Operations like `arr * 2` execute inside a **single compiled C loop** (often using SIMD CPU instructions) instead of running a Python bytecode loop with dynamic type lookups on every single element.

> [!example] Why the Distractors Are Wrong
> - **Option 1 (compresses its numbers):** NumPy stores raw, uncompressed fixed-width numbers (e.g., 8 bytes each for `float64`)—it uses less RAM than a Python `list` simply because it avoids 28-byte Python object wrappers + 8-byte pointers, not compression.
> - **Option 3 (your selected option — splits across all CPU cores automatically):** Basic element-wise arithmetic like `arr * 2` runs on a **single CPU thread** (not automatic multi-core parallelism); its speed comes from contiguous memory and C-level vectorization.
> - **Option 4 (keeps a separate pointer to every number):** That describes a **Python `list`**, not a NumPy array! NumPy computes any element's address directly via `base_address + index * itemsize`.

> [!tip] Mnemonic: "One Type + Side-by-Side Memory + One C Loop = Vectorized Speed!"
> A Python `list` chases 1 million scattered pointers; NumPy marches straight through **one contiguous block of identical numbers in a single C loop**!


### Question 5 ([Assessment] NumPy and Vectorized Computing)
Each line below has a bug. Which one fails silently, with no error and no warning?

- `p = a[0:2]; p[:] = 0`, meant to leave `a` unchanged ✅
- `0 <= a <= 100` on an array `a`
- `np.array([1, 2, 3]) + np.array([1, 2])`
- `a.append(4)` on an array `a`

![](../../00-Attachments/Pasted%20image%2020261205011332.png)

> [!info] Rule
> **Basic slicing (`a[0:2]`) returns a VIEW that shares memory with the original array `a`—NOT a copy!** Modifying `p[:] = 0` overwrites `a[0]` and `a[1]` directly in place with **zero errors and zero warnings**, silently corrupting `a`. (To leave `a` unchanged, you must write `p = a[0:2].copy()`.)

> [!example] Why the Other Three Raise Immediate Errors
> - **Option 1 (`p = a[0:2]; p[:] = 0`):** Silent bug—`a` gets mutated to `[0, 0, ...]` without any exception or warning.
> - **Option 2 (`0 <= a <= 100`):** Chained comparison expands to `(0 <= a) and (a <= 100)`, raising **`ValueError: The truth value of an array with more than one element is ambiguous`** (must use `(0 <= a) & (a <= 100)`).
> - **Option 3 (`np.array([1, 2, 3]) + np.array([1, 2])`):** Shapes `(3,)` and `(2,)` cannot broadcast together, raising **`ValueError: operands could not be broadcast together with shapes (3,) (2,)`**.
> - **Option 4 (`a.append(4)`):** `ndarray` has no `.append()` method (that belongs to Python `list`), raising **`AttributeError: 'numpy.ndarray' object has no attribute 'append'`**.

> [!tip] Mnemonic: "A Slice Is a Window (`VIEW`), Not a Photocopy (`COPY`)!"
> Painting over the window (`p[:] = 0`) paints right onto the original array `a`—silently, with no error and no warning!


### Question 6 ([Assessment] NumPy and Vectorized Computing)
Using the broadcasting rule (line the shapes up from the right; each pair of sizes must be equal or one of them must be 1), which pair of shapes can be broadcast together?

- `(3, 4)` and `(4,)` ✅
- `(2, 3)` and `(3, 2)`
- `(4, 3)` and `(4,)`
- `(3, 4)` and `(3,)`

> [!info] Rule
> **Right-align both shapes, pad missing leading dimensions with `1`, and compare each column from right to left:** every pair of aligned sizes must either be **equal** or have **one equal to `1`**.

> [!example] Right-Aligned Shape Check for All 4 Options
> - **✅ Option 1: `(3, 4)` and `(4,)` $\to$ Compatible!**
>   ```text
>   Shape A: (3, 4)
>   Shape B: (1, 4)  <- right-aligned, padded with 1 on the left
>   Result:  (3, 4)  <- right col: 4 == 4 (match); left col: 3 vs 1 (broadcasts!)
>   ```
> - **❌ Option 2: `(2, 3)` and `(3, 2)` $\to$ `ValueError`**
>   - Right column compares `3` vs `2` (neither equal nor `1`).
> - **❌ Option 3: `(4, 3)` and `(4,)` (your selected option) $\to$ `ValueError`**
>   - Right-aligning gives `(4, 3)` vs `(1, 4)` $\to$ right column compares `3` vs `4` (fails!).
> - **❌ Option 4: `(3, 4)` and `(3,)` $\to$ `ValueError`**
>   - Right-aligning gives `(3, 4)` vs `(1, 3)` $\to$ right column compares `4` vs `3` (fails!).

> [!tip] Mnemonic: "Flush Right First — A 1-D `(n,)` Always Matches the Number of Columns `(rows, n)`!"
> Flush `(4,)` to the right under `(3, 4)` so `4` lines up under `4`—giving `(3, 4)` and `(1, 4)`!

### Question 7 ([Assessment] NumPy and Vectorized Computing)
What does this print?
```python
import numpy as np
a = np.array([1, 2, 3])
a[0] = 3.9
print(a)
```

- `[3 2 3]` ✅
- `[3.9 2. 3. ]`
- A `TypeError` is raised
- `[4 2 3]`

![](../../00-Attachments/Pasted%20image%2020261205012215.png)

> [!info] Rule
> **An existing NumPy array's `dtype` is fixed at creation—assigning a `float` into an `int` array silently truncates toward zero (drops the decimal part without rounding or raising an error):**
> - `a = np.array([1, 2, 3])` creates an integer array (`dtype=int64`).
> - `a[0] = 3.9` casts `3.9` via `int(3.9)` $\to$ **`3`** (never rounds to `4`, never promotes `a` to `float64`, and never raises a `TypeError`).

> [!example] Step-by-Step Trace & Distractor Traps
> - **Step 1:** `a = np.array([1, 2, 3])` $\to$ `array([1, 2, 3])` with `dtype=int64`.
> - **Step 2:** `a[0] = 3.9` $\to$ `3.9` is truncated to `3` to fit `int64` $\to$ `array([3, 2, 3])`.
> - **Step 3:** `print(a)` outputs **`[3 2 3]`**.
> - **Distractor Traps:**
>   - **`[3.9 2. 3. ]` (Option 2):** Creating a new array with a float (`np.array([3.9, 2, 3])`) upcasts the whole array to `float64`, whereas mutating an element in place (`a[0] = 3.9`) forces the new value into `a`'s existing `int64` `dtype`.
>   - **`A TypeError is raised` (Option 3 — your selected option):** NumPy silently casts numeric types on assignment rather than raising `TypeError` (one of the classic silent bugs from Lecture 8!).
>   - **`[4 2 3]` (Option 4):** Python/NumPy integer conversion truncates (`int(3.9) == 3`), it does not round.

> [!tip] Mnemonic: "An Existing `int` Array Chops Off Decimals — It Never Rounds and Never Complains!"
> `a` was born `int64`, so `a[0] = 3.9` silently chops off `.9` into **`3`**, printing **`[3 2 3]`**!


### Question 8 ([Assessment] NumPy and Vectorized Computing)
What does this print?
```python
import numpy as np
avg = np.array([95, 85, 55])
conds = [avg >= 60, avg >= 80, avg >= 90]
grades = np.select(conds, ["D", "B", "A"], default="F")
print(grades)
```

- `['A' 'B' 'F']`
- `['D' 'B' 'F']`
- `['D' 'D' 'F']` ✅
- `['A' 'B' 'D']`

![](../../00-Attachments/Pasted%20image%2020261205012704.png)

> [!info] Rule
> **`np.select(condlist, choicelist, default)` stops at the FIRST `True` condition in `condlist`—it does NOT pick the "most specific" or last matching condition!** Because `avg >= 60` is listed first in `conds`, any score $\ge 60$ (including `95` and `85`) immediately matches condition 0 (`"D"`) and never reaches `avg >= 80` or `avg >= 90`.

> [!example] Element-by-Element Condition Trace & Distractor Traps
> - **Conditions & Choices:**
>   - `conds[0]`: `avg >= 60` $\to$ `[True, True, False]` $\to$ `"D"`
>   - `conds[1]`: `avg >= 80` $\to$ `[True, True, False]` $\to$ `"B"`
>   - `conds[2]`: `avg >= 90` $\to$ `[True, False, False]` $\to$ `"A"`
> - **Result per element (`avg = [95, 85, 55]`):**
>   - `95`: `conds[0]` (`95 >= 60`) is already `True` $\to$ picks **`'D'`**!
>   - `85`: `conds[0]` (`85 >= 60`) is already `True` $\to$ picks **`'D'`**!
>   - `55`: All conditions `False` $\to$ falls back to `default=` **`'F'`**!
>   - Final output: **`['D' 'D' 'F']`**.
> - **Distractor Trap (`['A' 'B' 'F']` — your selected option):** Would only print if `conds` were ordered from strictest to loosest (`[avg >= 90, avg >= 80, avg >= 60]` with `["A", "B", "D"]`).

> [!tip] Mnemonic: "`np.select` Works Like `if / elif / else` — First `True` Wins!"
> Always put your **strictest** threshold (`>= 90`) first in `np.select`—putting `>= 60` first makes `95` and `85` match `"D"` immediately, printing **`['D' 'D' 'F']`**!


### Question 9 ([Assessment] NumPy and Vectorized Computing)
What does this print?
```python
import numpy as np
L = [0, 1, 2, 3, 4]
part = L[0:2]
part[0] = 99
a = np.arange(5)
p = a[0:2]
p[0] = 99
print(L[0], a[0])
```

- `99 99`
- `0 0`
- `99 0`
- `0 99` ✅

![](../../00-Attachments/Pasted%20image%2020261205013119.png)

> [!info] Rule
> **Slicing a Python `list` creates a shallow COPY, whereas basic slicing of a NumPy `ndarray` returns a VIEW sharing the exact same memory buffer:**
> - `part = L[0:2]` allocates a brand-new list `[0, 1]`—changing `part[0] = 99` leaves `L[0]` untouched at **`0`**.
> - `p = a[0:2]` creates a zero-copy view pointing directly into `a`'s underlying memory—changing `p[0] = 99` mutates `a[0]` in place to **`99`**.

> [!example] Step-by-Step Memory Trace & Distractor Traps
> - **Python `list` (`L`):**
>   1. `L = [0, 1, 2, 3, 4]`
>   2. `part = L[0:2]` $\to$ `part` is a separate list `[0, 1]`.
>   3. `part[0] = 99` $\to$ `part` becomes `[99, 1]`, while `L` remains `[0, 1, 2, 3, 4]` $\to$ **`L[0]` is `0`**.
> - **NumPy `ndarray` (`a`):**
>   1. `a = np.arange(5)` $\to$ `array([0, 1, 2, 3, 4])`.
>   2. `p = a[0:2]` $\to$ `p` is a **view** sharing `a`'s memory buffer.
>   3. `p[0] = 99` $\to$ mutates `a` in place to `array([99, 1, 2, 3, 4])` $\to$ **`a[0]` is `99`**.
> - **Final output:** **`0 99`**.
> - **Distractor Trap (`0 0` — your selected option):** Assumes NumPy slices copy data like Python lists; NumPy avoids copying on slices for speed and memory efficiency (use `a[0:2].copy()` if you want an independent copy).

> [!tip] Mnemonic: "`list` Slice = Photocopy (`0`); NumPy Slice = Window (`99`)!"
> `L` stays safe at **`0`**, while `a` gets overwritten through the view to **`99`**, printing **`0 99`**!


### Question 10 ([Assessment] NumPy and Vectorized Computing)
What does this print?
```python
import numpy as np
a = np.arange(0, 10, 2)
b = np.linspace(0, 1, 5)
print(len(a), a[-1], len(b), b[-1])
```

- `5 8 5 0.8`
- `5 8 5 1.0` ✅
- `6 10 5 1.0`
- `5 8 1 0.0`

![](../../00-Attachments/Pasted%20image%2020261205013653.png)

> [!info] Rule
> **`np.arange(start, stop, step)` is stop-EXCLUSIVE (like `range()`), while `np.linspace(start, stop, num)` is stop-INCLUSIVE and always returns floats:**
> - `np.arange(0, 10, 2)` steps by `2` up to—but **excluding**—`10`, giving `array([0, 2, 4, 6, 8])` (`len` = **`5`**, last element = **`8`**).
> - `np.linspace(0, 1, 5)` generates **`5`** evenly spaced floats **including both endpoints `0.0` and `1.0`**, giving `array([0.  , 0.25, 0.5 , 0.75, 1.  ])` (`len` = **`5`**, last element = **`1.0`**).

> [!example] Array Values & Distractor Traps
> - **Array `a` (`np.arange(0, 10, 2)`):** `[0, 2, 4, 6, 8]` $\to$ `len(a)` = **`5`**, `a[-1]` = **`8`**.
> - **Array `b` (`np.linspace(0, 1, 5)`):** `[0.0, 0.25, 0.5, 0.75, 1.0]` $\to$ `len(b)` = **`5`**, `b[-1]` = **`1.0`**.
> - **Final output:** **`5 8 5 1.0`**.
> - **Distractor Traps:**
>   - **`5 8 5 0.8` (Option 1):** Confuses `linspace(0, 1, 5)` with `arange(0, 1, 0.2)` (which would stop at `0.8`).
>   - **`6 10 5 1.0` (Option 3):** Falsely assumes `np.arange` includes the stop value `10`.
>   - **`5 8 1 0.0` (Option 4):** Confuses the 3rd argument (`5` = number of points) with a step size larger than `1`.

> [!tip] Mnemonic: "`arange` Stops Before `stop`; `linspace` Lands Right ON `stop`!"
> `arange(0, 10, 2)` stops before `10` at **`8`** (`5` items), while `linspace(0, 1, 5)` lands right on **`1.0`** (`5` items)—printing **`5 8 5 1.0`**!


### `np.linspace()` Fencepost Rule & Step Size
How `np.linspace(start, stop, num)` calculates evenly spaced points between two endpoints:

- `np.linspace(0, 1, 5)` $\to$ `array([0.  , 0.25, 0.5 , 0.75, 1.  ])` ✅
- `np.linspace(0, 1, 6)` $\to$ `array([0. , 0.2, 0.4, 0.6, 0.8, 1. ])`

> [!info] Rule
> **Fencepost Rule ($\text{num} - 1$ gaps):** Because `np.linspace(start, stop, num)` **includes both `start` and `stop`**, placing `num` points creates **`num - 1` equal intervals** between them:
> $$\text{step} = \frac{\text{stop} - \text{start}}{\text{num} - 1}$$
> - Dividing `[0, 1]` into **5 points** creates **$5 - 1 = 4$ gaps**, so each step is $\frac{1 - 0}{4} = \mathbf{0.25}$.
> - Getting a step of **$0.2$** requires **6 points** ($6 - 1 = 5$ gaps $\to \frac{1}{5} = 0.2$).

> [!example] Side-by-Side Comparison
> ```python
> import numpy as np
>
> np.linspace(0, 1, 5)   # 5 points, 4 gaps of 0.25 -> [0.0, 0.25, 0.5, 0.75, 1.0]
> np.linspace(0, 1, 6)   # 6 points, 5 gaps of 0.20 -> [0.0, 0.2, 0.4, 0.6, 0.8, 1.0]
> np.arange(0, 1, 0.2)   # step=0.2, stop-exclusive  -> [0.0, 0.2, 0.4, 0.6, 0.8] (5 points, stops before 1.0!)
> ```

> [!tip] Mnemonic: "5 Fenceposts = 4 Gaps (`num - 1`)!"
> Divide the total span by **`num - 1`**, not `num`—5 points from `0` to `1` means 4 quarters (**`0.25`** each), while steps of `0.2` take **6** points!


