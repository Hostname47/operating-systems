# Operating Systems - Part 1 - Virtualization

A running program on an OS does one simple job: It executes instructions. (Many millions, sometimes billions of instructions are executed per second).

CPU fetches instructions from memory code segment, then decodes it and execute it (things like: add two numbers, access memory, check a condition..).

Von Neumann model of computing3

The core idea is simple: a single shared memory holds both **instructions and data**, and a CPU fetches/executes them one at a time in a cycle — fetch → decode → execute → writeback.

Key ideas in the model:

![Von Neumann architecture diagram showing CPU (ALU, Control unit, Registers, Fetch-Decode-Execute cycle) connected via a system bus to Memory (instructions and data in shared space) and I/O devices](images/von-neumann-architecture.png)

**Single shared memory** — instructions and data live in the same address space. This is the defining trait (and the source of the "von Neumann bottleneck").

**Sequential execution** — the control unit runs a loop: fetch instruction from memory → decode it → execute → repeat. The Program Counter (PC) tracks where you are.

**The bottleneck** — because instructions _and_ data share the same bus to memory, you can't fetch the next instruction while reading/writing data. That bandwidth limit is why modern CPUs add caches, pipelines, and Harvard-like splits internally.

Von Neumann wasone ofthe earlypioneers of computing systems. He also did pioneer ing work on game theory and atomic bombs, and played in the NBA for six years. OK, one of those things isn’t true.

===

Of course, modern processors do many bizarre and frightening things underneath the hoodtomakeprogramsrun faster, e.g., executing multiple instructions at once, and even issu ing and completing them out of order!

The OS virtualize resouces: the IS takes a physical resouces (CPU, RAM..) and create an abstraction/illusion that each process has it all to itself.

Example:

- **CPU** → you have 4 cores but 100 processes. The OS time-slices them so fast each process _feels_ like it has a dedicated CPU.

- **Memory** → each process gets its own virtual address space (e.g. starts at 0x0000). The OS maps it to actual physical RAM behind the scenes.

- **Disk** → instead of raw sectors, you get files and directories. The FS abstracts the physical storage.

OS exposes ways to clients to use through **system calls\*\*** \*\*that are available to applications. Since the OS allow apps to access memory and devices, we say that the OS provides standard libraries to apps.

To run a program in the background using the Linux terminal, append an **ampersand (\*\***&\***\*)** to the end of your command. This immediately frees up the command prompt so you can continue typing other commands while the program executes.

**1. Start a New Program in the Background**

