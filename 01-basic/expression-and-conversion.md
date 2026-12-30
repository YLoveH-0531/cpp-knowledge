# Expressions and Type Conversions

## Introduction
Everything a program computes is computed by evaluating expressions: an assignment is an expression, a function call is an expression, and so is the construction of an object (TCPL §10.1). To predict the result of an expression several questions need an answer, 

which operands each operator takes, 

what type and value category the result has, 

and which conversions are applied on the way,

in what order the operands are evaluated and the side effects happen(The order of evaluation is often left unspecified, so that a compiler can generate better code) . 

## What

An **expression** is a sequence of operators and operands that specifies a computation ([expr]/1). Evaluating it can yield a result and can cause side effects. An operator is unary, binary or ternary (`?:`), except the function call operator, which takes any number of operands.

Two levels have to be kept apart. The rules of the language fix the structure and the meaning of an expression before the program runs: how the operators group their operands, which conversions apply, and what type and value category the result has. The evaluation happens when the program runs: the parts are evaluated and the side effects take place. The rules only constrain that order: they say which evaluations are sequenced before which, and where they say nothing the order is left open (How iii). 
| Question | Decided by | Level | Where |
|---|---|---|---|
| 1. Structure: how do the operators group their operands? | precedence and associativity | structure | How ii, item 1 |
| 2. Operator semantics: is the operator built in or overloaded, and what must its operands be? | the operand types; the rule of the operator, or overload resolution | structure | How ii, item 2 |
| 3. Conversions: which standard or user-defined conversions does each operand need? | the requirements of question 2; the standard conversions, the user-defined conversions and the casts | the rules before the run, the conversions during the evaluation | How i, How ii, item 3, iv, v |
| 4. Result: what type and value category does the expression have? | the rule of the operator and the conversions of question 3 | structure | How ii, item 4, vi.1, [value-category.md](../07-language-mechanics/value-category.md) |
| 5. Evaluation: which subexpressions are evaluated, and in what order? | the sequencing rules; where they say nothing, the implementation | evaluation | How iii, items 1 to 3, Note ii |
| 6. Side effects and lifetime: what changes, and when are the temporaries destroyed? | the operators; the end of the full-expression | evaluation | How iii, items 4 to 6 |

Two expressions run through the questions. The first needs standard conversions only. In the second a class takes part in a built-in operator by way of a conversion function:

```cpp
struct Number { operator int() const { return 41; } };   // converts a Number to an int

short a = 10;
double b = 2.5;
Number num;
auto sum = a + b;                 // expression 1: standard conversions, sum is a double
int total = num + 1;              // expression 2: a user-defined conversion, then the built-in +
```

| Question | `a + b` | `num + 1` |
|---|---|---|
| 1. Structure | `+` with the operands `a` and `b` | `+` with the operands `num` and `1` |
| 2. Operator semantics | built in: no operand has a class type | `num` has a class type, so overload resolution runs ([over.match.oper]/2); no `operator+` is declared, and the built-in `operator+(int, int)` is chosen |
| 3. Conversions | `a`: lvalue-to-rvalue, then a floating-integral conversion to `double`, which the usual arithmetic conversions ask for; `b`: lvalue-to-rvalue | `num`: a user-defined conversion by `Number::operator int`; `1`: none |
| 4. Result | a prvalue of type `double` | a prvalue of type `int` |
| 5. Evaluation | `a` and `b` are read in either order, then the sum is computed | the call of `operator int` and the literal `1` come in either order, then the sum |
| 6. Side effects and lifetime | none | those of `operator int`; no temporary of class type |

An overloaded operator keeps the syntax of the built-in one: its precedence, grouping and number of operands cannot be changed ([over.oper]/6), so `a + b * c` still groups as `a + (b * c)`. The requirements on the operand types and the value category are replaced by the rules of a function call, and in C++11 so is the order of evaluation ([expr]/2): in `f() << g()` either call may come first. Since C++17 an overloaded operator written in operator notation keeps the order of the built-in operator, so `f()` comes first, while an explicit call such as `operator<<(f(), g())` still follows the rules of a function call (Note ii). An overloaded `&&` or `||` never skips its right operand, because both operands are arguments of a function call.

The rules are those of C++11, and the clause numbers are N3337's. Where C++17 (N4659) changed a rule, the text says so, and Note ii collects the changes.

## How
### ii. Expression structure and semantics

