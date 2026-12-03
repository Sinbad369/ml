

> [!info] 1. Lists (`[]`) — Ordered, Mutable Sequences
> - **Create, Index & Slice:**
>   - `nums = [10, 20, 30, 40]`
>   - Indexing: `nums[0]` $\to$ `10`, `nums[-1]` $\to$ `40`
>   - Slicing (`stop` is exclusive): `nums[1:3]` $\to$ `[20, 30]`
> - **Grow & Remove (Mutate in place):**
>   - `nums.append(50)` $\to$ adds one item to the end (`[10, 20, 30, 40, 50]`)
>   - `nums.extend([60, 70])` $\to$ unpacks and adds multiple items (`[..., 60, 70]`)
>   - `nums.insert(1, 15)` $\to$ inserts `15` at index `1`
>   - `nums.pop()` $\to$ removes & returns the last item (or `pop(i)` at index `i`)
>   - `nums.remove(20)` $\to$ removes the **first** matching value `20`
> - **Sorting (`sort()` vs `sorted()`):**
>   - `nums.sort()` $\to$ sorts the list **in place** and returns `None`! (Trap: `x = nums.sort()` makes `x` equal to `None`!)
>   - `sorted(nums)` $\to$ returns a **brand-new sorted list**, leaving `nums` untouched.

> [!warning] 2. Aliasing vs. Copying Lists (`b = a` Trap!)
> - **`b = a` does NOT copy the list!** Both `a` and `b` point to the **exact same list in memory** (aliasing). Mutating `b.append(99)` also changes `a`!
> - **How to make a real (shallow) copy:**
>   - `b = a.copy()`
>   - `b = a[:]`
>   - `b = list(a)`

> [!important] 3. Tuples (`()`) — Ordered, Immutable Fixed Records
> - **Syntax:** `point = (10, 20)` | Single-item tuple **must** have a trailing comma: `single = (5,)` (without the comma, `(5)` is just the integer `5`!).
> - **Key Rule:** Indexed and sliced just like lists (`point[0]`), but **immutable**—you cannot add, remove, or overwrite items (`point[0] = 99` raises a `TypeError`).
> - **Use case:** Fixed records that should not change (coordinates, RGB colors, database rows) and tuple unpacking (`x, y = point`).

> [!example] 4. Dictionaries (`{key: value}`) — Key-Value Lookups
> - **Create & Access:**
>   - `user = {"name": "Aisha", "age": 20}`
>   - `user["name"]` $\to$ `"Aisha"` (raises `KeyError` if the key does not exist!)
>   - `user.get("city", "Unknown")` $\to$ safely returns `"Unknown"` (or `None` by default) instead of crashing when a key is missing.
> - **Add, Update & Delete:**
>   - `user["age"] = 21` (updates existing key) | `user["city"] = "Jeddah"` (adds new key)
>   - `del user["age"]` or `user.pop("age")`
> - **Views & Key Rules:**
>   - `user.keys()`, `user.values()`, `user.items()`
>   - Keys must be **unique** and **immutable/hashable** (`str`, `int`, `tuple` work; `list` cannot be a dictionary key!).

> [!abstract] 5. Sets (`{a, b}` or `set()`) — Unique Items & Fast Membership
> - **Create:** `tags = {"python", "ai", "python"}` $\to$ `{"python", "ai"}` (duplicates vanish automatically; unordered, so **no indexing** `tags[0]`!).
> - **Empty set trap:** `{}` creates an empty **dict**—use **`set()`** for an empty set!
> - **Operations:** `s.add(x)`, `s.remove(x)` (crashes if missing), `s.discard(x)` (safe if missing), union `a | b`, intersection `a & b`, difference `a - b`.
> - **Superpower:** Instant $O(1)$ membership checks (`"ai" in tags` $\to$ `True`), even on millions of items.

> [!tip] 6. Golden Rule: Picking the Right Container
> - **Need order + ability to change items?** $\to$ **`list`** (`[]`)
> - **Need a fixed record that never changes?** $\to$ **`tuple`** (`()`)
> - **Need to look up values by a label/name?** $\to$ **`dict`** (`{k: v}`)
> - **Need unique items only or fast `"x in container"` checks?** $\to$ **`set`** (`set()`)


