# Expressions and Type Conversions

## Why

Everything a program computes is computed by evaluating expressions: an assignment is an expression, a function call is an expression, and so is the construction of an object (TCPL §10.1). Note i quotes Stroustrup on the design behind these rules: expression syntax, lvalue results, evaluation order, promotions and conversions inherited from C, and named casts.

## What

1. An **expression** is a sequence of operators and operands that specifies a computation ([expr]/1). Evaluating it can yield a result and can cause side effects. An operator is unary, binary or ternary (`?:`), except the function call operator, which takes any number of operands.

2. To predict the result of an expression, several questions need an answer,

   decided by the rules of the language before the program runs:

      - which operands each operator takes (decided by precedence and associativity),
      - which operator is meant, a built-in one or an overloaded one, and what it requires of its operands,
      - which conversions are applied on the way,
      - what type and value category the result has,

   happen when the program runs:

      - in what order the operands are evaluated and the side effects happen.

   The first four questions are aspects of a single analysis, not sequential steps: when overload resolution runs, it compares the implicit conversion sequences of the operands, so which operator is meant and which conversions are applied depend on each other (How i.2, iii.3).

3. overloaded operator related rules,

   1. keeps the syntax of the built-in one: its precedence, grouping and number of operands (How i.1).
   2. The requirements on the operand types and the value category are replaced by the rules of a function call (How i.2).
   3. In C++11 so is the order of evaluation. Since C++17 an overloaded operator written in operator notation keeps the order of the built-in operator (How ii.1).
   4. The operands are converted as the arguments of a function call (How i.3).

4. The following two expressions illustrate this analysis. The first needs standard conversions only. In the second a class takes part in a built-in operator by way of a conversion function:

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
   | 1. Expression structure | `+` with the operands `a` and `b` | `+` with the operands `num` and `1` |
   | 2. Operator selection | built in: no operand has a class type | `num` has a class type, so overload resolution runs ([over.match.oper]/2); no `operator+` is declared, and the built-in `operator+(int, int)` is chosen |
   | 3. Conversions | `a`: lvalue-to-rvalue, then a floating-integral conversion to `double`, which the usual arithmetic conversions ask for; `b`: lvalue-to-rvalue | `num`: a user-defined conversion by `Number::operator int`; `1`: none |
   | 4. Result type and value category | a prvalue of type `double` | a prvalue of type `int` |
   | 5. Evaluation, side effects, and lifetime | `a` and `b` are read in either order, then the sum is computed | the call of `operator int` and the literal `1` come in either order, then the sum; the side effects are those of `operator int`; no temporary of class type |

## How

### i. Expression structure and semantics

<!-- 【你的材料】P04-01 4 (grouping); P04-02 to P04-10 (operands and result of each group); P04-11 1.a, 1.d (conversions of operands). 【外部补充】[expr]/2, /8, /9; cppreference "Operator precedence" -->

   These rules are applied before the program runs. They determine what an expression means, but not the order in which its parts are evaluated. The four items answer questions 1 to 4 of What.

   1. **Grouping.** Precedence says which operator takes its operands first. For operators of equal precedence the associativity decides: `a = b = c` is `a = (b = c)` and `a - b - c` is `(a - b) - c`. Parentheses override both.
   2. **Operator selection and operand requirements.** First, determine which operator is meant. If no operand has a class or enumeration type, it is the built-in one. If an operand has such a type and the operator can be overloaded, overload resolution (iii.3) chooses among the operator functions the program declares and the built-in candidates, and a user-defined conversion may be needed to bring a class operand to a type that a built-in candidate accepts ([over.match.oper]/1, /2). The operators `.`, `.*`, `::` and `?:` cannot be overloaded and are always built in.
   3. **Operand conversions.** Many binary operators with arithmetic or enumeration operands also convert both operands to a common type using the usual arithmetic conversions (iii.4). A class-type operand is converted to a type accepted by the chosen built-in operator through a user-defined conversion (iii.2), and the operator is then treated as the built-in one ([over.match.oper]/7).
   4. **The result.** Its type and value category follow from the rule of the operator. `a + b` for two `short` has type `int` (iii.4) and is a prvalue, and `++a` is an lvalue.

