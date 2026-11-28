
# Lexical analysis:

a compiler takes in a string of characters and removes all excesses. It then tokenizes the string

# Syntax Analysis/Parser

The tokens are used to create an AST (abstract Syntax Tree). This follows the rules of the programming language, and if any errors are found outputs them.


# Static Analysis:

Identifiers are binded to their values and a symbol table is created.
for statically typed languages: type checking is done.

the AST is than "traversed" to understand the meaning of the Code. This Traversal Connects us to the backend:

---

# Intermediate Representation:

The AST is used to create an intermediate file. This process allows easier conversion to machine code or running on a vm
# Optimization

The code is optimized to use less storage and memory. This could involve removing redundant logic, or using logical identities to move to more efficient/simplified code.

---

# Code generation:

### Machine code:

direct conversion of code to a specific hardware (e.g ARM or x86)
### Bytecode:
machine code is created for an idealized CPU which can be used as an IR for converting into various specific hardwares.
### VMs:
create a vm that runs the code inside itself. This allows the VM to be run on many different devices.

# Runtime:

1. dynamic type checking
2. running services like a garbage collector