<!-- 【你的材料】P04-01 4 (grouping); P04-02 to P04-10 (operands and result of each group); P04-11 1.a, 1.d (conversions of operands). 【外部补充】[expr]/2, /8, /9; cppreference "Operator precedence" -->

   These rules are applied before the program runs. They decide what an expression means, not yet in what order its parts are evaluated. The four items answer questions 1 to 4 of What.

   1. **Grouping.** Precedence says which operator takes its operands first. For operators of equal precedence the associativity decides: `a = b = c` is `a = (b = c)` and `a - b - c` is `(a - b) - c`. Parentheses override both. The standard lists no precedence levels; they follow from its grammar. Overloading changes neither. Associativity only says how operators of the same precedence group; it does not say which operand is evaluated first (How iii).
   2. **Operator and requirements.** First, which operator is meant. If no operand has a class or enumeration type, it is the built-in one. If an operand has such a type and the operator can be overloaded, overload resolution chooses among the operator functions the program declares and the built-in candidates, and a user-defined conversion may be needed to bring a class operand to a type that a built-in candidate accepts ([over.match.oper]/1, /2). The operators `.`, `.*` and `::` cannot be overloaded and are always built in. `?:` cannot be overloaded either, but when its second and third operands have class or enumeration type, the rules for overloaded operators decide which conversions they undergo ([over.match.oper]/1). When a class declares an `operator+` for itself and also a conversion function to `int`, `a + b` calls the `operator+`: its arguments need no conversion at all (iv.3; [over.match.oper]/6). Then each operator says what it needs from its operands and what it yields. The table in vi.1 gives it for the built-in operators, and [value-category.md](../07-language-mechanics/value-category.md) gives the categories in detail. For an overloaded operator these requirements are replaced by the rules of a function call ([expr]/2): an operand only has to fit the parameter it initializes, and the type and the value category of the result come from the declaration of the function. For example, the left operand of the built-in `=` has to be a modifiable lvalue, while the `operator=` of a class without a `&` qualifier can be called on a temporary.  The syntax of expressions does not depend on the operand types (TCPL §10.3), so built-in and user-defined types are used alike. 
   3. **Conversions of the operands.** Where an operator expects a prvalue and gets a glvalue, the lvalue-to-rvalue, array-to-pointer or function-to-pointer conversion applies ([expr]/8). That is why Primer calls the operands of the arithmetic and relational operators R-values. Many binary operators with arithmetic or enumeration operands also bring both operands to a common type with the usual arithmetic conversions (iv.4). An operand of class type gets to a type that the chosen built-in operator accepts through a user-defined conversion (iv.2), and the operator is then treated as the built-in one ([over.match.oper]/7). Which conversions apply is known before the run; the conversion itself, such as reading the value of an object, is carried out during the evaluation.
   4. **The result.** Its type and value category follow from the rule of the operator and from the conversions of item 3. `a + b` for two `short` has type `int` (iv.4) and is a prvalue, and `++a` is an lvalue.

### iii. Expression evaluation

<!-- 【你的材料】P04-01 4 (order of evaluation, undefined behavior); P04-03 4 (short circuit); P04-10 1 (comma). 【外部补充】[intro.execution]/10, /12, /15; [expr]/10; [expr.log.and]/1; [expr.log.or]/1; [expr.cond]/1; [expr.comma]/1; [expr.call]/8 and N4659 [expr.call]/5; [class.temporary]/3 -->

   These answer questions 5 and 6 of What: items 1 to 3 are about the order, items 4 to 6 about the side effects and the temporaries. When an expression is evaluated, the evaluation consists of value computations and possibly some side effects ([intro.execution]/12). Not every subexpression is evaluated: the built-in `&&`, `||` and `?:` skip an operand whose value is not needed, and an unevaluated operand, such as the operand of `sizeof`, is not evaluated at all ([expr]/7).

   1. **No order by default.** Unless the standard says otherwise, evaluations of operands and of subexpressions are unsequenced, but the value computations of the operands are sequenced before the value computation of the result ([intro.execution]/15).
   2. **The orders guaranteed in C++11.** For the built-in operators, `&&` and `||` evaluate the left operand first and the right one only when the left one does not decide the result ([expr.log.and]/1, [expr.log.or]/1). `?:` evaluates the condition first and then one of the other two ([expr.cond]/1). `,` evaluates the left operand first ([expr.comma]/1). An overloaded `&&`, `||` or `,` is a function call and has none of these guarantees in C++11 (Note ii). C++17 adds orders for `=`, the compound assignments, `<<`, `>>`, `[]`, `.*`, `->*`, the function expression of a call and the allocation in a `new` expression (Note ii).
   3. **Function calls.** Every argument is evaluated before the body runs, and the bodies of two calls in one expression do not interleave ([intro.execution]/15). Between the arguments the versions differ. In C++11 they are unsequenced ([expr.call]/8), so `f(i++, i++)` is undefined. Since C++17 the initializations of the parameters, each with the evaluation of its argument, are indeterminately sequenced ([expr.call]/5): the same call is well-defined, and only the order of the two `i++` is unspecified.
   4. **Conflicts are undefined.** If a side effect on a scalar object is unsequenced relative to another side effect on the same object, or to a value computation that uses its value, the behavior is undefined ([intro.execution]/15). `i = i + 1` is fine, because the value computation of `i + 1` comes before the assignment. `i + i++` is not.
   5. **Discarded values.** An expression evaluated only for its side effects has its value discarded ([expr]/10).
   6. **The end of the full-expression.** Temporaries created in it are destroyed at its end ([class.temporary]/3), unless a reference was bound to them ([class.temporary]/5; [pointer-reference.md](pointer-reference.md)).

### iv. Implicit conversions

   Two mechanisms do the work: the standard conversions (item 1) and the user-defined conversions (item 2). Overload resolution sees them as implicit conversion sequences (item 3). Items 4 to 6 are rules that cut across them: the usual arithmetic conversions, the contexts of implicit conversion and narrowing. The explicit conversions are in v.

#### 1. Standard conversions

