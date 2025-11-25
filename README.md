# Round Robin MultiThread

Assignment to simulate Round Robin queue scheduler with multithreading by giving each thread a priority based upon what process they are handling

## Description

This simulation uses Round Robin algorithm with multithreading, mutexes, condition variable, and atomicity. Each process is given a thread with a priority level which the scheduler will use to give each thread a time slice in the correct order. Mutexes are used for thread safety, condition variable is used to alert the other threads. Atomicity is used as a conditional flag to signal completeness.

## Setup

**Requirements:**

- IDE of choice
- C++ compiler
- C++ plugins (Optional)

*MinGW Installer: [mingw](https://www.msys2.org/)*

*VSCode C++: [docs](https://code.visualstudio.com/docs/languages/cpp)*

### Run

- Navigate active directory in console to the respective file path from the files in the repo. Ex.`~/myFile`

```bash
//For g++
g++ main.cpp -o main

//For gcc
gcc main.cpp -o main

//To compile multiple cpp files (versions given)
g++ *.cpp -o main
gcc *.cpp -o main
```

- Run the following command to run the file

```bash
./main

//Another option
main.exe

//main is synonymous with what you named the output file to be after the -o flag
```

### VScode Run Option

- press `F5` to run with debugging by default or `Ctrl+F5` to run without debugging
- If different keybinds look for the ribbon at the top and look for `Run` and look at the dropdown for the run commands
- Select `Run Without Debugging` or `Start Debugging`

### Terminate

- Focus on the terminal window in the IDE
- Press the following keystrokes `Ctrl+c` to terminate the program
