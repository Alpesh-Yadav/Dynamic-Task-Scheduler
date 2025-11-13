🧩 Dynamic Task Scheduler in C++

A robust and efficient C++ implementation of a Dynamic Task Scheduler that intelligently determines the optimal execution order of interdependent tasks.
It leverages Topological Sorting (Kahn’s Algorithm) to resolve task dependencies and integrates a Min-Heap (priority queue) to always execute the most critical (highest-priority) task first.

✨ Key Features

Dependency Resolution:
Automatically manages and resolves task dependencies using Topological Sort to ensure valid execution order.

Priority-Based Execution:
Uses a Min-Heap to dynamically select and execute the task with the highest priority (lowest numeric value) among the available ones.

Cycle Detection:
Detects and reports cyclic dependencies that make scheduling impossible.

Dynamic Task Management:
Supports flexible addition of tasks and dependencies, making it suitable for evolving workflows.

Efficiency:
Achieves a time complexity of O((V + E) log V), where V is the number of tasks and E the number of dependencies — ensuring scalability for large systems.

⚙ Core Algorithms & Data Structures

Topological Sort (Kahn’s Algorithm) — for dependency resolution

Priority Queue (Min-Heap) — for dynamic priority-based execution

Adjacency List — for efficient graph representation

💡 Use Cases

Build systems (task dependency management)

Workflow automation engines

Project planning tools

Task scheduling in operating systems or compilers