<!-- 【你的材料】P04-11 1.a to 1.j; P06-06 2 (the ranks); M20-10 (access control on derived-to-base). 【外部补充】[conv]/1; [conv.lval] to [conv.bool]; [over.ics.scs]/1 to /3 and Table 12; [class.access.base]/4 -->

   Standard conversions are the implicit conversions with built-in meaning ([conv]/1). [over.ics.scs] Table 12 sorts them into four categories, and the table below lists the categories in the order in which a standard conversion sequence applies them. The rank is a second classification, used by overload resolution (iv.3): each conversion has one, and the table gives it. The category named Conversion is the group of the six conversions from the integral to the boolean conversion.

   | Category | Conversion | Example | Rank | Clause |
   |---|---|---|---|---|
   | Lvalue transformation | Lvalue-to-rvalue | `int a = i;` reads the value of `i` | Exact Match | [conv.lval] |
   | Lvalue transformation | Array-to-pointer | `int* p = arr;` ([array.md](array.md)) | Exact Match | [conv.array] |
   | Lvalue transformation | Function-to-pointer | `void (*fp)() = f;` | Exact Match | [conv.func] |
   | Promotion | Integral promotion | `short`, `char`, `bool` to `int` | Promotion | [conv.prom] |
   | Promotion | Floating-point promotion | `float` to `double` | Promotion | [conv.fpprom] |
   | Conversion | Integral conversion | `long` to `short`; `int` to `unsigned`, modulo 2^n | Conversion | [conv.integral] |
   | Conversion | Floating-point conversion | `double` to `float` | Conversion | [conv.double] |
   | Conversion | Floating-integral conversion | `double` to `int` truncates; `int` to `double` | Conversion | [conv.fpint] |
   | Conversion | Pointer conversion | `0` or `nullptr` to a pointer and pointer to `void*` ([pointer-reference.md](pointer-reference.md), How ii.3); derived to base | Conversion | [conv.ptr] |
   | Conversion | Pointer-to-member conversion | pointer to a base member to a pointer to a derived member | Conversion | [conv.mem] |
   | Conversion | Boolean conversion | arithmetic, unscoped enumeration, pointer or pointer to member to `bool`; a zero or null value is `false` | Conversion | [conv.bool] |
   | Qualification adjustment | Qualification | `int*` to `const int*` ([pointer-reference.md](pointer-reference.md)) | Exact Match | [conv.qual] |

   A standard conversion sequence is not a single conversion. It has up to three, at most one from each of three groups and in this order: an lvalue transformation, then a promotion or a conversion, then a qualification conversion ([conv]/1, [over.ics.scs]/2). It can also be empty, the identity conversion. For `Derived* d`, `const Base* b = d;` applies the lvalue-to-rvalue conversion to `d`, a pointer conversion to `Base*` and a qualification conversion to `const Base*`. A rank is not a category. The lvalue transformations and the qualification conversion share the rank Exact Match, and a whole sequence has a rank too: the worst among the ranks of its conversions and of any reference binding ([over.ics.scs]/3). `Derived*` to `const Base*` has the rank Conversion, because the pointer conversion has it. Binding a `const Base&` directly to a `Derived` object is a derived-to-base Conversion, so that sequence has the rank Conversion although none of the conversions in the table is involved ([over.ics.ref]/1).

   The array-to-pointer conversion is not applied where the array is not used as a prvalue: as the operand of `&`, `sizeof` and `typeid`, in `decltype`, and when a reference to the array is initialized ([expr]/8; Primer 4.11). A conversion from a derived class to its base is ill-formed when the base is inaccessible or ambiguous ([conv.ptr]/3). With `public` inheritance anyone can convert, with `protected` the class and the classes derived from it, with `private` only the class itself and its friends ([class.access.base]/4; T05, planned).

#### 2. User-defined conversions

<!-- 【你的材料】none: P04-11 stops at the standard conversions and the casts. 【为连贯补充】the link from the standard conversions to the class notes and to overload resolution. 【外部补充】[class.conv]/1, /4; [class.conv.ctor]/1, /2; [class.conv.fct]/1, /2; [over.ics.user]/1, /2 -->

   A class can specify conversions of its own ([class.conv]/1). In the contexts that permit them, they take part in the implicit conversion sequences (iv.3), and an explicit conversion can use them as well (v). There are two mechanisms:

   | Mechanism | Declared as | Converts | Example |
   |---|---|---|---|
   | Converting constructor | a constructor without `explicit` ([class.conv.ctor]/1) | the type of its parameter to the class | `Box(int)` makes `Box b = 1;` valid |
   | Conversion function | `operator T()` as a member, with no return type ([class.conv.fct]/1) | the class to `T` | `Number::operator int` makes `int i = num;` valid |

   1. **`explicit`.** An `explicit` constructor or conversion function does not take part in an implicit conversion. It is used where the direct-initialization syntax or a cast asks for it ([class.conv.ctor]/2, [class.conv.fct]/2); an `explicit` conversion function is possible since C++11. With `explicit Box(int)`, `Box b = 1;` is an error, while `Box b(1);` and `static_cast<Box>(1)` compile. `explicit operator bool` is the one that still works in a condition (iv.5).
   2. **At most one.** At most one user-defined conversion is applied implicitly to a single value ([class.conv]/4). With `struct X { operator int(); }; struct Y { operator X(); };` and a `Y y`, `int b = y;` is an error, because it would need `Y` to `X` and then `X` to `int`, while `int c = X(y);` is fine: each of the two conversions is an initialization of its own.
   3. **The sequence.** The implicit conversion that contains a user-defined conversion is a user-defined conversion sequence: a standard conversion sequence, the user-defined conversion, then a second standard conversion sequence ([over.ics.user]/1). The first converts the source to the parameter of the constructor, or to the object the conversion function is called on, and the second converts the result to the target type ([over.ics.user]/2). In `double d = num;` the sequence is `Number::operator int`, then the floating-integral conversion `int` to `double`.

   The details of converting constructors, `explicit` and `explicit` conversion functions are in [constructors-and-destructors.md](../02-class-object-oop/02-class-and-oop/constructors-and-destructors.md), section 5.

