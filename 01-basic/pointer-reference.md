# Pointers, References

<!-- DRAFT v3 2026-11-25 for T01. v1 (11-24) is in _sources/drafts/T01-draft-raw-v1.md and v2 in T01-draft-raw-v2.md; the raw copy of this version is _sources/drafts/T01-draft-raw.md. Source tags are HTML comments; remove them when sealing. -->

> A pointer is an object whose value is one of four kinds: a pointer to an object or function, a pointer past the end of an object, the null pointer value, or an invalid pointer value. A reference is another name for an object or function, and is not an object itself.

## Why

<!-- 【你的材料】P02-04 KEY POINT; C-08. -->

- **Access an object without copying it.** A pointer or a reference gives indirect access to an object. C++ has both because pointers came from C, while references were added mainly so that overloaded operators read naturally (Note, i).

## What

### i. Expression and value category

<!-- 【你的材料】C-18 (1.2 value category; R-value); P16-02 3.c. 【外部补充】[expr]/1, [expr]/5, [expr.unary.op]/1 and /3, N4659 [basic.lval]/1, N3337 [basic.lval]/1, [expr.prim.general]/8, [dcl.type.simple]/4; cppreference Value categories -->

An *expression* is a sequence of operators and operands that specifies a computation ([expr]/1). `x`, `42`, `a + b`, `*p` and `f()` are expressions.

A pointer accesses the object it points to through the indirection expression `*p`, which designates that object ([expr.unary.op]/1). A reference is used through its name: the expression `r` designates the object to which `r` is bound ([expr]/5). The rules for `&`, `*` and reference binding are stated for expressions, and two properties of an expression matter for them: its type and its value category. cppreference calls them "two independent properties".

The type of an expression is never a reference type: if an expression initially has the type "reference to `T`", its type is adjusted to `T` before any further analysis ([expr]/5).

Every expression belongs to exactly one of three value categories: lvalue, xvalue or prvalue ([basic.lval]/1). The definitions below are the C++17 wording; N3337 words them differently (see the Note of [value-category.md](../07-language-mechanics/value-category.md)). The standard defines **glvalue** first and derives the others from it:

- **glvalue** ("generalized lvalue"): an expression whose evaluation determines the identity of an object, bit-field or function.
  - **lvalue**: a glvalue that is not an xvalue. Examples: a variable name, `*p`, a call of a function that returns an lvalue reference.
  - **xvalue** ("expiring value"): a glvalue that denotes an object or bit-field whose resources can be reused (usually because it is near the end of its lifetime). The object does not have to be near the end of its lifetime: `static_cast<int&&>(x)` is an xvalue, and `x` is still alive afterwards. Another example is a call of a function that returns an rvalue reference, such as `std::move(x)` (T04, planned).
- **prvalue** ("pure rvalue"): an expression whose evaluation initializes an object or a bit-field, or computes the value of the operand of an operator, as specified by the context in which it appears. Examples: `42`, `a + b`, `&x`, a call of a function that returns by value.

An **rvalue** is a prvalue or an xvalue. So an xvalue is both a glvalue and an rvalue: glvalue = lvalue or xvalue, and rvalue = prvalue or xvalue. The built-in `&`, for example, requires an lvalue operand ([expr.unary.op]/3), so `&x` is valid for a variable `x`, while `&42` and `&static_cast<int&&>(x)` are ill-formed; the result of `&x` is itself a prvalue.

Type and value category are independent. For an `int x`, the expressions `x`, `static_cast<int&&>(x)` and `42` all have type `int`, and are an lvalue, an xvalue and a prvalue respectively. The declared type of a variable does not decide the category of the expression that names it either:

```cpp
#include <type_traits>

int fun() { return 42; }
int&& x = fun();                                                              // the variable x is declared with type int&&
static_assert(std::is_same<decltype(x), int&&>::value, "x has type int&&");   // decltype(x) reports that declared type
int& y = x;                                                                   // OK: the expression x is an lvalue
// int&& z = x;                                                               // error: an rvalue reference cannot bind to an lvalue
```

### ii. Pointer

<!-- 【你的材料】P02-03 2.b (Pointers, Values, void); C-08. 【外部补充】N4659 [basic.compound]/3 and [basic.stc]/4; N3337 [basic.compound]/3, [expr.add]/5, [expr.unary.op]/1 and /3, [conv.ptr]/2 -->

A pointer is the first way to refer to an object indirectly. It is itself an object, and every value of a pointer type is one of four kinds ([basic.compound]/3 in C++17):

1. a **pointer to an object or function** (the pointer is said to point to it);

2. a **pointer past the end of an object**;

   A pointer to an object, or past the end of one, represents an address: that of the first byte the object occupies, or that of the first byte after its storage.

   The pointer past the end needs care. For `int a[3]`, `a + 3` is a pointer past the end of `a`, and `for (int* p = a; p != a + 3; ++p)` stops there. It can be compared and used as an end marker, but it does not point to an element, so it must not be dereferenced, and it is not considered to point to an unrelated object of the object's type that happens to be located at that address.