### ii. Expression evaluation

   When an expression is evaluated, the evaluation consists of value computations and possibly some side effects ([intro.execution]/12).

   1. **Order of evaluation.** Unless the standard says otherwise, evaluations of operands and of subexpressions are unsequenced. For the built-in operators, `&&` and `||` evaluate the left operand first and the right one only when the left one does not decide the result ([expr.log.and]/1, [expr.log.or]/1). `?:` evaluates the condition first and then one of the other two ([expr.cond]/1). `,` evaluates the left operand first ([expr.comma]/1). In C++11, an overloaded operator follows the evaluation-order rules of a function call ([expr]/2): an overloaded `&&`, `||` or `,` has none of these guarantees, and in `f() << g()` either call may come first. C++17 adds orders for `=`, the compound assignments, `<<`, `>>`, `[]`, `.*`, `->*`, the function expression of a call and the allocation in a `new` expression. Since C++17 an overloaded operator written in operator notation keeps the order of the built-in operator, so `f()` comes first, while an explicit call such as `operator<<(f(), g())` still follows the rules of a function call.
   2. **Unsequenced conflicts and undefined behavior.** If a side effect on a scalar object is unsequenced relative to another side effect on the same object, or to a value computation that uses its value, the behavior is undefined ([intro.execution]/15). `i = i + 1` is fine, because the value computation of `i + 1` comes before the assignment. `i + i++` is not.
   3. **Discarded values and unevaluated operands.** An expression evaluated only for its side effects has its value discarded ([expr]/10), for example the old value that `i++;` yields, or the value of `f()` in `(f(), g())` ([expr.comma]/1); and an unevaluated operand, such as the operand of `sizeof`, is not evaluated at all ([expr]/7).

### iii. Implicit conversions

   Implicit conversions use two mechanisms: standard conversions and user-defined conversions. Overload resolution represents them as implicit conversion sequences.

#### 1. Standard conversions

<!-- 【你的材料】P04-11 1.a to 1.j; P06-06 2 (the ranks); M20-10 (access control on derived-to-base). 【外部补充】[conv]/1; [conv.lval] to [conv.bool]; [over.ics.scs]/1 to /3 and Table 12; [class.access.base]/4 -->

   Standard conversions are implicit conversions with built-in meaning ([conv]/1). [over.ics.scs] Table 12 sorts them into four categories, and the table below lists the categories in the order in which a standard conversion sequence applies them. The rank is a second classification, used by overload resolution (iii.3).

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

   A standard conversion sequence is not a single conversion. It has up to three, at most one from each of three groups and in this order: an lvalue transformation, then a promotion or a conversion, then a qualification conversion ([conv]/1, [over.ics.scs]/2). It can also be empty, the identity conversion. For `Derived* d`, `const Base* b = d;` applies the lvalue-to-rvalue conversion to `d`, a pointer conversion to `Base*` and a qualification conversion to `const Base*`. A rank is not a category, and ranks are used by overload resolution (iii.3). The lvalue transformations and the qualification conversion share the rank Exact Match, and a whole sequence has a rank that is the rank of its highest-ranked conversion ([over.ics.scs]/3).

   The array-to-pointer conversion is not applied where the array is not used as a prvalue: as the operand of `&`, `sizeof` and `typeid`, in `decltype`, and when a reference to the array is initialized. A conversion from a derived class to its base is ill-formed when the base is inaccessible or ambiguous ([conv.ptr]/3). With `public` inheritance anyone can convert, with `protected` the class and the classes derived from it, with `private` only the class itself and its friends ([class.access.base]/4; T05, planned).

#### 2. User-defined conversions

   A class can define its own conversions ([class.conv]/1). Where permitted, these conversions participate in implicit conversion sequences (iii.3). They can also be used in explicit conversions (iv). There are two mechanisms:

   | Mechanism | Declared as | Converts | Example |
   |---|---|---|---|
   | Converting constructor | a constructor without `explicit` ([class.conv.ctor]/1) | the type of its parameter to the class | `Box(int)` makes `Box b = 1;` valid |
   | Conversion function | `operator T()` as a member, with no return type ([class.conv.fct]/1) | the class to `T` | `Number::operator int` makes `int i = num;` valid |

   1. **`explicit`.** An `explicit` constructor or conversion function does not take part in an implicit conversion. It is used where the direct-initialization syntax or a cast asks for it ([class.conv.ctor]/2, [class.conv.fct]/2); an `explicit` conversion function is possible since C++11. `explicit operator bool` is the one that still works in a condition.
   2. **At most one.** At most one user-defined conversion is applied implicitly to a single value ([class.conv]/4).
   3. **The sequence.** The implicit conversion that contains a user-defined conversion is a user-defined conversion sequence: a standard conversion sequence, the user-defined conversion, then a second standard conversion sequence ([over.ics.user]/1). The first converts the source to the parameter of the constructor, or to the object the conversion function is called on, and the second converts the result to the target type ([over.ics.user]/2).

   The details of converting constructors, `explicit` and `explicit` conversion functions are in [constructors-and-destructors.md](../02-class-object-oop/02-class-and-oop/constructors-and-destructors.md), section 5.

