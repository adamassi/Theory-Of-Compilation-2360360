# FanC Compiler: Flex/Bison Front End to LLVM IR

A compiler for **FanC**, a small statically typed C-like language, written in C++ for the Technion course **Theory of Compilation (236360)**. Over the semester it was built up in stages: a lexical analyzer, a parser with semantic analysis, and finally a code generator that emits **LLVM IR**, which runs with LLVM's `lli`.

## Pipeline

```mermaid
flowchart LR
    SRC["FanC source"] --> LEX["Lexer<br/>scanner.lex (Flex)"]
    LEX -->|tokens| PAR["Parser<br/>parser.y (Bison)"]
    PAR -->|AST| SEM["Semantic analysis<br/>visitor + scoped symbol table"]
    SEM -->|typed AST| GEN["Code generation<br/>codegen_visitor.hpp"]
    GEN -->|LLVM IR| LLI["lli (LLVM interpreter)"]
```

## The language

- Types: `int` (32-bit), `byte` (0–255, literals such as `5b`), `bool`, `string` (print arguments only), `void` for functions
- Functions with parameters and return values; a `main` entry point
- Statements: variable declarations and assignment, `if` / `else`, `while`, `break`, `continue`, `return`, nested blocks
- Expressions: arithmetic, relational operators, `and` / `or` / `not` with short-circuit evaluation, explicit casts between `int` and `byte`
- Built-ins: `print(string)` and `printi(int)`

## Stages

| Folder | Stage | What it contains |
| --- | --- | --- |
| `hw1/` | Lexical analysis | Flex scanner: tokens, string literals with escape sequences (`\n`, `\t`, `\"`, `\xHH`, …), lexical error reporting |
| `hw3/` | Syntax + semantic analysis | Bison grammar with precedence rules, AST node classes (`nodes.hpp`), visitor interface, semantic visitor with a scoped symbol table: declarations, scopes, type checking, function signatures, `break`/`continue` placement, return types |
| `project/` | Code generation | The full front end plus `codegen_visitor.hpp`, which walks the AST and emits LLVM IR |

### Code generation highlights (`project/`)
- **Stack frames:** each function allocates a fixed-size frame with `alloca`. Variables are mapped to frame slots tracked in the symbol table and accessed with `getelementptr`, `load` and `store`, which keeps the IR in valid SSA form without building φ-nodes for variables.
- **Fresh virtual registers** for every intermediate value, and **labels and branches** for control flow (`if`/`else`, `while`, `break`, `continue`).
- **Short-circuit boolean evaluation** compiled into conditional branches, with `phi` merging the result where needed.
- **Integer semantics:** `byte` results are truncated to 8 bits (`trunc`) and widened with `zext` when they're mixed with `int`.
- **Division-by-zero guard:** every division compares the divisor with zero and branches to a per-function error block that calls `divide_by_zero_error`, which prints an error message and exits.
- **Self-contained output:** every generated module defines its own `print`, `printi` and division-by-zero handler, and declares only `printf`, `scanf` and `exit` from the C standard library. String literals are emitted as global constants.

## Building and running

The compiler was developed and tested in the course's Linux environment. It needs:
- **Flex** and **Bison 3.x** (the Bison 2.3 that ships with macOS is too old: it emits token macros that clash with the AST class names)
- `g++` with C++17
- LLVM (`lli`) to run the generated IR. `lli` resolves the C standard library functions the module declares (`printf`, `scanf`, `exit`) from the host system

```bash
cd project
flex scanner.lex
bison -d parser.y
g++ -std=c++17 -o hw5 *.c *.cpp

./hw5 < program.fanc > program.ll   # compile FanC to LLVM IR
lli program.ll                      # run it (requires lli and the system C library)
```

The course's own Makefile and test suite aren't included in this repository. No separate runtime file is needed to run the output: the compiler emits its helper functions into every module, and the remaining dependencies are `lli` and the system C library.

## Example

```c
int fib(int n) {
    if (n < 2) return n;
    return fib(n - 1) + fib(n - 2);
}

void main() {
    int i = 0;
    while (i < 10) {
        printi(fib(i));
        i = i + 1;
    }
}
```

## Credits

- Course: Theory of Compilation (236360), Taub Faculty of Computer Science, Technion.
- Authors: **Adam Assi** and **Najeeb Abu Kheit**.
- The course provided the assignment specifications and starter interfaces (e.g. the error-message functions and code buffer in `output.hpp`/`output.cpp`, and the AST/visitor skeleton), which the implementation builds on.
