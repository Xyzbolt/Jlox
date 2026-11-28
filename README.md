# Jlox

A tree-walk interpreter for the [Lox](https://craftinginterpreters.com/the-lox-language.html) programming language, written in Java by following Robert Nystrom's [*Crafting Interpreters*](https://craftinginterpreters.com/).

![Java](https://img.shields.io/badge/Java-181717?style=flat-square&logo=openjdk&logoColor=white)

## About

Jlox is built from scratch with no parsing libraries. Source code goes through the classic pipeline:

```
source  →  Scanner  →  tokens  →  Parser  →  AST  →  Interpreter  →  output
```

## Documentation

I have written extensive documentation of the process of learning and understanding the compiler process, these can be found inside the documentations folder.

## Features

- [x] Lexical scanning
- [x] Recursive-descent parser and expression AST
- [x] Statements, variables and scope
- [ ] Control flow (`if`, `while`, `for`) `<- Currently Working on`
- [ ] Functions and closures
- [ ] Resolver / static variable binding
- [ ] Classes, `this`, and inheritance
- [ ] REPL and script execution

## Getting Started

### Prerequisites

- JDK 17 or newer

### Build

```bash
git clone https://github.com/Xyzbolt/Jlox.git
cd Jlox
mvn compile
```

## Acknowledgements

All credit for the language design and the structure of this implementation goes to Robert Nystrom and [*Crafting Interpreters*](https://craftinginterpreters.com/), which is free to read online.

## License

<!-- TODO: choose a license (MIT is a common default) and add a LICENSE file. -->
