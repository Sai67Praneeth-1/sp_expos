# eXpOS — Operating System

![Operating System](https://img.shields.io/badge/Project-Operating%20System-blue)
![Stages](https://img.shields.io/badge/Stages-3--20-green)
![Architecture](https://img.shields.io/badge/Architecture-16--bit-orange)

## About

This repository contains my implementation of **eXpOS**, a complete operating system developed incrementally from the early stages of system initialization to a fully functional OS.

I built the system stage by stage, implementing and integrating the different components required for process execution, memory management, scheduling, system calls, interrupts, file management, and disk operations.

The project is organized according to the development stages, making it possible to see how the operating system grows from a basic system into a complete working environment.

---

# What I Built

The implementation covers the major components of the operating system, including:

* Boot and kernel initialization
* Process creation and termination
* Process table management
* Process states and state transitions
* Process scheduling
* Context switching
* Memory management
* Page allocation and deallocation
* System calls
* Interrupt handling
* Exception handling
* User-level program execution
* Kernel-level execution
* Program loading
* File system operations
* Disk management
* Process synchronization
* Resource management

The system can maintain **up to 16 processes simultaneously**, with the kernel maintaining the necessary information for each process.

---

# Repository Structure

The repository is organized around the different stages of development.

```text
sp_expos/
│
├── expl/
│
├── prac/
│
├── spl/
│
├── stage_3/
├── stage_4/
├── stage_5/
├── stage_6/
├── stage_7/
├── stage_8/
├── stage_9/
├── stage_10/
├── stage_11/
├── stage_12/
├── stage_13/
├── stage_14/
├── stage_15/
├── stage_16/
│
├── stage_17/
│   └── stage_17_1/
│
├── stage_18/
│   └── stage_18_0/
│
├── stage_19/
├── stage_20/
│
├── xfs-interface/
├── xsm/
│
├── Makefile
└── download.sh
```

Each stage builds on the functionality developed in the previous stages.

---

# Development Stages

I developed the operating system progressively instead of implementing everything at once.

The repository preserves the individual stages so that the development of the system can be followed from the initial kernel components to the final implementation.

```text
Stage 3
   |
   v
Stage 4
   |
   v
Stage 5
   |
   v
Stage 6
   |
   v
Stage 7
   |
   v
Stage 8
   |
   v
Stage 9
   |
   v
Stage 10
   |
   v
Stage 11
   |
   v
Stage 12
   |
   v
Stage 13
   |
   v
Stage 14
   |
   v
Stage 15
   |
   v
Stage 16
   |
   v
Stage 17
   |
   v
Stage 18
   |
   v
Stage 19
   |
   v
Stage 20
```

Keeping every stage in the repository also makes it easier to understand how individual operating-system concepts were introduced and then integrated into the kernel.

---

# SPL, EXP, and PRACTICAL Components

The repository also contains the tools and files used while developing and testing the operating system.

### `spl/`

Contains the **System Programming Language** related components used for writing the low-level parts of the system.

SPL provides the programming layer used to implement the kernel functionality.

### `expl/`

Contains the **eXpOS programming environment** and related experimental programs used while working with the system.

### `prac/`

Contains practical programs and implementations used for testing and working with the different operating-system concepts.

---

# XSM

The `xsm/` directory contains the components related to the **XSM machine** on which the operating system executes.

The XSM provides the underlying machine environment for running the kernel and user programs.

The relationship can be viewed as:

```text
        User Programs
              |
              v
        +-------------+
        |   eXpOS OS  |
        |   Kernel    |
        +-------------+
              |
              v
        +-------------+
        |     XSM     |
        |   Machine   |
        +-------------+
```

This separation allowed me to work with both the operating system and the machine environment underneath it.

---

# XFS Interface

The `xfs-interface/` directory contains the interface used for working with the **XFS file system**.

It provides the tools required to interact with the file-system layer and disk-related functionality.

The overall flow is:

```text
User Program
     |
     v
System Call
     |
     v
File System
     |
     v
XFS Interface
     |
     v
Disk
```

This forms the storage layer of the system.

---

# Process Management

Process management is one of the central components of my implementation.

When a program is executed, the operating system creates a process and maintains the information needed to control it.

The process table keeps track of information such as:

* Process ID
* Process state
* Parent process
* Memory information
* Stack information
* Register values
* Scheduling information
* Resource information

A process moves between different states during its lifetime.

```text
             CREATED
                |
                v
              READY
                |
                v
             RUNNING
             /     \
            /       \
           v         v
       WAITING    TERMINATED
           |
           v
         READY
```

Correct process-state management is important because scheduling, system calls, memory management, and synchronization all depend on it.

---

# Scheduling

The scheduler decides which ready process should receive CPU time.

When multiple processes are available, the scheduler selects the appropriate process and transfers execution to it.

```text
+-------------------+
|  Ready Processes  |
+---------+---------+
          |
          v
+-------------------+
|     Scheduler     |
+---------+---------+
          |
          v
+-------------------+
| Selected Process  |
+---------+---------+
          |
          v
+-------------------+
|       CPU         |
+-------------------+
```

Scheduling is closely connected with context switching because changing the running process requires the current execution context to be saved and another process's context to be restored.

---

# Context Switching

I implemented the mechanisms required to switch execution between processes.

When a process stops running, its execution state must be saved. When it is scheduled again, the saved state is restored.

```text
Process A
    |
    | Save Context
    v
  Kernel
    |
    | Restore Context
    v
Process B
```

The context contains the information required for the process to continue execution correctly.

This is one of the most important parts of process management because the kernel has to preserve the execution state accurately.

---

# Memory Management

Memory management provides processes with the memory required for execution.

The system manages:

* Process memory
* Stack memory
* Pages
* Page tables
* Free memory
* Kernel memory
* User memory

A simplified memory layout is:

```text
+----------------------+
|        Kernel        |
+----------------------+
|    Process Memory    |
+----------------------+
|    Process Memory    |
+----------------------+
|      Free Pages      |
+----------------------+
```

Memory management is directly connected with process creation because a process cannot execute correctly without the required memory being allocated and initialized.

---

# System Calls

System calls provide the interface between user programs and the kernel.

A user program uses a system call when it needs the kernel to perform an operation that requires privileged access.

```text
User Program
     |
     | System Call
     v
   Kernel
     |
     | Perform Operation
     v
   Result
     |
     v
User Program
```

The system-call mechanism allows user programs to request kernel services without directly accessing privileged resources.

---

# Interrupts

Interrupts allow the processor to respond to events that require kernel attention.

The general flow is:

```text
CPU Execution
      |
      v
   Interrupt
      |
      v
Kernel Handler
      |
      v
Handle Event
      |
      v
Resume / Switch
```

Interrupt handling is closely connected with scheduling and process execution because the kernel may need to regain control of the CPU and decide what should happen next.

---

# Exception Handling

The system also handles exceptions that occur during program execution.

When an exception occurs, execution is transferred to the appropriate kernel handler.

```text
Program Execution
       |
       v
    Exception
       |
       v
 Kernel Handler
       |
       v
 Handle Exception
       |
       v
 Resume / Terminate
```

This prevents exceptional conditions from being handled as normal program execution.

---

# Program Loading

Before a user program can execute, it needs to be loaded into memory and associated with a process.

The process can be summarized as:

```text
Program
   |
   v
Program Loading
   |
   v
Memory Allocation
   |
   v
Process Creation
   |
   v
Ready
   |
   v
CPU
```

The kernel prepares the required memory, process information, and execution state before allowing the program to run.

---

# File System

The file system provides persistent storage for programs and data.

The storage-related components handle operations between user programs and the underlying disk.

```text
Application
     |
     v
System Call
     |
     v
File System
     |
     v
Disk Management
     |
     v
Disk Blocks
```

The `xfs-interface` directory contains the interface used to work with this storage layer.

---

# Kernel Workflow

The complete execution flow can be simplified as:

```text
                  BOOT
                   |
                   v
          Kernel Initialization
                   |
                   v
            Load Program
                   |
                   v
            Create Process
                   |
                   v
           Allocate Memory
                   |
                   v
              READY
                   |
                   v
             SCHEDULER
                   |
                   v
              RUNNING
                   |
          +--------+--------+
          |                 |
          v                 v
    System Call        Interrupt
          |                 |
          +--------+--------+
                   |
                   v
             Kernel
             Handling
                   |
                   v
          Context Switch
                   |
                   v
           Another Process
```

This represents the interaction between the major components of the system.

---

# Build and Run

The repository contains a `Makefile` and `download.sh` script to simplify the setup and execution process.

First, clone the repository:

```bash
git clone https://github.com/Sai67Praneeth-1/sp_expos.git
cd sp_expos
```

The project can then be built using the provided build system:

```bash
make
```

The required tools and dependencies can be obtained using:

```bash
./download.sh
```

The exact commands required for a particular stage can vary depending on which stage is being worked on.

For development, I normally work with the relevant `stage_*` directory together with the SPL, XSM, and XFS components.

---

# Working With Individual Stages

Each `stage_*` directory represents a particular point in the development of the operating system.

For example:

```text
stage_10/
stage_11/
stage_12/
...
stage_19/
stage_20/
```

The later stages contain increasingly complete versions of the system.

The final implementation is available under:

```text
stage_20/
```

This makes `stage_20` the main point of reference for the completed system, while the earlier directories preserve the progression of the implementation.

---

# Testing and Debugging

I tested the system incrementally while developing each stage.

For debugging, I tracked information such as:

* Process IDs
* Process states
* Ready and waiting processes
* Register values
* Memory allocation
* Page information
* Stack information
* System-call execution
* Interrupt handling
* Context switches
* Kernel execution flow

This was particularly important because a problem in one component can often appear as an error somewhere else.

For example, an issue that looks like a scheduling problem can actually be caused by an incorrect process state or a context-switching error.

---

# The Most Challenging Part

The most challenging part of building the system was getting the different kernel components to work together correctly.

Process creation alone involves several components:

```text
Process Creation
      |
      +----> Process Table
      |
      +----> Memory Allocation
      |
      +----> Stack
      |
      +----> Process State
      |
      +----> Ready Queue
      |
      +----> Scheduler
      |
      +----> Context Switching
```

Because these components depend on each other, debugging required tracing the execution flow instead of looking at only one function.

This was also one of the most useful parts of the project because it forced me to understand how the operating system actually works internally.

---

# Key Takeaways

Building the system gave me practical experience with:

* Operating-system architecture
* Process management
* CPU scheduling
* Context switching
* Memory management
* System calls
* Interrupt handling
* Exception handling
* File systems
* Disk management
* Process synchronization
* Low-level debugging
* Kernel development

The biggest thing I learned is that the individual OS concepts are tightly connected.

A process needs memory to execute, the scheduler needs process information, context switching needs the process state, system calls require kernel handling, and file operations eventually interact with the storage layer.

Understanding these connections was the main learning experience from building the system.

---

# Future Improvements

Some areas I would like to explore further are:

* Additional scheduling strategies
* More extensive synchronization mechanisms
* Better kernel debugging tools
* Additional system calls
* Automated testing
* Improved memory-management techniques
* Better kernel tracing
* Additional user-level programs

---

# Repository

**GitHub:** [sp_expos](https://github.com/Sai67Praneeth-1/sp_expos)

The repository contains the complete stage-wise implementation, supporting tools, and the final Stage 20 implementation.

---
