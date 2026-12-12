# Scheme Interpreter

Interpreter for a subset of Scheme, written in Python.

<p align="center"><img src="assets/session.webp" alt="A terminal session in the Scheme interpreter defining factorial, mapping it over a list, and calling a function made by compose" width="700"></p>

A session in the interpreter: a recursive factorial, `map` over a list, and a function built with `compose`.

## Problem

Understand how a programming language is parsed, represented, evaluated, and extended by building an interpreter for one. Built as a course project for Structure and Interpretation of Computer Programs at UC Berkeley.

## Workflow

```mermaid
flowchart TD
    A["Input line from the REPL"] --> B["Tokenize"]
    B --> C["Parse into linked-list expressions"]
    C --> D["scheme_eval(expr, env)"]
    D --> E{"What is expr?"}
    E -- "symbol" --> F["Look up in the frame chain"]
    E -- "number, boolean" --> G["Return as is"]
    E -- "special form" --> H["Form handler<br/>define, lambda, if, quote, begin, and, or"]
    E -- "call" --> I["Evaluate operator and operands"]
    I --> J["scheme_apply(procedure, args)"]
    J --> K{"Procedure type"}
    K -- "built-in" --> L["Call the Python function"]
    K -- "user-defined" --> M["Make a child frame,<br/>bind parameters, eval the body"]
    M --> D
    H --> D
    F --> N["Print the result"]
    G --> N
    L --> N
```

## Approach

- Built the evaluator around a core `scheme_eval` / `scheme_apply` cycle: eval handles symbols, literals, special forms and calls, and apply runs built-in or user-defined procedures.
- Implemented lexically scoped environment frames, so closures capture the frame where they were defined.
- Implemented the special forms `define`, `lambda`, `if`, `quote`, `begin`, `and` and `or`.
- Supported both user-defined and built-in procedures, including recursion.

## Not implemented

`let`, `cond` and tail-call optimization are optional parts of the course project and are not filled in, so deep recursion grows the Python stack.

## Result

A working interpreter for a Scheme subset with a REPL, lexical scoping, closures and recursion.

## Tools

Python.

## Code availability

This project was completed as coursework. Per course policy, solution code is not posted publicly here. I am glad to walk through the implementation directly. Reach out at vdkarthikeya@berkeley.edu.
