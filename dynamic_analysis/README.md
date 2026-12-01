# Dynamic Analysis in Reverse Engineering

## Introduction

`Static analysis` tells you what code *says*. `Dynamic analysis` tells you what code *does*.

In the real world, attackers rarely leave obvious traces in source code. Malware obfuscates its logic, unpacks itself at runtime, modifies its own instructions, and communicates with remote servers only when executed. No amount of reading decompiled code will reveal these behaviors - you have to watch the program run.

Dynamic analysis is the technique that bridges this gap. It is used every day by malware analysts to understand ransomware, by penetration testers to bypass protections, and by vulnerability researchers to find exploits that only trigger under specific conditions. Mastering it means you can uncover what a program is truly doing - regardless of how hard its author tried to hide it.

This project will give you the hands-on skills to debug binaries, trace execution, monitor system calls, and analyze runtime behavior using the same tools used by professional security researchers worldwide.Sonnet 

## Learning Objectives

At the end of this project, you are expected to be able to  explain to anyone,  **without the help of Google**:

- What are the key differences between static and dynamic analysis, and why is dynamic analysis important in reverse engineering?

- What techniques can be employed in dynamic analysis, such as setting breakpoints, performing memory dumping, and tracing program execution?

- How can debugging tools like GDB, x64dbg, and OllyDbg be effectively utilized to analyze binary files and track their execution?

- What methods can be used to monitor system behavior during program execution, particularly using tools like Process Monitor and Wireshark?

- How does a program interact with the operating system, including its file system access, API calls, and network communications?

- What best practices should be followed for documenting findings from dynamic analysis, including observed behaviors and potential vulnerabilities?

- In what real-world scenarios can dynamic analysis skills be applied, such as in malware analysis, security testing, and software debugging?