#### 3. Implicit conversion sequences

<!-- 【你的材料】none. 【为连贯补充】the ranking that overload resolution applies to the two mechanisms. 【外部补充】[over.best.ics]/1 to /3; [over.match.viable]/3; [over.ics.ellipsis]/1; [over.ics.rank]/2, /4 -->

   When overload resolution compares candidates, it forms an implicit conversion sequence for each argument-parameter pair of each candidate function: the conversion that initializes the parameter from the argument ([over.best.ics]/1, /2; [over.match.viable]/3). One argument can therefore have a different sequence for each candidate. A well-formed sequence has one of three forms ([over.best.ics]/3):

   | Form | Made of | Example |
   |---|---|---|
   | Standard conversion sequence | zero to three standard conversions (iv.1) | `int` to `long` |
   | User-defined conversion sequence | a standard conversion sequence, one user-defined conversion, a standard conversion sequence (iv.2) | `int` to `Box` through `Box(int)` |
   | Ellipsis conversion sequence | an argument matched to the `...` of the function ([over.ics.ellipsis]/1) | the arguments of `std::printf` after the format string |

   The forms are ranked in the order of the table: a standard conversion sequence is better than a user-defined one, and a user-defined one is better than an ellipsis one ([over.ics.rank]/2). Standard conversion sequences are then ordered by their ranks: Exact Match is better than Promotion, and Promotion is better than Conversion ([over.ics.rank]/4). So with `void pick(long)` and `void pick(Box)`, `pick(1)` calls `pick(long)`, although `int` to `long` has the rank Conversion. The rules for two sequences of the same form and the same rank are left to the overload resolution note (T03, planned).

#### 4. Usual arithmetic conversions

<!-- 【你的材料】P02-01 2.2.2 (conversion goes from the lower level to the higher, at the same level from signed to unsigned); P04-11 1.d. 【外部补充】[expr]/9; [conv.rank]; [expr.cond]/6 -->

   Binary operators whose operands have arithmetic or enumeration type bring both operands to a common type ([expr]/9; N4659 [expr]/11 has the same words). It is a rule that picks the target type, not a kind of conversion: it applies the promotions and the standard conversions of iv.1, and it starts only when both operands have arithmetic or enumeration type, so a class operand has been through its conversion function first (iv.2). This covers `+ - * / %`, the relational and equality operators and `& ^ |`. The shifts are not included: each operand is promoted on its own. The arithmetic and bitwise operators have the common type as the type of the result, while the relational and equality operators yield `bool`. The conditional operator has its own rules ([expr.cond]): the usual arithmetic conversions apply only when its second and third operands have arithmetic or enumeration type ([expr.cond]/6), and then the common type is the type of the result.

   1. If either operand has scoped enumeration type, nothing is converted, and the other operand must have the same type.
   2. Otherwise, if either operand is `long double`, the other becomes `long double`; else if either is `double`, the other becomes `double`; else if either is `float`, the other becomes `float`. In short, the conversion goes from the lower level to the higher: `int` to `float`.
   3. Otherwise both operands are promoted (integral promotion), and then the first row of the next table that applies decides.

   | After the promotion | What happens |
   |---|---|
   | both have the same type | nothing more |
   | both are signed or both are unsigned | the operand of the lesser integer conversion rank becomes the type of the other |
   | the unsigned operand has a rank greater than or equal to the signed one | the signed operand becomes unsigned: at the same level, `int` goes to `unsigned int` |
   | the signed type can represent all values of the unsigned type | the unsigned operand becomes the signed type |
   | otherwise | both become the unsigned type that corresponds to the signed operand's type |

   Examples:

   | Expression | Common type | Why |
   |---|---|---|
   | `'a' + 'b'` | `int` | both `char` are promoted |
   | `1 + 1.5f` | `float` | item 2 of the list |
   | `1.5f + 2.5` | `double` | item 2 of the list |
   | `1 + 1u` | `unsigned` | the same rank: the unsigned operand wins |
   | `-1 < 1u` | `unsigned` | `-1` becomes `UINT_MAX` ([conv.integral]/2), so the comparison is `false` |
   | `true ? -1 : 0u` | `unsigned` | both operands of `?:` are arithmetic, so the same conversions apply |

