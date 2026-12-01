+++
date = '2026-11-30T14:30:41+07:00'
draft = false
title = 'Rust Type Inference'
description = "How Rust infers a let binding's type from later uses, and when the compiler needs an annotation"
tags = ['rust', 'notes']
comments = true
images = ['inference.png']
+++

![Two Vec<u8> values: one annotated, one inferred from a later push](inference.png)

In Rust, a type is known at compile time. On a `let` you can **omit the annotation** and let the compiler infer it from how the value is used.

## Inference from later use

```rust
let mut v = Vec::new();     // Vec<_>; the Vec<T> where T is pending
v.push(1u8);                // v: Vec<u8>; the first use pins T to u8

let mut m = HashMap::new(); // HashMap<_, _>; both params pending
m.insert("a", 1);           // HashMap<&str, i32>; one call pins both
```

The compiler gathers a constraint from every use of a value — `push(1u8)` says `T = u8` — then solves them together. The `push` came after the `let` and still decided its type. Once decided, nothing changes it:

```rust
let mut v = Vec::new(); // Vec<T> where T is pending
v.push(1u8);            // first use pins the T to u8
v.push(2u32);           // won't compile; the second push uses u32
```

The `v.push()` expects the type to be `u8` instead of `u32`.

## When inference fails

Inference needs a unique answer. If several types fit, the compiler won't guess:

```rust
let n = "42".parse().unwrap();      // won't compile:
                                    // the parse result type is unknown
```

Above code is ambiguous, the compiler doesn't know what to parse into; the fix is to annotate the binding.

```rust
let n: i32 = "42".parse().unwrap(); // here type is known, i32
```

The `let n: i32` will be used by the compiler to pin the type.
