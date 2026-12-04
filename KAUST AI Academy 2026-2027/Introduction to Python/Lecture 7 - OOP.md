
> [!info] 1. Classes, Objects, `__init__`, & `self`
> - **Class vs. Object:** A **class** (`class Dog:`) is the blueprint/type; an **object** (`d = Dog("Rex")`) is an actual instance created from it.
> - **`__init__(self, ...)`:** The initializer dunder method called automatically when instantiating an object (`Dog("Rex")`) to set up **instance attributes** (`self.name = name`).
> - **`self`:** Explicitly refers to the **current instance** calling the method. Every instance method takes `self` as its first parameter, and Python passes the object automatically (`d.bark()` $\to$ `Dog.bark(d)`).
> - **Instance vs. Class Attributes:** Instance attributes (`self.name`) belong to each individual object; class attributes (defined directly inside `class`, outside `__init__`) are shared across all instances.

> [!important] 2. Dunder (Magic) Methods — Making Built-ins & Operators Work
> Python triggers double-underscore methods automatically when you use built-in functions or operators on your custom objects:
> - **`__str__(self)`** $\to$ `print(obj)` / `str(obj)` (readable string for humans).
> - **`__repr__(self)`** $\to$ REPL / debugging representation (unambiguous developer string).
> - **`__eq__(self, other)`** $\to$ `obj1 == obj2` (value equality instead of default memory-address identity).
> - **`__lt__(self, other)`** $\to$ `obj1 < obj2` and **`sorted(objs)`** (defines ordering).
> - **`__len__(self)`** $\to$ `len(obj)` (must return a non-negative `int`).
> - **`__add__(self, other)`** $\to$ `obj1 + obj2` (returns a new combined object without mutating either operand).
> ```python
> class Vector:
>     def __init__(self, x, y):
>         self.x, self.y = x, y
>     def __repr__(self):
>         return f"Vector({self.x}, {self.y})"
>     def __eq__(self, other):
>         return (self.x, self.y) == (other.x, other.y)
>     def __add__(self, other):
>         return Vector(self.x + other.x, self.y + other.y)
> ```

> [!warning] 3. Encapsulation & `@property`
> - **Convention for internal data:** A single leading underscore (`self._balance`) signals "internal/protected—don't touch directly." (Double underscore `self.__balance` triggers name mangling `_ClassName__balance`).
> - **`@property` & `@<name>.setter`:** Let you expose a method like a clean attribute (`acct.balance`) while enforcing validation on writes (`acct.balance = -50` $\to$ `ValueError`), without changing how callers read or assign it.
> ```python
> class Account:
>     def __init__(self, balance):
>         self._balance = balance
>
>     @property
>     def balance(self):
>         return self._balance
>
>     @balance.setter
>     def balance(self, value):
>         if value < 0:
>             raise ValueError("Balance cannot be negative")
>         self._balance = value
> ```

> [!example] 4. Inheritance (`super()`), Polymorphism, & Abstract Base Classes
> - **Inheritance ("is-a" relationship):** `class Child(Parent):` inherits all attributes and methods from `Parent` and can override or extend them.
> - **`super()`:** Calls the parent class's method (most commonly `super().__init__(...)` inside `Child.__init__` so parent setup isn't duplicated).
> - **Polymorphism & Duck Typing:** Different classes implement the same method name (e.g., `.area()` or `.speak()`), so caller code works uniformly across types without `if isinstance(...)` chains.
> - **Abstract Base Classes (`abc`):** Inheriting from `ABC` and decorating methods with `@abstractmethod` defines a required contract—Python raises **`TypeError`** if anyone tries to instantiate the ABC directly or instantiate a subclass that forgot to implement an abstract method.
> ```python
> from abc import ABC, abstractmethod
>
> class Shape(ABC):
>     @abstractmethod
>     def area(self):
>         pass
>
> class Square(Shape):
>     def __init__(self, side):
>         super().__init__()
>         self.side = side
>     def area(self):
>         return self.side ** 2
> ```