3. the **null pointer value** for that type;

   `void*` is an object pointer type. The standard guarantees that it can hold the value of any object pointer ([basic.compound]/4); a standard conversion cannot put a function pointer into it ([conv.ptr]/2). It is used as the return type or parameter type of generic interfaces (for example, `malloc` returns `void*`). A `void*` cannot be dereferenced ([expr.unary.op]/1), and pointer arithmetic needs a pointer to a completely-defined object type, which `void` is not ([expr.add]/1). To get an object pointer back from a `void*`, use `static_cast` ([expr.static.cast]/13).

4. an **invalid pointer value**.

   A pointer value becomes an invalid pointer value when the storage it points into reaches the end of its storage duration: the values of all pointers representing the address of any part of that region become invalid ([basic.stc]/4 in C++17).

The value representation of a pointer is implementation-defined ([basic.compound]/3). Do not treat a pointer as "just an integer". What its type decides is what `*p` denotes and how far `p + 1` moves.

Two built-in operators connect pointers to value categories: the built-in `&e` needs `e` to be an lvalue and yields a pointer, which is a prvalue; the built-in `*p` is an lvalue that designates the object `p` points to ([expr.unary.op]/1, /3).

### iii. Reference

<!-- 【你的材料】object-and-reference.md (What 2-5); C-18 (1.2, 4.1); P02-03 2.a; P16-02 3.b (one sentence). 【外部补充】[dcl.ref]/1, /2, /4, /5 and /6, [basic]/3, [dcl.spec.auto]/6 -->

Using a pointer takes `&` to get an address and `*` to reach the object. A reference needs neither: it is initialized to refer to an object or function ([dcl.ref]/5), and can be thought of as another name for it ([dcl.ref]/1, note). A reference is an entity, and is not an object. It is unspecified whether a reference requires storage ([dcl.ref]/4).

There are two kinds, and they are distinct types ([dcl.ref]/2): an **lvalue reference** `T&` and an **rvalue reference** `T&&`. They differ in what they can bind to (How, i.1). An rvalue reference lets a function tell an rvalue argument from an lvalue argument, and implement operations such as moving when appropriate (T04, planned).

A reference to a reference cannot be written directly ([dcl.ref]/5). When one is formed indirectly, through a typedef-name, a template type parameter or `decltype` (and `auto`, which is deduced as if by a template type parameter, [dcl.spec.auto]/6), reference collapsing applies ([dcl.ref]/6).

## How

### i. Mechanism

#### 1. Reference binding

<!-- 【你的材料】P02-03 2.a; P02-04 (Reference to Const; Q&A); C-18 (4.2 lifetime, 4. Note); C-08. 【外部补充】[dcl.init.ref]/5, [class.temporary]/5; TC++PL 4th ed. 7.7.1; MEC++ Item 19 -->

This subsection quotes the C++17 rules for initializing a reference ([dcl.init.ref]), as worded in N4659. The numbers (5.1.1, 5.2.2.2 and so on) are N4659's clause numbers, and the standard's own examples follow the clause they belong to. The rest of this note follows C++11. Note, ii traces how the clause reached this form, and Note iii of [value-category.md](../07-language-mechanics/value-category.md) describes the prvalue model that 5.2.1 and 5.2.2.2 rely on.

**/1:**

> A variable whose declared type is “reference to type T” shall be initialized.

```cpp
int g(int) noexcept;
void f() {
  int i;
  int& r = i;                   // r refers to i
  r = 1;                        // the value of i becomes 1
  int* p = &r;                  // p points to i
  int& rr = r;                  // rr refers to what r refers to, that is, to i
  int (&rg)(int) = g;           // rg refers to the function g
  rg(i);                        // calls function g
  int a[3];
  int (&ra)[3] = a;             // ra refers to the array a
  ra[1] = i;                    // modifies a[1]
}
```

**/2:**

> A reference cannot be changed to refer to another object after initialization. [ Note: Assignment to a reference assigns to the object referred to by the reference ([expr.ass]). — end note ] Argument passing and function value return are initializations.

**/3:**

> The initializer can be omitted for a reference only in a parameter declaration ([dcl.fct]), in the declaration of a function return type, in the declaration of a class member within its class definition ([class.mem]), and where the extern specifier is explicitly used.

```cpp
int& r1;                        // error: initializer missing
extern int& r2;                 // OK
```

**/4:**

> Given types “cv1 T1” and “cv2 T2”, “cv1 T1” is reference-related to “cv2 T2” if T1 is the same type as T2, or T1 is a base class of T2. “cv1 T1” is reference-compatible with “cv2 T2” if
>
> - (4.1) T1 is reference-related to T2, or
> - (4.2) T2 is “noexcept function” and T1 is “function”, where the function types are otherwise the same,
>
> and cv1 is the same cv-qualification as, or greater cv-qualification than, cv2. In all cases where the reference-related or reference-compatible relationship of two types is used to establish the validity of a reference binding, and T1 is a base class of T2, a program that necessitates such a binding is ill-formed if T1 is an inaccessible or ambiguous ([class.member.lookup]) base class of T2.

**/5, introduction:**

