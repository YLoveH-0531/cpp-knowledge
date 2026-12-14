# Value Categories

<!-- DRAFT v1 2026-12-11 for T02. The raw copy of this version is _sources/drafts/T02-draft-raw.md. Source tags are HTML comments; remove them when sealing. -->

> Every expression has a type and a value category: lvalue, xvalue or prvalue. The category answers two questions, whether the expression has an identity and whether it can be treated as an rvalue, and the rules for `&`, assignment, reference binding and overload resolution are stated in terms of the answers. The category is read from the form of the expression, never from the declared type of a variable.

## Why

<!-- 【你的材料】C-18 (2. Why R-value?; 4.4 Note); P16-02 3.c; M19-18 5.1. 【外部补充】[basic.lval]/1; learncpp "Move constructors and move assignment"; N2027 -->

For every expression the language has to decide three things: whether it can be assigned to or have its address taken, what kind of reference it can initialize, and, when it is passed as an argument, whether the callee must copy it or may take its resources. The value category is the answer, and the rules are written per category: the clause of each built-in operator says which category the operator expects of its operands and which it yields ([basic.lval]/1, note).

The third decision is what C++11 needed more categories for. An lvalue argument may be used again later, so the only reasonable thing to do with it is to copy it: `a = b` is not expected to change `b`. An rvalue argument is a temporary or has been marked as expendable, so its resources can be taken instead of copied, which is much cheaper ([learncpp](https://www.learncpp.com/cpp-tutorial/move-constructors-and-move-assignment/), "The key insight behind move semantics"). A function can behave differently in the two cases only because the language can tell them apart by the category of the argument. The category only allows the callee to take the resources; whether it does is decided by the function that overload resolution selects (Usage).

The old names are historical. An lvalue was something that could appear on the left of an assignment, an rvalue on the right ([basic.lval]/1), and that no longer fits: a `const` variable is an lvalue that cannot be assigned to, and an rvalue of class type can be assigned to (Relation i). The xvalue is a C++11 addition that came with rvalue references.

The rule that surprises most readers is that a variable declared `int&&` is an lvalue when it is named. It follows from how the category is determined (How ii) and it has a purpose (Relation i); it is not an exception to memorize.

## What

<!-- 【你的材料】M18-14 (the tree; "a label on expressions, not on objects"); C-18 1.2 and 1.3. 【外部补充】[basic.lval]/1 and /2, [conv.lval], [conv.rval] in N4659, [expr.static.cast]/1 -->

A **value category** is a property of an expression: every expression is exactly one of lvalue, xvalue or prvalue ([basic.lval]/1). It belongs to the expression, not to the object. `i` and `std::move(i)` designate the same object, and they are an lvalue and an xvalue.

The definitions are in [pointer-reference.md](../01-basic/pointer-reference.md), What i; this note starts from them. The three categories come from two questions about an expression:

1. Does it have an *identity*: does its evaluation determine which object, bit-field or function it is?
2. Can it be treated as an *rvalue*: may the resources of the object be taken?

| Category | Identity | Treated as an rvalue | Examples |
|---|---|---|---|
| lvalue | yes | no | `i`, `*p`, `"abc"` |
| xvalue | yes | yes | `std::move(i)`, `static_cast<int&&>(i)` |
| prvalue | no | yes | `42`, `i + 1`, `&i` |

The fourth combination, no identity and not an rvalue, is not a category. Two groups name the rows that share an answer: a **glvalue** has an identity (lvalue or xvalue), and an **rvalue** can be treated as one (xvalue or prvalue). The xvalue belongs to both. The word "identity" is C++17's; N3337 words the same split differently (Note ii). Here "can be moved from" means that a move constructor, a move assignment operator or another overload that implements move semantics can bind to the expression (cppreference); the standard's own definitions mention reusable resources only for the xvalue (Note ii).

```text
             expression
            /          \
       glvalue          rvalue
    (has identity)  (can be moved from)
      /      \        /      \
 lvalue       xvalue         prvalue
```

An expression can be converted to another category:

- **glvalue → prvalue.** The lvalue-to-rvalue conversion reads the value of an object ([conv.lval]); the array-to-pointer and function-to-pointer conversions also produce prvalues. The standard applies them wherever a prvalue is expected ([basic.lval]/2): in `int a = i;` the lvalue `i` becomes a prvalue that holds its value.
- **lvalue → xvalue.** `static_cast<T&&>(e)` and `std::move(e)` mark the object as expendable ([expr.static.cast]/1). Nothing is moved by it.
- **prvalue → xvalue.** Temporary materialization, since C++17 ([conv.rval]): where a glvalue is needed but the expression is a prvalue, for example when it initializes a reference, a temporary object is created and the result denotes it. In C++11 a class prvalue already is a temporary object. See Note iii.

## How

### i. Key concepts

<!-- 【你的材料】M18-14 ("a temporary object is an xvalue" is a misconception); P16-02 3.c; P02-05; C-18 1.2. 【外部补充】[expr]/5, [expr.prim.general]/8 -->

- **Expression vs object.** The category belongs to the expression, the lifetime to the object. `std::move(x)` is an xvalue, yet `x` is not a temporary and is not about to be destroyed: `x` and `std::move(x)` are two expressions that designate one object. The object has no category.
- **Type vs category.** Both are properties of an expression, and neither decides the other: `x`, `static_cast<int&&>(x)` and `42` all have type `int`, and they are an lvalue, an xvalue and a prvalue. The type of an expression is never a reference ([expr]/5).
- **Variable `x` vs expression `x`.** For `int&& x = val();` the variable has the declared type `int&&`, which decided what it could be initialized with. The expression `x` that names it has type `int` and is an lvalue ([expr.prim.general]/8). `decltype(x)` reports the declared type, and `decltype((x))` reads the expression (iii.2).
- **rvalue vs rvalue reference.** "rvalue" is a category; "rvalue reference" is a type, `T&&`, that can bind to rvalues. Declaring something with that type does not make the expression that names it an rvalue.
- **lvalue vs "can be assigned to".** The historical reading fails in both directions: a `const` variable is an lvalue that cannot be assigned to, and an rvalue of class type can be, because `operator=` is a member function and member functions can be called on rvalues (Relation i).

### ii. Mechanism: finding the category of an expression

<!-- 【你的材料】P04-01 to P04-10 (the result categories per operator); P06-03 2.g; C-18 1.2 i and ii. 【外部补充】[expr.prim.general]/1, /6, /8, [lex.ext]/2, [expr.call]/10, [expr.static.cast]/1, [expr.cast]/1, [expr.const.cast]/1, [expr.reinterpret.cast]/1, [expr.ref]/2 and /4, [expr.cond]/4 and /5, [expr.comma]/1 -->

The category is read from the form of the expression: look at its outermost operator and apply the rule for that form. Reasoning backwards from "can I take its address?" or "can it be moved?" does not work, because those are consequences of the category, not its definition.

1. A name is an lvalue if it names a variable, a function or a data member, and a prvalue if it names an enumerator ([expr.prim.general]/8). The declared type of a variable plays no role.
2. A built-in literal is a prvalue, except a string literal, which is an lvalue ([expr.prim.general]/1). A user-defined literal is a call of a literal operator ([lex.ext]/2), so its category follows the return type, as in rule 3. Parentheses change nothing: `(e)` has the category of `e` ([expr.prim.general]/6).
3. A function call is an lvalue if the function returns an lvalue reference or an rvalue reference to a function type, an xvalue if it returns an rvalue reference to an object type, and a prvalue otherwise ([expr.call]/10). This includes calls of overloaded operators and conversion functions: "User-defined operators are functions, and the categories of values they expect and yield are determined by their parameter and return types" ([basic.lval]/1, note).
4. A cast to type `T` follows the same pattern: an lvalue if `T` is an lvalue reference or an rvalue reference to a function type, an xvalue if `T` is an rvalue reference to an object type, a prvalue if `T` is not a reference ([expr.static.cast]/1; [expr.cast]/1 and [expr.reinterpret.cast]/1 say the same, and [expr.const.cast]/1 only has the object-type cases).
5. A built-in operator has its own clause. `*p`, `p[i]`, `a = b` and `++a` yield lvalues; `&a`, `a++` and `a + b` yield prvalues (table in iii.1).
6. `E1.E2`, for a non-static data member that is not a reference, is an lvalue if `E1` is an lvalue and an xvalue if `E1` is an xvalue; for a prvalue `E1` see the table and Note i. `E1->E2` is converted to `(*(E1)).E2`, so it is an lvalue ([expr.ref]/2, /4).
7. `c ? a : b` has the type and category of `a` and `b` when both are glvalues of the same category and type; otherwise it is a prvalue ([expr.cond]/4, /5).
8. `(a, b)` has the type and category of `b` ([expr.comma]/1).

### iii. Lookup tables

#### 1. Common expressions

<!-- 【你的材料】P04-02 to P04-10; P06-03 2.g; P06-07 (function names); C-18 1.2. 【外部补充】the clauses in the table (N3337) -->

| Expression | Category | Rule (N3337) |
|---|---|---|
| a variable or function name | lvalue | [expr.prim.general]/8 |
| an enumerator | prvalue | [expr.prim.general]/8 |
| `42`, `true`, any built-in literal except a string | prvalue | [expr.prim.general]/1 |
| `"abc"` | lvalue | [expr.prim.general]/1 |
| `(e)` | that of `e` | [expr.prim.general]/6 |
| `*p`, `p[i]` | lvalue | [expr.unary.op]/1, [expr.sub]/1 |
| `&e` | prvalue | [expr.unary.op]/3 |
| `a = b`, `a += b`, `++a` | lvalue | [expr.ass]/1, [expr.pre.incr]/1 |
| `a++` | prvalue | [expr.post.incr]/1 |
| `a + b`, `a < b`, `!a` (built-in) | prvalue | follows from [basic.lval]/1: a value not associated with an object |
| `f()` where `f` returns `T&`, `T&&` (`T` an object type) or `T` | lvalue, xvalue, prvalue | [expr.call]/10 |
| `static_cast<T&&>(e)` (`T` an object type), `std::move(e)` | xvalue | [expr.static.cast]/1, [expr.call]/10 |
| `static_cast<T>(e)`, `T` not a reference | prvalue | [expr.static.cast]/1 |
| `s.m` with `s` an lvalue, `p->m` (data member) | lvalue | [expr.ref]/2, /4 |
| `mk().m`, where `mk()` returns a class by value | xvalue (prvalue in N3337, see Note i) | [expr.ref]/4 |
| `c ? a : b` | that of `a` and `b` if both are glvalues of the same category and type, otherwise prvalue | [expr.cond]/4, /5 |
| `(a, b)` | that of `b` | [expr.comma]/1 |

The operator rows are for the built-in operators: a call of an overloaded operator is a function call, and its category follows the return type (How ii, rule 3). The category of every operator is in N1 (planned).

#### 2. Reading the category with `decltype`

<!-- 【你的材料】P02-05 (decltype, auto). 【外部补充】[dcl.type.simple]/4, [dcl.spec.auto]/6, [temp.deduct.call]/2 -->

`decltype((e))` reports the category of `e` as a type: `T&` for an lvalue, `T&&` for an xvalue, `T` for a prvalue ([dcl.type.simple]/4). The inner parentheses matter: for an unparenthesized name, `decltype(x)` is the declared type of the entity and no category is read.

| `e` | Category of `e` | `decltype(e)` | `decltype((e))` | `auto v = e;` |
|---|---|---|---|---|
| `i` (`int i`) | lvalue | `int` | `int&` | `int` |
| `ci` (`const int ci`) | lvalue | `const int` | `const int&` | `int` |
| `x` (`int&& x = val();`) | lvalue | `int&&` | `int&` | `int` |
| `static_cast<int&&>(i)` | xvalue | `int&&` | `int&&` | `int` |
| `i + 1` | prvalue | `int` | `int` | `int` |

`auto v = e;` deduces the type as for a by-value function parameter ([dcl.spec.auto]/6): it takes the type of the expression `e`, which is never a reference, drops top-level `const` and `volatile`, and turns an array or function type into a pointer ([temp.deduct.call]/2). The deduction rules in full are in T12 (planned).

### iv. Usage

<!-- 【你的材料】C-18 1.3 (move operation); M19-18 5.1. 【为连贯补充】 -->

The built-in `&` and the left operand of `=` need an lvalue:

```cpp
void f() {
    int i = 0;
    int* p = &i;      // OK: i is an lvalue
    // int* q = &42;  // error: the operand of & must be an lvalue, and 42 is a prvalue
    // 42 = i;        // error: the left operand of = must be a modifiable lvalue
    (void)p;
}
```

What a reference can bind to also depends on the category of its initializer: see Reference binding in [pointer-reference.md](../01-basic/pointer-reference.md). Overload resolution looks at it too, so the same call can select different functions:

```cpp
#include <utility>

void take(int&);          // for lvalues
void take(int&&);         // for rvalues

void g() {
    int i = 0;
    take(i);              // lvalue: take(int&)
    take(42);             // prvalue: take(int&&)
    take(std::move(i));   // xvalue: take(int&&)
}
```

`std::move` only changes the category of the expression. It is a call of a function that returns `static_cast<remove_reference<T>::type&&>(t)` ([forward]):

```cpp
#include <utility>

int i = 0;
int&& r = std::move(i);   // OK: std::move(i) is an xvalue; r now names i, and nothing has been moved
```

A move happens only when a move constructor or a move assignment operator is selected for such an expression (T04, planned).

## Relation

### i. Issues

<!-- 【你的材料】C-18 4.4 (Note); M19-18 5.1; M18-13 (EMC++ Item 25); P04-01 3.c; P06-03 guess; M18-14. 【外部补充】[expr.prim.general]/8, N2027, [class.copy]/31, [basic.lval]/1 note and /5, [over.oper]/7 -->

**A named rvalue reference is an lvalue.**

```cpp
void take(int&);
void take(int&&);

void relay(int&& x) {
    take(x);                       // x is a name, so an lvalue: take(int&)
    take(static_cast<int&&>(x));   // a cast to int&&: an xvalue, take(int&&)
}
```

The declared type `int&&` decided what `x` could be initialized with. Once `x` is a name, the rule for names applies (How ii, rule 1). This is deliberate. N2027, the introduction to rvalue references by Hinnant, Stroustrup and Kozicki, calls it "a key safety feature of move semantics designed to prevent accidently moving twice from some named variable": a name can be used again, so a move out of it has to be written out, with `std::move` or a cast. The standard states the rule and gives no reason; this reason comes from N2027. A wrapper that passes a parameter on without `std::forward` makes the same mistake (T12, planned).

**`std::move` moves nothing, and `return std::move(local)` can hurt.** `std::move(x)` only makes the expression an xvalue (Usage). In `return std::move(local);`, where `local` has the return type of the function, it is usually a mistake: copy elision for a returned local needs the return expression to be the name of the local ([class.copy]/31), and `std::move(local)` is a call, not a name. The object is then moved (or copied, if there is no move constructor) instead of being constructed in place. g++ 11.4 and clang 14 both warn about it with `-Wall` (`-Wpessimizing-move`). Write `return local;`. More in T04 (planned).

> **Q (C++ Primer 6.3):** Why is `get_val(s, 0) = 'A'` legal when `get_val` returns `char&` (it returns `str[ix]`), but not when it returns `char`?

A call is classified by its return type ([expr.call]/10): `char&` gives an lvalue, which is what the built-in `=` needs, and `char` gives a prvalue. Picturing the by-value call as a temporary initialized with the returned value is a good model of the second case. It holds for built-in types only. For a class type the assignment is a call of `operator=`, a member function, and member functions can be called on rvalues unless they are declared with an `&` qualifier ([basic.lval]/5: "an rvalue of class type can also be used to modify its referent under certain circumstances"):

```cpp
struct S { int m; };
int fi();
S   fs();

void t() {
    // fi() = 1;     // error: a prvalue of a built-in type cannot be assigned to
    fs() = S();      // OK: S::operator= is a member function, called here on a prvalue
}
```

`std::string("a") = "b"` compiles for the same reason.

> **Q (C++ Primer 4.1):** Can an overloaded operator change the value category of its result, and of its operands?

The result, yes; the operands, no. An overloaded operator is a function call, so the return type decides the category of the result (`T&` gives an lvalue, `T&&` an xvalue, `T` a prvalue). The operands keep their categories: the parameter types only decide which operands the operator accepts ([basic.lval]/1, note). The built-in `+=` needs an lvalue on the left, but "this is not required by operator functions" ([over.oper]/7):

```cpp
struct A {};
A& operator+=(A&, const A&);        // the left operand must be an lvalue; the call is an lvalue
A  operator+ (const A&, const A&);  // accepts any category; the call is a prvalue
A  operator- (A&&, A&&);            // accepts rvalues only
```

What the language does not allow is changing the number of operands, the precedence or the grouping ([over.oper]/6).

**Category is not lifetime.** "An rvalue dies at the end of the expression" and "an lvalue is long-lived" both mix up the expression and the object. A local variable is an lvalue and ends with its block; `std::move(x)` is an rvalue and `x` lives on. A temporary object is an object: it lives until the end of the full-expression unless a reference extends it ([lifetime.md](../02-class-object-oop/01-object-foundation/lifetime.md)), and an xvalue is at most an expression that denotes it. "A temporary object is an xvalue" is therefore a misconception.

### ii. Connection

How ii turns the first issue into an application of rule 1, and the third and fourth into rule 3: a call is classified by its return type, and its operands are accepted according to its parameter types. The third also needs the fact that member functions can be called on rvalues. The last issue is the difference between an expression and an object (How i). The second needs the copy elision rules (T04).

**See also:**

- [pointer-reference.md](../01-basic/pointer-reference.md): the definitions of the categories (What i), and what a reference can bind to.
- [02-initialization-forms.md](../02-class-object-oop/01-object-foundation/01-initialization/02-initialization-forms.md): the C++17 rule that a class prvalue initializes its target directly.
- [lifetime.md](../02-class-object-oop/01-object-foundation/lifetime.md): how long a temporary lives, and when a reference extends that.
- [array.md](../01-basic/array.md): the array-to-pointer conversion, which produces a prvalue.
- Expressions and conversions (planned, N1): the category of every operator, and the full list of conversions.
- Functions (planned, N2) and overload resolution (planned, T03): return values, and how the category takes part in ranking the candidates.
- Copy and move (planned, T04): `std::move`, move constructors, `return std::move`.
- Forwarding (planned, T12): forwarding references, `std::forward` and `auto` deduction.

## Example

<!-- 【为连贯补充】the program; its rows repeat the lookup table in How iii.1. -->

```cpp
#include <cstdio>
#include <type_traits>
#include <utility>

#define CAT(e) (std::is_lvalue_reference<decltype((e))>::value ? "lvalue" : \
                std::is_rvalue_reference<decltype((e))>::value ? "xvalue" : "prvalue")
#define SHOW(e) std::printf("%-14s %s\n", #e, CAT(e))   // decltype does not evaluate e

struct S { int m; };
S   s = {3};
int g = 0;
int&  lref() { return g; }
int&& rref() { return static_cast<int&&>(g); }
int   val()  { return 42; }

void take(int&)  { std::puts("take(int&)"); }
void take(int&&) { std::puts("take(int&&)"); }

int main() {
    int i = 1, *p = &i;
    int&& rr = val();
    SHOW(i);      SHOW(rr);      SHOW(*p);      SHOW("abc");   SHOW(42);
    SHOW(i + 1);  SHOW(&i);      SHOW(++i);     SHOW(i++);     SHOW(s.m);
    SHOW(lref()); SHOW(rref());  SHOW(val());   SHOW(std::move(i));
    std::printf("i is still %d\n", i);
    take(rr);                // the name rr is an lvalue
    take(std::move(rr));     // an xvalue
}
```

Output:

```text
i              lvalue
rr             lvalue
*p             lvalue
"abc"          lvalue
42             prvalue
i + 1          prvalue
&i             prvalue
++i            lvalue
i++            prvalue
s.m            lvalue
lref()         lvalue
rref()         xvalue
val()          prvalue
std::move(i)   xvalue
i is still 1
take(int&)
take(int&&)
```

Verifies:

- Each row agrees with the lookup table in How iii.1: a variable declared `int&&` (`rr`) is an lvalue, `++i` is an lvalue but `i++` is a prvalue, `rref()` and `std::move(i)` are xvalues, `"abc"` and `s.m` are lvalues.
- `decltype((e))` reads the category (`T&`, `T&&`, `T`) and does not evaluate `e`: `i` is still 1 after `SHOW(++i)` and `SHOW(i++)`.
- A named rvalue reference selects `take(int&)`; only after `std::move` does `take(int&&)` get chosen.

## Note

### i. A member of a class prvalue

<!-- 【外部补充】N3337 and N4659 [expr.ref]/4.2; measured with g++ 11.4 and clang 14 -->

For `mk().m`, where `mk()` returns a class by value, N3337 says the result is a prvalue ([expr.ref]/4.2: "otherwise, it is a prvalue"), and N4659 says it is an xvalue, because the prvalue is materialized first ([conv.rval]). g++ 11.4 and clang 14 report an xvalue even with `-std=c++11`, so they apply the later rule in every mode.

### ii. Wording of the definitions

<!-- Moved here from pointer-reference.md, Note, on 2026-12-14. 【外部补充】N3337 and N4659 [basic.lval]/1, current draft [basic.lval] and [iterator.requirements.general] -->

[pointer-reference.md](../01-basic/pointer-reference.md), What i, uses the C++17 definitions ([basic.lval]/1 in N4659 and the [current draft](https://eel.is/c++draft/basic.lval)): a glvalue is defined by identity, a prvalue by what its evaluation does, an xvalue as a glvalue whose resources can be reused, an lvalue as a glvalue that is not an xvalue, and an rvalue as a prvalue or an xvalue. N3337 defines them in the other direction: an lvalue designates a function or an object; an xvalue refers to an object, usually near the end of its lifetime (so that its resources may be moved, for example); an rvalue is an xvalue, a temporary object or a subobject thereof, or a value that is not associated with an object; a prvalue is an rvalue that is not an xvalue; a glvalue is an lvalue or an xvalue. The categories and their grouping are the same. Since C++17 a prvalue becomes a temporary only where one is needed ([conv.rval]); Note iii covers that. The C++20 text adds that an expression of type `void` is a prvalue.

**"Value type".** The standard has no such term for the type of a variable as opposed to the value category of the expression that names it: say *type* and *value category*. In the library the words mean something else, for example the type of `*i` for an input iterator `i` ([iterator.requirements.general](https://eel.is/c++draft/iterator.requirements.general), current draft); other languages use them as the opposite of "reference type".

### iii. How the prvalue changed in C++17

<!-- 【你的材料】gpt-qa-summary-expression-reference.md section 10 (10.1, 10.2). 【外部补充】N3337 [basic.lval]/1, [class.temporary]/1, [expr.type.conv]/3, [dcl.init]/16, [class.copy]/31; N4659 [basic.lval]/1 and /2, [class.temporary]/1 and /2, [conv.rval]/1, [expr]/10, [dcl.init]/17, [stmt.return]/2; P0135R0, P0135R1. Moved here from pointer-reference-const.md, Note i, on 2026-12-11. -->

The three value categories and their grouping are the same in C++11 and C++17 (Wording of the definitions, above). What changed in C++17 is what a prvalue *is*, and with it where a temporary object comes from. The change is P0135R1 (Richard Smith, 2016-06; the motivation is in P0135R0), whose aim is that a prvalue of class type initializes its target object directly, with no copy or move in between.

**Two models.**

- **C++11 and C++14 (N3337): the object comes first.** A class prvalue already is a temporary object: `T{}` "creates a temporary object" ([expr.type.conv]/3), and so does returning a prvalue ([class.temporary]/1). That temporary then initializes the target: a constructor of the target's class is chosen with the temporary as its argument ([dcl.init]/16.6.1). The copy or move may be omitted, and then "the implementation treats the source and target of the omitted copy/move operation as simply two different ways of referring to the same object" ([class.copy]/31). N3337 does not keep the expression and the object apart: an rvalue includes "a temporary object" (items 1.4 and 1.5 below), and the value of `T{}` is "that temporary object as a prvalue".
- **C++17 (N4659): the context comes first.** A prvalue is an expression that initializes an object, "as specified by the context in which it appears"; it is not an object itself. The object it initializes is its *result object*. [dcl.init]/17.6.1 is new: when the source is a prvalue of the destination's class, "the initializer expression is used to initialize the destination object". A prvalue becomes a temporary object only where a glvalue is needed, by temporary materialization ([class.temporary]/1 lists two other situations that create temporary objects: passing or returning some trivially-copyable objects, and throwing an exception).

**Terms.** Four words that are easy to mix up:

| Term | What it is | Example |
|---|---|---|
| Expression | Operators and operands that specify a computation; it can be evaluated and is not an object | `f()` |
| Value category | A property of an expression | `f()` is a prvalue |
| Result object | A role: the object that a prvalue initializes, decided by where the prvalue is used | `t` in `T t = f();` |
| Temporary object | One kind of object: created by materialization, to pass or return a trivially-copyable object, and when throwing an exception | the object that `const T& r = f();` binds to |

**The wording before.** N3337, [basic.lval]/1, items 1.4 and 1.5:

> - (1.4) An rvalue (so called, historically, because rvalues could appear on the right-hand side of an assignment expression) is an xvalue, a temporary object ([class.temporary]) or subobject thereof, or a value that is not associated with an object.
> - (1.5) A prvalue (“pure” rvalue) is an rvalue that is not an xvalue.

N3337, [class.temporary]/1, first sentence:

> Temporaries of class type are created in various contexts: binding a reference to a prvalue ([dcl.init.ref]), returning a prvalue ([stmt.return]), a conversion that creates a prvalue ([conv.lval], [expr.static.cast], [expr.const.cast], [expr.cast]), throwing an exception ([except.throw]), entering a handler ([except.handle]), and in some initializations ([dcl.init]).

**The wording after.** N4659, [basic.lval]/1, items 1.1 and 1.2:

> - (1.1) A glvalue is an expression whose evaluation determines the identity of an object, bit-field, or function.
> - (1.2) A prvalue is an expression whose evaluation initializes an object or a bit-field, or computes the value of the operand of an operator, as specified by the context in which it appears.

N4659, [basic.lval]/2, from "The result object" to the end of the note:

> The result object of a prvalue is the object initialized by the prvalue; a prvalue that is used to compute the value of an operand of an operator or that has type cv void has no result object. [ Note: Except when the prvalue is the operand of a decltype-specifier, a prvalue of class or array type always has a result object. For a discarded prvalue, a temporary object is materialized; see Clause [expr]. — end note ]

N4659, [class.temporary]/1, the places where a temporary object is created:

> Temporary objects are created
>
> - (1.1) when a prvalue is materialized so that it can be used as a glvalue,
> - (1.2) when needed by the implementation to pass or return an object of trivially-copyable type (see below), and
> - (1.3) when throwing an exception. [ Note: The lifetime of exception objects is described in [except.throw]. — end note ]

Compared with N3337, "returning a prvalue", "a conversion that creates a prvalue" and "in some initializations" are gone, and "binding a reference to a prvalue" has become the more general "a prvalue is materialized". Returning a prvalue no longer creates a temporary object by itself; the return statement initializes a result object (Return statements, below).

**Temporary materialization.** The conversion that creates the temporary object, N4659 [conv.rval]/1:

> A prvalue of type T can be converted to an xvalue of type T. This conversion initializes a temporary object of type T from the prvalue by evaluating the prvalue with the temporary object as its result object, and produces an xvalue denoting the temporary object. T shall be a complete type. [ Note: If T is a class type (or array thereof), it must have an accessible and non-deleted destructor; see [class.dtor]. — end note ]

```cpp
struct X { int n; };
int k = X().n;      // OK, X() prvalue is converted to xvalue
```

When it is applied, [expr]/10 and [class.temporary]/2:

> Whenever a prvalue expression appears as an operand of an operator that expects a glvalue for that operand, the temporary materialization conversion is applied to convert the expression to an xvalue.
>
> The materialization of a temporary object is generally delayed as long as possible in order to avoid creating unnecessary temporary objects. [ Note: Temporary objects are materialized:
>
> - (2.1) when binding a reference to a prvalue ([dcl.init.ref], [expr.type.conv], [expr.dynamic.cast], [expr.static.cast], [expr.const.cast], [expr.cast]),
> - (2.2) when performing member access on a class prvalue ([expr.ref], [expr.mptr.oper]),
> - (2.3) when performing an array-to-pointer conversion or subscripting on an array prvalue,
> - (2.4) when initializing an object of type `std::initializer_list<T>` from a braced-init-list ([dcl.init.list]),
> - (2.5) for certain unevaluated operands ([expr.typeid], [expr.sizeof]), and
> - (2.6) when a prvalue appears as a discarded-value expression.
>
> — end note ]

Three points about it:

1. One conversion does two things: it initializes a temporary object from the prvalue (the temporary becomes the prvalue's result object) and produces an xvalue that denotes it. The note requires an accessible, non-deleted destructor because the temporary will be destroyed.
2. An xvalue says that an object's resources can be reused; it says nothing about creating an object. `std::move(obj)` is an xvalue and creates nothing. An xvalue can denote an existing object or a materialized temporary.
3. Member access shows the materialization (item 2.2 above): the call `f()` is still a prvalue, while `f().m` is an xvalue, because `f()` was materialized before the member was taken.

```cpp
#include <type_traits>

// member access takes the member of a materialized temporary, so f().m is an xvalue
struct S { int m; };
S f();

static_assert(std::is_same<decltype((f())), S>::value, "the call itself: a prvalue");
static_assert(std::is_same<decltype((f().m)), int&&>::value, "the member of the materialized temporary: an xvalue");
```

**Binding a reference to a prvalue.** [dcl.init.ref]/5.2.1 applies the temporary materialization conversion to a prvalue initializer (How i.1 in [pointer-reference.md](../01-basic/pointer-reference.md)). Before C++17 only class and array prvalues, which already were temporary objects, bound directly (5.2.1 in N3337); a scalar prvalue had no object to bind to, so the last clause created a temporary and copy-initialized it. In C++17 every prvalue whose type is reference-compatible with the referred type takes the 5.2.1 path, so `const int& r = 42;` and `int&& r = 42;` now bind directly. Any other prvalue, as in `double&& r = 42;`, is converted to a prvalue of the referred type and materialized (5.2.2.2). The drafting note in P0135R1 says that "some cases now bind directly that did not before" (`int &&b = int(); // used to not bind directly, now does`) and that this "does not appear to affect any of the places where we use the term 'bind directly'". So the classification changed, and by the paper's own assessment nothing that uses the term is affected (the history of the rule is in Note ii of [pointer-reference.md](../01-basic/pointer-reference.md)).

**Return statements.** A `return` statement is where the result object shows in code. N4659, [stmt.return]/2, from "A return statement with any other operand" to the end of the note:

> A return statement with any other operand shall be used only in a function whose return type is not cv void; the return statement initializes the glvalue result or prvalue result object of the (explicit or implicit) function call by copy-initialization from the operand. [ Note: A return statement can involve an invocation of a constructor to perform a copy or move of the operand if it is not a prvalue or if its type differs from the return type of the function. A copy operation associated with a return statement may be elided or converted to a move operation if an automatic storage duration variable is returned ([class.copy]). — end note ]

What the statement initializes depends on the return type:

| Return type | The return statement initializes |
|---|---|
| `T` | the result object of the call |
| `T&` or `T&&` | the glvalue result: the returned reference is initialized from the operand ([dcl.init.ref]/2) |
| `void` | nothing: a prvalue of type cv void has no result object |

Returning by value (copy elision, NRVO) is not covered here; see [function.md](../01-basic/function.md).

## Reference

- cppreference: [Value categories](https://en.cppreference.com/w/cpp/language/value_category)
- [Move constructors and move assignment](https://www.learncpp.com/cpp-tutorial/move-constructors-and-move-assignment/) (learncpp): the key insight behind move semantics
- [N2027, A Brief Introduction to Rvalue References](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2006/n2027.html) (Hinnant, Stroustrup, Kozicki, 2006): why a named rvalue reference is an lvalue
- C++ standard (N3337, the C++11 draft), by claim:
  - [basic.lval](https://timsong-cpp.github.io/cppwp/n3337/basic.lval): the categories; /2 conversions to prvalue; /5 an rvalue of class type can be assigned to
  - [expr](https://timsong-cpp.github.io/cppwp/n3337/expr): /5 the type of an expression is never a reference
  - [expr.prim.general](https://timsong-cpp.github.io/cppwp/n3337/expr.prim.general): literals, parentheses, names
  - [expr.unary.op](https://timsong-cpp.github.io/cppwp/n3337/expr.unary.op), [expr.sub](https://timsong-cpp.github.io/cppwp/n3337/expr.sub), [expr.ass](https://timsong-cpp.github.io/cppwp/n3337/expr.ass), [expr.pre.incr](https://timsong-cpp.github.io/cppwp/n3337/expr.pre.incr), [expr.post.incr](https://timsong-cpp.github.io/cppwp/n3337/expr.post.incr): the categories that built-in operators yield
  - [expr.call](https://timsong-cpp.github.io/cppwp/n3337/expr.call), [expr.static.cast](https://timsong-cpp.github.io/cppwp/n3337/expr.static.cast), [expr.cast](https://timsong-cpp.github.io/cppwp/n3337/expr.cast), [expr.const.cast](https://timsong-cpp.github.io/cppwp/n3337/expr.const.cast), [expr.reinterpret.cast](https://timsong-cpp.github.io/cppwp/n3337/expr.reinterpret.cast): calls and casts are classified by return type and target type
  - [expr.ref](https://timsong-cpp.github.io/cppwp/n3337/expr.ref), [expr.cond](https://timsong-cpp.github.io/cppwp/n3337/expr.cond), [expr.comma](https://timsong-cpp.github.io/cppwp/n3337/expr.comma): member access, `?:`, comma
  - [dcl.type.simple](https://timsong-cpp.github.io/cppwp/n3337/dcl.type.simple): `decltype`
  - [dcl.spec.auto](https://timsong-cpp.github.io/cppwp/n3337/dcl.spec.auto), [temp.deduct.call](https://timsong-cpp.github.io/cppwp/n3337/temp.deduct.call): `auto` deduces the type as for a by-value function parameter, so arrays and functions decay to pointers
  - [lex.ext](https://timsong-cpp.github.io/cppwp/n3337/lex.ext): a user-defined literal is a call of a literal operator
  - [conv.lval](https://timsong-cpp.github.io/cppwp/n3337/conv.lval): lvalue-to-rvalue conversion
  - [over.oper](https://timsong-cpp.github.io/cppwp/n3337/over.oper): operator functions
  - [class.copy](https://timsong-cpp.github.io/cppwp/n3337/class.copy): /31 copy elision for a returned local
  - [forward](https://timsong-cpp.github.io/cppwp/n3337/forward): `std::move`
  - [expr.type.conv](https://timsong-cpp.github.io/cppwp/n3337/expr.type.conv), [class.temporary](https://timsong-cpp.github.io/cppwp/n3337/class.temporary), [dcl.init](https://timsong-cpp.github.io/cppwp/n3337/dcl.init): /3 `T{}` creates a temporary object; a class prvalue is a temporary object that is then copied or moved into the target (Note iii)
- C++ standard (N4659, the C++17 draft): [conv.rval](https://timsong-cpp.github.io/cppwp/n4659/conv.rval), temporary materialization; [expr.ref](https://timsong-cpp.github.io/cppwp/n4659/expr.ref), /4.2
- C++ standard (N4659), the prvalue model (Note iii): [basic.lval](https://timsong-cpp.github.io/cppwp/n4659/basic.lval), [class.temporary](https://timsong-cpp.github.io/cppwp/n4659/class.temporary), [expr](https://timsong-cpp.github.io/cppwp/n4659/expr), [dcl.init](https://timsong-cpp.github.io/cppwp/n4659/dcl.init), [stmt.return](https://timsong-cpp.github.io/cppwp/n4659/stmt.return), [dcl.init.ref](https://timsong-cpp.github.io/cppwp/n4659/dcl.init.ref): a prvalue initializes an object, the result object, materialization, the return statement, binding a reference to a prvalue
- C++ standard (current draft): [basic.lval](https://eel.is/c++draft/basic.lval), the definitions of the categories and, since C++20, an expression of type `void` is a prvalue (Note ii); [iterator.requirements.general](https://eel.is/c++draft/iterator.requirements.general), the "value type" of an input iterator (Note ii)
- Papers: [P0135R0](https://wg21.link/p0135r0) and [P0135R1](https://wg21.link/p0135r1), guaranteed copy elision through simplified value categories (Note iii)