> [!tip] 5. Composition vs. Inheritance & When NOT to Write a Class
> - **Composition ("has-a" relationship):** Build complex objects by storing instances of other classes as attributes (`self.engine = Engine()` inside `Car`) instead of forcing fragile inheritance hierarchies. Prefer composition unless there is a true "is-a" relationship.
> - **When NOT to write a class:**
>   - A **single function** already solves the task cleanly without shared mutable state.
>   - Simple data can live in a **`dict`, `tuple`, or `namedtuple`/`dataclass`** without custom behavior.
>   - A class has only `__init__` and **one other method**—that's usually just a function in disguise!


### Question 1 ([Assessment] Object-Oriented Programming)
A `Student` class needs a helper `is_passing(score)` that only checks whether a number is at least 50. It uses no data from any particular student and does not build objects. Which kind of method fits best?

- A `@staticmethod`, because it needs neither `self` nor `cls` ✅
- A `@property`, so that it can be read without parentheses
- A `@classmethod`, because it receives the class as `cls`
- A dunder method, so that Python calls it automatically

![](../../00-Attachments/Pasted%20image%2020261204231922.png)

> [!info] Rule
> Use **`@staticmethod`** for a utility/helper function that belongs logically inside a class's namespace (`Student.is_passing(75)`) but **needs neither an instance (`self`) nor the class itself (`cls`)**.

> [!example] Method Decorators Comparison
> **✅ Good (`@staticmethod` — receives neither `self` nor `cls`):**
> ```python
> class Student:
>     @staticmethod
>     def is_passing(score):
>         return score >= 50
>
> Student.is_passing(72)   # True (callable directly on the class, no instance needed)
> ```
>
> **❌ Distractor Traps:**
> - **`@property` (Option 2):** Turns an instance method taking `self` into a computed attribute read without parentheses (`student.grade`).
> - **`@classmethod` (Option 3):** Receives `cls` as its first parameter—used for accessing class-level state or factory constructors (`Student.from_dict(...)`).
> - **Dunder method (Option 4):** Hooks into built-in Python operators/functions (`__str__`, `__eq__`, `__len__`), not custom helpers like `is_passing(score)`.

> [!tip] Mnemonic: "Needs Instance $\to$ `self`; Needs Class/Factory $\to$ `cls`; Needs Neither $\to$ `@staticmethod`!"
> Because `is_passing(score)` only inspects the `score` argument passed in, it needs neither `self` nor `cls`—making **`@staticmethod`** the exact right fit!


### Question 2 ([Assessment] Object-Oriented Programming)
What happens when this code runs?
```python
class Student:
    def __init__(self, name, scores):
        self.name = name
        self.scores = scores
    def average(self):
        return sum(self.scores) / len(self.scores)
    def grade(self):
        if average() >= 85:
            return "A"
        return "B"
print(Student("Aisha", [88, 92, 79]).grade())
```

- A `NameError`: the name `average` is not defined ✅
- It prints `B`
- A `TypeError`: `average()` is missing the argument `self`
- It prints `A`

![](../../00-Attachments/Pasted%20image%2020261204232931.png)

> [!info] Rule
> **Inside a class, methods are NOT automatically in local or global scope—you must call them on `self` (`self.average()`).** Because `grade()` writes bare `average()` instead of `self.average()`, Python searches local/enclosing/global/built-in scopes (LEGB), skips the `class Student` namespace, and raises **`NameError: name 'average' is not defined`**.

> [!example] Code Examples (Good vs. `NameError` vs. `TypeError` Traps)
> **✅ Good (`self.average()` looks up the method on the instance):**
> ```python
> def grade(self):
>     if self.average() >= 85:   # 86.33 >= 85 -> True -> returns "A"
>         return "A"
>     return "B"
> ```
>
> **❌ Actual Code (bare `average()` $\to$ `NameError`):**
> ```python
> def grade(self):
>     if average() >= 85:        # NameError: name 'average' is not defined
> ```
>
> **❌ Option 3 Trap (`TypeError` would only happen if called via the class without `self`):**
> ```python
> def grade(self):
>     if Student.average() >= 85: # TypeError: average() missing 1 required positional argument: 'self'
> ```

> [!tip] Mnemonic: "Inside a Class, Always Prefix Sibling Methods with `self.`!"
> Python doesn't implicitly attach `self.` like Java or C++—writing bare `average()` looks outside the class and immediately triggers **`NameError`**!


### Working Version: Calling a Sibling Method Inside a Class