> A reference to type “cv1 T1” is initialized by an expression of type “cv2 T2” as follows:

**/5, order of the cases:** The cases of /5 are tried in this order. The tree summarizes the clauses quoted below; it is not the standard's text. "Direct" and "indirect" follow the closing sentence of /5: every case except the last binds directly, and "the last" is read as all of 5.2.2 (CWG 2704, still open, says that is what the sentence means).

```text
reference "cv1 T1"  <-  initializer expression of type "cv2 T2"
│
├─ 5.1  the reference is an lvalue reference, and the expression is
│    ├─ 5.1.1  an lvalue (not a bit-field), reference-compatible: binds to it ......................... (direct)
│    └─ 5.1.2  of class type, convertible to a reference-compatible lvalue: binds to the result ....... (direct)
│
└─ 5.2  otherwise: only a non-volatile const lvalue reference or an rvalue reference may go on; any other is ill-formed
     ├─ 5.2.1  the expression is
     │    ├─ 5.2.1.1  an rvalue (not a bit-field) or a function lvalue, reference-compatible
     │    ├─ 5.2.1.2  of class type, convertible to a reference-compatible rvalue or function lvalue
     │    └─ either way: the "converted initializer"; a prvalue is adjusted to "cv1 T4" and materialized;
     │       the reference binds to the resulting glvalue (or to a base class subobject) .............. (direct)
     └─ 5.2.2  otherwise
          ├─ 5.2.2.1  T1 or T2 is a class, T1 not reference-related to T2: user-defined conversion as for
          │           copy-initialization of a "cv1 T1"; its result direct-initializes the reference .. (indirect)
          └─ 5.2.2.2  otherwise: convert to a prvalue of "cv1 T1", materialize it, bind to the result .. (indirect)
               └─ also required if T1 is reference-related to T2 (the case 5.2.2.1 leaves out):
                    ├─ 5.2.2.3  cv1 not less than cv2
                    └─ 5.2.2.4  T&& takes no lvalue
```

**/5.1:**

> (5.1) If the reference is an lvalue reference and the initializer expression
>
> - (5.1.1) is an lvalue (but is not a bit-field), and “cv1 T1” is reference-compatible with “cv2 T2”, or
> - (5.1.2) has a class type (i.e., T2 is a class type), where T1 is not reference-related to T2, and can be converted to an lvalue of type “cv3 T3”, where “cv1 T1” is reference-compatible with “cv3 T3”[106] (this conversion is selected by enumerating the applicable conversion functions ([over.match.ref]) and choosing the best one through overload resolution),
>
> then the reference is bound to the initializer expression lvalue in the first case and to the lvalue result of the conversion in the second case (or, in either case, to the appropriate base class subobject of the object). [ Note: The usual lvalue-to-rvalue, array-to-pointer, and function-to-pointer standard conversions are not needed, and therefore are suppressed, when such direct bindings to lvalues are done. — end note ]

Footnote 106: This requires a conversion function returning a reference type.

```cpp
double d = 2.0;
double& rd = d;                 // rd refers to d
const double& rcd = d;          // rcd refers to d

struct A { };
struct B : A { operator int&(); } b;
A& ra = b;                      // ra refers to A subobject in b
const A& rca = b;               // rca refers to A subobject in b
int& ir = B();                  // ir refers to the result of B::operator int&
```

**/5.2:**

> (5.2) Otherwise, the reference shall be an lvalue reference to a non-volatile const type (i.e., cv1 shall be const), or the reference shall be an rvalue reference.

```cpp
double& rd2 = 2.0;              // error: not an lvalue and reference not const
int  i = 2;
double& rd3 = i;                // error: type mismatch and reference not const
```

**/5.2.1:**

> (5.2.1) If the initializer expression
>
> - (5.2.1.1) is an rvalue (but not a bit-field) or function lvalue and “cv1 T1” is reference-compatible with “cv2 T2”, or
> - (5.2.1.2) has a class type (i.e., T2 is a class type), where T1 is not reference-related to T2, and can be converted to an rvalue or function lvalue of type “cv3 T3”, where “cv1 T1” is reference-compatible with “cv3 T3” (see [over.match.ref]),
>
> then the value of the initializer expression in the first case and the result of the conversion in the second case is called the converted initializer. If the converted initializer is a prvalue, its type T4 is adjusted to type “cv1 T4” ([conv.qual]) and the temporary materialization conversion is applied. In any case, the reference is bound to the resulting glvalue (or to an appropriate base class subobject).

```cpp
struct A { };
struct B : A { } b;
extern B f();
const A& rca2 = f();                // bound to the A subobject of the B rvalue.
A&& rra = f();                      // same as above
struct X {
  operator B();
  operator int&();
} x;
const A& r = x;                     // bound to the A subobject of the result of the conversion
int i2 = 42;
int&& rri = static_cast<int&&>(i2); // bound directly to i2
B&& rrb = x;                        // bound directly to the result of operator B
```

**/5.2.2:**

