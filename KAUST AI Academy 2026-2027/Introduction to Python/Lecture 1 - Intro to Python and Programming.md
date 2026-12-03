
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


### Question 4 ([Assessment] Intro to Python & Programming)
Python only understands an instruction that follows its exact structure. Which line correctly tells Python to add 5 and 5 and display the result?

- `print(5 + 5`
- `print 5 + 5`
- `print(5 + 5)` ✅
- `Print(5 + 5)`

![](../../00-Attachments/Pasted%20image%2020261203233830.png)

> [!info] Rule
> In Python 3, `print()` is a **built-in function** that strictly follows three syntax rules:
> 1. **All lowercase:** Python is **case-sensitive**, so the function name must be `print` (not `Print`).
> 2. **Balanced parentheses:** Arguments passed to a function must be enclosed inside matching opening `(` and closing `)` parentheses.

> [!example] Whiteboard / Trap Check
> - **Option 1** (`print(5 + 5`) raises a `SyntaxError` because the closing parenthesis `)` is missing.
> - **Option 2** (`print 5 + 5`) raises a `SyntaxError` because Python 3 requires parentheses around `print()` arguments (that syntax only worked in legacy Python 2).
> - **Option 4** (`Print(5 + 5)`) raises a `NameError` because Python is case-sensitive and `Print` with a capital `P` is not defined.

> [!tip] Mnemonic: "Lowercase `print` + Matching `( )`!"
> Every function call in Python needs **exact lowercase spelling** and **both parentheses closed**!


### Question 5 ([Assessment] Intro to Python & Programming)
When you run a code cell in Google Colab, where does the code actually run?

- On a cloud runtime, which sends the output back to your browser ✅
- Inside Google Drive, where the notebook file is stored
- Inside your web browser, using your laptop's own processor
- In a terminal on your own laptop, as if it were a `.py` script

![](../../00-Attachments/Pasted%20image%2020261203234036.png)