```python
class Student:
    def __init__(self, name, scores):
        self.name = name
        self.scores = scores

    def average(self):
        return sum(self.scores) / len(self.scores)

    def grade(self):
        if self.average() >= 85:   # ✅ Prefix sibling method with self.
            return "A"
        return "B"

print(Student("Aisha", [88, 92, 79]).grade())   # Output: A
```

> [!info] Why It Works Now
> - **`self.average()`** looks up `average` on the current `Student` instance (`"Aisha"`) and passes `self` automatically.
> - `(88 + 92 + 79) / 3` evaluates to `86.33...`, which satisfies `>= 85` and returns `"A"`.

### Question 3 ([Assessment] Object-Oriented Programming)
What happens when this code runs?
```python
class Student:
    def __init__(self, name):
        self.name = name
    def __str__(self):
        print(self.name)
a = Student("Aisha")
print(a)
```

- It prints `Aisha` once and nothing else
- It prints `Aisha`, then raises a `TypeError` (`__str__` returned `None`) ✅
- It prints `Aisha` and then `None` on the next line
- It prints the default text with the class name and a memory address

![](../../00-Attachments/Pasted%20image%2020261204233822.png)

> [!info] Rule
> **`__str__` must `return` a `str`—never `print()` it!** When `print(a)` runs, Python calls `a.__str__()`:
> 1. Inside `__str__`, `print(self.name)` runs and outputs **`Aisha`** to the console.
> 2. Because `__str__` has no `return` statement, it implicitly returns **`None`**.
> 3. `print(a)` checks the return value of `__str__`, rejects `None` because it is not a string, and immediately raises **`TypeError: __str__ returned non-string (type NoneType)`** (instead of printing `None`).

> [!example] Code Examples (Broken vs. Fixed)
> **❌ Broken (`print` inside `__str__` $\to$ prints `Aisha`, then crashes with `TypeError`):**
> ```python
> class Student:
>     def __init__(self, name):
>         self.name = name
>     def __str__(self):
>         print(self.name)   # Outputs "Aisha", then implicitly returns None -> TypeError!
> ```
>
> **✅ Fixed (`return` a `str` inside `__str__` $\to$ prints `Aisha` cleanly):**
> ```python
> class Student:
>     def __init__(self, name):
>         self.name = name
>     def __str__(self):
>         return self.name   # Returns str to print(a) -> outputs "Aisha" with no error
> ```

> [!tip] Mnemonic: "`__str__` Must `return` a String — `print()` Inside `__str__` Triggers `TypeError`!"
> `print(a)` already does the printing for you; `__str__`'s only job is to **`return`** a `str`!


### Question 4 ([Assessment] Object-Oriented Programming)
What does this code print?
```python
class Person:
    pass
class Student(Person):
    pass
class Instructor(Person):
    pass
a = Student()
print(isinstance(a, Person), type(a) == Person,
      isinstance(a, Instructor), issubclass(Student, Person))
```

- `True False False True` ✅
- `False False False True`
- `True True False True`
- `True False True True`

![](../../00-Attachments/Pasted%20image%2020261204234232.png)

> [!info] Rule
> **`isinstance()` respects inheritance, while `type(a) == Class` checks only exact class identity:**
> - `isinstance(obj, Class)` returns `True` if `obj` is an instance of `Class` **or any subclass** of `Class`.
> - `type(obj) == Class` returns `True` **only** if `obj`'s exact runtime class is `Class` (ignoring parent classes).
> - `issubclass(Sub, Parent)` checks whether class `Sub` inherits from `Parent`.

> [!example] Expression-by-Expression Evaluation (`a = Student()`)
> - **`isinstance(a, Person)` $\to$ `True`:** `Student` inherits from `Person` ("a `Student` *is-a* `Person`").
> - **`type(a) == Person` $\to$ `False`:** `type(a)` is `Student`, which is **not** equal to `Person` (Option 3 Trap!).
> - **`isinstance(a, Instructor)` $\to$ `False`:** `Student` and `Instructor` are sibling subclasses—neither inherits from the other.
> - **`issubclass(Student, Person)` $\to$ `True`:** `Student(Person)` directly subclasses `Person`.
> - **Final output:** **`True False False True`**.