> (5.2.2) Otherwise:
>
> - (5.2.2.1) If T1 or T2 is a class type and T1 is not reference-related to T2, user-defined conversions are considered using the rules for copy-initialization of an object of type “cv1 T1” by user-defined conversion ([dcl.init], [over.match.copy], [over.match.conv]); the program is ill-formed if the corresponding non-reference copy-initialization would be ill-formed. The result of the call to the conversion function, as described for the non-reference copy-initialization, is then used to direct-initialize the reference. For this direct-initialization, user-defined conversions are not considered.
> - (5.2.2.2) Otherwise, the initializer expression is implicitly converted to a prvalue of type “cv1 T1”. The temporary materialization conversion is applied and the reference is bound to the result.
>
> If T1 is reference-related to T2:
>
> - (5.2.2.3) cv1 shall be the same cv-qualification as, or greater cv-qualification than, cv2; and
> - (5.2.2.4) if the reference is an rvalue reference, the initializer expression shall not be an lvalue.

```cpp
struct Banana { };
struct Enigma { operator const Banana(); };
struct Alaska { operator Banana&(); };
void enigmatic() {
  typedef const Banana ConstBanana;
  Banana &&banana1 = ConstBanana(); // ill-formed
  Banana &&banana2 = Enigma();      // ill-formed
  Banana &&banana3 = Alaska();      // ill-formed
}

const double& rcd2 = 2;         // rcd2 refers to temporary with value 2.0
double&& rrd = 2;               // rrd refers to temporary with value 2.0
const volatile int cvi = 1;
const int& r2 = cvi;            // error: cv-qualifier dropped
struct A { operator volatile int&(); } a;
const int& r3 = a;              // error: cv-qualifier dropped
                                // from result of conversion function
double d2 = 1.0;
double&& rrd2 = d2;             // error: initializer is lvalue of related type
struct X { operator int&(); };
int&& rri2 = X();               // error: result of conversion function is lvalue of related type
int i3 = 2;
double&& rrd3 = i3;             // rrd3 refers to temporary with value 2.0
```

**/5, closing sentence:**

> In all cases except the last (i.e., implicitly converting the initializer expression to the underlying type of the reference), the reference is said to bind directly to the initializer expression.

### ii. Syntax and lookup tables

#### 1. Reading declarations

<!-- 【你的材料】P02-03 3; P02-05 (Type Aliases); C-14. 【外部补充】[dcl.constexpr]/9, [expr.const]/3; compiler check -->

The harder cases, read as in How, ii.2:

| Declaration | Reads as |
|---|---|
| `int *&r = p;` | `r` is a reference to a pointer to `int` |
| `typedef char* pstring;` then `const pstring cstr` | `char* const`: the `const` applies to the pointer, not to `char`; a typedef is not text substitution |
| `typedef char* pstring;` then `const pstring* ps` | pointer to `char* const` |
| `static int n;` then `constexpr int* p = &n;` | `int* const`: `constexpr` applies to the pointer itself, not to what it points to |

The initializer of a `constexpr` object must be a constant expression ([dcl.constexpr]/9), and an address constant expression is the address of an object with static storage duration ([expr.const]/3). So `n` must be static or global.

#### 2. Const related

1. Both handles can be limited with `const`. A **const access path**, such as `const int*` or `const int&`, cannot be used to modify the object, even if the object itself is not const and can be modified through another path ([dcl.type.cv]/3).

   > **Key point (C++ Primer 2.4):** It is important to realize that a reference to const restricts only what we can do through that reference. Binding a reference to const to an object says nothing about whether the underlying object itself is const. Because the underlying object might be non-const, it might be changed by other means.

2. Two points that are easy to confuse, side by side.

   **a. Three const declarations.** Read a declaration from the name outwards, right to left: the symbol closest to the name has the most immediate effect on its type.

   - `const int* p` (also written `int const* p`) is a **pointer to const**: the `int` is read-only through `p`, but `p` itself can be re-pointed to another `int`.
   - `int* const p` is a **const pointer**: `p` cannot be re-pointed, but the `int` it points to is writable through `p`.
   - `const int& r` is a **reference to const**: the `int` is read-only through `r`. A reference cannot be const itself, so a "const reference" always means this.
   - `const int* const p` combines the first two.

   **b. Top-level and low-level const (C++ Primer).** *Top-level const* means that the object itself is const; it can appear on any object type (arithmetic, class or pointer). *Low-level const* appears in the base type of a pointer or reference: the object pointed to or referred to is read-only through this path. In `const int* const p`, the right `const` is top-level (on `p`) and the left one is low-level (on `*p`).

#### 3. Pointer conversions

<!-- 【你的材料】P04-11 1.f-1.i. 【外部补充】[conv.ptr], [conv.qual], [conv.bool] -->

| Conversion | Standard | Details |
|---|---|---|
| Null pointer constant (`0`, `nullptr`) to any pointer type | [conv.ptr]/1 | How, ii.5 |
| Object pointer to `void*` or `const void*` | [conv.ptr]/2 | Object types only; adding `const` is a further qualification conversion |
| Qualification: `int*` to `const int*`, not the reverse | [conv.qual]/1, /4 | How, ii.4 |
| Pointer to `bool` | [conv.bool]/1 | Null becomes `false`, anything else `true`; this is why `if (p)` works |