#### 5. Narrowing conversions

<!-- 【你的材料】P02-01 2.2.2 (conversions that lose information, by implication); TCPL §10.5 (the idea). 【外部补充】[dcl.init.list]/3, /7; measured with g++ 11.4 and clang 14 -->

   A narrowing conversion is an implicit conversion that may change the value of a number. This is only the intuition: the test is the list in [dcl.init.list]/7, which singles out some of the standard conversions of iv.1 by source and target type and adds no kind of conversion of its own. A narrowing conversion is one of these:

转换类型	窄化判断及例外	例子
Floating-point → Integer	总是窄化，没有常量表达式例外。	int a{3.0}; // Error
Floating-point → lower-rank floating-point	常量表达式且转换结果在目标类型表示范围内，则不算窄化；不要求精度完全不变。	float a{0.1}; // OK；double d=0.1; float b{d}; // Error
Integer → Floating-point	常量表达式，转换结果在目标类型范围内，且转换回原整数类型后保持原值，才不算窄化。	float a{42}; // OK；float b{16777217}; // Error（IEEE 754 binary32）
Integer → Integer	目标类型不能表示源类型的全部值时，属于窄化；常量表达式转换后能表示且往返保持原值，则例外。	constexpr int a=42; short b{a}; // OK；int n=42; short c{n}; //

### v. Explicit conversions

<!-- 【你的材料】P04-11 2 (the cast forms); C-37 (the four named casts); P19-02 1 (forms of dynamic_cast); M20-10. 【外部补充】[expr.static.cast]/1, /7, /11; [expr.dynamic.cast]/1 to /9; [expr.const.cast]/1; [expr.reinterpret.cast]/1 to /8; [expr.cast]/2, /4; [expr.type.conv]/1, /3; [dcl.init]/15; [dcl.type.cv]/4; [basic.lval]/10; TCPL §11.5 -->

   An explicit conversion is requested by the programmer, written as a cast, in functional notation or with one of the four named casts ([expr.cast]/2). These are notations, not a third mechanism next to the standard and user-defined conversions of iv.1 and iv.2: the paragraph after the table says how they are related. `T{e}` looks like the functional notation but is an initialization ([expr.type.conv]/3), not a cast. Stroustrup lists the forms "in my order of preference and safety of use" (TCPL §11.5):

   | Notation | What it does | Checked | Notes |
   |---|---|---|---|
   | `T{e}` | direct-list-initializes a temporary of type `T` ([expr.type.conv]/3): no narrowing, or a constructor | compile time | `int{3.5}` is an error |
   | `static_cast<T>(e)` | a conversion that `T t(e);` could do, so an explicit constructor counts too ([expr.static.cast]/4), and the inverse of most standard conversions ([expr.static.cast]/7), among them `void*` to an object pointer (/13) and base to derived, unless the base is virtual (/11); also integer or floating point to an enumeration (/10). It calls constructors and conversion functions, and never removes `const` | compile time | the default choice; it tells the reader and the compiler that a possible loss of precision is intended. A downcast to the wrong type is undefined ([expr.static.cast]/11) |
   | `dynamic_cast<T>(e)` | walks a class hierarchy: upcast, downcast, cross-cast, or a pointer to `void*` for the most derived object. `T` is a pointer or reference to a class, or `cv void*`; except for an upcast the source must be polymorphic ([expr.dynamic.cast]/1, /5 to /7) | run time | a failed pointer cast gives a null pointer, a failed reference cast throws `std::bad_cast` ([expr.dynamic.cast]/9); it costs a run-time check |
   | `const_cast<T>(e)` | adds or removes `const` and `volatile`, nothing else ([expr.const.cast]/1) | compile time | writing through the result to an object that was defined `const` is undefined ([dcl.type.cv]/4) |
   | `reinterpret_cast<T>(e)` | one of the low-level conversions listed in [expr.reinterpret.cast]/1 and no other, for example a pointer to another pointer type, or a pointer to an integer and back; what the result is, is largely implementation-defined or unspecified (/3 to /7), and the conversion alone does not make an access through an unrelated type valid (see Notes). Function pointer to object pointer is only conditionally supported (/8) | compile time | between object pointers the result is `static_cast` through `void*` if both types are standard-layout and the target alignment is no stricter, or if either type is `void`, and unspecified otherwise; the round trip back to the original type yields the original pointer under the same alignment condition ([expr.reinterpret.cast]/7), and so does the round trip through an integer of sufficient size (/5); never removes `const` ([expr.reinterpret.cast]/2). Accessing an object through a glvalue obtained from the result is undefined unless that glvalue has one of the types [basic.lval]/10 permits, such as the object's own type, `char` or `unsigned char`, or a base class type |
   | `(T)e` | the first of `const_cast`, `static_cast` (even to an inaccessible base), `static_cast` then `const_cast`, `reinterpret_cast`, `reinterpret_cast` then `const_cast` that applies; the first one is used even if the cast is then ill-formed ([expr.cast]/4); `T` can be any type | compile time | the notation does not say which one was chosen |
   | `T(e)` | with one expression it is defined to be the same as `(T)e` ([expr.type.conv]/1); `T` must be a simple type name | compile time | in an expression `unsigned(x)` is fine, while `unsigned int(x)` and `int*(p)` are errors; for a built-in `T` it is as unsafe as the C-style cast |

   The column Checked says when a rule of the language can reject the conversion, not whether its result is safe to use. A `dynamic_cast` upcast needs no run-time check and no polymorphic type, because it is equivalent to the implicit conversion ([expr.dynamic.cast]/5).

   **Casts and implicit conversions.** `static_cast<T>(e)` is well-formed when `T t(e);` is ([expr.static.cast]/4), so it can use the standard conversions and the converting constructors and conversion functions, `explicit` ones included (iv.2), and it adds the inverses of most standard conversions ([expr.static.cast]/7). `dynamic_cast`, `const_cast` and `reinterpret_cast` have rules of their own. The functional and the C-style cast choose among these casts ([expr.cast]/4), so they can do what direct-initialization cannot: for an `int* p`, `long(p)` reinterprets the pointer, while `long l(p);` is an error. Direct-initialization is an initialization, written `T t(e);`, `T t{e};`, `new T(e)` or as a member initializer ([dcl.init]/15); a cast is an expression that yields a value. `T{e}` is direct-list-initialization, as strict as `T t{e};`: `long{p}` fails like `long l(p);`, and `int{3.5}` is a narrowing error (iv.6).

   Prefer `T{e}` where it is enough, then a named cast. The implicit pointer conversions are in [pointer-reference.md](pointer-reference.md), How ii.3.

