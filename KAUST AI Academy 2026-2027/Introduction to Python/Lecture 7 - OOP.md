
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