#### 3. Implicit conversion sequences

<!-- 【你的材料】none. 【为连贯补充】the ranking that overload resolution applies to the two mechanisms. 【外部补充】[over.best.ics]/1 to /3; [over.match.viable]/3; [over.ics.ellipsis]/1; [over.ics.rank]/2, /4 -->

   When overload resolution compares candidates, it forms an implicit conversion sequence for each argument-parameter pair of each candidate function. Each sequence describes how the argument is converted to initialize the corresponding parameter ([over.best.ics]/1, /2; [over.match.viable]/3). One argument can therefore have a different sequence for each candidate. A well-formed sequence has one of three forms ([over.best.ics]/3):

   | Form | Made of | Example |
   |---|---|---|
   | Standard conversion sequence | zero to three standard conversions (iii.1) | `int` to `long` |
   | User-defined conversion sequence | a standard conversion sequence, one user-defined conversion, a standard conversion sequence (iii.2) | `int` to `Box` through `Box(int)` |
   | Ellipsis conversion sequence | an argument matched to the `...` of the function ([over.ics.ellipsis]/1) | the arguments of `std::printf` after the format string |

   The forms are ranked in the order of the table: a standard conversion sequence is better than a user-defined one, and a user-defined one is better than an ellipsis one ([over.ics.rank]/2). Standard conversion sequences are then ordered by their ranks: Exact Match is better than Promotion, and Promotion is better than Conversion ([over.ics.rank]/4). So with `void pick(long)` and `void pick(Box)`, `pick(1)` calls `pick(long)`, although `int` to `long` has the rank Conversion. The rules for two sequences of the same form and the same rank are left to the overload resolution note (T03, planned).

#### 4. Usual arithmetic conversions

<!-- 【你的材料】P02-01 2.2.2 (conversion goes from the lower level to the higher, at the same level from signed to unsigned); P04-11 1.d. 【外部补充】[expr]/9; [conv.rank]; [expr.cond]/6 -->

   **[expr]/9** (N3337; N4659 [expr]/11 has the same words):

   > Many binary operators that expect operands of arithmetic or enumeration type cause conversions and yield result types in a similar way. The purpose is to yield a common type, which is also the type of the result. This pattern is called the usual arithmetic conversions, which are defined as follows:
   >
   > - (9.1) If either operand is of scoped enumeration type ([dcl.enum]), no conversions are performed; if the other operand does not have the same type, the expression is ill-formed.
   > - (9.2) If either operand is of type long double, the other shall be converted to long double.
   > - (9.3) Otherwise, if either operand is double, the other shall be converted to double.
   > - (9.4) Otherwise, if either operand is float, the other shall be converted to float.
   > - (9.5) Otherwise, the integral promotions ([conv.prom]) shall be performed on both operands. Then the following rules shall be applied to the promoted operands:
   >   - (9.5.1) If both operands have the same type, no further conversion is needed.
   >   - (9.5.2) Otherwise, if both operands have signed integer types or both have unsigned integer types, the operand with the type of lesser integer conversion rank shall be converted to the type of the operand with greater rank.
   >   - (9.5.3) Otherwise, if the operand that has unsigned integer type has rank greater than or equal to the rank of the type of the other operand, the operand with signed integer type shall be converted to the type of the operand with unsigned integer type.
   >   - (9.5.4) Otherwise, if the type of the operand with signed integer type can represent all of the values of the type of the operand with unsigned integer type, the operand with unsigned integer type shall be converted to the type of the operand with signed integer type.
   >   - (9.5.5) Otherwise, both operands shall be converted to the unsigned integer type corresponding to the type of the operand with signed integer type.

   The common type is the type of the result of `+ - * / %` and `& ^ |`; the relational and equality operators use it for the comparison and yield `bool`. The shifts do not use this rule: each operand is promoted on its own ([expr.shift]/1). The conditional operator uses it only when its second and third operands both have arithmetic or enumeration type ([expr.cond]/6).

   Examples:

   | Expression | Common type | Why |
   |---|---|---|
   | `'a' + 'b'` | `int` | both `char` are promoted (9.5) |
   | `1 + 1.5f` | `float` | the `int` becomes `float` (9.4) |
   | `1.5f + 2.5` | `double` | the `float` becomes `double` (9.3) |
   | `1 + 1u` | `unsigned` | the same rank: the unsigned operand wins (9.5.3) |
   | `-1 < 1u` | `unsigned` | `-1` becomes `UINT_MAX` ([conv.integral]/2), so the comparison is `false` (9.5.3) |
   | `true ? -1 : 0u` | `unsigned` | both operands of `?:` are arithmetic, so the same conversions apply ([expr.cond]/6) |