### i. Issues

<!-- 【你的材料】P04-01 4 (the note on undefined behavior); P04-05 6; P04-11 1.d, 2. 【外部补充】TCPL §10.3.2 to §10.3.4, §11.5.3; [conv.fpint]/1. 【为连贯补充】issue 7, the other face of the second expression in What -->

1. **Precedence does not read like English.** `i & mask == 0` is `i & (mask == 0)`, and `0 <= x <= 99` is `(0 <= x) <= 99`, which is always true: the first comparison gives `0` or `1`, and both are at most 99 (TCPL §10.3.3).

   ```cpp
   bool bad_mask(int i, int mask)  { return i & mask == 0; }     // i & (mask == 0)
   bool good_mask(int i, int mask) { return (i & mask) == 0; }
   bool bad_range(int x)           { return 0 <= x <= 99; }      // (0 <= x) <= 99, always true
   bool good_range(int x)          { return 0 <= x && x <= 99; }
   ```

2. **One object, two accesses, no order.** `*beg = toupper(*beg++);` (Primer 4.5) and `v[i] = i++;` (TCPL §10.3.2) read and modify one object in unsequenced evaluations: undefined in C++11, well-defined since C++17 (Note ii), but still hard to read.
3. **Signed meets unsigned.** In `-1 < 1u` the `-1` becomes `UINT_MAX` and the comparison is `false` (How iv.4). The same happens in `n < v.size()` when `n` is negative. g++ with `-Wall` and clang with `-Wextra` warn (`-Wsign-compare`).
4. **A value-destroying conversion is implicit.** `int i = 2.7;` gives 2, `char c = 300;` gives an implementation-defined value when `char` is signed, and converting a floating-point value that does not fit to an integer type is undefined ([conv.fpint]/1). Braces turn these into errors (How iv.6).
5. **A temporary dies at the end of the full-expression.** The pointer returned by `c_str()` of a temporary string dangles after the statement (TCPL §10.3.4):

   ```cpp
   #include <string>

   const char* dangling(const std::string& a, const std::string& b) {
       const char* cs = (a + b).c_str();   // the temporary a + b is destroyed at the end of this statement
       return cs;                          // dangling
   }
   ```

6. **A C-style cast hides which conversion it is.** It can drop `const`, reinterpret bits, or convert to a `private` base, and the notation does not tell (TCPL §11.5.3):

   ```cpp
   void c_style(const int* cp, long l) {
       int* a = (int*)cp;          // a const_cast in disguise
       double* b = (double*)&l;    // a reinterpret_cast in disguise
       (void)a;
       (void)b;
   }
   ```

7. **An implicit conversion function lets a class use the operators of the target type.** With `operator int() const`, `num + 1` compiles, and so do `num * 2`, `num << 1` and `num == 3`: the class behaves like an `int` in each of them, whether that was meant or not (How iv.2).

### ii. Connection

- **Make the grouping visible.** Add parentheses when in doubt, and split a complicated expression into statements with an extra variable (TCPL §10.3.3).
- **Keep the accesses to one object sequenced.** Reading and modifying the same scalar object in one expression is fine when the standard orders the accesses: `i = i + 1`, `i += 1`, `i++`, the operands of `&&`, `||`, `?:` and `,`, and since C++17 those of the operators in Note ii. It is undefined when a modification is unsequenced relative to another access, as in `i + i++`. When in doubt, give the modification a statement of its own.
- **Convert on purpose.** Use `{}` for initialization, so that a narrowing is an error. Use `static_cast` where a conversion is meant, and keep `reinterpret_cast` and `const_cast` for the few places that need them. They are easy to search for. Declare a constructor or a conversion function `explicit` unless the implicit conversion is wanted; an `explicit operator bool` still works in conditions (How iv.5).
- **Let the compiler help.** g++ with `-Wall` warns about `-Wparentheses`, `-Wsign-compare` and `-Wsequence-point`. clang warns about `-Wparentheses` and `-Wunsequenced` with `-Wall`, and about `-Wsign-compare` with `-Wextra`.