Not covered here: array-to-pointer conversion ([array.md](array.md)), derived-class to base-class pointer (inheritance note, T05, planned) and the casts between pointer types (N1, planned).

#### 4. Copy and qualification conversion

<!-- 【你的材料】P02-04 (Top-Level && Low-Level); P06-02 3.a; P19-08 2.b. 【外部补充】[conv.lval]/1, [conv.qual]/1 and /4 -->

Binding is one kind of initialization; copying a pointer or a reference is another.

1. Copying an object does not carry over the source's top-level const: the destination's constness comes from its own declaration. After `int* const fixed = &a;`, `int* p = fixed;` is fine.
2. When a pointer or a reference is initialized, the cv-qualification of the pointed-to or referred-to type can be increased but not removed (qualification conversion, [conv.qual]/1; `volatile` follows the same rule). `int*` converts to `const int*` and not the other way round; an `int` lvalue can bind to a `const int&` and not the other way round.
3. With more than one pointer level, `const` can be added at an inner level only if `const` is also present at every level between it and the outermost pointer ([conv.qual]/4). So `char**` does not convert to `const char**`, but it does convert to `const char* const*`. This is the example from the standard, showing what would go wrong if the first conversion were allowed:

```cpp nocheck
const char c = 'c';
char* pc;
const char** pcc = &pc;   // rejected by the compiler; suppose it were accepted
*pcc = &c;                // allowed through const char**: pc now points to the const object c
*pc = 'C';                // allowed through char*: modifies a const object
```

With `const char* const* pcc = &pc;` instead, the second assignment is an error, because `*pcc` is const.

#### 5. Null pointer conversion and nullptr

<!-- 【外部补充】C-27 has only a title. [conv.ptr]/1, [lex.nullptr]/1, [support.types]/3 -->

`0` (an integral constant expression with the value zero) and `nullptr` are null pointer constants, and a null pointer constant converts to any pointer type; the result is the null pointer value of that type ([conv.ptr]/1). `nullptr` is a keyword introduced in C++11: a prvalue of type `std::nullptr_t` ([lex.nullptr]/1). `NULL` is a macro with an implementation-defined definition; the standard says it may be defined as `0` or `0L`, but not as `(void*)0` ([support.types]/3). Prefer `nullptr`.

## Relation

### i. Connection

**See also:**

- [array.md](array.md): array-to-pointer conversion.
- [value-category.md](../07-language-mechanics/value-category.md): the full definitions, the category of any expression, why a named rvalue reference is an lvalue, `decltype` and `auto`, and how the prvalue changed in C++17.
- Copy and move (planned, T04): move operations and `std::move`, which build on rvalue references and xvalues.
- Forwarding (planned, T12): reference collapsing in full, forwarding references and `std::forward`.
- Expressions and conversions (planned, N1): the full catalog of implicit conversions, and the casts between pointer types.
- Later: inheritance (T05) for derived-to-base pointer conversion, callable objects (T10) for function pointers.

## Example

Every program was compiled with `g++ -std=c++11 -Wall -Wextra -pedantic` (g++ 11.4) and `clang++ -std=c++11 -Wall -Wextra -pedantic` (clang 14). Both give the same output and no warnings.

### i. References and const

```cpp
#include <iostream>

struct Noisy {
    Noisy()  { std::cout << "  created\n"; }
    ~Noisy() { std::cout << "  destroyed\n"; }
};

int main() {
    int x = 10;
    int& r = x;                 // r is another name for x
    const int& cr = x;          // reference to const: restricts only this path
    const double& d = x;        // type mismatch: d binds to a temporary double copy
    // double& bad = x;         // error: a double& cannot bind to that temporary
    x = 20;                     // x itself is not const, so it may change
    std::cout << (&r == &x) << ' ' << (sizeof(r) == sizeof(int)) << ' ' << cr << ' ' << d << '\n';
    // cr = 30;                 // error: cr is a reference to const
    {
        const Noisy& n = Noisy();   // the temporary lives as long as n
        std::cout << "  in block\n";
        (void)n;
    }
    std::cout << "after\n";
}
```

Output:

```text
1 1 20 10
  created
  in block
  destroyed
after
```

Verifies:

- `1 1`: `&r == &x` is true and `sizeof(r) == sizeof(int)` is true, so the name `r` stands for `x` ([expr]/5, [expr.sizeof]/2).
- `20`: `cr` sees the new value, so a reference to const restricts the path and not the object ([dcl.type.cv]/3).
- `10`: `d` still shows the old value, because it bound to a temporary copy made at initialization ([dcl.init.ref]/5).
- `created`, `in block`, `destroyed`: the temporary lives as long as `n` ([class.temporary]/5).
- The two commented-out lines were each confirmed to fail to compile in both compilers: `cr = 30` (`cr` is a reference to const) and `double& bad = x` (a non-const lvalue reference does not bind to the temporary, [dcl.init.ref]/5).

### ii. Pointers, const and conversions

