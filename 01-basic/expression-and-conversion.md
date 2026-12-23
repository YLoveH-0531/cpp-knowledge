# Expressions and Type Conversions

## Why

<!-- 【你的材料】P04-01 (what an expression is, grouping, order of evaluation); P04-11 (implicit and explicit conversions). 【外部补充】TCPL 4th ed. §10.1, §10.3, §10.5 (Stroustrup's view, not rules of the standard) -->

Everything a program computes is computed by evaluating expressions: an assignment is an expression, a function call is an expression, and so is the construction of an object (TCPL §10.1). To predict the result of an expression four questions need an answer: which operands each operator takes, in what order the operands are evaluated and the side effects happen, what type and value category the result has, and which conversions are applied on the way. The syntax of expressions does not depend on the operand types (TCPL §10.3), so built-in and user-defined types are used alike. The price is two sets of rules that are easy to get wrong. The order of evaluation is often left unspecified, so that a compiler can generate better code. A program that depends on that order may give different results with different compilers, and a program in which two unsequenced evaluations conflict on one object has undefined behavior. The implicit conversions came from C, and some of them quietly change the value: "In my opinion, too many conversions are allowed" (TCPL §10.5.2). C++ added two tools to hold them back: brace initialization, which rejects the value-changing ones, and named casts, which make the conversions that are still wanted visible in the source.

## What

<!-- 【你的材料】P04-01 1 to 3 (definition, operator kinds, overloading); P04-02 to P04-10 (the four attributes of each operator group). 【外部补充】[expr]/1, [expr]/2, [over.oper]/6; N4659 [over.match.oper]/2 and [expr.call]/5; cppreference "Operator precedence" (precedence and associativity are compile-time, order of evaluation is run-time) -->

An **expression** is a sequence of operators and operands that specifies a computation ([expr]/1). Evaluating it can yield a result and can cause side effects. An operator is unary, binary or ternary (`?:`), except the function call operator, which takes any number of operands.

Two levels have to be kept apart. The rules of the language fix the structure and the meaning of an expression before the program runs: how the operators group their operands, which conversions apply, and what type and value category the result has. The evaluation happens when the program runs: the parts are evaluated and the side effects take place. The rules only constrain that order: they say which evaluations are sequenced before which, and where they say nothing the order is left open (How iii). Conversions belong to both levels: the rules decide which ones apply, and they are carried out during the evaluation. Four questions describe an expression:

| Question | Decided by | Level | Where |
|---|---|---|---|
| Which operands does each operator take? | precedence and associativity | structure | How ii, item 1 |
| What type and value category does the result have? | the rule of each operator | structure | How ii, item 4, vi.1, [value-category.md](../07-language-mechanics/value-category.md) |
| Which conversions are applied? | the standard conversions and the casts | the rules before the run, the conversions during the evaluation | How ii, item 3, iv, v |
| In what order are the operands evaluated? | the sequencing rules; where they say nothing, the implementation | evaluation | How iii, Note ii |

An overloaded operator keeps the syntax of the built-in one: its precedence, grouping and number of operands cannot be changed ([over.oper]/6), so `a + b * c` still groups as `a + (b * c)`. The requirements on the operand types and the value category are replaced by the rules of a function call, and in C++11 so is the order of evaluation ([expr]/2): in `f() << g()` either call may come first. Since C++17 an overloaded operator written in operator notation keeps the order of the built-in operator, so `f()` comes first, while an explicit call such as `operator<<(f(), g())` still follows the rules of a function call (Note ii). An overloaded `&&` or `||` never skips its right operand, because both operands are arguments of a function call.

The rules are those of C++11, and the clause numbers are N3337's. Where C++17 (N4659) changed a rule, the text says so, and Note ii collects the changes.

## How

### i. Key concepts

<!-- 【你的材料】P04-01 4 (grouping and order); P04-11 1.a, 1.b (promotion, `bool`); P02-01 2.2.2. 【外部补充】[intro.execution]/12, /13; [conv]/3; [basic.lval]/1; TCPL §10.3.3 -->

   The terms below answer the four questions of What: Grouping the first, Type and value category the second, the Conversion rows the third, the Evaluation rows the fourth. The Conversion rows are not three kinds of conversion: they ask who requests it (implicit or explicit), which rank a standard conversion has (promotion or conversion) and where a `bool` is required (contextual conversion).

   | Area | Term | Meaning | Example |
   |---|---|---|---|
   | Structure | Grouping | which operands an operator takes; decided by precedence and associativity | `i & mask == 0` groups as `i & (mask == 0)` |
   | Structure | Type and value category | every expression has a type and a value category, and the rule of its operator decides both for the result (How ii, item 4) | `a + b` for two `short` is a prvalue of type `int` |
   | Evaluation | Order of evaluation | which operand is evaluated first; independent of grouping | in `f() + g() * h()` the multiplication is done before the addition, yet `f` may be called after `h` |
   | Evaluation | Value computation and side effect | evaluating an expression computes a value and may change the state: modify an object, read a `volatile` object, call a library I/O function ([intro.execution]/12) | `i++`: the value is the old `i`, the side effect is the increment |
   | Evaluation | Sequenced before | A is sequenced before B: A is complete before B starts. If neither is before the other they are unsequenced and may overlap; if one is before the other but it is unspecified which, they are indeterminately sequenced and cannot overlap ([intro.execution]/13) | the bodies of two function calls in one expression are indeterminately sequenced; `i` and `i++` in `i + i++` are unsequenced |
   | Conversion | Implicit and explicit conversion | an implicit conversion is applied by the compiler where the context needs another type; an explicit conversion is requested by the programmer, and a cast is one way to write it | `int i = 2.7;` converts implicitly; `static_cast<int>(2.7)` is an explicit conversion written as a cast |
   | Conversion | Promotion and conversion | a promotion keeps the value (the integral promotions, and `float` to `double`); a conversion is a standard conversion of rank Conversion (integral, floating-point, floating-integral, pointer, pointer-to-member, boolean) and may lose information | `short` to `int` is a promotion; `double` to `int` is a conversion |
   | Conversion | Contextual conversion to `bool` | the conversion used by `if`, `while`, `for`, `do`, `!`, `&&`, `\|\|` and the condition of `?:`. It is well-formed when `bool t(e);` is, so an `explicit` conversion function counts too ([conv]/3) | `if (std::cin)` |

### ii. Expression structure and semantics

<!-- 【你的材料】P04-01 4 (grouping); P04-02 to P04-10 (operands and result of each group); P04-11 1.a, 1.d (conversions of operands). 【外部补充】[expr]/2, /8, /9; cppreference "Operator precedence" -->

   These rules are applied before the program runs. They decide what an expression means, not yet in what order its parts are evaluated.

   1. **Grouping.** Precedence says which operator takes its operands first. For operators of equal precedence the associativity decides: `a = b = c` is `a = (b = c)` and `a - b - c` is `(a - b) - c`. Parentheses override both. The standard lists no precedence levels; they follow from its grammar. Overloading changes neither. Associativity only says how operators of the same precedence group; it does not say which operand is evaluated first (How iii).
   2. **Requirements and result.** Each operator says what it needs from its operands and what it yields. The table in vi.1 gives it for the built-in operators, and [value-category.md](../07-language-mechanics/value-category.md) gives the categories in detail. For an overloaded operator these requirements are replaced by the rules of a function call ([expr]/2): an operand only has to fit the parameter it initializes, and the type and the value category of the result come from the declaration of the function. For example, the left operand of the built-in `=` has to be a modifiable lvalue, while the `operator=` of a class without a `&` qualifier can be called on a temporary.
   3. **Conversions of the operands.** Where an operator expects a prvalue and gets a glvalue, the lvalue-to-rvalue, array-to-pointer or function-to-pointer conversion applies ([expr]/8). That is why Primer calls the operands of the arithmetic and relational operators R-values. Many binary operators with arithmetic or enumeration operands also bring both operands to a common type with the usual arithmetic conversions (iv.2). Which conversions apply is known before the run; the conversion itself, such as reading the value of an object, is carried out during the evaluation.
   4. **The result.** Its type and value category follow from the rule of the operator and from the conversions of item 3. `a + b` for two `short` has type `int` (iv.2) and is a prvalue, and `++a` is an lvalue.

### iii. Expression evaluation

<!-- 【你的材料】P04-01 4 (order of evaluation, undefined behavior); P04-03 4 (short circuit); P04-10 1 (comma). 【外部补充】[intro.execution]/10, /12, /15; [expr]/10; [expr.log.and]/1; [expr.log.or]/1; [expr.cond]/1; [expr.comma]/1; [expr.call]/8 and N4659 [expr.call]/5; [class.temporary]/3 -->

   When an expression is evaluated, the evaluation consists of value computations and possibly some side effects ([intro.execution]/12). Not every subexpression is evaluated: the built-in `&&`, `||` and `?:` skip an operand whose value is not needed, and an unevaluated operand, such as the operand of `sizeof`, is not evaluated at all ([expr]/7).

   1. **No order by default.** Unless the standard says otherwise, evaluations of operands and of subexpressions are unsequenced, but the value computations of the operands are sequenced before the value computation of the result ([intro.execution]/15).
   2. **The orders guaranteed in C++11.** For the built-in operators, `&&` and `||` evaluate the left operand first and the right one only when the left one does not decide the result ([expr.log.and]/1, [expr.log.or]/1). `?:` evaluates the condition first and then one of the other two ([expr.cond]/1). `,` evaluates the left operand first ([expr.comma]/1). An overloaded `&&`, `||` or `,` is a function call and has none of these guarantees in C++11 (Note ii). C++17 adds orders for `=`, the compound assignments, `<<`, `>>`, `[]`, `.*`, `->*`, the function expression of a call and the allocation in a `new` expression (Note ii).
   3. **Function calls.** Every argument is evaluated before the body runs, and the bodies of two calls in one expression do not interleave ([intro.execution]/15). Between the arguments the versions differ. In C++11 they are unsequenced ([expr.call]/8), so `f(i++, i++)` is undefined. Since C++17 the initializations of the parameters, each with the evaluation of its argument, are indeterminately sequenced ([expr.call]/5): the same call is well-defined, and only the order of the two `i++` is unspecified.
   4. **Conflicts are undefined.** If a side effect on a scalar object is unsequenced relative to another side effect on the same object, or to a value computation that uses its value, the behavior is undefined ([intro.execution]/15). `i = i + 1` is fine, because the value computation of `i + 1` comes before the assignment. `i + i++` is not.
   5. **Discarded values.** An expression evaluated only for its side effects has its value discarded ([expr]/10).
   6. **The end of the full-expression.** Temporaries created in it are destroyed at its end ([class.temporary]/3), unless a reference was bound to them ([class.temporary]/5; [pointer-reference.md](pointer-reference.md)).

### iv. Implicit conversions

#### 1. Standard conversions

<!-- 【你的材料】P04-11 1.a to 1.j; P06-06 2 (the ranks); M20-10 (access control on derived-to-base). 【外部补充】[conv]/1; [conv.lval] to [conv.bool]; [over.ics.scs] Table 12; [over.ics.rank]/2; [class.access.base]/4 -->

   Standard conversions are the implicit conversions with built-in meaning ([conv]/1). The rank column is from [over.ics.scs] Table 12: Exact Match, Promotion or Conversion. Overload resolution uses it (T03, planned).

   | Conversion | Example | Rank | Clause |
   |---|---|---|---|
   | Lvalue-to-rvalue | `int a = i;` reads the value of `i` | Exact Match | [conv.lval] |
   | Array-to-pointer | `int* p = arr;` ([array.md](array.md)) | Exact Match | [conv.array] |
   | Function-to-pointer | `void (*fp)() = f;` | Exact Match | [conv.func] |
   | Qualification | `int*` to `const int*` ([pointer-reference.md](pointer-reference.md)) | Exact Match | [conv.qual] |
   | Integral promotion | `short`, `char`, `bool` to `int` | Promotion | [conv.prom] |
   | Floating-point promotion | `float` to `double` | Promotion | [conv.fpprom] |
   | Integral conversion | `long` to `short`; `int` to `unsigned`, modulo 2^n | Conversion | [conv.integral] |
   | Floating-point conversion | `double` to `float` | Conversion | [conv.double] |
   | Floating-integral conversion | `double` to `int` truncates; `int` to `double` | Conversion | [conv.fpint] |
   | Pointer conversion | `0` or `nullptr` to a pointer and pointer to `void*` ([pointer-reference.md](pointer-reference.md), How ii.3); derived to base | Conversion | [conv.ptr] |
   | Pointer-to-member conversion | pointer to a base member to a pointer to a derived member | Conversion | [conv.mem] |
   | Boolean conversion | arithmetic, unscoped enumeration, pointer or pointer to member to `bool`; a zero or null value is `false` | Conversion | [conv.bool] |

   The array-to-pointer conversion is not applied where the array is not used as a prvalue: as the operand of `&`, `sizeof` and `typeid`, in `decltype`, and when a reference to the array is initialized ([expr]/8; Primer 4.11). A conversion from a derived class to its base is ill-formed when the base is inaccessible or ambiguous ([conv.ptr]/3). With `public` inheritance anyone can convert, with `protected` the class and the classes derived from it, with `private` only the class itself and its friends ([class.access.base]/4; T05, planned). A standard conversion sequence always ranks better than a user-defined one ([over.ics.rank]/2), so the conversions that constructors and conversion functions define come after all of the above (N3, planned).

#### 2. Usual arithmetic conversions

<!-- 【你的材料】P02-01 2.2.2 (conversion goes from the lower level to the higher, at the same level from signed to unsigned); P04-11 1.d. 【外部补充】[expr]/9; [conv.rank]; [expr.cond]/6 -->

   Binary operators whose operands have arithmetic or enumeration type bring both operands to a common type ([expr]/9; N4659 [expr]/11 has the same words). This covers `+ - * / %`, the relational and equality operators and `& ^ |`. The shifts are not included: each operand is promoted on its own. The arithmetic and bitwise operators have the common type as the type of the result, while the relational and equality operators yield `bool`. The conditional operator has its own rules ([expr.cond]): the usual arithmetic conversions apply only when its second and third operands have arithmetic or enumeration type ([expr.cond]/6), and then the common type is the type of the result.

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

#### 3. Contexts of implicit conversions

<!-- 【你的材料】P04-11 1.a to 1.e (the situations); P14-04 2.e.ii (explicit conversion functions and conditions). 【外部补充】[conv]/2, /3 -->

   Primer 4.11 lists the situations in which the compiler converts implicitly:

   1. **Operands.** Values of integral types smaller than `int` are promoted, and operands of mixed types are brought to a common type (iv.2).
   2. **Conditions.** The condition of `if`, `while`, `for` and `do`, the operands of `!`, `&&` and `||`, and the first operand of `?:` are contextually converted to `bool`.
   3. **Initialization and assignment.** The initializer is converted to the type of the variable, and in an assignment the right operand is converted to the type of the left. An expression `e` converts implicitly to `T` exactly when `T t = e;` is well-formed ([conv]/3).
   4. **Function calls and `return`.** An argument is converted to the parameter type and the operand of `return` to the return type; both are initializations (N2 and T03, planned).

#### 4. Narrowing conversions

<!-- 【你的材料】P02-01 2.2.2 (conversions that lose information, by implication); TCPL §10.5 (the idea). 【外部补充】[dcl.init.list]/3, /7; measured with g++ 11.4 and clang 14 -->

   A narrowing conversion is an implicit conversion that may change the value of a number. This is only the intuition: the test is the list in [dcl.init.list]/7. A narrowing conversion is one of these:

   1. from a floating-point type to an integer type;
   2. from `long double` to `double` or `float`, or from `double` to `float`, unless the source is a constant expression whose value is within the range of the target type;
   3. from an integer or unscoped enumeration type to a floating-point type, unless the source is a constant expression and the value after the conversion fits into the target type and converts back to the original value;
   4. from an integer or unscoped enumeration type to an integer type that cannot represent all the values of the source, unless the source is a constant expression and the value after the conversion fits into the target type and converts back to the original value.

   For item 4, N4140 and N4659 word the exception differently: the value, after integral promotions, has to fit into the target type. The wordings differ for `int x{4294967295u};`, which the N3337 text lets pass on a two's complement machine and the newer one rejects; g++ 11.4 and clang 14 reject it in every `-std` mode.

   List-initialization (`{}`) makes a narrowing conversion ill-formed ([dcl.init.list]/3), while `= expr` and `(expr)` accept it silently. The standard only asks for a diagnostic, and its form differs: for a non-constant source g++ 11.4 gives a warning and clang 14 an error, in every `-std` mode from `c++11` to `c++20`. Constants are used below, because both compilers reject them.

   ```cpp
   void narrowing() {
       double d = 2.7;
       int a = d;       // OK: '=' accepts the narrowing, a is 2
       int b{3.5};      // error: narrowing conversion of a constant
       char c{300};     // error: the constant does not fit
       char e{100};     // OK: the constant fits
   }
   ```

### v. Explicit conversions

<!-- 【你的材料】P04-11 2 (the cast forms); C-37 (the four named casts); P19-02 1 (forms of dynamic_cast); M20-10. 【外部补充】[expr.static.cast]/1, /7, /11; [expr.dynamic.cast]/1 to /9; [expr.const.cast]/1; [expr.reinterpret.cast]/2, /5, /7, /8; [expr.cast]/4; [expr.type.conv]/1, /3; [dcl.type.cv]/4; [basic.lval]/10; TCPL §11.5 -->

   An explicit conversion is requested by the programmer. The casts are one way to write it, and `T{e}` is another: it is an initialization ([expr.type.conv]/3), not a cast. Stroustrup lists the forms "in my order of preference and safety of use" (TCPL §11.5):

   | Notation | What it does | Checked | Notes |
   |---|---|---|---|
   | `T{e}` | direct-list-initializes a temporary of type `T` ([expr.type.conv]/3): no narrowing, or a constructor | compile time | `int{3.5}` is an error |
   | `static_cast<T>(e)` | a conversion that `T t(e);` could do, so an explicit constructor counts too ([expr.static.cast]/4), and the inverse of most standard conversions ([expr.static.cast]/7), among them `void*` to an object pointer (/13) and base to derived, unless the base is virtual (/11); also integer or floating point to an enumeration (/10). It calls constructors and conversion functions, and never removes `const` | compile time | the default choice; it tells the reader and the compiler that a possible loss of precision is intended. A downcast to the wrong type is undefined ([expr.static.cast]/11) |
   | `dynamic_cast<T>(e)` | walks a class hierarchy: upcast, downcast, cross-cast, or a pointer to `void*` for the most derived object. `T` is a pointer or reference to a class, or `cv void*`; except for an upcast the source must be polymorphic ([expr.dynamic.cast]/1, /5 to /7) | run time | a failed pointer cast gives a null pointer, a failed reference cast throws `std::bad_cast` ([expr.dynamic.cast]/9); it costs a run-time check |
   | `const_cast<T>(e)` | adds or removes `const` and `volatile`, nothing else ([expr.const.cast]/1) | compile time | writing through the result to an object that was defined `const` is undefined ([dcl.type.cv]/4) |
   | `reinterpret_cast<T>(e)` | reinterprets the bits: a pointer as another pointer type, a pointer as an integer and back; function pointer to object pointer is only conditionally supported ([expr.reinterpret.cast]/8) | compile time | between object pointers the result is `static_cast` through `void*` if both types are standard-layout and the target alignment is no stricter, or if either type is `void`, and unspecified otherwise; the round trip back to the original type yields the original pointer under the same alignment condition ([expr.reinterpret.cast]/7), and so does the round trip through an integer of sufficient size (/5); never removes `const` ([expr.reinterpret.cast]/2). Accessing an object through a glvalue obtained from the result is undefined unless that glvalue has one of the types [basic.lval]/10 permits, such as the object's own type, `char` or `unsigned char`, or a base class type |
   | `(T)e` | the first of `const_cast`, `static_cast` (even to an inaccessible base), `static_cast` then `const_cast`, `reinterpret_cast`, `reinterpret_cast` then `const_cast` that applies; the first one is used even if the cast is then ill-formed ([expr.cast]/4); `T` can be any type | compile time | the notation does not say which one was chosen |
   | `T(e)` | with one expression it is defined to be the same as `(T)e` ([expr.type.conv]/1); `T` must be a simple type name | compile time | in an expression `unsigned(x)` is fine, while `unsigned int(x)` and `int*(p)` are errors; for a built-in `T` it is as unsafe as the C-style cast |

   Prefer `T{e}` where it is enough, then a named cast. The implicit pointer conversions are in [pointer-reference.md](pointer-reference.md), How ii.3.

### vi. Quick reference

#### 1. Operators: associativity, operands and result

<!-- 【你的材料】P04-02 to P04-10 (precedence and associativity, operand type and value category, result type and value category of each group); P04-12 (an empty page: the order of the rows below is the precedence order). 【外部补充】grammar of [expr]; cppreference "Operator precedence"; [expr.sizeof]/1; [expr.add]; [expr.ass]/1, /7; [over.oper]/7; [expr.cond]/2 to /5; [expr.comma]/1 -->

   The common built-in operators, tightest first. The standard states no precedence levels: they are derived from its grammar. The categories are from [value-category.md](../07-language-mechanics/value-category.md), where the edge cases are. For an overloaded operator the types follow the declaration of the function.

   | Operators | Associativity | Operands | Result type | Result category |
   |---|---|---|---|---|
   | `a.m` `p->m` `a[i]` | left to right | `a.m`: a class object; `p->m`: a pointer to a class object; `a[i]`: a pointer and an integer | the member or element type | `p->m` and `a[i]`: lvalue; `a.m`: the category of `a` |
   | `f(x)` | left to right | any number | the return type | by the return type |
   | `a++` `a--` | left to right | modifiable lvalue, arithmetic (not `bool`; for `++` that holds only since C++17, `--` never accepted it) or pointer | the type of `a` | prvalue (the old value) |
   | `++a` `--a` | right to left | modifiable lvalue, arithmetic (not `bool`; for `++` that holds only since C++17, `--` never accepted it) or pointer | the type of `a` | lvalue |
   | `*p` | right to left | a pointer | the pointee type | lvalue |
   | `&a` | right to left | an lvalue | pointer to the type of `a` | prvalue |
   | `+a` `-a` `~a` | right to left | arithmetic (`~`: integral) | the promoted type of `a` | prvalue |
   | `!a` | right to left | converted to `bool` | `bool` | prvalue |
   | `sizeof e` `sizeof(T)` | right to left | any; `e` is not evaluated | `std::size_t`, a constant | prvalue |
   | `(T)e` | right to left | convertible to `T` | `T` | by `T` |
   | `a * b` `a / b` `a % b` | left to right | arithmetic; `%` integral | the common type | prvalue |
   | `a + b` `a - b` | left to right | arithmetic; a pointer and an integer; for `-` also two pointers | the common type; for a pointer and an integer, the pointer type; for two pointers, `std::ptrdiff_t` | prvalue |
   | `a << b` `a >> b` | left to right | integral, each promoted on its own | the promoted type of `a` | prvalue |
   | `a < b` `a <= b` `a > b` `a >= b` | left to right | arithmetic or pointer | `bool` | prvalue |
   | `a == b` `a != b` | left to right | arithmetic or pointer | `bool` | prvalue |
   | `a & b` | left to right | integral | the common type | prvalue |
   | `a ^ b` | left to right | integral | the common type | prvalue |
   | `a \| b` | left to right | integral | the common type | prvalue |
   | `a && b` | left to right | converted to `bool` | `bool` | prvalue |
   | `a \|\| b` | left to right | converted to `bool` | `bool` | prvalue |
   | `c ? a : b` | right to left | `c` converted to `bool` | the common type if `a` and `b` are arithmetic; the other cases, such as operands that differ in `const`, a base and a derived class, `void` and `throw` operands, are in [expr.cond] | an lvalue if both are lvalues of one type, an xvalue if both are xvalues of one type, otherwise usually a prvalue ([expr.cond]/4, /5) |
   | `a = b` `a += b` and the other compound forms | right to left | `a`: a modifiable lvalue | the type of `a` | lvalue, the left operand |
   | `a, b` | left to right | any | the type of `b` | that of `b` |

   Associativity says how operators of the same precedence group. It does not say which operand is evaluated first (How iii). Left out because they are less common or have a syntax of their own: `::`, `.*`, `->*`, `new`, `delete`, `throw`, `typeid`, `noexcept`, `alignof` and the named casts (How v). The postfix operators bind tighter than the prefix ones, so `*p++` is `*(p++)`. For the built-in operators `a op= b` is equivalent to `a = a op b`, except that `a` is evaluated only once ([expr.ass]/7); an overloaded `operator op=` is an ordinary function and need not behave so ([over.oper]/7). `++a` returns the updated operand itself, while `a++` has to keep the old value to return it, which for a class type usually means a copy; prefer the prefix form when the old value is not used (TCPL §11.6, advice 1).

#### 2. Built-in types and literals

<!-- 【你的材料】P02-01 (Table 2.1 and Table 2.2; 2.2.3 literals 1 and 2). 【外部补充】[basic.fundamental]/1 to /8; [expr.sizeof]/1; [lex.icon] Table 6; [lex.fcon]; [lex.ccon]; [lex.string]; [lex.nullptr] -->

   | Type | Literals | What the standard guarantees |
   |---|---|---|
   | `bool` | `true`, `false` | an integral type; `true` converts to 1 and `false` to 0 |
   | `char`, `signed char`, `unsigned char` | `'a'`, `'\n'` | `sizeof` is 1; whether plain `char` is signed is implementation-defined |
   | `wchar_t`, `char16_t`, `char32_t` | `L'a'`, `u'a'`, `U'a'` | `char16_t` and `char32_t` have the size of `uint_least16_t` and `uint_least32_t`; the size of `wchar_t` is implementation-defined |
   | `short`, `int`, `long`, `long long`, each also `unsigned` | `42`, `42u`, `42L`, `42UL`, `42LL`, `42ULL`; `052` octal; `0x2A` hexadecimal | each type is at least as large as the one before ([basic.fundamental]/2). A literal has the first type of its list in [lex.icon] Table 6 that can hold its value |
   | `float`, `double`, `long double` | `1.5f`, `1.5`, `1.5L` | each has at least the precision of the one before ([basic.fundamental]/8); a literal without a suffix is `double` |
   | string literal | `"abc"`, `u8"abc"`, `L"abc"`, `u"abc"`, `U"abc"` | an array of `const char` (plain and `u8`), `const wchar_t` (`L`), `const char16_t` (`u`) or `const char32_t` (`U`) |
   | `std::nullptr_t` | `nullptr` | its only value is the null pointer constant |

   The minimum sizes come from the C limits that `<climits>` reproduces ([c.limits]): `char` 8 bits, `short` and `int` 16, `long` 32, `long long` 64. Primer's Table 2.1 lists the same numbers. An escape sequence starts with a backslash and stands for a character that is not printable or has a special meaning, such as `\n` and `\\`.

## Relation

### i. Issues

<!-- 【你的材料】P04-01 4 (the note on undefined behavior); P04-05 6; P04-11 1.d, 2. 【外部补充】TCPL §10.3.2 to §10.3.4, §11.5.3; [conv.fpint]/1 -->

1. **Precedence does not read like English.** `i & mask == 0` is `i & (mask == 0)`, and `0 <= x <= 99` is `(0 <= x) <= 99`, which is always true: the first comparison gives `0` or `1`, and both are at most 99 (TCPL §10.3.3).

   ```cpp
   bool bad_mask(int i, int mask)  { return i & mask == 0; }     // i & (mask == 0)
   bool good_mask(int i, int mask) { return (i & mask) == 0; }
   bool bad_range(int x)           { return 0 <= x <= 99; }      // (0 <= x) <= 99, always true
   bool good_range(int x)          { return 0 <= x && x <= 99; }
   ```

2. **One object, two accesses, no order.** `*beg = toupper(*beg++);` (Primer 4.5) and `v[i] = i++;` (TCPL §10.3.2) read and modify one object in unsequenced evaluations: undefined in C++11, well-defined since C++17 (Note ii), but still hard to read.
3. **Signed meets unsigned.** In `-1 < 1u` the `-1` becomes `UINT_MAX` and the comparison is `false` (How iv.2). The same happens in `n < v.size()` when `n` is negative. g++ with `-Wall` and clang with `-Wextra` warn (`-Wsign-compare`).
4. **A value-destroying conversion is implicit.** `int i = 2.7;` gives 2, `char c = 300;` gives an implementation-defined value when `char` is signed, and converting a floating-point value that does not fit to an integer type is undefined ([conv.fpint]/1). Braces turn these into errors (How iv.4).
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

### ii. Connection

- **Make the grouping visible.** Add parentheses when in doubt, and split a complicated expression into statements with an extra variable (TCPL §10.3.3).
- **Keep the accesses to one object sequenced.** Reading and modifying the same scalar object in one expression is fine when the standard orders the accesses: `i = i + 1`, `i += 1`, `i++`, the operands of `&&`, `||`, `?:` and `,`, and since C++17 those of the operators in Note ii. It is undefined when a modification is unsequenced relative to another access, as in `i + i++`. When in doubt, give the modification a statement of its own.
- **Convert on purpose.** Use `{}` for initialization, so that a narrowing is an error. Use `static_cast` where a conversion is meant, and keep `reinterpret_cast` and `const_cast` for the few places that need them. They are easy to search for.
- **Let the compiler help.** g++ with `-Wall` warns about `-Wparentheses`, `-Wsign-compare` and `-Wsequence-point`. clang warns about `-Wparentheses` and `-Wunsequenced` with `-Wall`, and about `-Wsign-compare` with `-Wextra`.

**See also:**

- [pointer-reference.md](pointer-reference.md): the implicit pointer conversions (How ii.3), the definitions of expression, type and value category (What i), and a reference that extends the life of a temporary (Example i).
- [value-category.md](../07-language-mechanics/value-category.md): the category of every operator's result, in detail.
- [array.md](array.md): the array-to-pointer conversion.
- [02-initialization-forms.md](../02-class-object-oop/01-object-foundation/01-initialization/02-initialization-forms.md): list-initialization, where narrowing is rejected.
- [scope-linkage-lifetime.md](../07-language-mechanics/scope-linkage-lifetime.md): when the lifetime of an object or a reference begins and ends (How viii).
- Functions (planned, N2) and overload resolution (planned, T03): conversions of arguments, and the ranks of How iv.1.
- Class basics (planned, N3): constructors and conversion functions as user-defined conversions, `explicit`, overloaded operators.
- Inheritance (planned, T05): derived-to-base conversions and `dynamic_cast` in use.
- Object layout and alignment (planned, N6): object representation and type punning.
- Bit manipulation (planned, N8): the bitwise and shift operators.

## Example

<!-- 【为连贯补充】the program; its sections repeat How iii (item 2), iv.2 and v. -->

```cpp
#include <cstdint>
#include <cstdio>
#include <limits>
#include <type_traits>
#include <typeinfo>

static_assert(std::is_same<decltype('a' + 'b'), int>::value, "char + char is int");
static_assert(std::is_same<decltype(1 + 1u), unsigned>::value, "int + unsigned is unsigned");
static_assert(std::is_same<decltype(1 + 1.5f), float>::value, "int + float is float");
static_assert(std::is_same<decltype(1.5f + 2.5), double>::value, "float + double is double");
static_assert(std::is_same<decltype(true ? -1 : 0u), unsigned>::value, "?: with two arithmetic operands uses the usual arithmetic conversions");

static int f(int v) { std::printf("f(%d) ", v); return v; }   // prints when it is evaluated

struct Base { virtual ~Base() {} };
struct Derived : Base {};

int main() {
    // 1. Guaranteed orders: && skips its right operand, the comma operator goes left to right
    if (f(0) && f(1)) {}
    int r = (f(2), f(3));
    std::printf("-> r=%d\n", r);

    // 2. The signed operand becomes unsigned
    int minus_one = -1;
    std::printf("minus_one + 0u == UINT_MAX: %d\n", minus_one + 0u == std::numeric_limits<unsigned>::max());

    // 3. '=' accepts a narrowing conversion silently (the brace forms are rejected, see How iv.4)
    double d = 2.7;
    int truncated = d;
    std::printf("truncated = %d\n", truncated);

    // 4. Explicit conversions
    int n = static_cast<int>(-2.9);           // truncates toward zero
    Derived dv;
    Base plain;
    Base* bp = &dv;
    Base* bq = &plain;
    std::printf("static_cast<int>(-2.9) = %d\n", n);
    std::printf("dynamic_cast to Derived*: %s %s\n",
                dynamic_cast<Derived*>(bp) ? "ok" : "null",
                dynamic_cast<Derived*>(bq) ? "ok" : "null");
    try {
        (void)dynamic_cast<Derived&>(*bq);
    } catch (const std::bad_cast&) {
        std::puts("dynamic_cast to Derived& throws bad_cast");
    }
    const int* cp = &n;                       // n itself is not a const object
    *const_cast<int*>(cp) = 5;
    std::uintptr_t u = reinterpret_cast<std::uintptr_t>(bp);
    std::printf("n = %d, round trip through an integer: %d\n", n, reinterpret_cast<Base*>(u) == bp);
}
```

Output:

```text
f(0) f(2) f(3) -> r=3
minus_one + 0u == UINT_MAX: 1
truncated = 2
static_cast<int>(-2.9) = -2
dynamic_cast to Derived*: ok null
dynamic_cast to Derived& throws bad_cast
n = 5, round trip through an integer: 1
```

Verifies:

- `f(1)` is not called: `&&` skips its right operand when the left one is `0`. `f(2)` comes before `f(3)`: the comma operator evaluates its left operand first.
- The `static_assert`s hold: `char + char` is `int`, mixed `int` and `unsigned` gives `unsigned`, and `?:` with two arithmetic operands converts them like the arithmetic operators do. `-1` plus `0u` equals `UINT_MAX`.
- `int truncated = d;` compiles and gives 2: `=` accepts the narrowing.
- `static_cast<int>(-2.9)` truncates toward zero. `dynamic_cast` gives a null pointer for the object that is not a `Derived` and throws for the reference. The `const_cast` write is allowed because `n` is not a const object, and the pointer survives a round trip through an integer.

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
| "Wherever possible, values are converted so as not to lose information. Unfortunately, some value-destroying ("narrowing") conversions are also performed implicitly." "In my opinion, too many conversions are allowed." "The {}-initializer syntax prevents narrowing." (§10.5, §10.5.2) | The implicit conversions come from C. Braces are the later remedy (iv.4). |
| "The fundamental idea behind the named casts is to make type conversion more visible and to allow the programmer to express the intent of a cast." (§11.5.2) "Prefer T{v} conversions for well-behaved construction and the named casts (e.g., static_cast) for other conversions." (§11.5.4) | The four named casts, which are easy to search for, and the order of the table in v. |

### ii. What changed between C++11 and C++17

<!-- 【你的材料】P04-01 4 (the four operators); P04-05 6 (`*beg = toupper(*beg++)`). 【外部补充】N3337 [intro.execution]/15, [expr]/2, [expr.call]/8, [expr.new]/16, [expr.ass]/1; N4659 [intro.execution]/17 and /18, [expr]/2, [expr.ass]/1, [expr.shift]/4, [expr.sub]/1, [expr.mptr.oper]/4, [expr.call]/5, [expr.new]/19, [over.match.oper]/2, [expr.pre.incr]/1, [conv.array]/1, [conv.rval], [conv.fctptr], [conv.ptr]/1, [conv.bool]/1, [expr.static.cast]/10; P0145R3, P0002R1, P0135R1, P0012R1; CWG 903, 1423, 1766; cppreference "Order of evaluation" and "noexcept specifier"; the GCC option -fstrong-eval-order; measured with g++ 11.4 and clang 14 -->

   The change that matters most is the order of evaluation. C++17 adopted [P0145R3](https://wg21.link/p0145r3), which fixes the order for the operators below. Everything not listed stays as in C++11. In particular the arguments of a function call are still evaluated in an unspecified order, but without interleaving.

| Expression | C++11 (N3337) | C++17 (N4659) |
|---|---|---|
| `E1 = E2`, `E1 op= E2` | operands unsequenced ([expr.ass]/1) | `E2` is sequenced before `E1` ([expr.ass]/1) |
| `E1 << E2`, `E1 >> E2` | unsequenced | `E1` before `E2` ([expr.shift]/4) |
| `E1[E2]` | unsequenced | `E1` before `E2` ([expr.sub]/1) |
| `E1.*E2`, `E1->*E2` | unsequenced | `E1` before `E2` ([expr.mptr.oper]/4) |
| `F(A1, A2)` | `F` and the arguments unsequenced ([expr.call]/8) | `F` before every argument; the arguments are indeterminately sequenced ([expr.call]/5) |
| `new T(args)` | the allocation function is indeterminately sequenced with the arguments ([expr.new]/16) | the allocation comes first ([expr.new]/19) |
| an overloaded operator in operator notation | the rules of a function call: the operands are unsequenced ([expr]/2, [expr.call]/8) | the order of the built-in operator ([over.match.oper]/2, [expr.call]/5); `&&` and `\|\|` still evaluate both operands |
| the built-in `&&`, `\|\|`, `?:`, `,` | left operand first | the same |

   The example `*beg = toupper(*beg++);` from Primer 4.5 shows the effect. In C++11 the read of `beg` on the left and the increment on the right are unsequenced, so the behavior is undefined. In C++17 the right operand is evaluated completely first, and then `*beg` is evaluated with the incremented `beg`: for `char s[] = "abc"; char* beg = s;` the statement stores `'A'` in `s[1]` and leaves `"aAc"`. It is well-defined now, and almost certainly not what the author meant.

   The difference between operator notation and an explicit call shows in the example of [expr.call]/5 in N4659. The code is the standard's; the comments on the last two lines are added:

   ```cpp
   struct S {
     S(int);
   };
   int operator<<(S, int);
   int i, j;
   int x = S(i=1) << (i=2);          // operator notation: i is 2
   int y = operator<<(S(j=1), j=2);  // explicit call: j is 1 or 2
   ```

   In C++17 the first initialization sequences its operands as the built-in `<<` does, so `i` ends as 2 ([expr.shift]/4). The second is an ordinary call, and the standard leaves it unspecified whether `j` ends as 1 or 2. In C++11 both lines are undefined, because in each of them the two assignments to one variable are unsequenced ([expr.call]/8, [intro.execution]/15).

   Where the standard leaves the order open, compilers differ, so a program that works on one of them proves nothing. On the machine used here, g++ 11.4 evaluates the arguments of `f(a(), b())` right to left and clang 14 left to right, in every `-std` mode. For `a[f()] = g()`, g++ evaluates the right operand first from `-std=c++17` on (the GCC option is `-fstrong-eval-order`), and clang does so in every mode, which C++11 allows. For the example above, both leave `i` as 2 in every mode, although before C++17 nothing in the standard promises it, and they differ on `j`: g++ leaves 1 and clang 2.

   The smaller changes in the wording of N3337 and N4659 that concern this note are in the next table. A defect report (CWG) is applied to the older standards as well, so the compilers follow it in every `-std` mode.

| Change | C++11 (N3337) | C++17 (N4659) | Source |
|---|---|---|---|
| temporary materialization | not a conversion | [conv.rval]; array-to-pointer applies it to an array prvalue ([conv.array]/1) | [P0135R1](https://wg21.link/p0135r1) |
| `++` on a `bool` | deprecated: it sets the value to `true` ([expr.pre.incr]/1) | the operand must be an arithmetic type other than `bool`; both compilers reject it with `-std=c++17` and accept it with `c++11` and `c++14` | [P0002R1](https://wg21.link/p0002r1) |
| function pointer conversion | the exception specification is not part of the function type | a pointer to a `noexcept` function converts to a pointer to a function without it ([conv.fctptr]) | [P0012R1](https://wg21.link/p0012r1) |
| null pointer constant | an integral constant expression with the value zero ([conv.ptr]/1) | an integer literal with the value zero | [CWG 903](https://cplusplus.github.io/CWG/issues/903.html): `const int z = 0; int* p = z;` is an error in every mode |
| `std::nullptr_t` to `bool` | any context | direct-initialization only ([conv.bool]/1) | [CWG 1423](https://cplusplus.github.io/CWG/issues/1423.html): `bool b = nullptr;` is an error, `bool b(nullptr);` is fine, in every mode |
| `static_cast` of an out-of-range value to an enumeration without a fixed underlying type | the value is unspecified ([expr.static.cast]/10) | the behavior is undefined | [CWG 1766](https://cplusplus.github.io/CWG/issues/1766.html) |

   The usual arithmetic conversions ([expr]/9 and /11) and the integral promotions read the same.

### iii. Where the source notes differ from the standard

<!-- 【你的材料】the pages named in the first column. 【外部补充】the clauses named in the third column; the table keeps your wording and puts the standard beside it -->

   The notes are kept as they were; this table only puts the standard beside them.

| Source | What it says | What the standard says |
|---|---|---|
| Primer 4.1 | "Other than four operator(&&, \|\|, ? :, =), all other operator will not specify evaluation order" | The four are `&&`, `\|\|`, `?:` and `,` ([expr.log.and]/1, [expr.log.or]/1, [expr.cond]/1, [expr.comma]/1). `=` is not one of them in C++11. In C++17 it is, and so are the compound assignments, `<<`, `>>`, `[]`, `.*`, `->*`, the function expression of a call and the allocation in a `new` expression (Note ii). |
| Primer 4.1 | "It is an error for an expression to refer to and change the same object. Expressions that do so have undefined behavior." | Only when the two are unsequenced ([intro.execution]/15). `i = i + 1` refers to `i` and changes it and is well-defined. |
| Primer 4.5 | `*beg = toupper(*beg++);` "this assignment is undefined" | True in C++11, false since C++17 (Note ii). |
| Primer 4.5 | "Two forms all have right Associativity" | The grammar groups the postfix `++` and `--` with the other postfix operators, from left to right, and the prefix ones from right to left. |
| Primer 4.11 | "dynamic_cast, always used for conversion from base class type pointer to inherited class type pointer" | It also does upcasts, cross-casts and casts to `void*`, works on references, and needs a polymorphic source type except for an upcast ([expr.dynamic.cast]/1, /5 to /7). |
| Cherno, Cast | `const_cast` removes "const, volatile and `__unaligned`" | `__unaligned` is a Microsoft extension. The standard's `const_cast` adds or removes `const` and `volatile` ([expr.const.cast]/1). |
| Cherno, Cast | `reinterpret_cast` "can convert any type of pointer" | It also converts between pointers and integers, a function pointer and an object pointer only conditionally ([expr.reinterpret.cast]/8), and it never removes `const` ([expr.reinterpret.cast]/2). |
| Cherno, type pun | `int a = 1; double b = *(double*)(&a);` as type punning, and "union can be used very well" for it | Undefined: it reads a `double` through an lvalue of another type ([basic.lval]/10) from an object that is usually smaller. Reading an inactive union member is undefined in ISO C++ as well ([class.union]/1); the [GCC manual](https://gcc.gnu.org/onlinedocs/gcc/Optimize-Options.html) says GCC supports it as an extension. The portable way is to copy the bytes with `memcpy` (`std::bit_cast` since C++20). The object-layout note (N6, planned) is the place for the full discussion. |
| Primer 4.11 | "we can use static_cast to convert void \* to (not suit for const void\*) any type only, other pointer type conversions other than situations above are not allowed. If we want to convert them, we only could use old-style conversion type" | The first half holds: `static_cast` from `const void*` gives a pointer to `const T`, not to `T`, because it would cast away `const` ([expr.static.cast]/13). The second half does not: `reinterpret_cast` converts between object pointer types ([expr.reinterpret.cast]/7), `const_cast` changes `const` and `volatile` at any pointer level ([expr.const.cast]/3), and the old-style cast is only another spelling of these ([expr.cast]/4). |
| Primer 19.2 | `dynamic_cast<type&&>(e)`, "must be a rvalue" | `e` has to be an expression of a complete class type, and the result is an xvalue ([expr.dynamic.cast]/2; a glvalue in N4659). An lvalue is accepted: this compiles with both compilers in every mode. |

   TCPL has one more difference of its own: §10.5.2.3 calls `int* p = (1+2)*(2*(1-1));` "OK, but weird". That is the C++11 wording, where any integral constant expression with the value zero is a null pointer constant. Since [CWG 903](https://cplusplus.github.io/CWG/issues/903.html) only an integer literal with the value zero is, and g++ 11.4 and clang 14 reject the line in every mode.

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
  - [over.ics.scs](https://timsong-cpp.github.io/cppwp/n3337/over.ics.scs), [over.ics.rank](https://timsong-cpp.github.io/cppwp/n3337/over.ics.rank): the ranks
  - [dcl.init.list](https://timsong-cpp.github.io/cppwp/n3337/dcl.init.list): /3 a required narrowing conversion makes the program ill-formed, /7 the narrowing conversions
  - [expr.static.cast](https://timsong-cpp.github.io/cppwp/n3337/expr.static.cast), [expr.dynamic.cast](https://timsong-cpp.github.io/cppwp/n3337/expr.dynamic.cast), [expr.const.cast](https://timsong-cpp.github.io/cppwp/n3337/expr.const.cast), [expr.reinterpret.cast](https://timsong-cpp.github.io/cppwp/n3337/expr.reinterpret.cast), [expr.cast](https://timsong-cpp.github.io/cppwp/n3337/expr.cast), [expr.type.conv](https://timsong-cpp.github.io/cppwp/n3337/expr.type.conv): the casts
  - [basic.fundamental](https://timsong-cpp.github.io/cppwp/n3337/basic.fundamental), [lex.icon](https://timsong-cpp.github.io/cppwp/n3337/lex.icon), [basic.lval](https://timsong-cpp.github.io/cppwp/n3337/basic.lval), [class.union](https://timsong-cpp.github.io/cppwp/n3337/class.union): the types, the literals, the aliasing rule
- C++ standard (N4659, the C++17 draft), for the changes in Note ii: [intro.execution](https://timsong-cpp.github.io/cppwp/n4659/intro.execution), [expr.ass](https://timsong-cpp.github.io/cppwp/n4659/expr.ass), [expr.shift](https://timsong-cpp.github.io/cppwp/n4659/expr.shift), [expr.sub](https://timsong-cpp.github.io/cppwp/n4659/expr.sub), [expr.mptr.oper](https://timsong-cpp.github.io/cppwp/n4659/expr.mptr.oper), [expr.call](https://timsong-cpp.github.io/cppwp/n4659/expr.call), [expr.new](https://timsong-cpp.github.io/cppwp/n4659/expr.new), [over.match.oper](https://timsong-cpp.github.io/cppwp/n4659/over.match.oper), [conv.rval](https://timsong-cpp.github.io/cppwp/n4659/conv.rval), [conv.fctptr](https://timsong-cpp.github.io/cppwp/n4659/conv.fctptr)
- Papers: [P0145R3](https://wg21.link/p0145r3), refining expression evaluation order; [P0002R1](https://wg21.link/p0002r1), removing `operator++` for `bool`; [P0012R1](https://wg21.link/p0012r1), `noexcept` in the type system; [P0135R1](https://wg21.link/p0135r1), temporary materialization

## Appendix: a GPT explanation of the Key concepts table

This is GPT's row-by-row explanation of the table in How i, in Chinese. The question that came with it is not included, and the text is kept exactly as it was pasted.

````text
这张表不是在讲一个完整的知识点，而是在整理分析 C++ 表达式时需要区分的几组概念。它把结构、求值和类型转换放在了一张表里，所以第一次看会觉得概念之间联系不明显。

我建议先抓住三个问题：
1. 表达式怎么组织？ —— 运算符优先级、结合性决定分组。
2. 表达式怎么执行？ —— 哪些操作先求值，哪些操作有先后关系，求值会不会改变状态。
3. 表达式的类型如何匹配？ —— 是否发生隐式转换、显式转换，以及具体采用哪种转换。
下面逐行解释。
一、Structure：表达式是怎样分组的？
1. Grouping（分组）
原文：
which operands an operator takes; decided by precedence and associativity

这里的 grouping 指：一个表达式按照运算符的优先级和结合性，解析成什么样的结构。

看这个例子：
i & mask == 0


== 的优先级高于 &，所以它被解析为：
i & (mask == 0)


而不是：
(i & mask) == 0


这两种分组的计算含义完全不同。

如果你的本意是判断 i 和 mask 按位与的结果是否为零，就应该写：
(i & mask) == 0


这里有两个容易混淆的词：
- Precedence（优先级）：不同运算符之间，谁先结合。
- Associativity（结合性）：同一优先级的运算符之间，如何分组。
例如：
a - b - c


减法具有左结合性，所以分组为：
(a - b) - c


特别注意：分组不等于求值顺序。

优先级和结合性决定表达式的语法结构，不直接决定操作数先后执行的顺序。这正是下一行要讲的内容。
二、Evaluation：表达式是怎样求值的？
2. Order of evaluation（求值顺序）
原文：
which operand is evaluated first; independent of grouping

意思是：表达式中的操作数，究竟按照什么顺序求值。

看这个例子：
f() + g() * h()


按照运算符优先级，它的分组是：
f() + (g() * h())


这只说明 g() * h() 是加法的一个子表达式。

它不意味着必须先调用 g() 和 h()，然后才调用 f()。

例如，完全可能先执行：
h();
f();
g();


也可能先执行：
g();
h();
f();


这些函数的执行顺序不能仅凭运算符优先级推断。

这里还有一个小细节：乘法结果必须在加法结果计算之前得到，但这不意味着乘法的两个操作数必须先于加法的另一个操作数完成求值。

所以这句话真正想强调的是：

表达式的分组决定计算结构，求值顺序决定操作数实际何时执行，两者是不同的问题。
3. Value computation and side effect（值计算与副作用）
原文：
evaluating an expression computes a value and may change the state

这里是在解释：一次表达式求值可能包含两类事情。

第一类：Value computation（值计算）

计算表达式的值，或者确定它所指代的对象或函数。

第二类：Side effect（副作用）

改变程序状态，或者产生其他标准定义的副作用。

例如：
int i = 10;
int j = i++;


i++ 有两件事情：
部分    作用
Value computation    得到自增前的值 10
Side effect    将 i 增加到 11
所以最后：
j == 10;
i == 11;


原文还列出了其他副作用：
- 修改对象；
- 读取 volatile 对象；
- 调用标准库 I/O 函数。
这里不要把副作用理解得过于狭窄，它并不只是修改变量。读取 volatile 对象和执行 I/O 也属于标准所定义的副作用。

这一行的目的，是让你知道：分析求值顺序时，不能只关注最终算出来的值，还要关注副作用发生的时间。
4. Sequenced before（先于关系）
这是整个表格里最重要、也最值得理解的概念。

原文：
A is sequenced before B: A is complete before B starts.

它表示：

A 的求值先于 B 的求值完成。

C++ 用这个关系来描述不同求值之间的先后约束。

有三种情况：
关系    含义    是否可能重叠
Sequenced before    A 一定先于 B    不会
Unsequenced    A 和 B 之间没有先后约束    可能
Indeterminately sequenced    A、B 一定有先后，但不知道谁先    不会
用一个简单的例子理解：
int i = 0;
i = i + 1;


这条表达式内部存在多个求值，不能简单地把它理解成所有操作同时发生。

而下面这个例子：
i + i++


两个操作数分别涉及：
i       // 读取 i 的值
i++     // 读取 i 的值，并修改 i


对于内置 +，两个操作数的求值没有先后关系，因此它们是 unsequenced。

其中，i++ 对 i 的修改与另一操作数对 i 的读取之间没有先后约束，违反了同一内存位置上的求值规则，所以行为未定义（Undefined Behavior）。

这里要记住：

Unsequenced 不只是“不知道谁先”，它与 indeterminately sequenced 有本质区别。
- Indeterminately sequenced：一定有一个先、一个后，只是不指定具体顺序。
- Unsequenced：标准没有建立两者之间的先后关系。
原文这句话：
the bodies of two function calls in one expression are indeterminately sequenced

是说两个函数体的执行不会交错，但具体哪个函数体先执行不确定。

这句话本身有依据，不过很容易引起误解：它说的是函数体的执行，不是说函数调用的所有部分，包括实参求值，都一定是 indeterminately sequenced。

例如，在 C++11/14 中：
void f(int, int);

int i = 0;
f(i++, i++);  // undefined behavior


两个实参表达式的求值是 unsequenced，因此会产生未定义行为。尽管两个函数体的执行不会交错，也不能据此推断两个实参的求值有先后关系。

到了 C++17，函数实参之间的求值规则有所改变：不同实参的求值变成 indeterminately sequenced，但具体先后顺序仍未指定。

所以这行最好结合 C++ 版本理解。标准依据可以看 N3337（C++11 草案）[intro.execution] 和 N4659（C++17 草案）[intro.execution]。
timsong-cpp.github.io+1

三、Conversion：表达式的类型如何匹配？
前面讲的是表达式的结构和执行过程。接下来三行转向另一个问题：

当一个表达式的类型与某个操作所需要的类型不同时，C++ 如何处理？
5. Implicit and explicit conversion（隐式转换与显式转换）
这行讲的是：转换由谁发起，是否需要程序员明确写出来。

例如：
int i = 2.7;


这里 2.7 的类型是 double，而 i 的类型是 int。

编译器根据初始化规则，自动执行 double 到 int 的转换。这是隐式转换（implicit conversion）。

另一种写法：
int i = static_cast<int>(2.7);


程序员通过 static_cast 明确要求进行转换，这是显式转换（explicit conversion）。

两者的区别主要是：
- 隐式转换：由语言规则决定是否需要转换，程序员不必写出转换操作。
- 显式转换：程序员明确要求进行转换，例如使用 static_cast。
这里要注意，显式转换不等于只能通过 static_cast 实现。C++ 还有其他显式转换形式。
6. Promotion and conversion（提升与转换）
这一行最容易和上一行混淆。

上一行讨论的是：
转换是隐式发生的，还是程序员显式要求的？

这一行讨论的是：
在标准转换中，这次转换属于哪一种级别？

C++ 标准转换（standard conversion）中，数值转换有不同的等级，主要包括：
- Promotion（提升）
- Conversion（普通转换）
Promotion 是一种特殊的标准转换，通常具有保留原值的特点。

例如：
short s = 10;
int i = s;


short 转换为 int 是整数提升（integral promotion）。

为什么需要提升？

因为 C++ 许多运算都会先将较小的整数类型提升为 int 或 unsigned int，再进行运算。

例如：
short a = 10;
short b = 20;

auto c = a + b;  // c 的类型是 int


这里 a 和 b 都先进行整数提升，然后进行加法。

而：
double d = 2.7;
int i = d;


double 到 int 属于普通转换（conversion），不是 promotion。

它会丢弃小数部分，可能造成信息损失。

所以原文：
a promotion keeps the value ... a conversion ... may lose information

主要是想让你认识到：提升和普通转换是标准转换中的不同类别，提升通常不会改变原值，而普通转换可能损失信息。

不过，最好不要把 promotion 和 conversion 理解为“转换”和“非转换”的对立关系。Promotion 本身也是一种 conversion，只是它的标准转换等级叫 Promotion。
7. Contextual conversion to bool（上下文转换为 bool）
这行非常重要，尤其是理解 explicit operator bool 时。

先看一个例子：
std::cin


std::cin 并不是 bool 类型，而是 std::istream 类型。

但我们可以写：
if (std::cin) {
    // ...
}


为什么可以？

因为 if 的条件要求一个 bool 值，C++ 在这个上下文中允许进行 contextual conversion to bool。

例如，标准库流类型提供了类似这样的转换函数：
explicit operator bool() const;


注意这里有 explicit。

一般情况下，显式转换函数不能参与普通的隐式转换。但在特定的上下文转换为 bool 的场景中，显式转换函数也可以被考虑。

原文用下面这个表达式描述判断条件：
bool t(e);


这里不是让你真的创建一个变量，而是标准用来判断某个表达式 e 能不能进行上下文转换的规则。

如果下面的直接初始化是合法的：
bool t(e);


那么在要求上下文转换为 bool 的地方，e 就可以使用这种转换。

例如：
if (std::cin) { }
while (std::cin) { }

bool b = !std::cin;


这里还有一个重要限定：

!、&&、|| 指的是内置逻辑运算符需要的上下文转换。如果选择的是重载的逻辑运算符，就要按照重载运算符的规则分析，不能一概而论。

另外，原文列出的上下文并不完整。C++11 中，static_assert 的条件和 noexcept 说明符中的表达式也涉及上下文转换为 bool。
cppreference.com+1

四、整张表应该怎样理解？
我把 Claude 的表格重新归纳一下：
分类    概念    你需要回答的问题
Structure    Grouping    表达式被解析成什么结构？
Evaluation    Order of evaluation    操作数按照什么顺序求值？
Evaluation    Value computation and side effect    求值产生什么值？是否产生副作用？
Evaluation    Sequenced before    不同求值之间有什么先后约束？
Conversion    Implicit and explicit conversion    转换是由语言自动进行，还是由程序员明确要求？
Conversion    Promotion and conversion    标准转换属于提升还是普通转换？
Conversion    Contextual conversion to bool    在要求 bool 的特定上下文中，如何将表达式转换为 bool？
我觉得这张表的整体思路是合理的，但有两个地方值得修改：

第一，Grouping 的定义不够准确。

原文的：
which operands an operator takes

容易让人误以为是在说运算符有几个操作数。建议改成：
how operands are grouped into subexpressions; determined by operator precedence and associativity.

也就是：操作数如何组合成子表达式，由优先级和结合性决定。

第二，Sequenced before 的函数调用例子需要限定标准版本和具体对象。

建议明确区分函数体执行与函数实参求值，否则容易误认为函数调用中的所有操作都是 indeterminately sequenced。
五、我的建议：不要把这张表当成需要背诵的知识清单
它更适合用作一个分析表达式的概念索引。

例如，拿这个表达式：
int i = 10;
int result = i++ + 2.7;


你可以依次问：
1. Grouping：表达式如何分组？这里是 (i++) + 2.7。
2. Order of evaluation：两个操作数有没有先后顺序？内置 + 的两个操作数没有规定先后。
3. Value computation：i++ 的结果是旧值 10。
4. Side effect：i 被增加到 11。
5. Sequencing：两个操作数之间没有先后关系，但这里没有对同一对象产生冲突的未排序副作用。
6. Implicit conversion：i++ 的结果是 int，与 double 相加时，int 会转换为 double。
7. Promotion and conversion：这里涉及的是整数到浮点数的普通标准转换，不是整数提升。
8. Contextual conversion to bool：这个表达式没有处在要求 bool 的上下文中，因此不涉及这一项。
这才是这张表真正有用的地方：当你分析一个复杂表达式时，可以用这些概念把问题拆开，而不是把优先级、求值顺序、类型转换混在一起考虑。

对于你的 C++ 笔记，我建议保留这张表，但把它定位为术语总览，不要在这里展开所有规则。 后面分别在表达式、求值顺序、标准转换等主题中详细解释即可。
````