**See also:**

- [pointer-reference.md](pointer-reference.md): the implicit pointer conversions (How ii.3), the definitions of expression, type and value category (What i), and a reference that extends the life of a temporary (Example i).
- [value-category.md](../07-language-mechanics/value-category.md): the category of every operator's result, in detail.
- [array.md](array.md): the array-to-pointer conversion.
- [02-initialization-forms.md](../02-class-object-oop/01-object-foundation/01-initialization/02-initialization-forms.md): list-initialization, where narrowing is rejected.
- [scope-linkage-lifetime.md](../07-language-mechanics/scope-linkage-lifetime.md): when the lifetime of an object or a reference begins and ends (How viii).
- Functions (planned, N2) and overload resolution (planned, T03): conversions of arguments, the ranks of How iv.1 and the order of the conversion sequences of How iv.3.
- [constructors-and-destructors.md](../02-class-object-oop/02-class-and-oop/constructors-and-destructors.md): converting constructors, `explicit` and `explicit` conversion functions in detail (section 5); How iv.2 only outlines them.
- Class basics (planned, N3): overloaded operators.
- Inheritance (planned, T05): derived-to-base conversions and `dynamic_cast` in use.
- Object layout and alignment (planned, N6): object representation and type punning.
- Bit manipulation (planned, N8): the bitwise and shift operators.


## Note

### i. What Stroustrup says about the design

<!-- 【外部补充】TCPL 4th ed. §10.3, §10.3.1, §10.3.2, §10.5, §10.5.1, §10.5.2, §11.5.2, §11.5.4. The quotes were checked against a scanned copy of the book; line-break hyphens are removed. They are his views, not rules of the standard. -->

   The 4th edition of *The C++ Programming Language* describes C++11. The sentences below explain why the rules in this note look the way they do.

| TCPL says | It explains |
|---|---|
| "The syntax of expressions is independent of operand types." (§10.3) | An overloaded operator keeps its precedence, grouping and number of operands ([over.oper]/6), so a user-defined type can be used like a built-in one. |
| "Where logically feasible, the result of an operator that takes an lvalue operand is an lvalue denoting that lvalue operand." It is "particularly useful when writing code that needs to work uniformly and efficiently with both built-in and user-defined types". (§10.3.1) | Why `++a` and `a = b` are lvalues while `a++` is not, and why `c ? a : b` is an lvalue when `a` and `b` are lvalues of one type (vi.1). |
| "Better code can be generated in the absence of restrictions on expression evaluation order. However, the absence of restrictions on evaluation order can lead to undefined results." (§10.3.2) | Why How iii leaves the order open, and why C++17 fixed it only where the freedom bought little (Note ii). The book says the order is "undefined"; the standard says unsequenced, and the behavior is undefined only when two unsequenced evaluations conflict ([intro.execution]/15). |
| "This reflects the original purpose of these promotions in C: to bring operands to the "natural" size for arithmetic operations." (§10.5.1) | Why a `char + char` is an `int` (iv.1). |
| "Wherever possible, values are converted so as not to lose information. Unfortunately, some value-destroying ("narrowing") conversions are also performed implicitly." "In my opinion, too many conversions are allowed." "The {}-initializer syntax prevents narrowing." (§10.5, §10.5.2) | The implicit conversions come from C. Braces are the later remedy (iv.6). |
| "The fundamental idea behind the named casts is to make type conversion more visible and to allow the programmer to express the intent of a cast." (§11.5.2) "Prefer T{v} conversions for well-behaved construction and the named casts (e.g., static_cast) for other conversions." (§11.5.4) | The four named casts, which are easy to search for, and the order of the table in v. |


