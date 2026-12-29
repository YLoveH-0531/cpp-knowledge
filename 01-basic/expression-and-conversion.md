# Expressions and Type Conversions

## Why

<!-- 【你的材料】P04-01 (what an expression is, grouping, order of evaluation); P04-11 (implicit and explicit conversions). 【外部补充】TCPL 4th ed. §10.1, §10.3, §10.5 (Stroustrup's view, not rules of the standard) -->

Everything a program computes is computed by evaluating expressions: an assignment is an expression, a function call is an expression, and so is the construction of an object (TCPL §10.1). To predict the result of an expression several questions need an answer (What lists six), among them which operands each operator takes, in what order the operands are evaluated and the side effects happen, what type and value category the result has, and which conversions are applied on the way. The syntax of expressions does not depend on the operand types (TCPL §10.3), so built-in and user-defined types are used alike. The price is two sets of rules that are easy to get wrong. The order of evaluation is often left unspecified, so that a compiler can generate better code. A program that depends on that order may give different results with different compilers, and a program in which two unsequenced evaluations conflict on one object has undefined behavior. The implicit conversions came from C, and some of them quietly change the value: "In my opinion, too many conversions are allowed" (TCPL §10.5.2). C++ added two tools to hold them back: brace initialization, which rejects the value-changing ones, and named casts, which make the conversions that are still wanted visible in the source. A class adds conversions of its own through its constructors and conversion functions, and `explicit` keeps those from happening silently.

## What

<!-- 【你的材料】P04-01 1 to 3 (definition, operator kinds, overloading); P04-02 to P04-10 (the four attributes of each operator group). 【外部补充】[expr]/1, [expr]/2, [over.oper]/6; N4659 [over.match.oper]/2 and [expr.call]/5; cppreference "Operator precedence" (precedence and associativity are compile-time, order of evaluation is run-time) -->

An **expression** is a sequence of operators and operands that specifies a computation ([expr]/1). Evaluating it can yield a result and can cause side effects. An operator is unary, binary or ternary (`?:`), except the function call operator, which takes any number of operands.

Two levels have to be kept apart. The rules of the language fix the structure and the meaning of an expression before the program runs: how the operators group their operands, which conversions apply, and what type and value category the result has. The evaluation happens when the program runs: the parts are evaluated and the side effects take place. The rules only constrain that order: they say which evaluations are sequenced before which, and where they say nothing the order is left open (How iii). Conversions belong to both levels: the rules decide which ones apply, and they are carried out during the evaluation. Six questions help analyze an expression. They come in an order for thinking, not in the order of the phases of a compiler: when an operand has a class type, question 2 already needs the answer to question 3, because overload resolution compares the conversions of the operands, and question 4 follows from both.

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

### i. Key concepts

<!-- 【你的材料】P04-01 4 (grouping and order); P04-11 1.a, 1.b (promotion, `bool`); P02-01 2.2.2. 【外部补充】[intro.execution]/12, /13; [conv]/3; [basic.lval]/1; TCPL §10.3.3. 【为连贯补充】the Conversion rows from Standard and user-defined conversion on, and the table that crosses request and mechanism: they tie the terms to How iv and v -->

   The terms below belong to the questions of What: Grouping to question 1, Type and value category to question 4, the Conversion rows to question 3, the Evaluation rows to questions 5 and 6. The Conversion rows are not a flat list of kinds of conversion. They answer different questions, and the table follows their nesting: who requests a conversion (implicit or explicit), what does the work (standard or user-defined), how overload resolution sees it (an implicit conversion sequence, graded by rank), and three rules that cut across the others (contextual conversion to `bool`, the usual arithmetic conversions, narrowing). The Evaluation rows nest as well: an evaluation consists of value computations and side effects, the order of evaluation asks which evaluation comes first, and the standard states the answer with the relation sequenced before.

   | Area | Term | Meaning | Example |
   |---|---|---|---|
   | Structure | Grouping | how operands are grouped into subexpressions; determined by operator precedence and associativity | `i & mask == 0` groups as `i & (mask == 0)` |
   | Structure | Type and value category | every expression has a type and a value category, and the rule of its operator decides both for the result (How ii, item 4) | `a + b` for two `short` is a prvalue of type `int` |
   | Evaluation: part | Value computation and side effect | evaluating an expression computes a value and may change the state: modify an object, read a `volatile` object, call a library I/O function ([intro.execution]/12) | `i++`: the value is the old `i`, the side effect is the increment |
   | Evaluation: order | Order of evaluation | which of two evaluations comes first, for example which operand of an operator; grouping does not decide it, and the standard states it with the relation below | `f() + g() * h()` groups as `f() + (g() * h())`, yet the three calls can happen in any order |
   | Evaluation: relation | Sequenced before | A is sequenced before B: A is complete before B starts. If neither is before the other they are unsequenced and may overlap; if one is before the other but it is unspecified which, they are indeterminately sequenced and cannot overlap ([intro.execution]/13) | the bodies of two function calls in one expression are indeterminately sequenced; `i` and `i++` in `i + i++` are unsequenced |
   | Conversion: request | Implicit and explicit conversion | an implicit conversion is applied by the compiler where the context needs another type; an explicit conversion is requested by the programmer, and a cast is one way to write it | `int i = 2.7;` converts implicitly; `static_cast<int>(2.7)` is an explicit conversion written as a cast |
   | Conversion: mechanism | Standard and user-defined conversion | a standard conversion has built-in meaning and is one of those listed in [conv] (iv.1); a user-defined conversion is the call of a converting constructor or a conversion function of a class (iv.2). Either can be implicit, and an explicit conversion can ask for either | `short` to `double`; `Number` to `int` through `operator int` |
   | Conversion: sequence | Implicit conversion sequence | what overload resolution forms for each argument-parameter pair of each candidate function: a standard conversion sequence, a user-defined conversion sequence (standard, user-defined, standard) or an ellipsis conversion sequence, better in that order ([over.best.ics]/1 to /3, [over.ics.rank]/2; iv.3) | `int` to `long`; `int` to `Box` through `Box(int)` |
   | Conversion: rank | Promotion and conversion | the ranks of a standard conversion besides Exact Match, which overload resolution compares (iv.1). A promotion keeps the value (the integral promotions, and `float` to `double`); a conversion is a standard conversion of rank Conversion (integral, floating-point, floating-integral, pointer, pointer-to-member, boolean) and may lose information | `short` to `int` is a promotion; `double` to `int` is a conversion |
   | Conversion: rule | Contextual conversion to `bool` | the conversion that the conditions of `if`, `while`, `for` and `do`, the operands of `!`, `&&` and `\|\|`, the first operand of `?:`, the condition of `static_assert` and the constant expression of a `noexcept` specification require. It is well-formed when `bool t(e);` is, so an `explicit operator bool` counts too ([conv]/3; iv.5) | `if (std::cin)` |
   | Conversion: rule | Usual arithmetic conversions | the rule that brings both operands of a binary operator to a common type, made of promotions and standard conversions (iv.4) | `short + double` converts the `short` to `double` |
   | Conversion: rule | Narrowing conversion | a standard conversion that may change the value; in list-initialization it is an error (iv.6) | `int{3.5}` |

   Request and mechanism are two independent questions, and the table crosses them. `dynamic_cast`, `const_cast` and `reinterpret_cast` have rules of their own and are not in it (v):

   | | Standard conversion | User-defined conversion |
   |---|---|---|
   | Implicit | `double d = 1;` | `Box b = 1;` with a constructor `Box(int)` |
   | Explicit | `static_cast<int>(2.7)` | `static_cast<Box>(1)`, which also works when `Box(int)` is `explicit` |

### ii. Expression structure and semantics

<!-- 【你的材料】P04-01 4 (grouping); P04-02 to P04-10 (operands and result of each group); P04-11 1.a, 1.d (conversions of operands). 【外部补充】[expr]/2, /8, /9; cppreference "Operator precedence" -->

   These rules are applied before the program runs. They decide what an expression means, not yet in what order its parts are evaluated. The four items answer questions 1 to 4 of What.

   1. **Grouping.** Precedence says which operator takes its operands first. For operators of equal precedence the associativity decides: `a = b = c` is `a = (b = c)` and `a - b - c` is `(a - b) - c`. Parentheses override both. The standard lists no precedence levels; they follow from its grammar. Overloading changes neither. Associativity only says how operators of the same precedence group; it does not say which operand is evaluated first (How iii).
   2. **Operator and requirements.** First, which operator is meant. If no operand has a class or enumeration type, it is the built-in one. If an operand has such a type and the operator can be overloaded, overload resolution chooses among the operator functions the program declares and the built-in candidates, and a user-defined conversion may be needed to bring a class operand to a type that a built-in candidate accepts ([over.match.oper]/1, /2). The operators `.`, `.*` and `::` cannot be overloaded and are always built in. `?:` cannot be overloaded either, but when its second and third operands have class or enumeration type, the rules for overloaded operators decide which conversions they undergo ([over.match.oper]/1). When a class declares an `operator+` for itself and also a conversion function to `int`, `a + b` calls the `operator+`: its arguments need no conversion at all (iv.3; [over.match.oper]/6). Then each operator says what it needs from its operands and what it yields. The table in vi.1 gives it for the built-in operators, and [value-category.md](../07-language-mechanics/value-category.md) gives the categories in detail. For an overloaded operator these requirements are replaced by the rules of a function call ([expr]/2): an operand only has to fit the parameter it initializes, and the type and the value category of the result come from the declaration of the function. For example, the left operand of the built-in `=` has to be a modifiable lvalue, while the `operator=` of a class without a `&` qualifier can be called on a temporary.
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

## Example

<!-- 【为连贯补充】the program; its sections repeat How iii (item 2), iv.4, iv.6 and v, and section 5 runs the two expressions of What and the ranking of How iv.3. -->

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

struct Number {
    operator int() const { std::puts("Number::operator int"); return 41; }
};

struct Box { Box(int) {} };
void pick(long) { std::puts("pick(long)"); }
void pick(Box) { std::puts("pick(Box)"); }

int main() {
    // 1. Guaranteed orders: && skips its right operand, the comma operator goes left to right
    if (f(0) && f(1)) {}
    int r = (f(2), f(3));
    std::printf("-> r=%d\n", r);

    // 2. The signed operand becomes unsigned
    int minus_one = -1;
    std::printf("minus_one + 0u == UINT_MAX: %d\n", minus_one + 0u == std::numeric_limits<unsigned>::max());

    // 3. '=' accepts a narrowing conversion silently (the brace forms are rejected, see How iv.6)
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

    // 5. The two expressions of What, and the ranking of conversion sequences (How iv.3)
    short a = 10;
    double b = 2.5;
    Number num;
    static_assert(std::is_same<decltype((a + b)), double>::value, "a + b is a prvalue of type double");
    static_assert(std::is_same<decltype((num + 1)), int>::value, "num + 1 is a prvalue of type int");
    auto sum = a + b;                         // a is read, then converted to double
    int total = num + 1;                      // Number::operator int runs, then the built-in +
    std::printf("a + b = %.1f, num + 1 = %d\n", sum, total);
    pick(1);                                  // int to long is a standard conversion, int to Box a user-defined one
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
Number::operator int
a + b = 12.5, num + 1 = 42
pick(long)
```

Verifies:

- `f(1)` is not called: `&&` skips its right operand when the left one is `0`. `f(2)` comes before `f(3)`: the comma operator evaluates its left operand first.
- The `static_assert`s hold: `char + char` is `int`, mixed `int` and `unsigned` gives `unsigned`, and `?:` with two arithmetic operands converts them like the arithmetic operators do. `-1` plus `0u` equals `UINT_MAX`.
- `int truncated = d;` compiles and gives 2: `=` accepts the narrowing.
- `static_cast<int>(-2.9)` truncates toward zero. `dynamic_cast` gives a null pointer for the object that is not a `Derived` and throws for the reference. The `const_cast` write is allowed because `n` is not a const object, and the pointer survives a round trip through an integer.
- `decltype((a + b))` is `double` and `decltype((num + 1))` is `int`, both without a reference: the two expressions are prvalues. The sum `a + b` is 12.5, so `a` was converted to `double`.
- `Number::operator int` runs once, while `num + 1` is evaluated, and the sum is 42: the class takes part in the built-in `+` through its conversion function.
- `pick(1)` calls `pick(long)`: a standard conversion sequence is better than a user-defined one, although `int` to `long` has the rank Conversion.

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
  - [over.best.ics](https://timsong-cpp.github.io/cppwp/n3337/over.best.ics), [over.ics.scs](https://timsong-cpp.github.io/cppwp/n3337/over.ics.scs), [over.ics.user](https://timsong-cpp.github.io/cppwp/n3337/over.ics.user), [over.ics.ellipsis](https://timsong-cpp.github.io/cppwp/n3337/over.ics.ellipsis), [over.ics.rank](https://timsong-cpp.github.io/cppwp/n3337/over.ics.rank): the implicit conversion sequences, their ranks and their order
  - [class.conv](https://timsong-cpp.github.io/cppwp/n3337/class.conv), [class.conv.ctor](https://timsong-cpp.github.io/cppwp/n3337/class.conv.ctor), [class.conv.fct](https://timsong-cpp.github.io/cppwp/n3337/class.conv.fct), [over.match.oper](https://timsong-cpp.github.io/cppwp/n3337/over.match.oper): user-defined conversions and `explicit`, and operators with class operands
  - [dcl.init](https://timsong-cpp.github.io/cppwp/n3337/dcl.init): /15 direct-initialization. [iostate.flags](https://timsong-cpp.github.io/cppwp/n3337/iostate.flags): the `explicit operator bool` of `basic_ios`
  - [dcl.init.list](https://timsong-cpp.github.io/cppwp/n3337/dcl.init.list): /3 a required narrowing conversion makes the program ill-formed, /7 the narrowing conversions
  - [expr.static.cast](https://timsong-cpp.github.io/cppwp/n3337/expr.static.cast), [expr.dynamic.cast](https://timsong-cpp.github.io/cppwp/n3337/expr.dynamic.cast), [expr.const.cast](https://timsong-cpp.github.io/cppwp/n3337/expr.const.cast), [expr.reinterpret.cast](https://timsong-cpp.github.io/cppwp/n3337/expr.reinterpret.cast), [expr.cast](https://timsong-cpp.github.io/cppwp/n3337/expr.cast), [expr.type.conv](https://timsong-cpp.github.io/cppwp/n3337/expr.type.conv): the casts
  - [basic.fundamental](https://timsong-cpp.github.io/cppwp/n3337/basic.fundamental), [lex.icon](https://timsong-cpp.github.io/cppwp/n3337/lex.icon), [basic.lval](https://timsong-cpp.github.io/cppwp/n3337/basic.lval), [class.union](https://timsong-cpp.github.io/cppwp/n3337/class.union): the types, the literals, the aliasing rule
- C++ standard (N4659, the C++17 draft), for the changes in Note ii: [intro.execution](https://timsong-cpp.github.io/cppwp/n4659/intro.execution), [expr.ass](https://timsong-cpp.github.io/cppwp/n4659/expr.ass), [expr.shift](https://timsong-cpp.github.io/cppwp/n4659/expr.shift), [expr.sub](https://timsong-cpp.github.io/cppwp/n4659/expr.sub), [expr.mptr.oper](https://timsong-cpp.github.io/cppwp/n4659/expr.mptr.oper), [expr.call](https://timsong-cpp.github.io/cppwp/n4659/expr.call), [expr.new](https://timsong-cpp.github.io/cppwp/n4659/expr.new), [over.match.oper](https://timsong-cpp.github.io/cppwp/n4659/over.match.oper), [conv.rval](https://timsong-cpp.github.io/cppwp/n4659/conv.rval), [conv.fctptr](https://timsong-cpp.github.io/cppwp/n4659/conv.fctptr)
- Papers: [P0145R3](https://wg21.link/p0145r3), refining expression evaluation order; [P0002R1](https://wg21.link/p0002r1), removing `operator++` for `bool`; [P0012R1](https://wg21.link/p0012r1), `noexcept` in the type system; [P0135R1](https://wg21.link/p0135r1), temporary materialization
这段话其实在解释三个容易混淆的问题：

1. Cast 表格中的 `Checked`（编译期/运行期检查）究竟是什么意思？
2. `static_cast` 和其他 cast 与隐式转换是什么关系？
3. 为什么推荐 `T{e}` 和命名 cast，而不是随意使用 C-style cast？

它们共同想表达的是：**不同的转换写法有不同的适用规则和安全保障，不能只看转换能否编译，还要看转换结果是否安全。**

## **一、第一段：Checked 到底是什么意思？**

> The column Checked says when a rule of the language can reject the conversion, not whether its result is safe to use.

这里的 Checked 是指：语言规则在什么时候检查这次转换是否合法。

它不是在说转换结果是否安全。

例如：

```cpp
struct Base {
    virtual ~Base() = default;
};

struct Derived : Base {};

Base* p = nullptr;

Derived* d = static_cast<Derived*>(p);
```

这段代码可以通过编译，因为 `static_cast` 允许从基类指针转换为派生类指针（满足相应条件）。

但假如 `p` 实际指向的不是 `Derived` 对象，后续通过 `d` 访问对象就可能产生未定义行为。

所以：

- Compile-time check：编译器检查转换形式是否符合规则。
- Runtime check：程序运行时检查转换条件是否成立。
- Safe to use：转换结果是否真的可以按照目标类型使用。

这三个概念不能混为一谈。

再看 `dynamic_cast`：

```cpp
Base* p = new Base;
Derived* d = dynamic_cast<Derived*>(p);

if (d == nullptr) {
    // 转换失败
}
```

这里 `dynamic_cast` 在运行期检查对象是否能够转换为 `Derived`。失败时，指针转换返回 `nullptr`。

但有一个例外：

> A dynamic_cast upcast needs no run-time check and no polymorphic type, because it is equivalent to the implicit conversion.

Upcast 就是从派生类向基类转换：

```cpp
Derived* d = nullptr;
Base* b = dynamic_cast<Base*>(d);
```

这不需要运行期检查，也不要求基类具有虚函数。

因为它本质上与普通的隐式派生类到基类转换相同：

```cpp
Base* b = d;
```

所以作者想提醒你：不要看到 `dynamic_cast` 就认为一定需要运行期检查。

## **二、第二段：static_cast 和隐式转换是什么关系？**

> `static_cast<T>(e)` is well-formed when `T t(e);` is ([expr.static.cast]/4)

这句话是整段中最重要的部分。

它的意思是：

**如果下面这种直接初始化是合法的，那么通常也可以使用&#x20;**`static_cast`**&#x20;完成对应的转换。**

```cpp
T t(e);
```

例如：

**情况 A：普通标准转换**

```cpp
double d = 3.14;

int a(d);                       // 直接初始化，允许
int b = static_cast<int>(d);    // static_cast，也允许
```

两种方式都完成了 `double` 到 `int` 的转换。

**情况 B：显式转换构造函数**

```cpp
struct Box {
    explicit Box(int);
};

Box a(10);                       // OK：直接初始化
Box b = static_cast<Box>(10);    // OK：static_cast
Box c = 10;                      // Error：不允许隐式转换
```

为什么 `static_cast` 能使用 `explicit` 构造函数？

因为这里采用的是直接初始化的规则，而直接初始化允许使用 `explicit` 构造函数。

**情况 C：显式转换函数**

```cpp
struct Number {
    explicit operator int() const {
        return 42;
    }
};

Number n;

int a = static_cast<int>(n);     // OK
int b = n;                       // Error
```

同样，`static_cast` 可以明确请求使用显式转换函数。

所以原文：

> it can use the standard conversions and the converting constructors and conversion functions, explicit ones included

讲的就是这件事：

`static_cast` 可以利用标准转换，也可以利用用户定义转换，包括 `explicit` 构造函数和转换函数。

标准依据是 [N3337 \[expr.static.cast\]/4](https://timsong-cpp.github.io/cppwp/n3337/expr.static.cast?utm_source=chatgpt.com)。

[image](https://www.google.com/s2/favicons?domain=https://timsong-cpp.github.io\&sz=32)

timsong-cpp.github.io



### **还有一个额外能力：逆向标准转换**

> and it adds the inverses of most standard conversions ([expr.static.cast]/7).

这里的意思是：除了直接初始化能够进行的转换，`static_cast` 还允许显式执行大部分标准转换的反向转换。

例如，正常情况下：

```cpp
int n = 10;
void* p = &n;     // int* → void*，隐式转换
```

反过来：

```cpp
void* p = &n;
int* q = static_cast<int*>(p);  // void* → int*
```

`void*` 到对象指针的转换可以通过 `static_cast` 显式完成，但不能这样隐式完成：

```cpp
void* p = &n;
int* q = p;       // Error
```

另一个典型例子是继承关系：

```cpp
struct Base {
    virtual ~Base() = default;
};

struct Derived : Base {};

Derived d;
Base* b = &d;                         // 隐式向上转换
Derived* p = static_cast<Derived*>(b); // 显式向下转换
```

这里 `static_cast` 允许执行从 `Base*` 到 `Derived*` 的转换，但不会检查 `b` 是否真的指向 `Derived` 对象。

如果不满足对象关系要求，使用转换后的指针会导致未定义行为。

注意：并不是所有标准转换的逆向操作都能用 `static_cast`，标准明确列出了排除的类型。这里的 most 不是随意措辞。

[image](https://www.google.com/s2/favicons?domain=https://timsong-cpp.github.io\&sz=32)

timsong-cpp.github.io



### **三类 cast 各有自己的规则**

> `dynamic_cast`, `const_cast` and `reinterpret_cast` have rules of their own.

这句话是在把 `static_cast` 与另外三个命名 cast 区分开。

| Cast               | 主要用途                     | 关键特征                                                |
| ------------------ | ------------------------ | --------------------------------------------------- |
| `static_cast`      | 常规显式类型转换、继承关系的向下转换、数值转换等 | 编译期检查，不保证转换结果一定有效                                   |
| `dynamic_cast`     | 多态类型的安全向下转换、横向转换         | 需要运行期检查的场景要求源类型具有多态性；失败可返回 `nullptr` 或抛出 `bad_cast` |
| `const_cast`       | 增加或移除 `const`、`volatile` | 只能处理 cv 限定，不能改变对象本身是否为 const                        |
| `reinterpret_cast` | 特定的低层指针、整数等类型转换          | 不负责保证对象访问和类型解释的合法性                                  |

举几个关键区别：

```cpp
const int n = 10;
int* p = const_cast<int*>(&n);
*p = 20;  // Undefined Behavior
```

`const_cast` 可以让指针类型不再带 `const`，但不能把一个真正定义为 `const` 的对象变成可修改对象。

```cpp
int n = 10;
void* p = &n;
int* q = reinterpret_cast<int*>(p);
```

虽然这里也可以使用 `reinterpret_cast`，但 `void*` 到对象指针其实有更合适的 `static_cast` 写法。

这四种 cast 的适用范围和规则不同，不能简单地互相替代。标准分别在 [static_cast](https://timsong-cpp.github.io/cppwp/n3337/expr.static.cast?utm_source=chatgpt.com)、[dynamic_cast](https://timsong-cpp.github.io/cppwp/n3337/expr.dynamic.cast?utm_source=chatgpt.com)、[const_cast](https://timsong-cpp.github.io/cppwp/n3337/expr.const.cast?utm_source=chatgpt.com)、[reinterpret_cast](https://timsong-cpp.github.io/cppwp/n3337/expr.reinterpret.cast?utm_source=chatgpt.com) 中规定。

[image](https://www.google.com/s2/favicons?domain=https://timsong-cpp.github.io\&sz=32)

timsong-cpp.github.io+3



## **三、第三段：为什么&#x20;**`long(p)`**&#x20;可以，而&#x20;**`long l(p)`**&#x20;不可以？**

这是原文最值得理解的一个例子。

> The functional and the C-style cast choose among these casts ([expr.cast]/4), so they can do what direct-initialization cannot.

关键是区分三种写法：

| 写法          | 性质                               |
| ----------- | -------------------------------- |
| `long(p)`   | Functional-style cast（函数式显式类型转换） |
| `(long)p`   | C-style cast（C 风格显式类型转换）         |
| `long l(p)` | Direct-initialization（直接初始化）     |

假设：

```cpp
int n = 10;
int* p = &n;
```

**1. 直接初始化：**

```cpp
long l(p);  // Error
```

直接初始化按照初始化规则处理。

但是 C++ 没有规定指针可以隐式转换为 `long`，`long` 也没有能接收 `int*` 的构造函数，所以不合法。

**2. 函数式显式转换：**

```cpp
long l = long(p);
```

这里 `long(p)` 是显式转换表达式。

对于只有一个表达式的这种写法，它按照相应的 C-style cast 规则处理。C-style cast 会依次尝试不同的转换形式，其中包括 `reinterpret_cast`。

因此，在目标整数类型足够大、实现支持该转换的前提下，可以把指针显式转换为整数。

不过要注意：标准要求指针转换到能够容纳它的整数类型，转换映射由实现定义。`long` 不保证在所有平台上都足够大，例如 Windows 64 位平台上通常 `long` 仍然是 32 位。

更明确的写法是：

```cpp
#include <cstdint>

int* p = nullptr;
std::uintptr_t address = reinterpret_cast<std::uintptr_t>(p);
```

前提是实现提供 `std::uintptr_t`。

所以这里真正要表达的是：

**显式 cast 可以请求一些普通初始化规则不允许的转换，而直接初始化不具备这些能力。**

另外，C-style cast 会根据一套有顺序的规则选择转换方式，因此可能隐藏实际采用的是 `static_cast`、`reinterpret_cast` 还是其他形式。这也是不推荐它的原因。

[image](https://www.google.com/s2/favicons?domain=https://timsong-cpp.github.io\&sz=32)

timsong-cpp.github.io+1



## **四、第四段：Direct-initialization 和 Cast 有什么区别？**

> Direct-initialization is an initialization ...; a cast is an expression that yields a value.

这句话是在区分两个不同的语言行为。

**Direct-initialization 是初始化对象。**

常见形式：

```cpp
T t(e);
T t{e};
new T(e);
```

例如：

```cpp
int a(10);
int b{10};
```

它们都是初始化变量。

**Cast 是显式转换表达式。**

例如：

```cpp
double d = 3.14;
int n = static_cast<int>(d);
```

`static_cast<int>(d)` 是一个表达式，产生转换后的结果；这个结果随后用于初始化 `n`。

所以两者的关系是：

- 初始化：创建或初始化对象。
- Cast：产生一个经过显式转换的表达式结果。

虽然 `static_cast` 有些规则借用了直接初始化的规则，但两者不是同一个概念。

### **为什么特别强调&#x20;**`T{e}`**？**

> T is direct-list-initialization, as strict as T t.

这是在解释 `{}` 初始化的安全性。

例如：

```cpp
int a(3.5);  // OK，结果为 3
int b{3.5};  // Error：窄化转换
```

再看：

```cpp
int* p = nullptr;

long a(p);   // Error
long b{p};   // Error
```

`long b{p}` 不会像 C-style cast 一样尝试 reinterpret_cast。

因此，`{}` 初始化有两个重要特点：

1. 遵循初始化规则，不会随意尝试各种 cast。
2. 对窄化转换进行限制。

这就是作者推荐 `{}` 初始化的原因。

## **五、最后一句：作者到底建议怎么做？**

> Prefer T where it is enough, then a named cast.

这是一个 C++ 编码建议，可以理解为：

**优先使用列表初始化**

```cpp
int n{42};
```

能完成对象初始化，并且不希望发生窄化时，优先使用 `{}`。

**需要显式转换时，使用命名 cast**

```cpp
int n = static_cast<int>(3.5);
```

明确告诉读者你希望执行什么转换。

**避免 C-style cast**

```cpp
int n = (int)3.5;
```

转换方式不够明确，可能掩盖不必要的低层类型转换。

## **六、把整段话压缩成四个核心认识**

| 核心认识                         | 记住什么                          |
| ---------------------------- | ----------------------------- |
| Checked                      | 编译期合法性检查不等于转换结果安全             |
| static_cast                  | 采用直接初始化可做的转换，并允许标准规定的额外显式转换   |
| Functional / C-style cast    | 可以执行命名 cast 的多种转换规则，但选择过程不够直观 |
| Direct-initialization / `{}` | 是初始化，不是 cast；`{}` 还会拒绝窄化      |

**我认为这段话真正值得你理解的是第二、第三点的关系：**

`static_cast` 是有明确转换规则的显式转换；C-style cast 则会按照一套优先顺序尝试多种转换方式。两者都可以实现某些普通初始化无法完成的转换，但命名 cast 更容易看出程序员的意图。

对于你的笔记，不需要把这段全部展开。保留这四个核心认识，再配上 `void* → int*`、`Base* → Derived*` 和 `double → int` 三个例子，基本就够了。