> [!tip] Mnemonic: "`isinstance()` Climbs the Family Tree; `type() ==` Checks Only Your Exact Birth Certificate!"
> Because `a` was born a `Student`, `isinstance(a, Person)` is `True`, but `type(a) == Person` is **`False`**!


### Question 5 ([Assessment] Object-Oriented Programming)
In the lecture, `aisha.average()` replaces `average(students["Aisha"]["scores"])`. Which object-oriented idea does this show?

- Polymorphism: `average()` gives the same result for objects of every class
- Abstraction: `average()` is an abstract method that each student overrides
- Inheritance: `Student` takes `average()` from Python’s built-in list class
- Encapsulation: the data and the code that works on it live in the object ✅

![](../../00-Attachments/Pasted%20image%2020261204234824.png)

> [!info] Rule
> **Encapsulation** is the core OOP principle of **bundling data (attributes like `self.scores`) together with the methods that operate on that data (`average(self)`) inside a single object (`aisha`)**. Instead of storing raw dictionaries externally (`students["Aisha"]["scores"]`) and passing them into standalone functions (`average(...)`), the object owns both its state and its behavior (`aisha.average()`).

> [!example] Procedural Dicts vs. Encapsulated Object
> **❌ Procedural / Unencapsulated (data and behavior live separately):**
> ```python
> students = {"Aisha": {"scores": [88, 92, 79]}}
> average(students["Aisha"]["scores"])   # Caller must dig into nested dict keys manually
> ```
>
> **✅ Encapsulated (`Student` object bundles `scores` + `average()` together):**
> ```python
> aisha = Student("Aisha", [88, 92, 79])
> aisha.average()   # Data (self.scores) and method (.average()) live together in the object
> ```
>
> **❌ Distractor Traps:**
> - **Polymorphism (Option 1):** Means different classes respond to the same method name in their *own* way—not giving the "same result for every class."
> - **Abstraction (Option 2):** Instances (`aisha`) don't override abstract methods—*subclasses* override `@abstractmethod` definitions from an `ABC`.
> - **Inheritance (Option 3):** Python's built-in `list` class has no `.average()` method, and `Student` does not inherit from `list`.

> [!tip] Mnemonic: "Encapsulation = Data + Methods Packed in One Capsule!"
> Moving from `average(students["Aisha"]["scores"])` to `aisha.average()` puts the **data** (`scores`) and the **code that uses it** (`average()`) inside the same object capsule!


### Question 6 ([Assessment] Object-Oriented Programming)
What is a docstring, and how can someone read the docstring of a class `Student`?

- A triple-quoted string first in the class body, shown by `help(Student)` ✅
- A `#` comment written just above the class, shown by `print(Student)`
- A string stored in `self.doc`, shown by printing `a.doc` for an object `a`
- A string returned by `__init__`, shown each time a new object of the class is created

![](../../00-Attachments/Pasted%20image%2020261204235154.png)

> [!info] Rule
> **Docstrings (`"""..."""`):** A docstring is a triple-quoted string literal placed as the **very first statement inside a module, class, or function body**. Python automatically attaches it to the object's `.__doc__` attribute, and you can read it anytime with **`help(Student)`** or `print(Student.__doc__)`.

> [!example] Docstring Usage & Distractor Traps
> **✅ Good (Triple-quoted string first inside `class Student:`):**
> ```python
> class Student:
>     """Represents a student and their course scores."""
>     def __init__(self, name):
>         self.name = name
>
> help(Student)            # Displays the formatted docstring
> print(Student.__doc__)   # -> Represents a student and their course scores.
> ```
>
> **❌ Distractor Traps:**
> - **`#` comment above the class (Option 2):** Python's parser completely ignores `#` comments at runtime, and `print(Student)` just outputs `<class '__main__.Student'>`.
> - **`self.doc` / `a.doc` (Option 3):** Python uses double underscores (`Student.__doc__`), not a plain `self.doc` attribute.
> - **Returned by `__init__` (Option 4):** `__init__` must always return `None`—returning a string from `__init__` raises a `TypeError`!

> [!tip] Mnemonic: "Triple Quotes Inside the Top = Docstring; Read It with `help()`!"
> Comments (`#`) vanish when Python runs, whereas a triple-quoted string at the top of `class Student:` stays attached and pops right up with **`help(Student)`**!