### Question 1 ([Assessment] Containers: Lists, Dictionaries, Sets & Tuples)
Which line sorts the list `scores` from largest to smallest, changing `scores` itself?

- `sorted(scores)`
- `scores.sort(reverse=True)` ✅
- `scores.sort()`
- `scores = scores.sort(reverse=True)`

![](../../00-Attachments/Pasted%20image%2020261204012524.png)

> [!info] Rule
> - **`.sort(reverse=True)`** mutates the list **in place** in descending order (largest to smallest) and returns **`None`**.
> - Because `.sort()` modifies `scores` directly and returns `None`, you must call it as a standalone statement (`scores.sort(reverse=True)`), **never** assign its return value back to `scores`.

> [!example] Whiteboard / Trap Check
> - **`sorted(scores)`** leaves `scores` unchanged, sorts in ascending order (smallest to largest), and returns a new list.
> - **`scores.sort()`** mutates `scores` in place, but sorts from **smallest to largest** (`reverse=False` by default).
> - **`scores = scores.sort(reverse=True)`** is the classic trap—`.sort()` sorts the list and then returns `None`, wiping out `scores` so `scores` becomes `None`!

> [!tip] Mnemonic: "`.sort()` Is an In-Place Makeover That Hands Back an Empty Receipt (`None`)"
> Calling `scores.sort(reverse=True)` rearranges the furniture inside the room itself—if you write `scores = scores.sort(...)`, you throw away the room and keep the empty receipt (`None`)!


### Question 2 ([Assessment] Containers: Lists, Dictionaries, Sets & Tuples)
Which line raises an error, and which error is it?
```python
d = {}
d["name"] = "Aisha"
d[2026] = "year"
d[(3, 7)] = "point"
d[[3, 7]] = "point"
```

- Line 4 raises a `TypeError`
- Line 3 raises a `KeyError`
- Line 5 raises a `TypeError` ✅
- No line raises an error

![](../../00-Attachments/Pasted%20image%2020261204012945.png)

> [!info] Rule
> Dictionary keys in Python must be **immutable (hashable)** so their hash value never changes while inside the dictionary:
> - **Valid keys:** `str` (`"name"`), `int` (`2026`), and `tuple` of immutables (`(3, 7)`).
> - **Invalid keys:** Mutable containers like **`list`** (`[3, 7]`) are unhashable—using a list as a key raises `TypeError: unhashable type: 'list'`.

> [!example] Whiteboard / Trap Check
> - **Line 3 (`d[2026] = "year"`):** Assigning (`=`) to a new key **adds** that key-value pair to the dictionary—`KeyError` only happens when you *read* a missing key (`d[2026]`), not when you assign one! Plus, `2026` (`int`) is completely valid as a key.
> - **Line 4 (`d[(3, 7)] = "point"`):** `(3, 7)` is a **tuple** (immutable), so it works cleanly as a dictionary key.
> - **Line 5 (`d[[3, 7]] = "point"`):** `[3, 7]` is a **list** (mutable/unhashable), which triggers `TypeError: unhashable type: 'list'`.

> [!tip] Mnemonic: "Dict Keys Must Be Carved in Stone, Never Written in Pencil"
> Strings (`"name"`), integers (`2026`), and tuples (`(3, 7)`) are carved in stone (immutable), whereas a list (`[3, 7]`) is written in erasable pencil—Python refuses to file a key that someone could mutate later (`TypeError`)!


### Question 3 ([Assessment] Containers: Lists, Dictionaries, Sets & Tuples)
What does this code print?
```python
grades = {"Aisha": 88, "Omar": 92}
a = grades.get("Aisha")
b = grades.get("Sara")
c = grades.get("Sara", 0)
print(a, b, c)
```

- `88 0 0`
- `88 None None`
- `88 None 0` ✅
- Line 3 raises a `KeyError`

![](../../00-Attachments/Pasted%20image%2020261204013432.png)

> [!info] Rule
> **`dict.get(key, default=None)`** safely looks up a key without ever raising a `KeyError`:
> - **`grades.get("Aisha")`** finds `"Aisha"` and returns `88` (`a = 88`).
> - **`grades.get("Sara")`** does not find `"Sara"` and returns the built-in default **`None`** (`b = None`).
> - **`grades.get("Sara", 0)`** does not find `"Sara"` and returns the custom fallback **`0`** (`c = 0`).

