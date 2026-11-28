
# Outline
---
Q: What does a scanner do?
	why do we need this?

Q: How does it do these things

Q: what edges cases and factors may be considered


# Overview
---
A scanner has a simple job it must parse the plaintext of a language and convert it into tokens.

## Tokens
the meaningful blocks of semantic in source code:
- identifiers
- literals
- operations
- etc. 


# Additional Details
---

## Error Handling:
A scanner must read metadata (like line numbers) to allow for error highlighting capabilities later in the process of compilation.


# Implementation
---

## Recognizing:

tokens can be grouped by the lengths when scanning, as at this stage we aren't dealing with logic.

1. single length:
	simple switch statement
2. multiple char length:
	- follows the principle of **maximal munch**[^1]
	- uses **lookahead**[^2]
3. variable length
	each case (e.g. string, num, identifier) has to be dealt with separately

[^1]: Maximal munch is a scanning rule where priority is given to tokens with more characters wherever possible.

[^2]: lookahead is a programming technique: it involves peeking at characters ahead in the source code to determine the correct scanning algorithm. (less lookahead is generally more efficient)



