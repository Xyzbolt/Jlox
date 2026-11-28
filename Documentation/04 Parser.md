---
Skills: 
 - Programming
title: Crafting Interpreters
---

# Outline
---
Q: What does the parser do?
> What layer of abstraction is it building/built upon

Q: What design considerations are important for parsers
> Practical use implementations.


# Purpose
---
> Scanner → Parser → Logical Data structure …

A parser is 2nd in the hierarchy of abstraction. The Parser will create the Abstract syntax tree (AST), which is a relatively pure and unambiguous representation of the logic of the code.
> The parser is also an important tool in the development process, as it will have to report errors to the programmer during production.


## Ambiguity:

Parsers must handle ambiguity to make sure the “correct” logic is moved forward to the Logical data structure. Two properties are established to build an unambiguous representation:

1. Precedence: Order of operations between **different*** operators.
2. Associativity: Order of operations between the **same** operator.


## Syntax errors:

The parser must be able to handle errors and report them. The requirements include:

1. Detection
	the parser must not move the wrong code to the AST as this can cause unpredictable logic which can have bad consequences
2. Gracefully handling the error
	The parser will be constantly barraged with errors. It must not fail, crash or slow down because of these.

### Reporting:

When representing the parser must:

1. FASTTTT
	as production will be delayed otherwise
2. Report as many distinct errors as possible
	to allow the code to be fixed in less iterations
3. Avoid reporting cascading errors.
	As these ghost errors are only consequences of the initial error, therefore they should not overload the error report

These two values come in conflict as it is hard to recognise between distinct and cascading errors in the ambiguity of wrong code.

# Error Recovery
---
To fix this conflict, parsers must figure out a method to recover from errors such that the rest of the code can be parsed and checked for consecutive errors. 

## Panic Mode:

In this technique a parser enters panic mode as soon as it encounters and error.
Once in panic mode, the parser must follow a synchronisation process to align it’s tokens in such a way that normal parsing can continue.

### Synchronisation:

A rule in the grammar is defined as a **synchronisation point**. The parser exits any nested productions until that rule is found, and finally it discards any token until it can continue onward with that rule.
> for most parser designs the synchronisation point is set to statement rules.

### Error Productions:

another way to handle errors are handled is by creating specific productions **FOR** that error, allowing it to be consumed and a verbose output to be formed. 
> However, this technique is limited to common errors as a production would need to be made for each error to be handled via this method.


