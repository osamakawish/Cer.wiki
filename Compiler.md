# Compiler

The purpose of Cer is to construct a universal language (UL) compiler. That is, Cer will hopefully act as both a markup language as well as a programming language. In addition, Cer will be usable for shell commands on the Cer OS, if that is also developed.

## Philosophy

### Values

* Simplicity
* Multi-purpose
* Efficient

* Only create classes that are as generic as possible. Use templates for specific subclasses. This encourages simplicity.
* Document obsessively. And keep the documentation organized and clean.

## Basics

### Keywords

Using any keywords in Cer is simple. A notation is kept for keyword usage only, in order to permit coders to create and use objects using the same name. The `` ` `` symbol is isolated for referencing keywords or builtin functions and classes.

### Comments

Comments in Cer are denoted after and an underscore followed by a space, as follows:

```c++
_ This is a comment.
```

### Logic

Default operator: conjunction

### Strings

Default operator: string addition

### Arithmetic

Default operator: multiplication

### Collections

Default operator: union

### Loops

Default operator: composition

### Functions

Default operator: composition

### Pointers

Pointer notation is a bit different in Cer than in C++, and the concept is a little generalized. In Cer, pointers are denoted using the `@` symbol. In addition, pointer classes also exist. Pointer classes have `@` as a suffix while pointers themselves use the `@` as a prefix. 

For example:

```c++
`do@func[1;2] : {};
```

In the above code, we have `` `do@``, which uses the pointer class `do` in it. 

## Types

### Type Structure

In Cer, *the type structure of types is not strictly a tree*. That is, we do not necessarily have subtypes and supertypes.

### Creating your own

In Cer, we do not include any specific keyword for classes. Instead, class creation is treated like a function which returns itself.

Notation: ``className[inputs] :: className { ...some code... }``.

## Multi-threading

Multi-threading in Cer is completely straightforward. Say I want to computer two functions `f(1,2)` and `g('s',7)` in parallel. I would simply write:

```c++
f(1,2)? & g('s',7)?;
```

In Cer, the `&` symbol is used for *simultaneous conjunction*, where the semicolon `;` is used for *sequential conjunction*. That is, the computation for `x & y` evaluates `x` and `y` simultaneously, whereas whereas `x;y;` is evaluated in sequence.

This notation becomes essential to keep multithreading simple.