#### 5. Narrowing conversions

<!-- 【你的材料】P02-01 2.2.2 (conversions that lose information, by implication); TCPL §10.5 (the idea). 【外部补充】[dcl.init.list]/3, /7; measured with g++ 11.4 and clang 14 -->

   A narrowing conversion is, intuitively, an implicit conversion that may change a numeric value. The formal test is the list in [dcl.init.list]/7. It identifies certain standard conversions from iii.1 by their source and target types; it does not introduce a new kind of conversion. A narrowing conversion is one of these:

   | Conversion | Narrowing, and the exception | Example |
   |---|---|---|
   | Floating-point → integer | always; no exception for a constant expression | `int a{3.0};` error |
   | Floating-point → floating-point of lower rank: `long double` to `double` or `float`, `double` to `float` | not narrowing if the source is a constant expression and the value after the conversion is in the range of the target type, even if it cannot be represented exactly | `float a{0.1};` OK; `double d = 0.1; float b{d};` error |
   | Integer or unscoped enumeration → floating-point | not narrowing if the source is a constant expression, the value after the conversion fits the target type, and converting it back gives the original value | `float a{42};` OK; `float b{16777217};` error (an IEEE 754 binary32 `float` cannot represent 16777217) |
   | Integer or unscoped enumeration → an integer type that cannot represent all the values of the source | not narrowing if the source is a constant expression, the value after the conversion fits the target type, and converting it back gives the original value | `constexpr int a = 42; short b{a};` OK; `int n = 42; short c{n};` error |

### iv. Explicit conversions

<!-- 【你的材料】P04-11 2 (the cast forms); C-37 (the four named casts); P19-02 1 (forms of dynamic_cast); M20-10. 【外部补充】[expr.static.cast]/1, /7, /11; [expr.dynamic.cast]/1 to /9; [expr.const.cast]/1; [expr.reinterpret.cast]/1 to /8; [expr.cast]/2, /4; [expr.type.conv]/1, /3; [dcl.init]/15; [dcl.type.cv]/4; [basic.lval]/10; TCPL §11.5 -->

   An explicit conversion is requested by the programmer using the cast notation, functional notation, or one of the four named casts ([expr.cast]/2). These are notations, not a third conversion mechanism alongside standard and user-defined conversions. The table below summarizes each notation, what it does, when it can be rejected, and relevant notes:

   | Notation | What it does | Check time | Notes |
   |---|---|---|---|
   | `T{e}` | direct-list-initializes a temporary of type `T` ([expr.type.conv]/3): no narrowing, or a constructor | compile time | `int{3.5}` is an error |
   | `static_cast<T>(e)` | a conversion that `T t(e);` could do, so an explicit constructor counts too ([expr.static.cast]/4), and the inverse of most standard conversions ([expr.static.cast]/7), among them `void*` to an object pointer (/13) and base to derived, unless the base is virtual (/11); also integer or floating point to an enumeration (/10). It calls constructors and conversion functions, and never removes `const` | compile time | the default choice; it tells the reader and the compiler that a possible loss of precision is intended. A downcast to the wrong type is undefined ([expr.static.cast]/11) |
   | `dynamic_cast<T>(e)` | walks a class hierarchy: upcast, downcast, cross-cast, or a pointer to `void*` for the most derived object. `T` is a pointer or reference to a class, or `cv void*`; except for an upcast the source must be polymorphic ([expr.dynamic.cast]/1, /5 to /7) | run time | a failed pointer cast gives a null pointer, a failed reference cast throws `std::bad_cast` ([expr.dynamic.cast]/9); it costs a run-time check |
   | `const_cast<T>(e)` | adds or removes `const` and `volatile`, nothing else ([expr.const.cast]/1) | compile time | writing through the result to an object that was defined `const` is undefined ([dcl.type.cv]/4) |
   | `reinterpret_cast<T>(e)` | one of the low-level conversions listed in [expr.reinterpret.cast]/1 and no other, for example a pointer to another pointer type, or a pointer to an integer and back; what the result is, is largely implementation-defined or unspecified (/3 to /7) | compile time | generally performs a low-level reinterpretation of the bit pattern of its operands |
   | `(T)e` | the first of `const_cast`, `static_cast` (even to an inaccessible base), `static_cast` then `const_cast`, `reinterpret_cast`, `reinterpret_cast` then `const_cast` that applies; the first one is used even if the cast is then ill-formed ([expr.cast]/4); `T` can be any type | compile time | the notation does not say which one was chosen |
   | `T(e)` | with one expression it is defined to be the same as `(T)e` ([expr.type.conv]/1); `T` must be a simple type name | compile time | in an expression `unsigned(x)` is fine, while `unsigned int(x)` and `int*(p)` are errors; for a built-in `T` it is as unsafe as the C-style cast |

   **Casts and implicit conversions.** `static_cast<T>(e)` is well-formed if the declaration `T t(e);` is well-formed ([expr.static.cast]/4), so it can use the standard conversions and the converting constructors and conversion functions, `explicit` ones included (iii.2), and it adds the inverses of most standard conversions ([expr.static.cast]/7). `dynamic_cast`, `const_cast` and `reinterpret_cast` have rules of their own. The functional and the C-style cast choose among these casts ([expr.cast]/4), so they can do what direct-initialization cannot: for an `int* p`, `long(p)` reinterprets the pointer, while `long l(p);` is an error.

   Use `T{e}` when it suffices; otherwise, prefer a named cast. The implicit pointer conversions are in [pointer-reference.md](pointer-reference.md), How ii.3.