### Question 7 ([Assessment] Object-Oriented Programming)
What happens when this code runs?
```python
class Student:
    def contact(self):
        print("student")
class Library:
    def contact(self):
        print("library")
class Room:
    pass
for x in [Student(), Library(), Room()]:
    x.contact()
```

- A `TypeError` at once, because `Library` is not a kind of `Student`
- It prints `student` and `library`, then raises an `AttributeError` ✅
- It prints `student` and `library`; `Room()` is skipped quietly
- It prints `student`, then fails, because `Library` has no parent class

![](../../00-Attachments/Pasted%20image%2020261204235915.png)

> [!info] Rule
> **Duck typing ("If it walks like a duck and quacks like a duck..."):** Python does **not** check inheritance or shared base classes before calling `x.contact()`. As long as an object has a `.contact()` method at runtime, the call succeeds—and if an object lacks that attribute (`Room()`), Python immediately raises **`AttributeError: 'Room' object has no attribute 'contact'`** (it never skips missing methods quietly).

> [!example] Loop Iteration Trace & Distractor Traps
> - **Iteration 1 (`x = Student()`):** Has `.contact()` $\to$ prints **`student`**.
> - **Iteration 2 (`x = Library()`):** Has `.contact()` (no shared parent needed!) $\to$ prints **`library`**.
> - **Iteration 3 (`x = Room()`):** Has no `.contact()` method $\to$ crashes with **`AttributeError: 'Room' object has no attribute 'contact'`**.
> - **Distractor Traps:**
>   - **Options 1 & 4 (`TypeError` / fails on `Library`):** Confuse Python with statically typed languages (like Java/C++) that require a common superclass or interface.
>   - **Option 3 (`Room()` is skipped quietly):** Python never silently ignores missing methods—calling a nonexistent method always raises `AttributeError` unless wrapped in `try/except` or checked with `hasattr()`.

> [!tip] Mnemonic: "Duck Typing Checks Methods at Runtime — No Parent Needed, No Quiet Skipping!"
> `Student` and `Library` both "quack" (`.contact()`), so both print fine—then `Room()` fails to quack and triggers **`AttributeError`**!

### Question 8 ([Assessment] Object-Oriented Programming)
Which statement about `__str__` and `__repr__` is correct?

- `print(a)` always uses `__repr__`; `__str__` is used only by `help(a)`
- A class must define both of them, or `print(a)` raises a `TypeError`
- `__str__` is meant for debugging output, and `__repr__` for end users
- `print(a)` uses `__str__`, or `__repr__` if there is no `__str__` ✅

![](../../00-Attachments/Pasted%20image%2020261205000439.png)

> [!info] Rule
> **`__str__` is for end users (readable display), and `__repr__` is for developers/debugging (unambiguous representation):**
> - When you run **`print(a)`** or `str(a)`, Python looks for **`__str__` first**—and if `__str__` is not defined on the class, Python **falls back to `__repr__`**.
> - When you inspect `a` in the REPL/console or inside a list (`[a]`), Python calls **`__repr__`** directly (never falling back to `__str__`).

> [!example] Fallback Behavior & Distractor Traps
> **✅ Good (`__repr__` acts as fallback when `__str__` is omitted):**
> ```python
> class Student:
>     def __init__(self, name):
>         self.name = name
>     def __repr__(self):
>         return f"Student({self.name!r})"
>
> a = Student("Aisha")
> print(a)   # No __str__ defined -> falls back to __repr__ -> prints: Student('Aisha')
> ```
>
> **❌ Distractor Traps:**
> - **Option 1 (`print(a)` always uses `__repr__`):** Backwards—`print(a)` prefers `__str__`, and `help(a)` reads docstrings (`__doc__`), not `__str__`.
> - **Option 2 (must define both or `TypeError`):** Neither is required—Python inherits default implementations from `object`.
> - **Option 3 (your selected option):** Swaps their roles—`__str__` is for **end users**, while `__repr__` is for **debugging/developers**.

> [!tip] Mnemonic: "`__str__` = User String; `__repr__` = Developer Backup!"
> `print(a)` checks `__str__` first for a friendly user string, and automatically falls back to **`__repr__`** if `__str__` isn't defined!'