Add a space and & to your command: [[1](https://www.youtube.com/shorts/oWC-jDIZxVA), [2](https://www.reddit.com/r/node/comments/1ga7iuo/how_to_can_force_the_node_to_remain_running_after/)]

_myprogram\*\* \*\*&_

Use code with caution.

- **Note**: The terminal will still display any text output from the program. To prevent this text from cluttering your screen, redirect the output to a log file or hide it completely:

_myprogram\*\* **>** output.log 2**>**&**1 **&_

Turning a single CPU (or a small set of them) into a seemingly infinite number of CPUs and thus allowing manyprogramsto seemingly run at once is what we call virtualizing the CPU, the focus of the first major part of this book.

If two programs want to run at a particular time, which should run? This question is answered by a policy of the OS; policies are used in many different places within an OS to answer these types of questions.

OS is virtualizing memory. Each process accesses its own private virtual address space (sometimes just called its address space), which the OS somehow maps onto the physical memory of the machine.

**Address Space Layout Randomization (ASLR)** is the primary cybersecurity technique used to randomize memory locations. It prevents hackers from exploiting system vulnerabilities by continuously shifting the positions of key data areas—like the stack, heap, and libraries—in a process's memory space.

The **volatile keyword** in C is a type qualifier that informs the compiler that a variable's value can change at any time due to external forces outside the program's control.

_volatile int counter = 0;_

**atoi\*\***(\***\*)\*\*** stands for "ASCII to Integer"\*\* and is a built-in standard library function in C used to convert a string representation of a whole number into an actual integer value (int).

To use atoi, you must include the <stdlib.h> header file.

_#include **<**stdlib.h\*\*>_

*int **atoi**(\*\*const char *str);\*

**Concurrency\*\***:\*\* we use this conceptual term to refer to a host of problems that arise, and must be addressed, when working on many things at once (i.e., concurrently) in the same program.

When two threads increment a shared counter, the result is expected to be deterministic (e.g., 2 × N). However, each increment is not a single atomic operation; it is broken into multiple steps (read, update, write). Because both threads run concurrently, their operations can interleave in different ways. This leads to a **race condition**, where updates overwrite each other. As a result, the final value becomes inconsistent and changes across runs, sometimes even producing the correct value by chance.

As it turns out, the reason for these odd and unusual outcomes relate to how instructions are executed, which is one at a time. Unfortunately, a key part of the program above, where the shared counter is incremented, takes three instructions: one to load the value of the counter from memory into a register, one to increment it, and one to store it back into mem ory. Because these three instructions do not execute atomically (all at once), strange things can happen. It is this problem of concurrency that we will tackle later.

The software in the operating system that usually manages the disk is called the file system; it is thus responsible for storing any files the user creates in a reliable and efficient manner on the disks of the system.

The OS does not create a private, virtualized disk for each application.

**System Call**
User program asks the OS for a privileged service (read file, allocate memory). Can't do it directly — must go through the OS.

**Procedure Call**
Normal function call within the same privilege level. call → push return address → jump. No mode switch.

**Trap**
Intentional exception that transfers control to the OS. System calls are implemented via traps (int 0x80, syscall instruction). Also triggered by errors (div by zero, segfault).

**Trap Handler**
OS-registered routine that runs when a trap fires. The hardware jumps to a fixed address (set at boot via a trap table) — the OS decides what happens, not the user program.

**Kernel Mode vs User Mode**
Hardware-enforced privilege levels:

- **User mode** — restricted. Can't touch hardware, can't run privileged instructions.

- **Kernel mode** — full access. OS runs here.

The mode switch happens at the trap: user → kernel (handler runs) → back to user.

**The flow in one line:**

User program hits syscall → trap fires → CPU switches to kernel mode → trap handler runs → returns to user mode

When the OS is done servicing the request, it passes control back to the user via a special return-from-trap instruction, which reverts to user mode while simultaneously passing control back to where the application left off.

Topics not covered but I need to tackle them myself: Security, Networking, Graphics..

PART I

V i r t u a l i z a t i o n

In this chapter, we will discuss processes.

A process Is simply a running program. A typical system may need to run multiple programs (tens or even hundreds) at the same time, and that works even in cases where we have only one cpu, but how the OS create that illusion of a nearly-endless supply of said CPUs?

The os create that illusion by virtualizing the CPU: by running a process then stop executing it and start another one then go back then … and so on -> the illusion that many virtual CPUs exist when in fact there is only one physical CPU (or a few).

This basic technique, known as time sharing of the CPU, allows users to run as many concurrent processes as they would like; the potential cost is performance, as each will run more slowly if the CPU(s) must be shared.

**1. Virtualizing the CPU**

**CPU virtualization** means making one physical CPU appear as if it can run many programs simultaneously. In reality, the CPU runs only one program at a time (per core), but the OS switches between programs very quickly, creating the illusion of parallel execution.

**2. Mechanisms**

**Mechanisms** are the low-level tools and techniques the OS uses to make virtualization possible. Example:

- **Context switch**: saving the state of the currently running program and loading the state of another program.

- This allows the OS to stop Program A and start Program B.

Think of mechanisms as **"how the OS does something."**

**3. Policies**

**Policies** are the decision-making algorithms of the OS.

Example:

- If there are 10 programs waiting to run, **which one should run next?**

The answer comes from a **scheduling policy**.

A scheduling policy may consider:

- How long each program has already run.

- Whether the program is interactive (e.g., browser).

- Whether the system wants high responsiveness or maximum throughput.

Think of policies as **"what the OS chooses to do."**

**4. Time Sharing**

**Time sharing** means sharing a resource by giving each user/process a small amount of time.

Example:

CPU:
Program A -> 10 ms
Program B -> 10 ms
Program C -> 10 ms
Program A -> 10 ms
...

The switching happens so fast that all programs appear to run together.

Resources commonly time-shared:

- CPU

- Network connections

**5. Space Sharing**

**Space sharing** means dividing a resource into separate portions.

Example:

- Disk storage

Disk:
File A -> 100 MB
File B -> 200 MB
File C -> 50 MB

Each file gets its own piece of space.

Resources commonly space-shared:

- Disk storage

- RAM regions

- Database storage

**Key Idea**

| **Concept**        | **Meaning**                              | **Example**                   |
| ------------------ | ---------------------------------------- | ----------------------------- |
| CPU Virtualization | Make one CPU appear to run many programs | Multiple apps running         |
| Mechanism          | Low-level implementation technique       | Context switch                |
| Policy             | Decision-making algorithm                | CPU scheduler                 |
| Time Sharing       | Share by taking turns in time            | CPU scheduling                |
| Space Sharing      | Share by dividing space                  | Disk blocks                   |
| Context Switch     | Stop one process, start another          | Switch from Chrome to VS Code |

**Process:** A process is simply a program that is currently running. To describe a process at any moment, we look at its **machine state**, which is all the parts of the computer the program can read, modify, or use while executing.

**Machine State:** The collection of resources that define the current execution of a process, including memory, registers, and I/O-related information.

**Address Space:** The memory a process can access. It contains the program's instructions, data, variables, stack, heap, and other memory used during execution.

**Registers:** Small, very fast storage locations inside the CPU that hold values currently being used by the program.

**Program Counter (PC) / Instruction Pointer (IP):** A special register that stores the address of the next instruction the CPU will execute.

**Stack Pointer (SP):** A special register that points to the top of the process's stack.

**Frame Pointer (FP):** A register used to manage a function's stack frame, making it easier to access local variables, function parameters, and return addresses.

**Stack:** A memory region used for function calls, parameters, local variables, and return addresses.

**I/O Information:** Information about input/output resources used by a process, such as the list of files it currently has open.

**Mechanism:** A low-level technique that implements functionality (answers "How?"), e.g., a context switch.

**Policy:** A decision-making algorithm that determines what action to take (answers "Which?"), e.g., deciding which process should run next. Separating policy from mechanism makes the OS more modular and easier to modify.

**Process API:** The set of operating system functions used to manage processes.

- **Create:** Start a new process to run a program.

- **Destroy:** Terminate (kill) a process.

- **Wait:** Pause execution until another process finishes.

- **Control:** Manage a process, such as suspending or resuming it.

- **Status:** Retrieve information about a process, such as its state or running time.

![Diagram: Loading — From Program To Process. Shows the OS reading code and static data from a Program stored on Disk into the address space of a Process in Memory, alongside the CPU](images/loading-program-to-process.png)

**Process Creation:** To run a program, the OS must transform it from a file stored on disk into a running process.

First, the OS loads the program's **code** and **static data** (such as initialized global variables) from disk into the process's memory (**address space**). Older systems loaded everything at once (**eager loading**), while modern systems often load code and data only when needed (**lazy loading**).

Next, the OS creates the **stack**, which stores local variables, function parameters, and return addresses. It also initializes the stack with the command-line arguments passed to main() (argc and argv).

The OS then allocates the **heap**, which is used for dynamically allocated memory requested by functions such as malloc(). The heap can grow as the program requests more memory.

The OS also performs **I/O initialization**, such as setting up standard input, standard output, and standard error file descriptors so the program can interact with the terminal.

After all required memory and resources are prepared, the OS starts execution by transferring the CPU to the program's entry point, usually the main() function. At that moment, the program becomes a running process.

![Diagram: Process State Transitions. Running ↔ Ready (Descheduled / Scheduled); Running → Blocked (I/O: initiate); Blocked → Ready (I/O: done)](images/process-state-transitions.png)

**4.4 Process States**

A process can be in three main states during its life:

**Running:** The process is currently executing instructions on the CPU.

**Ready:** The process is prepared to run but is waiting for the OS to assign it the CPU.

**Blocked:** The process cannot run because it is waiting for an event, usually I/O (like disk or network input), to complete.

A process moves between these states depending on what it is doing. The OS switches a process from **ready → running** when it schedules it, and from **running → ready** when it temporarily pauses it (descheduling). If a process requests I/O, it goes from **running → blocked**, and once the I/O finishes, it returns to **ready**.

The OS continuously manages these transitions to keep the CPU busy and efficient, often running other processes while one is waiting for I/O.

---

A **zombie process** (often called a "defunct" process) is a completed process in a Unix-like operating system that still has an entry in the process table. It occurs when a child process finishes execution but its parent process fails to read its exit status. [[1](https://cubepath.com/docs/troubleshooting-guide/zombie-processes-what-they-are-and-how-to-remove-them), [2](https://www.geeksforgeeks.org/operating-systems/zombie-processes-prevention/)]

**Why Do They Exist?**

When a process finishes, the operating system does not immediately remove it from memory. Instead, the OS preserves its process table entry so the parent can check on its child's final status (e.g., successful completion or errors) using a wait() system call. [[1](https://www.geeksforgeeks.org/operating-systems/zombie-processes-prevention/)]

Because the child process is already dead but waiting to be "reaped" (officially cleared out by the parent), it is called a zombie. [[1](https://en.wikipedia.org/wiki/Zombie_process)]

**Data Structures:** The OS maintains data structures to track all processes and their states (running, ready, blocked, etc.). One of the most important is the **process list** (or **task list**), which contains information about every process in the system.

**Process Control Block (PCB):** The data structure that stores all information about a single process. In xv6, this is the proc structure.

Important information stored in a PCB includes:

- **Process State:** running, runnable (ready), sleeping (blocked), zombie, etc.

- **PID (Process ID):** unique identifier of the process.

- **Memory Information:** process memory address and size.

- **Register Context:** saved CPU register values (PC/IP, stack pointer, general-purpose registers, etc.).

- **Kernel Stack:** stack used by the kernel when handling the process.

- **Parent Process:** the process that created it.

- **Open Files:** files currently opened by the process.

- **Current Working Directory (\*\***cwd\***\*).**

**Register Context:** When a process is stopped, the OS saves its CPU register values in the PCB. Later, restoring these values allows the process to continue exactly where it left off. This is the basis of a **context switch**.

Beyond the basic states (running, ready, blocked), systems often have additional states:

- **Embryo/New:** process is being created.

- **Zombie:** process has finished execution but its PCB still exists so its parent can read its exit status.

**Zombie Process:** A terminated process that has not yet been fully cleaned up by the OS. Its parent usually calls wait() to collect its exit code and allow the OS to remove its remaining data structures. A return code of 0 usually means success, while a non-zero value indicates an error.

struct context {
int eip;
int esp;
int ebx;
int ecx;
int edx;
int esi;
int edi;
int ebp;
};

- **EIP (Extended Instruction Pointer):** Address of the next instruction to execute. This tells the CPU _where the process was_ when it was stopped.

- **ESP (Extended Stack Pointer):** Points to the top of the process's stack.

- **EBP (Extended Base Pointer / Frame Pointer):** Used to access function parameters and local variables within the current stack frame.

- **EBX:** General-purpose register often used to store temporary values that need to survive function calls.

- **ECX:** General-purpose register commonly used as a loop counter or for string operations.

- **EDX:** General-purpose register often used in arithmetic operations and for storing extra results.

- **ESI (Source Index):** Commonly used as a pointer to source data, especially in memory-copy and string instructions.

- **EDI (Destination Index):** Commonly used as a pointer to destination data in memory-copy and string instructions.

When the OS performs a **context switch**, it saves all these register values into the process's PCB. Later, when the process is scheduled again, the OS restores them, and the process continues as if it had never been interrupted. The three most important to remember are:

EIP -> What instruction to execute next?
ESP -> Where is the top of the stack?
EBP -> Where is the current function's stack frame?

The others (EBX, ECX, EDX, ESI, EDI) are mostly general-purpose registers holding the process's working data.