> [!example] Whiteboard / Trap Check
> - **`88 0 0`** assumes `.get()` defaults to `0` when no fallback is given—its default is `None`, not `0`.
> - **`88 None None`** ignores the explicit `0` fallback passed as the second argument on line 4.
> - **Line 3 raises a `KeyError`** is the classic trap—square-bracket lookup `grades["Sara"]` raises `KeyError`, whereas `.get("Sara")` was specifically designed to avoid crashing and return `None` instead.

> [!tip] Mnemonic: "`[ ]` Demands the Key at Gunpoint (`KeyError`); `.get()` Politely Hands Back `None` (or Your Backup)!"
> Square brackets `grades["Sara"]` crash if the key is missing, while `.get("Sara")` gently returns `None`—unless you hand it a safety net like `.get("Sara", 0)`!


### Question 4 ([Assessment] Containers: Lists, Dictionaries, Sets & Tuples)
A program checks, many times, whether a visitor's ID is in a collection of banned IDs. Each ID is stored once and the order does not matter. Which container fits best?

- A dictionary
- A list
- A tuple
- A set ✅

![](../../00-Attachments/Pasted%20image%2020261204013641.png)

> [!info] Rule
> A **`set`** is built specifically for **unique items** (automatic deduplication), **unordered** collections, and **instant $O(1)$ hash-based membership checks** (`visitor_id in banned_ids`), making repeated lookups blazingly fast regardless of how large the collection grows.

> [!example] Whiteboard / Trap Check
> - **A dictionary** stores `key: value` pairs—here we only have standalone IDs with no mapped values attached to each ID.
> - **A list** scans items one-by-one from start to finish ($O(n)$) on every `in` check, allows duplicates, and preserves order that we explicitly don't need.
> - **A tuple** also scans linearly ($O(n)$) for membership checks, allows duplicates, and is designed for ordered fixed records rather than fast membership sets.

> [!tip] Mnemonic: "A `set` Is a VIP Bouncer With a Hash-Clipboard"
> Instead of reading a long paper scroll line-by-line (`list`/`tuple`), a `set` checks `id in banned_ids` in a single instant glance—with zero duplicate names and no concern for seating order!


### Question 5 ([Assessment] Containers: Lists, Dictionaries, Sets & Tuples)
What does this code print?
```python
nums = [5, 3, 5, 9]
print(nums.index(5), nums.count(5), nums.count(7))
```

- `2 2 0`
- `0 1 0`
- `0 2 0` ✅
- `1 2 0`

![](../../00-Attachments/Pasted%20image%2020261204013929.png)

> [!info] Rule
> - **`list.index(x)`** returns the **0-based index of the FIRST matching occurrence** of `x` scanning left-to-right: the first `5` sits at index **`0`**.
> - **`list.count(x)`** returns the **total number of times** `x` appears anywhere in the list (`nums.count(5)` $\to$ **`2`**), and cleanly returns **`0`** if the value is absent (`nums.count(7)` $\to$ **`0`**).

> [!example] Whiteboard / Trap Check
> - **`2 2 0`** returns index `2` (the *second* `5`) instead of stopping at the first `5` at index `0`.
> - **`0 1 0`** undercounts `5` as `1` instead of `2`.
> - **`1 2 0`** uses 1-based counting (`1`) instead of Python's 0-based indexing (`0`).

> [!tip] Mnemonic: "`.index()` Stops at the First Door; `.count()` Tally-Checks Every Room!"
> `.index(5)` rings the doorbell of the **first** `5` it sees (`0`) and stops, while `.count()` walks the whole hallway tallying every match (`2` for `5`, `0` for `7`)!


### Question 6 ([Assessment] Containers: Lists, Dictionaries, Sets & Tuples)
What does this code print?
```python
a, b = 1, 2
a = b
b = a
print(a, b)
a, b = 1, 2
a, b = b, a
print(a, b)
```

- `2 2, then 2 1` ✅
- `1 2, then 2 1`
- `2 1, then 2 1`
- `2 2, then 2 2`

