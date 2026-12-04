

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



