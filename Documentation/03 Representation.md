

# Outline
---
Q: How can we represent our language?
	How to represent grammar
Q: How to represent logic
	Data Structures used for these representations


# Defining Representation
---

## Trees:

Language Expressions logic can be stored as a tree data structure, where the bottom nodes must be evaluated all the way to the top
> a post-order traversal

## Context-Free Grammar:

A context-free Grammar allows the defining of an infinite set of strings using a set of finite building blocks and recursion
> Terminology:
> Alphabet – Fundamental building block
> Derivations – Strings derived from the rules of grammar
> Productions – The rules that produce the strings
> Terminal – A literal value which ends recursion
> NonTerminal – A reference to another rule from where to derive the value (of the nonterminal)

This grammar is necassary to define the rules of our logic, which expressions are valid, and which are not.

### Grammar to represent Grammar:

A way to represent the grammar of our language is the backus-Naur form(BNF):
> this is a metagrammar in some sense

This allows us to formalise and test our grammar using a standard (BNF)



# Implementation 
---


## Visitor Pattern:

The problem involves defining various types and operations, where both should be extendable.
> However, extending both easily is not possible either within a functional or object oriented paradigm

this Results in the use of a compromise using the Visitor Pattern.
how it works is that:

1. A main class is defined with subclasses
2. each subclass is a type
3. an interface is defined with a function to “visit” each class
4. the main class defines an “accept” method
5. each subclass polymorphises it to run the “visit” function assosciated with this

in this way, we can easily extend each class, as no logic needs to be added to it’s definition
and also extend visitorpatterns since the logic is seperate