- cppreference: [Operator precedence](https://en.cppreference.com/w/cpp/language/operator_precedence), [Order of evaluation](https://en.cppreference.com/w/cpp/language/eval_order), [Implicit conversions](https://en.cppreference.com/w/cpp/language/implicit_conversion), [Explicit type conversion](https://en.cppreference.com/w/cpp/language/explicit_cast), [noexcept specifier](https://en.cppreference.com/w/cpp/language/noexcept_spec)
- Bjarne Stroustrup, *The C++ Programming Language*, 4th edition (Addison-Wesley, 2013): §10.1, §10.3, §10.5 and §11.5
- GCC manual: [-fstrong-eval-order](https://gcc.gnu.org/onlinedocs/gcc/C_002b_002b-Dialect-Options.html) and [-fstrict-aliasing](https://gcc.gnu.org/onlinedocs/gcc/Optimize-Options.html)
- C++ standard (N3337, the C++11 draft), by claim:
  - [expr](https://timsong-cpp.github.io/cppwp/n3337/expr): /1 the definition, /2 overloaded operators, /8 conversions of operands to prvalues, /9 the usual arithmetic conversions, /10 discarded values
  - [expr.ass](https://timsong-cpp.github.io/cppwp/n3337/expr.ass): /7 `E1 op= E2` is equivalent to `E1 = E1 op E2`, except that `E1` is evaluated once. [over.oper](https://timsong-cpp.github.io/cppwp/n3337/over.oper): /6 precedence, grouping and number of operands cannot be changed, /7 the identities among predefined operators need not hold for operator functions
  - [intro.execution](https://timsong-cpp.github.io/cppwp/n3337/intro.execution): /12 side effects, /13 sequenced before, /15 unsequenced evaluations and undefined behavior
  - [expr.log.and](https://timsong-cpp.github.io/cppwp/n3337/expr.log.and), [expr.log.or](https://timsong-cpp.github.io/cppwp/n3337/expr.log.or), [expr.cond](https://timsong-cpp.github.io/cppwp/n3337/expr.cond), [expr.comma](https://timsong-cpp.github.io/cppwp/n3337/expr.comma), [expr.call](https://timsong-cpp.github.io/cppwp/n3337/expr.call): the guaranteed orders
  - [conv](https://timsong-cpp.github.io/cppwp/n3337/conv), [conv.prom](https://timsong-cpp.github.io/cppwp/n3337/conv.prom), [conv.integral](https://timsong-cpp.github.io/cppwp/n3337/conv.integral), [conv.fpint](https://timsong-cpp.github.io/cppwp/n3337/conv.fpint), [conv.bool](https://timsong-cpp.github.io/cppwp/n3337/conv.bool): the standard conversions
  - [over.best.ics](https://timsong-cpp.github.io/cppwp/n3337/over.best.ics), [over.ics.scs](https://timsong-cpp.github.io/cppwp/n3337/over.ics.scs), [over.ics.user](https://timsong-cpp.github.io/cppwp/n3337/over.ics.user), [over.ics.ellipsis](https://timsong-cpp.github.io/cppwp/n3337/over.ics.ellipsis), [over.ics.rank](https://timsong-cpp.github.io/cppwp/n3337/over.ics.rank): the implicit conversion sequences, their ranks and their order
  - [class.conv](https://timsong-cpp.github.io/cppwp/n3337/class.conv), [class.conv.ctor](https://timsong-cpp.github.io/cppwp/n3337/class.conv.ctor), [class.conv.fct](https://timsong-cpp.github.io/cppwp/n3337/class.conv.fct), [over.match.oper](https://timsong-cpp.github.io/cppwp/n3337/over.match.oper): user-defined conversions and `explicit`, and operators with class operands
  - [dcl.init](https://timsong-cpp.github.io/cppwp/n3337/dcl.init): /15 direct-initialization. [iostate.flags](https://timsong-cpp.github.io/cppwp/n3337/iostate.flags): the `explicit operator bool` of `basic_ios`
  - [dcl.init.list](https://timsong-cpp.github.io/cppwp/n3337/dcl.init.list): /3 a required narrowing conversion makes the program ill-formed, /7 the narrowing conversions
  - [expr.static.cast](https://timsong-cpp.github.io/cppwp/n3337/expr.static.cast), [expr.dynamic.cast](https://timsong-cpp.github.io/cppwp/n3337/expr.dynamic.cast), [expr.const.cast](https://timsong-cpp.github.io/cppwp/n3337/expr.const.cast), [expr.reinterpret.cast](https://timsong-cpp.github.io/cppwp/n3337/expr.reinterpret.cast), [expr.cast](https://timsong-cpp.github.io/cppwp/n3337/expr.cast), [expr.type.conv](https://timsong-cpp.github.io/cppwp/n3337/expr.type.conv): the casts
  - [basic.fundamental](https://timsong-cpp.github.io/cppwp/n3337/basic.fundamental), [lex.icon](https://timsong-cpp.github.io/cppwp/n3337/lex.icon), [basic.lval](https://timsong-cpp.github.io/cppwp/n3337/basic.lval), [class.union](https://timsong-cpp.github.io/cppwp/n3337/class.union): the types, the literals, the aliasing rule
- C++ standard (N4659, the C++17 draft), for the changes in Note ii: [intro.execution](https://timsong-cpp.github.io/cppwp/n4659/intro.execution), [expr.ass](https://timsong-cpp.github.io/cppwp/n4659/expr.ass), [expr.shift](https://timsong-cpp.github.io/cppwp/n4659/expr.shift), [expr.sub](https://timsong-cpp.github.io/cppwp/n4659/expr.sub), [expr.mptr.oper](https://timsong-cpp.github.io/cppwp/n4659/expr.mptr.oper), [expr.call](https://timsong-cpp.github.io/cppwp/n4659/expr.call), [expr.new](https://timsong-cpp.github.io/cppwp/n4659/expr.new), [over.match.oper](https://timsong-cpp.github.io/cppwp/n4659/over.match.oper), [conv.rval](https://timsong-cpp.github.io/cppwp/n4659/conv.rval), [conv.fctptr](https://timsong-cpp.github.io/cppwp/n4659/conv.fctptr)
- Papers: [P0145R3](https://wg21.link/p0145r3), refining expression evaluation order; [P0002R1](https://wg21.link/p0002r1), removing `operator++` for `bool`; [P0012R1](https://wg21.link/p0012r1), `noexcept` in the type system; [P0135R1](https://wg21.link/p0135r1), temporary materialization