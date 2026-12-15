# Value Categories

<!-- DRAFT v1 2026-12-11 for T02. The raw copy of this version is _sources/drafts/T02-draft-raw.md. Source tags are HTML comments; remove them when sealing. -->

> Every expression has a type and a value category: lvalue, xvalue or prvalue. The category records two things about an expression, whether its evaluation determines the identity of an object and whether it can be moved from, and the rules for `&`, assignment, reference binding and overload resolution use it together with the type and other conditions. The category is read from the form of the expression, never from the declared type of a variable.

## Why

<!-- 【你的材料】C-18 (2. Why R-value?; 4.4 Note); P16-02 3.c; M19-18 5.1. 【外部补充】[basic.lval]/1; learncpp "Move constructors and move assignment"; N2027 -->

Many rules of the language depend on what kind of expression they are applied to: whether it can be assigned to or have its address taken, what kind of reference it can initialize, and, when it is passed as an argument, whether the callee must copy it or may take its resources. The value category is the property these rules are written in terms of. It is not the only input: the type (`const`, for example) and other conditions take part too. The clause of each built-in operator says which category the operator expects of its operands and which it yields ([basic.lval]/1, note).

The third of these is what C++11 needed more categories for. An lvalue argument may be used again later, so by convention it is copied rather than taken from: `a = b` is not expected to change `b`. An rvalue argument is either the result of a computation, such as a call that returns by value, or an object that has been marked as expendable with `std::move` or a cast to `T&&`. In both cases the program does not expect to use its value again, so its resources can be taken instead of copied, which is much cheaper ([learncpp](https://www.learncpp.com/cpp-tutorial/move-constructors-and-move-assignment/), "The key insight behind move semantics"). A function can behave differently in the two cases only because the language can tell them apart by the category of the argument: an rvalue can select an overload that takes `T&&`, and an lvalue cannot. The category itself moves nothing and only allows the callee to take the resources; whether it does is decided by the function that overload resolution selects.

## What

<!-- 【你的材料】M18-14 (the tree; "a label on expressions, not on objects"); C-18 1.2 and 1.3. 【外部补充】[basic.lval]/1 -->

A **value category** is a property of an expression: every expression is exactly one of lvalue, xvalue or prvalue ([basic.lval]/1). It belongs to the expression, not to the object. `i` and `std::move(i)` designate the same object, and they are an lvalue and an xvalue.

The definitions are in [pointer-reference.md](../01-basic/pointer-reference.md), What i, and Note ii below sets them beside the C++11 wording. Two questions help to see why there are three categories. They are a way of reading the definitions, not a second set of definitions:

1. Does it have an *identity*: does its evaluation determine which object, bit-field or function it is?
2. Can it be *moved from*: may a move constructor, a move assignment operator or another move overload bind to it, so that the resources of the object may be taken?

| Category | Identity | Can be moved from | Examples |
|---|---|---|---|
| lvalue | yes | no | `i`, `*p`, `"abc"` |
| xvalue | yes | yes | `std::move(i)`, `static_cast<int&&>(i)` |
| prvalue | no | yes | `42`, `i + 1`, `&i` |

```text
             expression
            /          \
       glvalue          rvalue
    (has identity)  (can be moved from)
      /      \        /      \
 lvalue       xvalue         prvalue
```

Whatever the wording of the definitions, the two groups hold the same categories: a glvalue is an lvalue or an xvalue, and an rvalue is an xvalue or a prvalue (Note ii). "Can be moved from" is a permission, not an action: the category moves nothing (Why).

## How

### i. Key concepts

<!-- 【你的材料】M18-14 ("a temporary object is an xvalue" is a misconception); P16-02 3.c; P02-05; C-18 1.2. 【外部补充】[expr]/5, [expr.prim.general]/8 -->

- **Type vs category.** Both are properties of an expression, and neither decides the other: `x`, `static_cast<int&&>(x)` and `42` all have type `int`, and they are an lvalue, an xvalue and a prvalue. The type of an expression is never a reference ([expr]/5).
- **rvalue vs rvalue reference.** "rvalue" is a category; "rvalue reference" is a type, `T&&`, that can bind to rvalues.

### ii. Mechanism: finding the category of an expression

<!-- 【你的材料】P04-01 to P04-10 (the result categories per operator); P06-03 2.g; C-18 1.2 i and ii. 【外部补充】[expr.prim.general]/1, /6, /8, [lex.ext]/2, [expr.call]/10, [expr.static.cast]/1, [expr.cast]/1, [expr.const.cast]/1, [expr.reinterpret.cast]/1, [expr.ref]/2 and /4, [expr.cond]/4 and /5, [expr.comma]/1, [class.this]/1 -->

For the common expressions the category is read from the form of the expression: look at its outermost operator and apply the rule for that form. A few other forms have a clause of their own, for example `this`, which is a prvalue ([class.this]/1).

1. An id-expression, that is a name such as `x` or `N::x`, is an lvalue if it names a variable, a function or a data member, and a prvalue if it names an enumerator ([expr.prim.general]/8). The declared type of a variable plays no role.
2. A built-in literal is a prvalue, except a string literal, which is an lvalue ([expr.prim.general]/1). A user-defined literal is a call of a literal operator ([lex.ext]/2), so its category follows the return type, as in rule 3. Parentheses change nothing: `(e)` has the category of `e` ([expr.prim.general]/6).
3. A function call is an lvalue if the function returns an lvalue reference or an rvalue reference to a function type, an xvalue if it returns an rvalue reference to an object type, and a prvalue otherwise ([expr.call]/10). This includes calls of overloaded operators and conversion functions.
4. A cast to type `T` follows the same pattern: an lvalue if `T` is an lvalue reference or an rvalue reference to a function type, an xvalue if `T` is an rvalue reference to an object type, a prvalue if `T` is not a reference ([expr.static.cast]/1; [expr.cast]/1 and [expr.reinterpret.cast]/1 say the same, and [expr.const.cast]/1 only has the object-type cases).
5. A built-in operator has its own clause. `*p`, `p[i]`, `a = b` and `++a` yield lvalues; `&a`, `a++` and `a + b` yield prvalues (table in iv.1). An overloaded operator is a function call instead, so its category follows the return type, as in rule 3.
6. `E1.E2` ([expr.ref]/4): if `E2` is a reference member or a static data member, it is an lvalue, whatever `E1` is. If `E2` is a non-static data member that is not a reference, it is an lvalue if `E1` is an lvalue and an xvalue if `E1` is an xvalue; for a prvalue `E1` see the table and Note i. `E1->E2` is converted to `(*(E1)).E2`, so it is an lvalue ([expr.ref]/2).
7. `c ? a : b` has the type and category of `a` and `b` when both are glvalues of the same category and type; otherwise it is a prvalue ([expr.cond]/4, /5).
8. `(a, b)` has the type and category of `b` ([expr.comma]/1).

### iii. Expressions that change value category

<!-- Moved here from What. 【外部补充】[basic.lval]/2, [conv.lval], [conv.rval] in N4659, [expr.static.cast]/1 -->

A conversion can give an expression another category:

- **glvalue → prvalue.** The lvalue-to-rvalue conversion reads the value of an object ([conv.lval]); the array-to-pointer and function-to-pointer conversions also produce prvalues. The standard applies them wherever a prvalue is expected ([basic.lval]/2): in `int a = i;` the lvalue `i` becomes a prvalue that holds its value.
- **lvalue → xvalue.** `static_cast<T&&>(e)` and `std::move(e)` mark the object as expendable ([expr.static.cast]/1). Nothing is moved by it.
- **prvalue → xvalue.** Temporary materialization, since C++17 ([conv.rval]): where a glvalue is needed but the expression is a prvalue, for example when it initializes a reference, a temporary object is created and the result denotes it.

### iv. Lookup tables

#### 1. Common expressions

<!-- 【你的材料】P04-02 to P04-10; P06-03 2.g; P06-07 (function names); C-18 1.2. 【外部补充】the clauses in the table (N3337) -->

   In the member rows, `s` is a variable of a class `S` with a non-static data member `m` that is not a reference, `p` points to an `S`, and `mk()` returns an `S` by value, so `mk()` is a prvalue. The operator rows are for the built-in operators: an overloaded operator is a function call, so its category follows the return type (How ii, rule 3).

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
   | `a + b`, `a < b`, `!a` | prvalue | follows from [basic.lval]/1: a value not associated with an object |
   | `f()` where `f` returns `T&`, `T&&` (`T` an object type) or `T` | lvalue, xvalue, prvalue | [expr.call]/10 |
   | `static_cast<T&&>(e)` (`T` an object type), `std::move(e)` | xvalue | [expr.static.cast]/1, [expr.call]/10 |
   | `static_cast<T>(e)`, `T` not a reference | prvalue | [expr.static.cast]/1 |
   | `s.m` with `s` an lvalue, `p->m` | lvalue | [expr.ref]/2, /4 |
   | `mk().m`, a member of a temporary | xvalue | [expr.ref]/4 (N3337 says prvalue, see Note i) |
   | `c ? a : b` | that of `a` and `b` if both are glvalues of the same category and type, otherwise prvalue | [expr.cond]/4, /5 |
   | `(a, b)` | that of `b` | [expr.comma]/1 |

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

## Relation

### i. Issues

<!-- 【你的材料】C-18 4.4 (Note); M19-18 5.1; M18-13 (EMC++ Item 25); P04-01 3.c; P06-03 guess; M18-14. 【外部补充】[expr.prim.general]/8, N2027, [basic.lval]/1 note and /5, [expr.ass]/1, [over.ass]/1, [over.match.funcs]/5, [class.temporary]/2 and [conv.rval] in N4659 -->

1. **A named rvalue reference is an lvalue.**

   ```cpp
   void take(int&);
   void take(int&&);

   void relay(int&& x) {
       take(x);                       // x is a name, so an lvalue: take(int&)
       take(static_cast<int&&>(x));   // a cast to int&&: an xvalue, take(int&&)
   }
   ```

   The declared type `int&&` decided what `x` could be initialized with. Once `x` is a name, the rule for names applies (How ii, rule 1). This is deliberate: a name can be used again, so a move out of it has to be written out, with `std::move` or a cast.

2. **Q (C++ Primer 6.3):** Why is `get_val(s, 0) = 'A'` legal when `get_val` returns `char&` (it returns `str[ix]`), but not when it returns `char`?

   A call is classified by its return type ([expr.call]/10): `char&` gives an lvalue, and `char` gives a prvalue. With `char&` the call denotes the element `str[ix]` itself, so assigning to it changes the string. The built-in `=` needs a modifiable lvalue as its left operand ([expr.ass]/1), so only that call can be assigned to.

   C++17 does not change this, although a prvalue can be turned into an xvalue by temporary materialization ([conv.rval]). Two points stop it from helping. First, materialization happens where a glvalue is needed, and the left operand of the built-in `=` is not among the places the standard lists ([class.temporary]/2, a Note in N4659). The list does include a prvalue that is a discarded-value expression, so the statement `fi();` creates a temporary `int` and throws it away, but that is a different context from `fi() = 1`. Second, materialization yields an xvalue, and an xvalue is not an lvalue: `int&& g(); g() = 1;` and `std::move(i) = 1;` are errors as well.

   For a class type the assignment is not the built-in operator but a call of `operator=`, which must be a non-static member function ([over.ass]/1). A member function declared without a ref-qualifier can take an rvalue as its object ([over.match.funcs]/5): "even if the implicit object parameter is not const-qualified, an rvalue can be bound to the parameter as long as in all other respects the argument can be converted to the type of the implicit object parameter." In C++17 terms the prvalue `fs()` is materialized to serve as that object, so `operator=` modifies a temporary, which is destroyed at the end of the full-expression. A `&` qualifier takes the permission away:

   ```cpp
   struct S { int m; };
   struct R { R& operator=(const R&) &; };   // the & qualifier: the object must be an lvalue
   int  fi();
   int& fl();
   S    fs();
   R    fr();

   void t() {
       // fi() = 1;     // error: a prvalue of a built-in type is not an lvalue
       fl() = 1;        // OK: fl() is an lvalue
       fs() = S();      // OK: S::operator= is a member function, called on a temporary
       // fs().m = 1;   // error: fs().m is an xvalue, and the built-in = needs an lvalue
       // fr() = R();   // error: the & qualifier does not accept an rvalue object
   }
   ```

   `std::string("a") = "b"` compiles for the same reason, because the assignment operators of `std::string` have no `&` qualifier. The same permission lets a typo such as `a + b = c` compile when the three are strings.

   Two questions should be kept apart. Whether an expression denotes an object is answered by the categories and by materialization, and an xvalue does denote one. Whether the object may be modified through the expression is answered by the operand rule of the built-in operator, or by the call rules of a member function. That is the whole difference between `fi() = 1` and `fs() = S()`.

   C++11 states the class case outright in [basic.lval]/5: "An lvalue for an object is necessary in order to modify the object except that an rvalue of class type can also be used to modify its referent under certain circumstances." N4659 no longer has that sentence; the result follows from [expr.ass]/1, [over.ass]/1 and [over.match.funcs]/5.

### ii. Connection

- [pointer-reference.md](../01-basic/pointer-reference.md): the definitions of the categories (What i), and what a reference can bind to.
- [02-initialization-forms.md](../02-class-object-oop/01-object-foundation/01-initialization/02-initialization-forms.md): the C++17 rule that a class prvalue initializes its target directly.
- [lifetime.md](../02-class-object-oop/01-object-foundation/lifetime.md): how long a temporary lives, and when a reference extends that.
- [array.md](../01-basic/array.md): the array-to-pointer conversion, which produces a prvalue.
- Expressions and conversions (planned, N1): the category of every operator, and the full list of conversions.
- Functions (planned, N2) and overload resolution (planned, T03): return values, and how the category takes part in ranking the candidates.
- Copy and move (planned, T04): `std::move`, move constructors, `return std::move`.
- Forwarding (planned, T12): forwarding references, `std::forward` and `auto` deduction.

## Example

<!-- 【为连贯补充】the program; its rows repeat the lookup table in How iv.1. -->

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

- Each row agrees with the lookup table in How iv.1: a variable declared `int&&` (`rr`) is an lvalue, `++i` is an lvalue but `i++` is a prvalue, `rref()` and `std::move(i)` are xvalues, `"abc"` and `s.m` are lvalues.
- `decltype((e))` reads the category (`T&`, `T&&`, `T`) and does not evaluate `e`: `i` is still 1 after `SHOW(++i)` and `SHOW(i++)`.
- A named rvalue reference selects `take(int&)`; only after `std::move` does `take(int&&)` get chosen.

## Note

### i. A member of a class prvalue

<!-- 【外部补充】N3337, N4140 and N4659 [expr.ref]/2 and /4.2; CWG 616; measured with g++ 11.4 and clang 14 -->

   For `mk().m`, where `mk()` returns a class by value, N3337 says the result is a prvalue ([expr.ref]/4.2: "otherwise, it is a prvalue"). [CWG 616](https://cplusplus.github.io/CWG/issues/616.html), a defect report adopted in April 2013, changed it to "otherwise E1.E2 is an xvalue", and N4140 and N4659 have that wording. A defect report applies to C++11 as well, so g++ 11.4 and clang 14 report an xvalue even with `-std=c++11`. C++17 adds a second step: the object expression must be a glvalue, so a class prvalue is materialized first ([expr.ref]/2, [conv.rval]), with the same result.

### ii. Wording of the definitions

<!-- Moved here from pointer-reference.md, Note, on 2026-12-14. 【外部补充】N3337, N4140 and N4659 [basic.lval]/1, current draft [basic.lval] -->

   [pointer-reference.md](../01-basic/pointer-reference.md), What i, uses the C++17 definitions ([basic.lval]/1 in N4659 and the [current draft](https://eel.is/c++draft/basic.lval)). The table puts them beside the C++11 and C++14 wording; N3337 and N4140 word [basic.lval]/1 identically.

| | C++11, C++14 (N3337, N4140) | C++17 (N4659) |
|---|---|---|
| Names and grouping | lvalue, xvalue, prvalue; a glvalue is an lvalue or an xvalue; an rvalue is an xvalue or a prvalue | the same |
| lvalue | designates a function or an object | a glvalue that is not an xvalue |
| xvalue | refers to an object, usually near the end of its lifetime (so that its resources may be moved, for example) | a glvalue that denotes an object or bit-field whose resources can be reused (usually because it is near the end of its lifetime) |
| prvalue | an rvalue that is not an xvalue | an expression whose evaluation initializes an object or a bit-field, or computes the value of the operand of an operator, as specified by the context in which it appears |
| glvalue | an lvalue or an xvalue | an expression whose evaluation determines the identity of an object, bit-field or function |
| rvalue | an xvalue, a temporary object or subobject thereof, or a value that is not associated with an object | a prvalue or an xvalue |
| Direction of definition | from lvalue, xvalue and rvalue to glvalue and prvalue | from glvalue and prvalue to lvalue, xvalue and rvalue |

Since C++17 a prvalue becomes a temporary only where one is needed ([conv.rval]); Note iii covers that. The C++20 text adds that an expression of type `void` is a prvalue.

### iii. How the prvalue changed in C++17

<!-- 【你的材料】gpt-qa-summary-expression-reference.md section 10 (10.1 to 10.4), copied here on 2026-12-15 (the section is still in that file); headings and cross-references renumbered. 【外部补充】N3337, N4140, N4659 and N4861 [basic.lval], [class.temporary], [expr.type.conv], [dcl.init], [class.copy], [class.copy.elision], [conv.rval], [expr], [stmt.return]; P0135R0, P0135R1, P1825R0; CWG 1590, CWG 2403 -->

#### 1. prvalue 的语义模型：C++11/14 的临时对象，C++17 的 result object

**因果链**：

- C++11/14（N3337）：条文明文要求造临时对象，再用它初始化目标。
  - 造临时对象：`T{}`，[expr.type.conv]/3 “creates a temporary object”。
  - 造临时对象：返回 prvalue，[class.temporary]/1 “returning a prvalue”。
  - 用它初始化目标：同类拷贝初始化要选构造函数，参数就是那个临时对象，[dcl.init]/16.6.1（N4140 是 17.6.1）。

  所以类 prvalue 先有一个临时对象（`T{}` 造临时对象，与上下文无关），再看上下文：初始化同类对象时，把它拷贝或移动进目标，允许省略（[class.copy]/31：省略后源和目标是同一个对象的两种叫法）。先有对象，后看上下文。与此对应，N3337 的说法是：prvalue 一词既指表达式（值类别），也指这个临时对象（[basic.lval]/1.4 的定义含 “a temporary object”；[expr.type.conv]/3 “its value is that temporary object as a prvalue”）。
- C++17（N4659）：目的是保证同类 prvalue 直接初始化目标，不拷贝不移动（P0135）。手段：
  - 把 prvalue 重新定义成初始化器：[basic.lval]/1.2 “initializes an object or a bit-field, or computes the value of the operand of an operator”（类类型只有前者）。
  - prvalue 只指表达式（C++11/14 里它既指表达式，也指临时对象）；对象和值另用 result object（被这个 prvalue 初始化的对象）和 result（存进上下文的值）表示：[basic.lval]/2。
  - 改掉上面几条：[expr.type.conv]/2 不再造临时对象；[class.temporary]/1 删去 “returning a prvalue”；[dcl.init]/17.6.1 新增一条：同类 prvalue 直接初始化目标，旧文变 17.6.2。

  这样就能让初始化语境决定目标对象，并且可以推迟临时量实质化（[class.temporary]/2 “generally delayed as long as possible”）。结果是上下文先给出对象（`T{}` 初始化谁，由上下文定），prvalue 去初始化它。先看上下文，后有初始化。

##### a. 几个词

| 词 | 是什么 | 例 |
|---|---|---|
| 表达式 | 运算符和操作数的序列，指定一次计算；会被求值，不是对象，没有寿命 | `f()` |
| 值类别 | 表达式的属性（见 What） | `f()` 是 prvalue |
| result object | 角色：被某个 prvalue 初始化的那个对象，由使用场合决定 | `T t = f();` 里是 `t` |
| 临时对象 | 一种具体的对象：prvalue 实质化时新造的对象（它同时是那个 prvalue 的 result object）；标准还列了为寄存器传递而造的中转对象和抛出异常时造的异常对象（下面的 [class.temporary]/1） | `const T& r = f();` 里新造的那个 |

##### b. 旧模型：N3337 的条文

值类别是表达式的分类，所以 prvalue 本该是表达式，不是对象；N3337 的措辞却把 rvalue 说成“临时对象”，表达式和对象混在了一起（见上面的因果链）。

**原文**（N3337 [basic.lval]/1，节选）：

> An rvalue (so called, historically, because rvalues could appear on the right-hand side of an assignment expression) is an xvalue, a temporary object or subobject thereof, or a value that is not associated with an object.
>
> A prvalue (“pure” rvalue) is an rvalue that is not an xvalue.

**译**：rvalue（历史上这样叫，因为 rvalue 可以出现在赋值表达式的右边）是 xvalue、临时对象或其子对象，或者不与对象关联的值。prvalue（“pure” rvalue）是不属于 xvalue 的 rvalue。

**原文**（N3337 [class.temporary]/1，第一句）：

> Temporaries of class type are created in various contexts: binding a reference to a prvalue, returning a prvalue, a conversion that creates a prvalue, throwing an exception, entering a handler, and in some initializations.

**译**：类类型的临时对象在多种场合创建：把引用绑到 prvalue、返回 prvalue、产生 prvalue 的转换、抛出异常、进入处理程序，以及某些初始化。

##### c. 新模型：N4659 的条文

**原文**（N4659 [basic.lval]/1，节选）：

> A glvalue is an expression whose evaluation determines the identity of an object, bit-field, or function.
>
> A prvalue is an expression whose evaluation initializes an object or a bit-field, or computes the value of the operand of an operator, as specified by the context in which it appears.

**译**：glvalue 是求值时确定对象、位域或函数的身份的表达式。prvalue 是求值时初始化一个对象或位域，或者算出运算符操作数的值的表达式，具体由它所在的上下文决定。

N4861（C++20）把后一条改成 “… computes the value of an operand of an operator, as specified by the context in which it appears, or an expression that has type cv void”：“the operand” 变成了 “an operand”，末尾多了 cv void 一项。

**原文**（N4659 [class.temporary]/1，前半）：

> Temporary objects are created
>
> - when a prvalue is materialized so that it can be used as a glvalue,
> - when needed by the implementation to pass or return an object of trivially-copyable type (see below), and
> - when throwing an exception.

**译**：临时对象在这些时候创建：prvalue 实质化，以便当作 glvalue 使用；实现为传入或返回平凡可复制类型的对象而需要时（见下）；抛出异常时。

对照 N3337 的那一句，“returning a prvalue”“a conversion that creates a prvalue”“in some initializations” 不在了，“binding a reference to a prvalue” 换成了更一般的 “a prvalue is materialized”：返回 prvalue 本身不再创建临时对象，这就是 C++17 的改变在条文里的样子。第二条是为寄存器传递留的口子（Note iii.4）。

##### d. result object

C++17 新增的是 result object：

**原文**（N4659 [basic.lval]/2，从 “The result object” 到 Note 结束）：

> The result object of a prvalue is the object initialized by the prvalue; a prvalue that is used to compute the value of an operand of an operator or that has type cv void has no result object. [Note: Except when the prvalue is the operand of a decltype-specifier, a prvalue of class or array type always has a result object. For a discarded prvalue, a temporary object is materialized; see Clause [expr]. — end note]

**译**：prvalue 的 result object 是被这个 prvalue 初始化的对象；用来算运算符操作数的值的 prvalue、以及 cv void 的 prvalue，没有 result object。Note：除了 decltype 的操作数，类类型或数组类型的 prvalue 恒有 result object；被丢弃的 prvalue 会实质化出一个临时对象。

N4861 把前半句改成 “a non-discarded prvalue that is used to compute the value of an operand of a built-in operator …”（[basic.lval]/5），Note 里写成 “For a discarded prvalue that has type other than cv void, a temporary object is materialized”。

类类型和数组类型恒有，其他类型要看场合：`int` 的 prvalue 做运算符的操作数（`(a + 1) * 3` 里的 `a + 1`）没有 result object，只是个值；`int x = a + 1;` 里 `a + 1` 的 result object 才是 `x`。

result object 不等于临时对象。result object 说的是角色：被这个 prvalue 初始化的那个对象，可以是任何对象；临时对象说的是对象的一种。两者在实质化时重合：`const T& r = f();` 里 `f()` 的 result object 就是新造的临时对象。更常见的情形不重合：`T t = f();` 里 result object 是 `t`，没有临时对象；`return f();` 里是外层那次调用的 result object（Note iii.2）。

##### e. 临时量实质化

**原文**（N4659 [conv.rval]/1，小节标题 Temporary materialization conversion）：

> A prvalue of type T can be converted to an xvalue of type T. This conversion initializes a temporary object of type T from the prvalue by evaluating the prvalue with the temporary object as its result object, and produces an xvalue denoting the temporary object. T shall be a complete type.

**译**：T 类型的 prvalue 可以转换成 T 类型的 xvalue。这个转换从该 prvalue 初始化一个 T 类型的临时对象（求值该 prvalue，以这个临时对象作为它的 result object），并产出指代该临时对象的 xvalue。T 必须是完整类型。

**原文**（N4659 [conv.rval]/1 的 Note）：

> If T is a class type (or array thereof), it must have an accessible and non-deleted destructor; see [class.dtor].

**译**：T 是类类型（或其数组）时，必须有可访问、未 delete 的析构函数；见 [class.dtor]。

1. 一次转换做两件事：用这个 prvalue 初始化一个临时对象（它成为这个 prvalue 的 result object），并产出指代该临时对象的 xvalue。“创建临时对象”和“产生 xvalue”是同一个转换的两面，不是先后两步。上面 Note 要求有析构函数，是因为造出来的临时对象迟早要被销毁。
2. xvalue 只表示“指代一个资源可复用的对象”（见 What），和创建对象无关：`std::move(obj)` 是 xvalue，没有创建任何对象。xvalue 可以指代已有的对象，也可以指代实质化新造的临时对象。
3. 实测：成员访问的结果是 xvalue，说明 `f()` 在取成员之前已经被实质化；而调用本身仍是 prvalue。

```cpp
#include <type_traits>

// member access takes the member of a materialized temporary, so f().m is an xvalue
struct S { int m; };
S f();

static_assert(std::is_same<decltype((f())), S>::value, "the call itself: prvalue");
static_assert(std::is_same<decltype((f().m)), int&&>::value, "the member of the materialized temporary: xvalue");
```

什么场合触发，先看一般规则，再看标准列的清单：

**原文**（N4659 [expr]/10）：

> Whenever a prvalue expression appears as an operand of an operator that expects a glvalue for that operand, the temporary materialization conversion is applied to convert the expression to an xvalue.

**译**：prvalue 出现在“期望 glvalue 的运算符操作数”的位置时，应用实质化转换，把它转成 xvalue。

**原文**（N4659 [class.temporary]/2，第一句）：

> The materialization of a temporary object is generally delayed as long as possible in order to avoid creating unnecessary temporary objects.

**译**：临时对象的实质化一般尽可能推迟，以免创建不必要的临时对象。

同一段的 Note 列了发生实质化的场合：绑定引用、类 prvalue 的成员访问、数组 prvalue 的数组转指针或下标、用 braced-init-list 初始化 `std::initializer_list`、某些不求值的操作数（`typeid`、`sizeof`）、弃值表达式。遇到一个 prvalue，先看它所在的上下文：在初始化某个对象，result object 就是那个对象，不新造；上面这些场合才实质化出新的临时对象；只当值用的，没有 result object。

#### 2. return 语句初始化的是“结果”

return 语句做的事，要用到 Note iii.1.d 的 result object。

**原文**（N4659 [stmt.return]/2，从 “A return statement with any other operand” 到 Note 结束）：

> A return statement with any other operand shall be used only in a function whose return type is not cv void; the return statement initializes the glvalue result or prvalue result object of the (explicit or implicit) function call by copy-initialization from the operand. [Note: A return statement can involve an invocation of a constructor to perform a copy or move of the operand if it is not a prvalue or if its type differs from the return type of the function. A copy operation associated with a return statement may be elided or converted to a move operation if an automatic storage duration variable is returned. — end note]

**译**：其他操作数的 return 只能用在返回类型不是 cv void 的函数里；return 语句用操作数**拷贝初始化**这次（显式或隐式）函数调用的 glvalue 结果或 prvalue 的 result object。Note：操作数不是 prvalue、或类型与返回类型不同时，return 可能调用构造函数来拷贝或移动操作数；返回自动存储期变量时，拷贝可以省略，或改成移动。

按返回类型分四种（调用表达式的值类别见 How ii, rule 3）：

| 返回类型 | return 初始化的是 |
|---|---|
| `T` | 这次调用的 result object |
| `T&` | 返回的引用：绑到操作数指代的对象 |
| `T&&` | 同上 |
| `void` | 没有结果可初始化：cv void 的 prvalue 没有 result object（Note iii.1.d） |

#### 3. 按值返回：RVO、NRVO、“保证拷贝消除”和隐式移动

返回类型是类类型 `T` 时，return 的操作数 E 是什么，决定怎样初始化 result object，也决定哪些拷贝、移动可以省、必须省、不能省。下面是判断表。“允许”是标准允许省略、编译器可以不做；“必须”是标准规定的初始化方式，不是省略（所谓“保证拷贝消除”说的就是这一类）；“不能省”是必须调用构造函数。

| return 的操作数 E | C++11/14 | C++17 起 |
|---|---|---|
| 同类型的 prvalue：`T()`、返回 `T` 的调用、`b ? T() : T()` | 允许省略（[class.copy]/31.3，“RVO”）；省不省，拷贝、移动构造函数都必须可用；默认编译都省了 | 必须：prvalue 直接初始化 result object，没有拷贝、移动，也不要求拷贝、移动构造函数（[dcl.init]/17.6.1；平凡类型有例外，见 Note iii.4）；多层 `return g();` 一路连到最终目标 |
| `{}` | 没有拷贝、移动：返回值直接列表初始化；选中的构造函数不能是 explicit | 同左 |
| 另一个类型的 prvalue，经转换构造函数或转换函数 | 转换的结果是临时对象，它 → 返回值允许省略；`T` 的拷贝、移动构造函数必须可用 | 必须：转换直接初始化 result object（[dcl.init]/17.6.3），`T` 一侧没有拷贝、移动 |
| 派生类的 prvalue：`D()` | 不能省：不是同一个类，用 `T(T&&)` 从 `D` 切片 | 同左 |
| 自动对象的名字：类型相同（不计 cv）、非 volatile、不是形参，`T x; return x;` | 允许 NRVO（[class.copy]/31.1），可选；不省就隐式移动，没有移动构造函数则拷贝 | 同左（[class.copy.elision]/1.1）；求值常量表达式时不许省略 |
| 同上，但 `x` 在内层块里、两个变量在不同路径上返回，或写成 `return (x);` | 标准允许，括号则没有明说；实现不一定做：内层块、作用域不重叠，clang 14 做、g++ 11.4 不做；两个变量同时存在，两家都不做；带括号，clang 14 做、g++ 11.4 只在 c++11 下做 | 同左 |
| 形参：`T p`、`T&& p` | 不允许 NRVO；`T p` 隐式移动；`T&& p` 是引用，按标准没有隐式移动，拷贝 | 同左；C++20 起 `T&& p` 也隐式移动（P1825R0） |
| 另一个类型的自动对象：派生类 `D d`、另一个类 `W w` | 不允许 NRVO（类型不同）；隐式移动按版本和选中的构造函数而定 | 同左 |
| 不是自动对象名字的 lvalue：全局变量、`static` 局部变量、成员、引用变量、`*p`、`b ? x : y` 等 | 不允许；拷贝，不能省 | 同左 |
| xvalue：`std::move(x)`、返回 `T&&` 的调用、`std::move(f())` | 不能省；移动（`std::move(x)` 还让 NRVO 不适用） | 同左 |
| 返回类型是 `const T` | 同 NRVO 一行；不省时返回值是 const，第二步（返回值 → `t`）只能拷贝 | 同 NRVO 一行（第二步已不存在） |

例外：初始化基类子对象时没有这个保证。`D() : Base(make()) {}` 在 `Base` 的拷贝、移动构造函数被 delete 时，g++ 11.4、clang 14 在 c++11 到 c++20 下都报错；换成数据成员 `m(make())`，C++17 起通过。条文里没有这条例外，CWG 2403 记的就是这件事，状态是 drafting。

#### 4. ABI：结果走寄存器还是内存

“函数怎么返回一个对象”里有几层，各管各的。调用者和被调用者分开编译，只能靠约定；下表列出各层，其中 C++ ABI 和平台 psABI 两层按返回类类型对象的情形展开：

| 层 | 管什么 | 出处 |
|---|---|---|
| 语言 | 调用表达式的值类别；结果是不是对象、是哪个对象、活多久；哪些拷贝、移动可以或必须不做；“平凡”的类（拷贝、移动构造函数和析构函数都平凡或被 delete，且至少有一个拷贝或移动构造函数未被 delete）：允许实现另造临时对象再平凡拷贝，以便用寄存器返回；C++17 的直接初始化对这类类型有例外 | C++ 标准；“平凡”的类一条见 [class.temporary]/3（N4659），动机见 CWG 1590 |
| C++ ABI | “对调用而言非平凡”的类（拷贝、移动构造函数或析构函数非平凡，或拷贝、移动构造函数全被 delete；是上一行的补集）：调用者传入一个地址，被调用者把返回值构造在这个地址上，析构由调用者负责；其余的类按 psABI 分类 | Itanium C++ ABI §3.1.3.1（g++、clang 在 Linux 上用）；Windows 上的 MSVC 另有一套约定 |
| 平台 psABI：x86-64 System V | 按大小和成员分类：整数类走 rax、rdx，浮点类走 xmm0、xmm1；大于 16 字节的（向量类型除外）和对调用而言非平凡的类走内存：隐藏指针放 rdi，其余参数顺延，返回时 rax 带回这个地址 | x86-64 System V psABI §3.2.3 |
| 平台 psABI：AArch64 | 按参数传递的规则：不大于 16 字节的复合类型走 x0、x1，浮点或向量的同质聚合（至多 4 个成员）走 v0–v3；其余走内存：地址放 x8，不占参数寄存器，被调用者不必保留它 | AAPCS64（Result return） |
| 平台 psABI：Windows x64 | 标量不大于 64 位走 rax，浮点、向量走 xmm0；用户定义的类型只有长度 1、2、4、8 字节且属于 C++03 POD 一类（无用户定义的构造、析构、拷贝赋值，无基类和虚函数，无私有、保护或引用类型的非静态数据成员）才走 rax；其余走内存：隐藏指针是第一个参数，放 rcx，返回时 rax 带回这个地址 | Microsoft x64 调用约定（Return values） |
| 编译器 | 把哪个对象的地址交给隐藏指针：`T t = f();` 传 `&t`，`return f();` 把收到的地址原样传下去；`return x;` 能否让 `x` 直接就在那个地址上（NRVO，可选）；栈槽怎么复用；内联后没有调用，约定不再约束 | 实现自由，受 as-if 规则约束；拷贝省略是标准明文允许的例外 |

## Reference

- cppreference: [Value categories](https://en.cppreference.com/w/cpp/language/value_category)
- [Move constructors and move assignment](https://www.learncpp.com/cpp-tutorial/move-constructors-and-move-assignment/) (learncpp): the key insight behind move semantics
- [N2027, A Brief Introduction to Rvalue References](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2006/n2027.html) (Hinnant, Stroustrup, Kozicki, 2006): why a named rvalue reference is an lvalue
- C++ standard (N3337, the C++11 draft), by claim:
  - [basic.lval](https://timsong-cpp.github.io/cppwp/n3337/basic.lval): the categories; /2 conversions to prvalue; /5 an rvalue of class type can be assigned to
  - [expr.prim.general](https://timsong-cpp.github.io/cppwp/n3337/expr.prim.general): literals, parentheses, names
  - [expr.call](https://timsong-cpp.github.io/cppwp/n3337/expr.call), [expr.static.cast](https://timsong-cpp.github.io/cppwp/n3337/expr.static.cast): calls and casts are classified by return type and target type
  - [expr.ref](https://timsong-cpp.github.io/cppwp/n3337/expr.ref): member access
  - [dcl.type.simple](https://timsong-cpp.github.io/cppwp/n3337/dcl.type.simple): `decltype`
  - [conv.lval](https://timsong-cpp.github.io/cppwp/n3337/conv.lval): lvalue-to-rvalue conversion
- C++ standard (N4659, the C++17 draft): [conv.rval](https://timsong-cpp.github.io/cppwp/n4659/conv.rval), temporary materialization; [expr.ref](https://timsong-cpp.github.io/cppwp/n4659/expr.ref), /4.2
- C++ standard (N4659), the prvalue model (Note iii): [basic.lval](https://timsong-cpp.github.io/cppwp/n4659/basic.lval), [class.temporary](https://timsong-cpp.github.io/cppwp/n4659/class.temporary), [stmt.return](https://timsong-cpp.github.io/cppwp/n4659/stmt.return): a prvalue initializes an object, the result object, materialization, the return statement
- Papers: [P0135R0](https://wg21.link/p0135r0) and [P0135R1](https://wg21.link/p0135r1), guaranteed copy elision through simplified value categories (Note iii)
