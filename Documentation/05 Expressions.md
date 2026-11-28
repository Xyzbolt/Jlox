---
Skills:
  - Programming
title: Crafting Interpreters
---

# Outline
---
Q: How can we represent logic?
	What are the Pros and Cons of each representation?
M: Representation specifications


# Representations Of Logic
---

Their are many ways to convert ASTs into code that can be run on the machine, some of them include:

1. Machine Code
2. Bytecode
3. Internal Representation

## Machine Code:

The most direct approach, the compiler creates a CPU specific binary of the code which can be directly run by the CPU without need for any accessories

>[!info] Pros and Cons:
> ### Pros:
> - Machine Code communicates directly with bare metal, allowing for speed and low latency
> - Can produce code optimized for the specific CPU
> ### Cons:
> - Needs to be compiled separately for each CPU
> - thus a different Compiler is made for each CPU


## Bytecode:

A more compatible approach that creates bytecode for a virtual machine, allowing the same compilation to be run in multiple devices.

> [!info] Pros and Cons:
> ### Pros:
> -  Closer to machine code representation thus it can create relatively efficient programs
> - Greater Compatibility through the use of a virtual machine(VM)
> ### Cons:
> - a VM is needed for each CPU architecture

## Internal Representation

An IR is simply using whatever process the parent language is using to compile the program, thus it is not a true method of compilation. Though, it is highly used

> [!info] Pros and Cons:
> ### Pros:
> - Easy to implement
> - Inherits all the robust features from the internal language
> ### Cons:
> - Slower, and inefficient since code is stored in a higher order representation
> - Limited to the parent language’s features and preferences

# Representation Specifics
---

## Truthiness and Falsiness

most languages assign a truthy and falsey value to non-boolean values. This allows use of boolean checks for conditions like empty strings, empty lists, and certain numbers.
> However, this can quickly become complicated and arbitrary, thus some languages (including Lox) simply prefer to have all values except null be truthy. This prevent errors to be raised when normal values are used as booleans.

## Order Of Operations

The order of operations (Left to Right or Right to Left) affects how code with side effects chains. Thus this piece of logic is also a specific to representational logic
> It is good practice to make sure this order is consistent among different compilers made for the same language.