> [!info] Rule
> When you run a cell in Google Colab, it follows a three-step cloud loop:
> 1. Your **browser** sends the code to a **cloud runtime** (a temporary virtual machine on Google's servers).
> 2. The **cloud runtime** executes the Python code.
> 3. The **output** is sent back and displayed right underneath the cell in your browser.

> [!example] Whiteboard / Trap Check
> - **Option 2** (`Inside Google Drive, where the notebook file is stored`) confuses **Storage** (Google Drive, where the `.ipynb` file sits) with **Compute/Memory** (the temporary cloud runtime VM that actually executes the code).
> - **Option 3** (`Inside your web browser, using your laptop's own processor`) is false—your browser is just the display interface; Google's cloud hardware (CPU/GPU/TPU) runs the code.
> - **Option 4** (`In a terminal on your own laptop...`) describes local `.py` execution, whereas Colab runs on Google's cloud machines with zero local setup.

> [!tip] Mnemonic: "Browser Sends $\to$ Cloud Runtime Runs $\to$ Output Returns!"
> Switch from Option 2 (Google Drive = storage) to the **1st option** (`On a cloud runtime, which sends the output back to your browser`)!


### Question 6 ([Assessment] Intro to Python & Programming)
In the chef analogy, storage is the pantry or the kitchen shelves. Which property of storage does this capture?

- It holds only the data that is being processed right now
- It keeps files and programs for the long term ✅
- It is the finished result that a program produces
- It carries out the instructions of the program one by one

![](../../00-Attachments/Pasted%20image%2020261203234307.png)

> [!info] Rule
> In the computer-as-a-kitchen analogy, each hardware/software role maps to a distinct part of cooking:
> - **Storage (SSD/HDD):** The **pantry or recipe bookshelf**—keeps files, datasets, and programs safely stored **for the long term** (and survives a power-off).
> - **Memory / RAM:** The **kitchen counter**—holds temporary ingredients/data actively being used right now (cleared when the session/power ends).
> - **CPU:** The **chef**—executes instructions step by step.
> - **Output:** The **finished meal / receipt**—the final result produced by the program.

> [!example] Whiteboard / Trap Check
> - **Option 1** (`It holds only the data that is being processed right now`) describes **Memory / RAM** (the kitchen counter), not Storage.
> - **Option 3** (`It is the finished result that a program produces`) describes **Output** (the finished meal/receipt).
> - **Option 4** (`It carries out the instructions of the program one by one`) describes the **CPU** (the chef).

> [!tip] Mnemonic: "Counter Clears Tonight, Pantry Stays for Months"
> When the kitchen closes (power off), anything left on the **counter (RAM)** gets tossed, while canned goods on the **pantry shelves (Storage)** sit untouched until next week!


### Question 7 ([Assessment] Intro to Python & Programming)
Yesterday a Colab notebook read a CSV file that you had uploaded to the runtime (not to Google Drive) and displayed a table. Today you reopen the notebook: the table is still visible, but running the cell again gives an error saying the file cannot be found. Why?

- A cell's output can be shown only once, after which the file is locked
- The output was saved in the notebook; the file ended with the old runtime ✅
- The CSV file was turned into byte code, so it cannot be read again
- Google Drive deletes every uploaded CSV file after one day

![](../../00-Attachments/Pasted%20image%2020261203234436.png)

> [!info] Rule
> In Google Colab, the **`.ipynb` notebook file** (stored in Google Drive) saves your **code cells, Markdown text, and previously rendered outputs** (like that displayed table). However, any file uploaded directly to the **Colab runtime** lives only on that temporary cloud virtual machine—once the runtime disconnects or times out overnight, the runtime's local disk and memory are completely wiped.

> [!example] Whiteboard / Trap Check
> - **Option 1** (`A cell's output can be shown only once...`) is false—cells can be rerun endlessly as long as the input file still exists on disk.
> - **Option 3** (`The CSV file was turned into byte code...`) confuses data files (`.csv`) with Python source code (`.py`), which is what Python compiles into `.pyc` byte code.
> - **Option 4** (`Google Drive deletes every uploaded CSV file after one day`) is false—files saved to Google Drive are persistent storage; the CSV vanished precisely because it was uploaded to the temporary **runtime**, *not* Google Drive.

> [!tip] Mnemonic: "A Receipt Survives in Your Wallet After the Food Truck Drives Away"
> Your `.ipynb` notebook keeps the printed receipt (the saved output table), while the ingredients inside the temporary food truck (the runtime's uploaded CSV) vanish the moment the truck clocks out!


### Question 8 ([Assessment] Intro to Python & Programming)
Why does the course start with Google Colab instead of installing tools on your own computer?

- Python code can only be run inside Google Colab notebooks
- Colab is the best tool for large projects with many files
- It removes setup barriers, so you can start on Python at once ✅
- Code in Colab always runs faster than code anywhere else

![](../../00-Attachments/Pasted%20image%2020261203234627.png)

> [!info] Rule
> **Google Colab** runs directly in your web browser on Google's cloud servers with **zero local Python installation or environment configuration**. Starting in Colab eliminates setup headaches so beginners can focus immediately on writing and learning Python, before later moving to local `.py` scripts and full IDEs like **VS Code** for larger, multi-file projects.

> [!example] Whiteboard / Trap Check
> - **Option 1** (`Python code can only be run inside Google Colab notebooks`) is false—Python runs locally via terminals, `.py` scripts, and IDEs like VS Code as well as in cloud notebooks.
> - **Option 2** (`Colab is the best tool for large projects with many files`) gets the roadmap backwards: notebooks are built for learning, exploration, and experiments, whereas local `.py` scripts and **VS Code** are better suited for large, multi-file projects.
> - **Option 4** (`Code in Colab always runs faster than code anywhere else`) is false—cloud network round-trips and shared free-tier runtimes aren't universally faster than a strong local machine.

> [!tip] Mnemonic: "Test-Drive on Google's Track Before Buying a Garage"
> Colab gives you a pre-fueled car in your browser so you learn to drive Python on day one—you only build your own local workshop (VS Code + `.py` files) once you're ready for heavy multi-file projects!


### Question 9 ([Assessment] Intro to Python & Programming)
Your Colab runtime times out and is shut down. Which of these is still there when you reopen the notebook later?

- An image file your code saved on the runtime
- Model weights you trained and saved on the runtime
- A CSV file you uploaded to the runtime
- The notebook's code, outputs and markdown text ✅

![](../../00-Attachments/Pasted%20image%2020261203235100.png)

> [!info] Rule
> Google Colab separates your **`.ipynb` notebook file** (stored persistently in Google Drive) from the **cloud runtime** (a temporary virtual machine):
> - **Survives runtime shutdown:** Everything inside the `.ipynb` document itself—your **code cells, rendered outputs, and Markdown text**.
> - **Wiped on runtime shutdown:** All RAM variables and every file created or uploaded on the runtime machine (generated images, trained model weights, uploaded CSVs) unless explicitly saved to Google Drive or downloaded.

> [!example] Whiteboard / Trap Check
> - **Option 1** (`An image file your code saved on the runtime`) is deleted because files written to the runtime's local disk disappear when the VM shuts down.
> - **Option 2** (`Model weights you trained and saved on the runtime`) are wiped along with the runtime unless mounted and saved to Google Drive or downloaded locally.
> - **Option 3** (`A CSV file you uploaded to the runtime`) is temporary runtime storage and vanishes upon timeout/disconnect.

> [!tip] Mnemonic: "The Chalkboard Stays Hung on the Wall; Everything on the Desk Gets Swept"
> Your `.ipynb` notebook is the chalkboard mounted in Google Drive (preserving code, Markdown notes, and printed outputs), while files placed on the runtime machine sit on a rental desk that gets cleared clean after hours!


### Question 10 ([Assessment] Intro to Python & Programming)
Interactive Python notebooks, such as the ones used in Google Colab, are saved with which file extension?

- `.pyc`
- `.ipynb` ✅
- `.py`
- `.md`

![](../../00-Attachments/Pasted%20image%2020261203235225.png)

> [!info] Rule
> **`.ipynb`** stands for **IPython Notebook**—the standard file format used by Jupyter and Google Colab to store interactive code cells, inline outputs/plots, and Markdown text cells together in one document.

> [!example] Whiteboard / Trap Check
> - **`.pyc`** (`Python Compiled`): Cached **byte code** automatically generated for the Python Virtual Machine—not an interactive notebook.
> - **`.py`** (`Python`): Plain-text Python **script** that runs top-to-bottom all at once without cells or saved outputs.
> - **`.md`** (`Markdown`): Formatted text/notes file only—contains no executable code.

> [!tip] Mnemonic: "`ipy` + `nb` = Interactive Python NoteBook"
> Read the letters out loud: **I-PY-NB** literally spells **I**nteractive **Py**thon **N**ote**b**ook, whereas `.py**c**` is **c**ompiled byte code!


