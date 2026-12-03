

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