![](../../00-Attachments/Pasted%20image%2020261204014130.png)

> [!info] Rule
> - **Sequential assignment (`a = b` then `b = a`):** Line 2 overwrites `a` with `b`'s value (`2`), destroying the original `1` before line 3 runs—so line 3 sets `b` equal to `a` (`2`), printing `2 2`.
> - **Tuple packing & unpacking (`a, b = b, a`):** Python evaluates the **entire right-hand side tuple `(b, a)` $\to$ `(2, 1)` first** before unpacking into `a` and `b` simultaneously—cleanly swapping them to print `2 1`.

> [!example] Whiteboard / Trap Check
> - **`1 2, then 2 1`** assumes `a = b` and `b = a` cancel each other out—they don't, because `a = b` erases `1` immediately.
> - **`2 1, then 2 1`** assumes two sequential assignments swap variables without a temporary variable—that fails in every programming language.
> - **`2 2, then 2 2`** ignores how Python's right-to-left tuple evaluation (`a, b = b, a`) snapshots both values before overwriting either variable.

> [!tip] Mnemonic: "Sequential Overwrites Spill the First Cup; Tuple Unpacking Swaps Both Hands at Once!"
> Pouring cup `b` into cup `a` (`a = b`) dumps `1` onto the floor so `b = a` just pours `2` back into `b` (`2 2`), whereas `a, b = b, a` grabs both cups in a tuple `(2, 1)` mid-air and sets them down swapped (`2 1`)!


### Question 7 ([Assessment] Containers: Lists, Dictionaries, Sets & Tuples)
Which statement about the list methods `append` and `insert` is correct?

- They change the list in place and return the updated list
- `append` changes it in place; `insert` returns a new list
- They change the list in place and return `None` ✅
- They return a new list and leave the original unchanged

![](../../00-Attachments/Pasted%20image%2020261204014317.png)

> [!info] Rule
> In Python, mutating list methods—including **`append()`**, **`insert()`**, **`extend()`**, **`remove()`**, **`sort()`**, and **`reverse()`**—modify the original list **in place** and always return **`None`** (never the updated list).

> [!example] Whiteboard / Trap Check
> - **Option 1** (`They change the list in place and return the updated list`) is the classic trap—writing `nums = nums.append(5)` wipes out `nums` and sets it to `None`!
> - **Option 2** (`append changes it in place; insert returns a new list`) is false—both `append` and `insert` mutate the list directly and return `None`.
> - **Option 4** (`They return a new list and leave the original unchanged`) describes string methods (since strings are immutable) or `sorted(nums)`, not mutating list methods.

> [!tip] Mnemonic: "Mutating List Methods Are Silent Workers — They Fix the Box and Hand Back `None`"
> Just like `.sort()` from Question 1, `.append()` and `.insert()` remodel the list right where it sits and return `None` so you never accidentally mistake a mutation for a copy!



### Question 8 ([Assessment] Containers: Lists, Dictionaries, Sets & Tuples)
Which statement correctly compares `grades.pop("Omar")` and `del grades["Omar"]`?

- `pop` removes only the value and keeps the key `"Omar"`
- Both remove the key `"Omar"`; only `del` returns its value
- Both remove the key `"Omar"`; only `pop` returns its value ✅
- `del` deletes the whole dictionary, not just one key

![](../../00-Attachments/Pasted%20image%2020261204014627.png)

> [!info] Rule
> Both **`grades.pop("Omar")`** and **`del grades["Omar"]`** delete the `"Omar"` key-value entry from the dictionary, with one key difference:
> - **`grades.pop("Omar")`** is a **method expression** that removes the entry **and returns its associated value** (e.g., `92`) so you can store or use it.
> - **`del grades["Omar"]`** is a **statement** (not a function/expression) that silently deletes the entry and **returns nothing** (trying `x = del grades["Omar"]` is a `SyntaxError`).

