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

### Code and text

Since Cer is meant to be multipurpose, we need to have notation for both text and code. The text allows use to create websites, while code allows us to manipulate our texts and images however we feel.

Thus, in Cer, the text is given priority for simplicity. Code is inserted inside a **code scope**, which is defined by anything written between `` { `` and `` } ``. 

### Built-ins/keywords

Using any built-in class, function, method, keyword, etc. in Cer is simple. A notation is kept for keyword usage only, in order to permit coders to create and use objects using the same name. There are two types of keywords in Cer: **system functions** and **program keywords**. System keywords use `$` in their notation while programming keywords use `` ` ``.

The most basic ones are system inputs and outputs.

Case by case inputting and outputting is done as follows:

```c++
{ 
`string input;
$put> "output" `endl;
$put< input;
}
```

> `` `string input `` denotes a `` `string `` type variable declaration called `input`.

> `` `endl `` denotes a line ending.

However, a simpler notation is kept for an easier interchange of inputs and outputs.

```c++
`string input;
$put> "Input something: " <input> `endl;
```

In general, the `<` refers to an input while `>` denotes output. It's meant to be interpreted more easily as "pointing towards where it's putting stuff". The `$` is meant to denote "system". 

### Comments

Comments in Cer are denoted after and an underscore followed by a space, as follows:

```c++
_ This is a comment.
```

### Program Structure

The `$program` structure is what's called to run the program. In Cer, every program has type `logic2`, ie. binary logic. A program outputs `true` in Cer if and only if it does not contain an error. If it does, it outputs `false`. Every program can only have a single program instance.

### Logic

Default operator: conjunction

### Strings

Default operator: string addition

### Arithmetic

Default operator: multiplication

### Collections

Default operator: addition

Cer uses a few simple distinctions in collections and data structures from many other programming languages to keep things intuitive and simple.

* Indices start at 1 in Cer.
* Cer uses interval notation from mathematics in indexing ordered collections. 
* All collections can have size restrictions
* Size restrictions can be in interval ranges, or union of integer interval ranges.
* Maps use colons in their notation.

**Collections notation** Example:

```c++

```

All collections use commas `,`, maps uses colons `:`..

**Interval ranges** Example:

```c++
_ Variable size array of strings
`array[`string] A = {"Hello"; ". "; "This "; "is a "; "program"; "."};
$put> A(0:1] `endl; _ Hello
$put> A[1] `endl; _ Hello
$put> A(0:3] `endl; _ Hello. This 
$put> A[1:3) `endl; _ . This 
$put> A(1:4) `endl; _ . This 
$put> A[:] `endl; _ Hello. This is a program.
```

As noted above, parentheses (`(` and `)`) are for non-inclusive indices, whereas brackets (`[` and `]`) are for inclusive indices. In other words:

* `(a:b)` denotes an interval from `a` non-inclusive to `b` non-inclusive.
* `(a:b]` denotes an interval from `a` non-inclusive to `b` inclusive.
* `[a:b)` denotes an interval from `a` inclusive to `b` non-inclusive.
* `[a:b]` denotes an interval from `a` inclusive to `b` inclusive.

In Cer, collections have two different parameter types:

* size (range of sizes)
* type (`void` type for arbitrary type)

Thus, size can be controlled in both collections that are not arrays as well as arrays themselves.

Example:

```c++
`array[`int] A = {1; 2; 7; -5}; 
`set[`char] B|3| = {'a', 'x', 'r'};
`map[`char:`int] C|3| = {'s':1, 'd':-3, 'r':0};
```

The reason for stating the size range next to the variable is that the size restriction is a property of the variable specifically. The collection type (`array`, `set`, `map`) is a property of both the variable and the object stored.

Another thing to note is that semicolons `;` are used for ordered collections, commas `,` for unordered collections, and colons `:` for maps. 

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

## Classes

### Class Structure

In Cer, *the class structure is not strictly a tree*. You may define classes as superclasses or as subclasses of another class. Declaring something as a superclass is generalizing the concept and only permits you to define functions and methods already contained on the class you are declaring a superclass of. Declaring something as a subclass of another class demands that you use all the functions of the class you are creating the subclass of.

The following example creates the the following class structure: `A > B > C` (ie. `C` is the subclass of `B` which is the subclass of `A`). It does so in the following order, in order to capture both the idea of creating a subclass and a super class.

1. Create class `B`.
2. Create class `A`, superclass of class `B`.
3. Create class `C`, subclass of class `B`.

```c++
`class B :: {

};

B << `class A :: {
    
};

B >> `class C :: {

}
```

> `B <<` declares B as a superclass.

> `B >>` declares B as a subclass.

> `::` is used for assigning unchangeable definitions.

> The curly brackets `{` and `}` are for declaring scopes, in addition to collection.

### Creating your own

In Cer, we do not include any specific keyword for classes. Instead, class creation is treated like a function which returns itself.

Notation: ``className[inputs] :: className { ...some code... }``.

## The diectional operator `:`

The **directional operator** `:` has a variety of functions, depending on context. It is generally read as "to".

* Setter (in maps, variables, functions, etc.)
* Class Conversions
* Definitions

## Descriptives

