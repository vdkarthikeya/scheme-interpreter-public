# Scheme Interpreter

Interpreter for a subset of Scheme, written in Python.

## Problem

Understand how a programming language is parsed, represented, evaluated, and extended by building an interpreter for one. Built as a course project for Structure and Interpretation of Computer Programs at UC Berkeley.

## Approach

- Built the evaluator around a core `scheme_eval` / `scheme_apply` cycle.
- Implemented lexically scoped environment frames.
- Implemented special forms: `define`, `lambda`, `if`, `cond`, `let`, `quote`, and `and` / `or`.
- Supported both user-defined and built-in procedures.
- Added tail-call optimization so deeply recursive Scheme programs run in constant stack space.

## Result

A working interpreter for a Scheme subset, where deep tail recursion no longer grows the Python stack.

## Tools

Python.

## Code availability

This project was completed as coursework. Per course policy, solution code isn't posted publicly here. I'm glad to walk through the implementation directly, reach out at vdkarthikeya@berkeley.edu.
