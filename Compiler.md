Welcome to the CS352Wiki wiki!
# What is language processor?
- compiler/interpreter.
- A compiler translates one source program into another target program, then the target program takes in input from user and generates an output.
- An interpreter executes on the program and input specified by user and produces an output.
## Example of a language processor system
- Java language processor combine compilation and interpretation
## Advantage and disadvantage
- A compiler is faster at mapping inputs to outputs. Whereas an interpreter is better at diagnosing bugs since it executes source program line by line.
## Compile in pieces
- Source program --preprocessor--> modified source program --compiler--> target assembly program --assembler--> relocatable machine code --linker/loader--> target machine code 
- Describe some of the tasks that an assembler needs to perform.

> Produce machine code from assembly code. This requires knowing about both the assembly language and the target architecture, and turning low-level abstractions such as ‘multiply two numbers’ into code that puts numbers in appropriate registers and such.