### Question 9 ([Assessment] Object-Oriented Programming)
What does this code print?
```python
class Student:
    def __init__(self, name):
        self.name = name
    @classmethod
    def from_text(cls, text):
        return cls(text.strip().upper())
s = Student.from_text("  aisha ")
print(s.name + "!")
```

- An `AttributeError`: the class `Student` has no attribute `name`
- An error, because `cls(...)` cannot be called inside the class
- A `TypeError`: `from_text()` is missing the argument `cls`
- `AISHA!` ✅

![](../../00-Attachments/Pasted%20image%2020261205001048.png)

> [!info] Rule
> **`@classmethod` as an alternative constructor (factory method):** When you call `Student.from_text("  aisha ")`, Python automatically passes the class `Student` as `cls`. Inside the method, calling `cls(...)` runs `Student("AISHA")`, creating and returning a brand-new `Student` instance whose `s.name` is `"AISHA"`.

> [!example] Step-by-Step Execution & Distractor Traps
> - **Call `Student.from_text("  aisha ")`:**
>   1. `cls` automatically receives `Student`, and `text` receives `"  aisha "`.
>   2. `text.strip().upper()` cleans whitespace and uppercases $\to$ `"AISHA"`.
>   3. `cls("AISHA")` calls `Student("AISHA")` $\to$ invokes `__init__(self, "AISHA")`, setting `self.name = "AISHA"`.
>   4. Returns the new `Student` object, assigned to `s`.
> - **`print(s.name + "!")`:** Concatenates `"AISHA" + "!"` $\to$ prints **`AISHA!`**.
> - **Distractor Traps:**
>   - **Option 1 (`AttributeError`):** `s` is a `Student` *instance* (not the `Student` class), so `s.name` exists and equals `"AISHA"`.
>   - **Option 2 (your selected option):** Calling `cls(...)` inside a `@classmethod` is completely valid—it is the standard Python idiom for alternative constructors.
>   - **Option 3 (`TypeError`):** `@classmethod` binds `cls` automatically, just like instance methods bind `self`.

> [!tip] Mnemonic: "`@classmethod` + `cls(...)` = Alternative Constructor Factory!"
> `cls` *is* `Student`—so `cls("AISHA")` simply builds and returns a fresh `Student("AISHA")` instance, making `s.name + "!"` print **`AISHA!`**!


### Question 10 ([Assessment] Object-Oriented Programming)
What happens when this code runs?
```python
class Rectangle:
    def __init__(self, width, height):
        self.width = width
        self.height = height
    @property
    def area(self):
        return self.width * self.height
r = Rectangle(3, 4)
r.area = 50
print(r.area)
```

- It prints `50`
- An `AttributeError`, because `area` has no setter ✅
- It prints `12`; the assignment is quietly ignored
- A `TypeError`, because `area` is a method

![](../../00-Attachments/Pasted%20image%2020261205001240.png)

> [!info] Rule
> **A `@property` without a matching `@<name>.setter` is read-only.** Reading `r.area` calls the getter and returns `12`, while trying to assign `r.area = 50` immediately raises **`AttributeError: property 'area' of 'Rectangle' object has no setter`**.

> [!example] Read-Only `@property` vs. Setter & Distractor Traps
> **❌ Actual Code (No `@area.setter` $\to$ `AttributeError` on assignment):**
> ```python
> r = Rectangle(3, 4)
> print(r.area)   # Works -> 12
> r.area = 50     # AttributeError: property 'area' of 'Rectangle' object has no setter
> ```
>
> **❌ Distractor Traps:**
> - **Option 1 (`It prints 50` — your selected option):** Unlike a regular attribute, a `@property` descriptor intercepts `r.area = 50` instead of overwriting `r.__dict__["area"]`.
> - **Option 3 (`It prints 12; the assignment is quietly ignored`):** Python never silently ignores invalid attribute assignments; it raises `AttributeError`.
> - **Option 4 (`TypeError`):** `@property` wraps the function in a `property` descriptor object, so attempting to set it without a setter raises **`AttributeError`**, not `TypeError`.

> [!tip] Mnemonic: "`@property` Alone = Read-Only; Writing Without `@area.setter` = `AttributeError`!"
> Because `area` only defines a getter (`@property`) and no `@area.setter`, `r.area = 50` is blocked immediately with **`AttributeError`**!