> [!example] Whiteboard / Trap Check
> - **Option 1** (`pop removes only the value and keeps the key "Omar"`) is false—a dictionary key cannot exist without a value, so `.pop("Omar")` removes the entire `"Omar"` key-value pair.
> - **Option 2** (`Both remove the key "Omar"; only del returns its value`) reverses the two—`del` is a statement with no return value, whereas `.pop()` returns the removed value.
> - **Option 4** (`del deletes the whole dictionary, not just one key`) confuses `del grades` (which deletes the variable name `grades`) with `del grades["Omar"]` (which deletes only the `"Omar"` key inside `grades`).

> [!tip] Mnemonic: "`pop` Pops the Prize Into Your Hand; `del` Drops It Straight Into the Shredder!"
> Think of a toaster (`grades.pop("Omar")`): it ejects the key out of the dictionary and **pops the value (`92`) right into your hand**, whereas `del grades["Omar"]` shreds it on the spot with nothing returned!



### Question 9 ([Assessment] Containers: Lists, Dictionaries, Sets & Tuples)
What does this code print?
```python
nums = [10, 20, 30, 40, 50, 60]
print(nums[0:5:2])
```

- `[20, 40]`
- `[10, 20, 30, 40, 50]`
- `[10, 30, 50]` ✅
- `[10, 30]`

![](../../00-Attachments/Pasted%20image%2020261204014822.png)

> [!info] Rule
> Extended slicing **`list[start:stop:step]`** starts at index `start` (`0`), stops **before** index `stop` (`5`), and jumps forward by `step` (`2`) each time:
> - Index `0`: `10`
> - Index `2` (`0 + 2`): `30`
> - Index `4` (`2 + 2`): `50`
> - Next index `6` is $\ge 5$, so it stops $\to$ **`[10, 30, 50]`**.

> [!example] Whiteboard / Trap Check
> - **`[20, 40]`** (`nums[1:5:2]`) starts at index `1` instead of index `0`.
> - **`[10, 20, 30, 40, 50]`** (`nums[0:5]`) ignores the `:2` step and grabs every element before index `5`.
> - **`[10, 30]`** (`nums[0:4:2]`) treats `stop=5` as inclusive-or-off-by-one, forgetting that index `4` (`50`) is strictly less than `5` (`4 < 5`) so it **is** included.

> [!tip] Mnemonic: "`[start:stop:step]` = Hop Every `step` Tiles Until You Hit the `stop` Wall!"
> Stand on tile `0` (`10`), leap 2 tiles at a time (`0` $\to$ `2` $\to$ `4`), and freeze right before hitting the wall at tile `5` (`60`)—landing on `[10, 30, 50]`!


### Question 10 ([Assessment] Containers: Lists, Dictionaries, Sets & Tuples)
Which statement about `mixed = [7, 2.5, "hi", True, None]` is correct?

- It is valid, but `None` is not stored, so it has 4 items
- It raises a `TypeError`, because all items in a list must share one type
- It is valid, but Python turns every item into a string
- It is a valid list of 5 items; lists can mix value types ✅

![](../../00-Attachments/Pasted%20image%2020261204014937.png)

> [!info] Rule
> Python **`list`** objects are **heterogeneous**, meaning a single list can hold elements of any mix of data types (`int`, `float`, `str`, `bool`, `NoneType`, other lists, etc.) without converting them—and **`None` is a real object (`NoneType`)**, so `len(mixed)` is **`5`**.

> [!example] Whiteboard / Trap Check
> - **Option 1** (`It is valid, but None is not stored, so it has 4 items`) is the trap—`None` is a concrete value representing "no value," not an empty slot that vanishes, so `mixed[4]` is `None` and `len(mixed)` is `5`.
> - **Option 2** (`It raises a TypeError, because all items in a list must share one type`) describes typed arrays in languages like C/Java, not Python lists.
> - **Option 3** (`It is valid, but Python turns every item into a string`) is false—`7` stays an `int`, `2.5` stays a `float`, `True` stays a `bool`, and `None` stays `NoneType`.

> [!tip] Mnemonic: "A Python List Is a Bento Box, Not a Uniform Carton — Even `None` Gets Its Own Compartment!"
> Unlike an egg carton that only holds identical eggs, a Python `list` holds sushi (`7`), rice (`2.5`), wasabi (`"hi"`), soy sauce (`True`), and an intentionally empty sauce dish (`None`)—5 distinct compartments, 5 items!



