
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


### Question 1 ([Assessment] Intro to Python & Programming)
Which sequence describes how Python runs a program, as shown in the lecture?

- Source code (`.py`) $\to$ byte code $\to$ Python Virtual Machine $\to$ output ✅
- Byte code $\to$ source code (`.py`) $\to$ Python Virtual Machine $\to$ output
- Source code (`.py`) $\to$ Python Virtual Machine $\to$ byte code $\to$ output
- Source code (`.py`) $\to$ output, with no translation step in between

![](../../00-Attachments/Pasted%20image%2020261203232725.png)

> [!info] Rule
> Python runs your program in a four-stage execution pipeline:
> $$\text{Source code (}\texttt{.py}\text{)} \xrightarrow{\text{Compiler}} \text{Byte code (}\texttt{.pyc}\text{)} \xrightarrow{\text{Python Virtual Machine (PVM)}} \text{Output}$$
> 1. You write human-readable **source code** (`.py`).
> 2. Python's compiler translates it into lower-level **byte code** (`.pyc`).
> 3. The **Python Virtual Machine (PVM)** executes that byte code (calling libraries as needed) to produce the final **output**.

> [!example] Whiteboard / Trap Check
> - **Option 2** (`Byte code -> source code...`) reverses the first two steps—you write `.py` source code first, and Python generates byte code from it.
> - **Option 3** (`Source code -> PVM -> byte code...`) puts the PVM before byte code; the PVM executes byte code *after* translation, not before.
> - **Option 4** (`Source code -> output, with no translation step...`) misses the intermediate compilation to byte code (`.pyc`).

> [!tip] Mnemonic: "Write `.py` $\to$ Compile to Byte Code $\to$ Run on PVM $\to$ Output!"
> Source code always comes **first**, byte code sits in the **middle**, and the **PVM** turns that byte code into **output**!

### Question 2 ([Assessment] Intro to Python & Programming)
A student wants to explore a dataset step by step, see each result right below the code that produced it, and write notes between the steps. Which format fits this best?

- A `.py` script run from a terminal
- A markdown file with no code in it
- A `.pyc` file of cached byte code
- An interactive Python notebook ✅

![](../../00-Attachments/Pasted%20image%2020261203232953.png)

> [!info] Rule
> An **interactive Python notebook (`.ipynb`)**—such as Jupyter Notebook or Google Colab—is built out of two types of cells:
> - **Code cells:** Run Python step by step and display each result/plot directly underneath the cell that produced it.
> - **Markdown cells:** Let you write formatted notes, headings, equations, and explanations right between code steps.

> [!example] Whiteboard / Trap Check
> - **Option 1** (`A .py script run from a terminal`) executes all code top-to-bottom in one go without inline outputs or formatted Markdown note blocks between steps.
> - **Option 2** (`A markdown file with no code in it`) holds formatted text notes only—it cannot execute Python code.
> - **Option 3** (`A .pyc file of cached byte code`) is an internal compiled binary file generated automatically for the Python Virtual Machine, not a human-editable notebook or script.

> [!tip] Mnemonic: "Step-by-Step Code + Inline Outputs + Notes = `.ipynb` Notebook!"
> Whenever you see **step-by-step exploration**, **results below code**, and **notes between steps**, switch from `.pyc` (cached byte code) to **An interactive Python notebook**!


### Question 3 ([Assessment] Intro to Python & Programming)
Which statement about running cells in a notebook is correct?

- Markdown cells must be run first, or code cells will not work
- Cells can run one by one in any order, so the run order matters ✅
- Each cell runs in its own separate Python, so cells share nothing
- Clicking one cell always runs every cell in the notebook together

![](../../00-Attachments/Pasted%20image%2020261203233221.png)

> [!info] Rule
> In an interactive notebook (`.ipynb`), cells execute independently and **share the same Python runtime memory**:
> - You can run cells **one by one in any order**—meaning the **execution order matters**, not the visual top-to-bottom layout on screen.
> - Running Cell 5 before Cell 2 (where a variable is defined) causes an error, and editing an earlier cell does not automatically rerun later cells.

> [!example] Whiteboard / Trap Check
> - **Option 1** (`Markdown cells must be run first...`) is false—Markdown cells only hold formatted text/notes and have zero effect on whether code cells run.
> - **Option 3** (`Each cell runs in its own separate Python...`) is false—all cells share a single runtime memory so variables defined in one cell remain available in subsequent cells.
> - **Option 4** (`Clicking one cell always runs every cell...`) describes a `.py` script running all at once, whereas clicking a notebook cell runs just that cell (unless you explicitly choose "Run all").

> [!tip] Mnemonic: "Shared Memory + Any Order $\implies$ Run Order Matters!"
> Switch from Option 1 to the **2nd option** (`Cells can run one by one in any order, so the run order matters`)!




