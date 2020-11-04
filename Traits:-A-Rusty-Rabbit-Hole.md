# What Are Traits in Rust?
Traits are similar to interfaces in other languages, but have a few differences.
They help define shared behavior amongst types. Essentially, a trait describes an abstract interface that types can implement.
Let's quickly talk about what types are.

## Types
Every variable, item, and value in a Rust program has a type. Some programming languages are typed (or strongly typed), while others are untyped (or weakly typed). For example, Python and JavaScript are weakly typed, while C++ and Java are strongly typed.
As a simple example, the type of a variable does not need to be specifically stated in Python (ex: var x = 3 or var x = "type"). In Java, however, types must be specifically stated (ex: int x = 3; or String x = "type";).

The third (current) iteration of Lavender is a strongly typed language, while prior iterations (v1 and v2) were weakly typed.

A few examples of types in Rust are as follows:
* **Primitive Types**
  * bool
  * int
  * float
* **User Defined Types**
  * struct
  * enum
* **Trait Types**
  * impl



**Associated Items**

A trait declares associated items, which can be one of three things:
1. Functions
2. Types
3. Constants





This information was primarily sourced from the following:
1. https://doc.rust-lang.org/book/ch10-02-traits.html
2. https://doc.rust-lang.org/reference/items/traits.html