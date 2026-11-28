# Jlox

A tree-walk interpreter for the [Lox](https://craftinginterpreters.com/the-lox-language.html) programming language, written in Java by following Robert Nystrom's [*Crafting Interpreters*](https://craftinginterpreters.com/).

![Java](https://img.shields.io/badge/Java-181717?style=flat-square&logo=openjdk&logoColor=white)
![Build](https://img.shields.io/badge/build-Maven-181717?style=flat-square&logo=apachemaven&logoColor=white)

## About

Jlox is built from scratch with no parsing libraries. Source code goes through the classic pipeline:

```
source  →  Scanner  →  tokens  →  Parser  →  AST  →  Interpreter  →  output
```

<!-- TODO: add a line on anything you did differently from the book, or any extensions/challenges you completed. -->

## Features

Tick off what your implementation covers:

- [ ] Lexical scanning
- [ ] Recursive-descent parser and expression AST
- [ ] Statements, variables and scope
- [ ] Control flow (`if`, `while`, `for`)
- [ ] Functions and closures
- [ ] Resolver / static variable binding
- [ ] Classes, `this`, and inheritance
- [ ] REPL and script execution

## Getting Started

### Prerequisites

- JDK 17 or newer <!-- TODO: confirm the version in pom.xml -->
- [Maven](https://maven.apache.org/)

### Build

```bash
git clone https://github.com/Xyzbolt/Jlox.git
cd Jlox
mvn compile
```

### Run

```bash
# Start the REPL
java -cp target/classes <package>.Lox

# Run a script
java -cp target/classes <package>.Lox path/to/script.lox
```

<!-- TODO: replace <package>.Lox with your real main class. -->

## Example

```lox
fun fib(n) {
  if (n < 2) return n;
  return fib(n - 1) + fib(n - 2);
}

print fib(10); // 55
```

## Project Structure

```
Jlox/
├── src/       # Scanner, parser, AST, interpreter
└── pom.xml    # Maven build configuration
```

## Acknowledgements

All credit for the language design and the structure of this implementation goes to Robert Nystrom and [*Crafting Interpreters*](https://craftinginterpreters.com/), which is free to read online.

## License

<!-- TODO: choose a license (MIT is a common default) and add a LICENSE file. -->
