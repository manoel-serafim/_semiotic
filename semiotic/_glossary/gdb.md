---
cover: ../.gitbook/assets/GDB_Archer_Fish_by_Andreas_Arnez.png
coverY: 110.048
---

# GDB

## [GNU Debugger](https://www.eecs.umich.edu/courses/eecs373/readings/Debugger.pdf)

GDB is an open-source debugging tool for inspection and control of the execution flow of programs, especially when diagnosing bugs, analyzing crashes, or testing code variants.

* **Breakpoint**: A marker set in the code where execution will stop, allowing the developer to inspect or modify program state. Use `break <line/function>` to set a breakpoint.
* **Watchpoint**: Similar to a breakpoint, but it stops execution when the value of a specified variable changes. It’s useful for tracking variable changes.
* **Step**: Command that executes the next line of code. If the line includes a function call, it "steps into" the function, allowing you to debug each line inside it.
* **Next**: Executes the next line of code but does not enter any function calls on that line. It’s useful to advance through code without stepping into every function.
* **Continue**: Resumes program execution until the next breakpoint or watchpoint.
* **Frame**: Refers to the current function or scope in the stack. Frames let you view or modify variables in different functions along the call stack. Use `frame <number>` to switch to a specific frame.
* **Backtrace**: A list of function calls leading up to the current function, showing the call stack. Use `bt` or `backtrace` to view it.
* **Print**: A command used to inspect the value of variables. `print <variable>` displays the variable’s current value, and `x` (examine) can be used to view memory directly.
* **Disassemble**: A command that shows the assembly instructions for the current code or function, helping inspect low-level execution details. Use `disassemble` for viewing it.
* **Registers**: Stores CPU information like program counters, stack pointers, etc. `info registers` displays current register values.
* **TUI (Text User Interface)**: A mode in GDB that provides a split screen for code, assembly, and command windows. Use `layout src` to show the source code and `layout asm` for assembly.
* **Core Dump**: A file created when a program crashes, containing memory and state information. Load a core dump in GDB to analyze the program's state at the time of the crash.
* **Attach/Detach**: `attach <pid>` lets you connect GDB to a running process by its process ID, while `detach` releases it without stopping the program. It’s useful for debugging processes without restarting them.
* **Info**: This command provides various details, such as `info breakpoints` to list breakpoints, `info threads` to show threads, and `info locals` to display local variables in the current frame.
* **Set**: Sets or modifies variables or registers at runtime. Use `set <variable> = <value>` to change a variable’s value directly in the debugger.