```cpp
#include <iostream>
#include <type_traits>

static int g = 1;
constexpr int* cp = &g;                      // constexpr applies to the pointer itself
static_assert(std::is_same<decltype(cp), int* const>::value, "cp is int* const");

int main() {
    int a = 1, b = 2;
    const int* pc = &a;                      // pointer to const: *pc is read-only
    pc = &b;                                 // but pc itself can be re-pointed
    int* const fixed = &a;                   // const pointer: fixed target, writable object
    *fixed = 5;
    int* p = fixed;                          // the source's top-level const is not copied
    const int* q = p;                        // adding low-level const is allowed
    char** pp = nullptr;                     // nullptr converts to any pointer type
    const char* const* ok = pp;              // const added at every inner level: allowed
    // int* bad1 = q;                        // error: cannot remove low-level const
    // const char** bad2 = pp;               // error: char** to const char** is rejected
    void* v = p;                             // object pointer to void*
    std::cout << *pc << ' ' << *q << ' ' << *static_cast<int*>(v) << ' '
              << (ok == nullptr) << ' ' << *cp << '\n';
}
```

Output:

```text
2 5 5 1 1
```

Verifies:

- `2`: `*pc` reads `b` after `pc` was re-pointed: only the `int` is read-only through `pc`.
- `5 5`: `*fixed = 5` changed `a`, so the object behind a const pointer is writable; `q` was copied from `p`, which was copied from `fixed`, so the top-level const was not carried over. The `void*` round trip gives back the same address ([conv.ptr]/2, [expr.static.cast]/13).
- `1` (first): `ok == nullptr` is true: `pp` is null, and `char**` converted to `const char* const*` ([conv.qual]/4).
- `1` (last): `*cp` reads `g`, and the `static_assert` shows that `decltype(cp)` is `int* const` ([dcl.constexpr]/9).
- The two commented-out error lines were each confirmed to fail to compile in both compilers.

## Note

<!-- 【你的材料】object-and-reference.md (Implementation); C-08; C-18 (3. Why we introduce reference). 【外部补充】FAQ, TC++PL 4th ed. 7.7.1, MS Learn -->

### i. Why references exist

