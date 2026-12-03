
> [!info] 1. Programs & Language Spectrum (Human $\to$ Machine)
> - **Program:** A precise set of instructions for a computer to follow *(analogy: the recipe)*.
> - **Language Spectrum:**
>   1. **Natural Languages** (Arabic, English): Clear to humans, too vague for machines.
>   2. **High-Level Programming Languages** (Python, JavaScript): Logical, readable, hides hardware details so we can focus on the problem.
>   3. **Low-Level Programming Languages** (Assembly, C): Close to hardware, harder to learn and write.
>   4. **Machine Language** (`01001000 00101011`): Pure binary instructions executed directly by hardware.

> [!important] 2. Computer Components & Kitchen Analogy
> | Component | What It Does | Kitchen Analogy |
> | :--- | :--- | :--- |
> | **CPU** | Executes instructions step by step | The chef cooking the recipe |
> | **Memory / RAM** | Holds temporary data while the program runs | The kitchen counter |
> | **Storage** | Holds files and programs long term (**survives a power-off**) | The pantry or recipe bookshelf |
> | **Program** | The instructions to follow | The recipe |
> | **Input** | Data given to the program | Ingredients / orders |
> | **Output** | Result produced by the program | Finished meal / receipt |

> [!example] 3. How Python Runs Code (The Interpreter Pipeline)
> $$\text{Source Code (}\texttt{hello.py}\text{)} \xrightarrow{\text{Compiler}} \text{Byte Code (}\texttt{.pyc}\text{)} \xrightarrow{\text{Python Virtual Machine (PVM) + Libraries}} \text{Output}$$
> 1. **High-level source code:** Written in a file such as `hello.py`.
> 2. **Byte code:** Python translates source code into lower-level **byte code**, stored automatically as `.pyc` files.
> 3. **Python Virtual Machine (PVM):** Executes the byte code and calls reusable **libraries** when needed.
> 4. **Output:** The final result displayed to the user.

> [!abstract] 4. File Formats: `.py` Scripts vs. `.ipynb` Notebooks
> | File | What It Contains | Typical Use | Execution Style |
> | :--- | :--- | :--- | :--- |
> | **`.py`** | Plain Python code saved as a script | Repeatable tasks: homework, data cleaning, automation, multi-file projects, GitHub | Runs **top to bottom, all at once** (`python hello.py`) |
> | **`.ipynb`** | **Code cells** (Python + inline outputs/plots) & **Markdown cells** (formatted text, headings, equations, images) | Data science, AI experiments, teaching, exploration | Runs **in steps** cell by cell; memory persists across executed cells |
> 
> - **IDE (Integrated Development Environment):** Code editor (e.g., **VS Code**) that highlights syntax, suggests completions, and runs files.
> - **Cell Execution Order Rule:** Cells run independently—the **order you run cells in matters**, not their visual order on screen. Changing an earlier cell does *not* automatically rerun later ones; when in doubt, **restart the runtime/kernel and run all cells from top to bottom**.

> [!warning] 5. Google Colab & Temporary Runtimes
> - **How a Colab cell executes:** Browser sends code to a cloud **runtime** (temporary VM/session) $\to$ runtime executes the Python code $\to$ output is sent back below the cell.
> - **Runtime Volatility Caution:**
>   - When a Colab runtime **stops, disconnects, restarts, or times out**, all **memory variables** and **data on the machine** (uploaded datasets, generated files, trained model weights) are **deleted**.
>   - The `.ipynb` notebook itself (your code and text cells) stays saved in Google Drive—always **download** files you want to keep or **save them to Google Drive** by mounting Drive before ending a session.
> - **Course Roadmap:** Start with **Google Colab** (zero setup) $\to$ use notebooks to learn & document $\to$ practice small `.py` scripts $\to$ move toward **VS Code** for larger projects.

> [!summary] Lecture 1 Quick Recap
> - A **program** is a precise set of instructions; **Python** is a **high-level** language.
> - A computer takes **input**, runs it on the **CPU** using **memory**, and produces **output**; **storage** is what survives a power-off.
> - Python translates source code into **byte code** (`.pyc`), which the **Python Virtual Machine** executes.
> - **`.py` scripts** run **all at once**; **`.ipynb` notebooks** run **in steps**, mixing code, text, and output.
> - In a notebook, the **order you run cells in matters**—when in doubt, **restart and run all**.
> - Data on a **Google Colab runtime** is deleted when the runtime stops—**download it or save it to Drive**