## Relation

### i. Issues

<!-- 【你的材料】P04-01 4 (the note on undefined behavior); P04-05 6; P04-11 1.d, 2. 【外部补充】TCPL §10.3.2 to §10.3.4, §11.5.3; [conv.fpint]/1. 【为连贯补充】issue 7, the other face of the second expression in What -->

1. **Precedence does not read like English.** `i & mask == 0` is `i & (mask == 0)`, and `0 <= x <= 99` is `(0 <= x) <= 99`, which is always true: the first comparison gives `0` or `1`, and both are at most 99 (TCPL §10.3.3).

   ```cpp
   bool bad_mask(int i, int mask)  { return i & mask == 0; }     // i & (mask == 0)
   bool good_mask(int i, int mask) { return (i & mask) == 0; }
   bool bad_range(int x)           { return 0 <= x <= 99; }      // (0 <= x) <= 99, always true
   bool good_range(int x)          { return 0 <= x && x <= 99; }
   ```

2. **One object, two accesses, no order.** `*beg = toupper(*beg++);` (Primer 4.5) and `v[i] = i++;` (TCPL §10.3.2) read and modify one object in unsequenced evaluations: undefined in C++11, well-defined since C++17, but still hard to read.
3. **Signed meets unsigned.** In `-1 < 1u` the `-1` becomes `UINT_MAX` and the comparison is `false` (How iii.4). The same happens in `n < v.size()` when `n` is negative. g++ with `-Wall` and clang with `-Wextra` warn (`-Wsign-compare`).
4. **A value-destroying conversion is implicit.** `int i = 2.7;` gives 2, `char c = 300;` gives an implementation-defined value when `char` is signed, and converting a floating-point value that does not fit to an integer type is undefined ([conv.fpint]/1). Braces turn these into errors (How iii.5).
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

7. **An implicit conversion function lets a class use the operators of the target type.** With `operator int() const`, `num + 1` compiles, and so do `num * 2`, `num << 1` and `num == 3`: the class behaves like an `int` in each of them, whether that was meant or not (How iii.2).

### ii. Connection