Stroustrup: "C++ inherited pointers from C, so I couldn't remove them without causing serious compatibility problems. References are useful for several things, but the direct reason I introduced them in C++ was to support operator overloading" (see his [FAQ](https://www.stroustrup.com/bs_faq2.html#pointers-and-references)). His example, shortened:

```cpp nocheck
void f1(const complex* x, const complex* y) { complex z = *x + *y; }   // without references: ugly
void f2(const complex& x, const complex& y) { complex z = x + y; }     // with references: better
```

He adds that to have both the functionality of pointers and that of references, one needs either two different types, as in C++, or two sets of operations on one type. The rule that a non-const lvalue reference does not bind a temporary is not a leftover of that history: it is a deliberate choice. The rule itself is [dcl.init.ref]/5.2 (How, i.1), and the standard gives no reason for it. Stroustrup does: "References to variables and references to constants are distinguished because introducing a temporary for a variable would have been highly error-prone; an assignment to the variable would become an assignment to the — soon-to-disappear — temporary." (*The C++ Programming Language*, 4th ed., §7.7.1; Meyers gives the same reason in *More Effective C++*, Item 19.)

**Implementation (common implementation).** In the language, a reference is not a const pointer: it is unspecified whether a reference requires storage ([dcl.ref]/4). Stroustrup: "The obvious implementation of a reference is as a (constant) pointer that is dereferenced each time it is used. It doesn't do much harm to think about references that way, as long as one remembers that a reference isn't an object that can be manipulated the way a pointer is" (*The C++ Programming Language*, 4th ed., §7.7.1). So "a constant pointer that is dereferenced automatically" is a fair mental model of the implementation, but it is not a statement about the language.

### ii. How reference initialization changed, C++98 to C++17

<!-- 【你的材料】gpt-qa-summary-expression-reference.md section 15 (15.3, 15.7). 【外部补充】CWG issue pages (cplusplus.github.io/CWG/issues); N2118, N2844, N3055, P0012R1, P0135R1, P0490R0 -->

The rule of [dcl.init.ref]/5 changed several times between C++98 and C++17. The tree shows how its shape grew, standard by standard, and names the paper or the Core Working Group (CWG) issue behind each change. The table lists the same facts by kind of initializer. A defect report (DR) applies to the earlier standards as well, so compilers follow some changes in C++11 mode: CWG 1571 is the example. It stands under C++17 because N4659 is the first draft that has its text. The text of the C++17 rule is in How, i.1.

**The shape of the rule, standard by standard.** Each stanza lists the cases of the rule. ★ marks what is new or changed against the stanza above it, brackets name the source, and "as C++11, except" means that only the lines shown differ. The stanzas show each standard's published wording. A defect report also changes the earlier standards, so a stanza is not always what a compiler does in that mode: CWG 1571, in the C++17 stanza, already applies in C++11 and C++14 mode. For C++17 the full tree is in How, i.1.

```text
C++98, C++03   ISO/IEC 14882:1998 and :2003, 8.5.3/5
│
├─ lvalue (not a bit-field), reference-compatible ............... binds directly
├─ class type, with a conversion function to such an lvalue ..... binds to the result
└─ otherwise: the reference must be to a non-volatile const type
     ├─ rvalue of class type, reference-compatible .............. directly, or a copy (implementation's choice)
     └─ anything else (an array rvalue too: unclear, CWG 450) ... a temporary, copy-initialized

C++11   N3337
│
├─ 5.1  lvalue reference; lvalue, or lvalue from a conversion function .... as before
└─ 5.2  otherwise: const lvalue reference, or ★ rvalue reference  [N2118]
     ├─ 5.2.1 ★  xvalue, class prvalue, array prvalue or function lvalue, reference-compatible,
     │           or a class with a conversion function to such a value .... binds directly
     │           [CWG 391, 450, 656, 896; N3055 and CWG 664; CWG 1138, 1139]
     └─ 5.2.2  otherwise .................................................. a temporary, copy-initialized
                 if T1 is reference-related to T2: cv1 not less than cv2; ★ T&& takes no lvalue  [N2844, CWG 1138]
"bind directly" ★ is defined: every case but the last  [CWG 589]

C++14   N4140   as C++11, except
│
├─ 5.1.2, 5.2.1  wording clarified ★  [CWG 1287, 1295, 1328, 1392, 1401]
└─ 5.2.2  otherwise, now in sub-clauses ★  [CWG 1604]
     ├─ 5.2.2.1 ★  T1 is a class: the conversion's result direct-initializes the reference .. no second temporary
     ├─ 5.2.2.2 ★  T1 is not a class ...................................................... a temporary, copy-initialized
     └─ 5.2.2.3, 5.2.2.4  if T1 is reference-related to T2: cv1 not less than cv2; T&& takes no lvalue

C++17   N4659   as C++14, except
│
├─ 4.2 ★  "noexcept function" is reference-compatible with the same function type  [P0012R1]
├─ 5.2.1 ★  any rvalue (a scalar prvalue too) or function lvalue, reference-compatible .... binds directly
│           a prvalue is adjusted to "cv1 T4" and materialized  [P0135R1, P0490R0]
├─ 5.2.2.1 ★  T1 or T2 is a class, T1 not reference-related to T2  [CWG 1571, 1572]
└─ 5.2.2.2 ★  otherwise: convert to a prvalue of "cv1 T1", materialize it, bind to the result  [P0135R1]
```

**The rule in each standard, by kind of initializer.** A cell that says "same" repeats the cell to its left.

| Initializer | C++98, C++03 | C++11 | C++14 | C++17 |
|---|---|---|---|---|
| lvalue, or lvalue returned by a conversion function | binds directly | same | same | same |
| class rvalue | directly or to a copy, as the implementation chooses | binds directly | same | same |
| array rvalue | unclear: the last clause would copy it | binds directly | same | same |
| xvalue | does not exist | binds directly | same | same |
| scalar prvalue (`42`) | temporary copy | same | same | binds directly, after materialization |
| needs a conversion (`const long& r = i;`) | temporary, copy-initialized | same | class T1: the conversion result initializes the reference; otherwise as before | T1 or T2 class: the conversion result initializes the reference; otherwise convert to a prvalue and materialize |
| `T&&` and an lvalue | no `T&&` | ill-formed if reference-related; otherwise a temporary | same | same |
| the term "bind directly" | said of the lvalue case only | defined for all clauses but the last | same | same, closing parenthesis reworded |

## Reference

- cppreference: [Reference declaration](https://en.cppreference.com/w/cpp/language/reference), [Reference initialization](https://en.cppreference.com/w/cpp/language/reference_initialization), [Value categories](https://en.cppreference.com/w/cpp/language/value_category), [Pointer declaration](https://en.cppreference.com/w/cpp/language/pointer), [cv type qualifiers](https://en.cppreference.com/w/cpp/language/cv), [Implicit conversions](https://en.cppreference.com/w/cpp/language/implicit_conversion)
- Stroustrup: [Why does C++ have both pointers and references?](https://www.stroustrup.com/bs_faq2.html#pointers-and-references). *The C++ Programming Language*, 4th ed., §7.7.1: the sentences quoted in Note, i, on why a non-const lvalue reference does not bind a temporary and on how references are implemented.
- Meyers, *More Effective C++*, Item 19 (temporaries and non-const reference parameters). Lippman, Lajoie, Moo, *C++ Primer*, 5th ed., §2.4 (const; the Key point quoted in How, ii.2).
- C++ standard, by claim. Section and paragraph numbers in the text are N3337's (the C++11 draft), and the links lead to it, except where the text says C++17 or N4659 (the value categories in What i, the pointer values in What ii, and the reference rules in How, i.1 and Note, ii):
  - [basic](https://timsong-cpp.github.io/cppwp/n3337/basic), [basic.compound](https://timsong-cpp.github.io/cppwp/n3337/basic.compound): object and reference are separate entities; the C++11 wording of valid pointer values; implementation-defined representation of pointers; `void*` can hold any object pointer
  - [basic.lval](https://timsong-cpp.github.io/cppwp/n3337/basic.lval), [expr.prim.general](https://timsong-cpp.github.io/cppwp/n3337/expr.prim.general): the C++11 definitions of lvalue, xvalue and prvalue; a variable name is an lvalue
  - [dcl.ref](https://timsong-cpp.github.io/cppwp/n3337/dcl.ref), [dcl.init.ref](https://timsong-cpp.github.io/cppwp/n3337/dcl.init.ref), [dcl.spec.auto](https://timsong-cpp.github.io/cppwp/n3337/dcl.spec.auto), [dcl.type.simple](https://timsong-cpp.github.io/cppwp/n3337/dcl.type.simple): lvalue and rvalue references; cv-qualified references; no reference to reference; reference collapsing; storage unspecified; no re-binding; direct binding and temporaries; `decltype` of a variable name is its declared type
  - [expr](https://timsong-cpp.github.io/cppwp/n3337/expr), [expr.sizeof](https://timsong-cpp.github.io/cppwp/n3337/expr.sizeof), [expr.unary.op](https://timsong-cpp.github.io/cppwp/n3337/expr.unary.op), [expr.add](https://timsong-cpp.github.io/cppwp/n3337/expr.add): a reference type is adjusted to the referred type in an expression; `sizeof` on a reference; `&` and `*`; pointer arithmetic
  - [dcl.type.cv](https://timsong-cpp.github.io/cppwp/n3337/dcl.type.cv), [dcl.constexpr](https://timsong-cpp.github.io/cppwp/n3337/dcl.constexpr), [expr.const](https://timsong-cpp.github.io/cppwp/n3337/expr.const): const access path; a `constexpr` object is const; address constant expressions
  - [dcl.init](https://timsong-cpp.github.io/cppwp/n3337/dcl.init), [conv.lval](https://timsong-cpp.github.io/cppwp/n3337/conv.lval): an uninitialized automatic object has an indeterminate value, and reading it is undefined
  - [conv.ptr](https://timsong-cpp.github.io/cppwp/n3337/conv.ptr), [conv.qual](https://timsong-cpp.github.io/cppwp/n3337/conv.qual), [conv.bool](https://timsong-cpp.github.io/cppwp/n3337/conv.bool), [expr.static.cast](https://timsong-cpp.github.io/cppwp/n3337/expr.static.cast), [lex.nullptr](https://timsong-cpp.github.io/cppwp/n3337/lex.nullptr), [support.types](https://timsong-cpp.github.io/cppwp/n3337/support.types): pointer conversions; qualification conversion; `static_cast` from `void*`; `nullptr` and `NULL`
  - [class.temporary](https://timsong-cpp.github.io/cppwp/n3337/class.temporary): a temporary bound to a reference, and its exceptions
  - [basic.lval](https://eel.is/c++draft/basic.lval) (current draft; N4659 has the same definitions in [basic.lval]/1): glvalue, lvalue, xvalue, prvalue and rvalue as used in What i
  - [basic.compound](https://eel.is/c++draft/basic.compound), [basic.stc](https://eel.is/c++draft/basic.stc) (current draft; N4659 has the same text in [basic.compound]/3 and [basic.stc]/4): the four kinds of pointer value; pointer values become invalid when storage duration ends; indirection through an invalid pointer value is undefined
  - [dcl.init.ref](https://timsong-cpp.github.io/cppwp/n4659/dcl.init.ref) (N4659): the C++17 rules for initializing a reference, quoted in How, i.1 and summarized in the tree in Note, ii
- Reference initialization, C++98 to C++17 (How, i.1 and Note, ii): CWG issues [391](https://cplusplus.github.io/CWG/issues/391.html), [450](https://cplusplus.github.io/CWG/issues/450.html), [589](https://cplusplus.github.io/CWG/issues/589.html), [656](https://cplusplus.github.io/CWG/issues/656.html), [664](https://cplusplus.github.io/CWG/issues/664.html), [896](https://cplusplus.github.io/CWG/issues/896.html), [1138](https://cplusplus.github.io/CWG/issues/1138.html), [1139](https://cplusplus.github.io/CWG/issues/1139.html), [1287](https://cplusplus.github.io/CWG/issues/1287.html), [1295](https://cplusplus.github.io/CWG/issues/1295.html), [1328](https://cplusplus.github.io/CWG/issues/1328.html), [1392](https://cplusplus.github.io/CWG/issues/1392.html), [1401](https://cplusplus.github.io/CWG/issues/1401.html), [1571](https://cplusplus.github.io/CWG/issues/1571.html), [1572](https://cplusplus.github.io/CWG/issues/1572.html), [1604](https://cplusplus.github.io/CWG/issues/1604.html), [2704](https://cplusplus.github.io/CWG/issues/2704.html); papers [N2118](https://wg21.link/n2118), [N2844](https://wg21.link/n2844), [N3055](https://wg21.link/n3055), [P0012R1](https://wg21.link/p0012r1), [P0135R1](https://wg21.link/p0135r1), [P0490R0](https://wg21.link/p0490r0)