- [pointer-reference.md](pointer-reference.md): the implicit pointer conversions (How ii.3), the definitions of expression, type and value category (What i), and a reference that extends the life of a temporary (Example i), for issue 5 above.
- [value-category.md](../07-language-mechanics/value-category.md): the category of every operator's result, in detail.
- [array.md](array.md): the array-to-pointer conversion.
- [02-initialization-forms.md](../02-class-object-oop/01-object-foundation/01-initialization/02-initialization-forms.md): list-initialization, where narrowing is rejected.
- [scope-linkage-lifetime.md](../07-language-mechanics/scope-linkage-lifetime.md): when the lifetime of an object or a reference begins and ends (How viii), for issue 5 above.
- Functions (planned, N2) and overload resolution (planned, T03): conversions of arguments, the ranks of How iii.1 and the order of the conversion sequences of How iii.3.
- [constructors-and-destructors.md](../02-class-object-oop/02-class-and-oop/constructors-and-destructors.md): converting constructors, `explicit` and `explicit` conversion functions in detail (section 5); How iii.2 only outlines them.
- Class basics (planned, N3): overloaded operators.
- Inheritance (planned, T05): derived-to-base conversions and `dynamic_cast` in use.
- Object layout and alignment (planned, N6): object representation and type punning.
- Bit manipulation (planned, N8): the bitwise and shift operators.

## Note

### i. Stroustrup on the design of these rules

<!-- 【外部补充】TCPL 4th ed. §10.3, §10.3.1, §10.3.2, §10.5, §10.5.1, §10.5.2, §11.5.2, §11.5.4. The quotes were checked against a scanned copy of the book; line-break hyphens are removed. They are his views, not rules of the standard. -->

   The 4th edition of *The C++ Programming Language* describes C++11. The sentences below explain why the rules in this note look the way they do.

   | TCPL says | It explains |
   |---|---|
   | "The syntax of expressions is independent of operand types." (§10.3) | An overloaded operator keeps its precedence, grouping and number of operands ([over.oper]/6), so a user-defined type can be used like a built-in one (How i.1). |
   | "Where logically feasible, the result of an operator that takes an lvalue operand is an lvalue denoting that lvalue operand." It is "particularly useful when writing code that needs to work uniformly and efficiently with both built-in and user-defined types". (§10.3.1) | Why `++a` and `a = b` are lvalues while `a++` is not, and why `c ? a : b` is an lvalue when `a` and `b` are lvalues of one type (How i.4). |
   | "Better code can be generated in the absence of restrictions on expression evaluation order. However, the absence of restrictions on evaluation order can lead to undefined results." (§10.3.2) | Why How ii leaves the order open. The book says the order is "undefined"; the standard says unsequenced, and the behavior is undefined only when two unsequenced evaluations conflict ([intro.execution]/15). |
   | "This reflects the original purpose of these promotions in C: to bring operands to the "natural" size for arithmetic operations." (§10.5.1) | Why a `char + char` is an `int` (iii.1). |
   | "Wherever possible, values are converted so as not to lose information. Unfortunately, some value-destroying ("narrowing") conversions are also performed implicitly." "In my opinion, too many conversions are allowed." "The {}-initializer syntax prevents narrowing." (§10.5, §10.5.2) | The implicit conversions come from C. Braces are the later remedy (iii.5). |
   | "The fundamental idea behind the named casts is to make type conversion more visible and to allow the programmer to express the intent of a cast." (§11.5.2) "Prefer T{v} conversions for well-behaved construction and the named casts (e.g., static_cast) for other conversions." (§11.5.4) | The four named casts, which are easy to search for, and the order of the table in iv. |

## Reference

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
- C++ standard (N4659, the C++17 draft): [intro.execution](https://timsong-cpp.github.io/cppwp/n4659/intro.execution), [expr.ass](https://timsong-cpp.github.io/cppwp/n4659/expr.ass), [expr.shift](https://timsong-cpp.github.io/cppwp/n4659/expr.shift), [expr.sub](https://timsong-cpp.github.io/cppwp/n4659/expr.sub), [expr.mptr.oper](https://timsong-cpp.github.io/cppwp/n4659/expr.mptr.oper), [expr.call](https://timsong-cpp.github.io/cppwp/n4659/expr.call), [expr.new](https://timsong-cpp.github.io/cppwp/n4659/expr.new), [over.match.oper](https://timsong-cpp.github.io/cppwp/n4659/over.match.oper), [conv.rval](https://timsong-cpp.github.io/cppwp/n4659/conv.rval), [conv.fctptr](https://timsong-cpp.github.io/cppwp/n4659/conv.fctptr)
- Papers: [P0145R3](https://wg21.link/p0145r3), refining expression evaluation order; [P0002R1](https://wg21.link/p0002r1), removing `operator++` for `bool`; [P0012R1](https://wg21.link/p0012r1), `noexcept` in the type system; [P0135R1](https://wg21.link/p0135r1), temporary materialization
