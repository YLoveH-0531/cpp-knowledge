# 表达式、值类别与引用：GPT 问答的整理

整理自 11-26 贴来的 GPT 回答：先四段，后补三段（其中一段和回答 4 完全相同，没有重复整理），最后又补两段，共八段。八段的问题依次是：引用与“剥掉引用”；值类别怎么确定；`int&& rr = 20;`、复合表达式、类型描述什么；`int&` 与 `int&&` 的绑定、`int i = 10;` 算不算表达式；变量和函数的类型、`int&` 与 `int&&` 为什么这样设计；`const int&` 与 `int&&` 都能绑右值时重载决议选谁；三个值类别各表示什么、glvalue 和 rvalue 为什么存在；右值引用变量能不能初始化 `int&`、是不是“引用的引用”。11-27 又贴来七段引用初始化的回答，整理成第九节。

- 核对口径是 N3337（C++11），和 C++17、C++20 措辞不同的地方单独注明。
- 文中的结果都用 g++ 11.4 和 clang 14（`-std=c++11 -Wall -Wextra -pedantic`）实测过，两家一致。
- 带【更正 n】的地方，GPT 的原话不准或不严；正文写的是按标准改过的说法，理由集中在第八节（更正 1–11）和 9.11（更正 12–18）。

## 先记住这十句话

1. 名字、实体、表达式、声明是四个不同的概念，不是上下级关系。类型属于实体（变量、函数）和表达式，值类别只属于表达式。`int i = 10;` 是声明，不是表达式，里面的 `10` 才是（第一节）。
2. 引用是已有对象的另一个名字，不是对象。“受限制的指针”只能当实现上的类比（第二节）。也没有“引用的引用”：折叠只发生在 typedef、模板参数、`decltype` 形成的类型上（第六节）。
3. 表达式的类型：先按各类表达式自己的规则给出初始类型，是 “reference to T” 的，由 [expr]/5 调整成 `T`。这是标准分析表达式的规则，不是运行时转换（第三节）。
4. 三个值类别区分两件事：表达式有没有“身份”（能不能确定是哪个对象），以及对象的资源能不能被复用。glvalue（有身份的）和 rvalue（可以按右值处理的）是它们的两个合并名称，xvalue 同时属于两边（第三节）。
5. 表达式的值类别：由表达式的形式对应的规则规定（变量名是 lvalue，调用看返回类型，转换看目标类型），不是从“能不能取地址、能不能移动”反推的（第三节）。
6. 类型调整不改类别。所以用 `int`、`int&`、`int&&` 声明的变量，名字作为表达式都是 `int` 类型的 lvalue（第三节）。
7. 值类别影响取地址、引用绑定和重载决议，这些是类别带来的后果，不是类别的定义；类别本身不代表对象已经被移动（第四节）。
8. 复合表达式自底向上分析：先子表达式，再用最外层运算符的规则（第五节）。
9. 引用初始化按 [dcl.init.ref]/5 判断。对同类型的普通对象：`int&` 只绑 lvalue，`int&&` 不能直接绑 lvalue，右值引用变量的名字 `x` 本身是 lvalue，所以 `int& y = x;` 合法，`int&& z = x;` 不合法；类型不同、类类型转换函数这些情况另有规则（第六节）。`const int&` 和 `int&&` 在不能直接绑定时创建临时对象。临时对象活多久是另一条规则（[class.temporary]/5）：绑定到引用变量时一般延长到该引用的生命期，引用形参、`return`、`new` 的初始化器等语境例外（第六节）。
10. `const T&` 和 `T&&` 两个重载都能绑右值实参，其他条件相当时选 `T&&`（[over.ics.rank]/3 的排名规则）；同类型的 lvalue 实参绑不了 `T&&`，只能选 `T&` 或 `const T&`（第七节）。

## 一、先分清：名字、实体、表达式、声明

这几个词常被混着用，先分开，后面的问题大多就清楚了。它们不是上下级关系：声明引入名字，并给变量、函数指定类型；名字出现在表达式的位置，才构成有类型、有值类别的表达式；表达式又能出现在声明里（比如初始化器）。

| 概念 | 例子 | 有类型吗 | 有值类别吗 |
|---|---|---|---|
| 名字（name） | `i`、`r`、`A`（类名）、`N`（命名空间名） | 没有（见下） | 没有 |
| 实体（entity） | 对象 `i`、引用 `r`、函数、类型、命名空间 | 对象、引用、函数等有（声明类型）【更正 1】 | 没有 |
| 表达式（expression） | `r`、`&r`、`r + 1`、`42` | 有（表达式的类型） | 有 |
| 声明、语句 | `int i = 10;`、`i = 10;` | 整条没有 | 整条没有，但里面含有表达式 |

- 实体的清单在 [basic]/3：value、object、reference、function、enumerator、type、class member、template、namespace 等。名字是标识符、运算符函数名、转换函数名、模板标识（template-id）等的一次使用，它指代某个实体或标签（[basic]/4）。表达式是“指定一次计算的运算符和操作数的序列”（[expr]/1 的 Note）。
- 名字本身不等于表达式，要看它出现在哪、指代什么。变量名、函数名、枚举项名出现在表达式的位置，标准叫 id-expression，这时才有类型和值类别：变量、函数、数据成员的名字得 lvalue，枚举项得 prvalue（[expr.prim.general]/8）；指代函数模板特化的 template-id（如 `f<int>`）也能构成表达式。类名 `A`、命名空间名 `N` 在通常的类型和命名空间语境里不是表达式。
- 标准里说的 “the type of the identifier”，指的是名字所指代的实体的类型（[dcl.ref]/1、[expr.prim.general]/8）。
- 表达式不一定是一个名字：`42` 里没有名字；`i + 1`、`&i` 里有名字 `i`，但它只是子表达式，整个表达式的类型和值类别要按运算符的规则另算（第五节）。

### 变量和函数的类型

变量和函数的类型也来自声明：声明里的 specifier 给出基础类型，declarator 再用 `*`（pointer to）、`()`（function returning）等修改它（[dcl.decl]/2）；引用类型由 `&`、`&&` 形成，规则在 [dcl.ref]/1。【更正 2】所以 `int i`、`int& r`、`int&& rr` 声明的变量，类型分别是 `int`、`int&`、`int&&`。这些变量名作为表达式的类型，见 3.1 和 3.4。

函数的类型包含返回类型和参数类型（[dcl.fct]/1）。一个函数涉及三种不同的“类型”，不要混：

| 声明 | 函数的类型 | 返回类型 | 调用表达式 |
|---|---|---|---|
| `double f(int);` | `double(int)` | `double` | `f(10)`：`double`，prvalue |
| `int& g();` | `int&()` | `int&` | `g()`：`int`，lvalue |
| `int&& h();` | `int&&()` | `int&&` | `h()`：`int`，xvalue |

函数名本身作为表达式也有类型和类别：`g` 的类型是 `int&()`，是 lvalue（[expr.prim.general]/8：实体是函数）。下面的 `static_assert` 都实测通过；`decltype(f)` 取实体的类型，`decltype((e))` 读表达式的类型和类别（读法见 3.4）：

```cpp
#include <type_traits>

double f(int);
int&   g();
int&&  h();

static_assert(std::is_same<decltype(f), double(int)>::value, "the type of f");
static_assert(std::is_same<decltype(g), int&()>::value, "the type of g");
static_assert(std::is_same<decltype(h), int&&()>::value, "the type of h");
static_assert(std::is_same<decltype((f(10))), double>::value, "f(10): double, prvalue");
static_assert(std::is_same<decltype((g())), int&>::value, "g(): int, lvalue");
static_assert(std::is_same<decltype((h())), int&&>::value, "h(): int, xvalue");
static_assert(std::is_same<decltype((g)), int& (&)()>::value, "the name g: an lvalue of type int&()");
```

### `int i = 10;` 和 `i = 10;`

| | `int i = 10;` | `i = 10;`（`int i;` 之后） |
|---|---|---|
| 语法 | 简单声明（simple-declaration）；在函数体里同时是声明语句（declaration-statement） | 表达式语句（expression-statement） |
| 整条是表达式吗 | 否。里面的 `10` 是表达式：`int`，prvalue | 否（整条是语句）。里面的 `i = 10` 是表达式：`int`，lvalue |
| `=` 是什么 | 初始化器的语法（copy-initialization），不是赋值运算符 | 赋值运算符 |
| 作用 | 定义对象并初始化 | 修改已有对象 |

依据：[dcl.dcl]/1（简单声明的语法）、[dcl.init]/1（初始化器的语法）、[dcl.init]/14（`T x = a;` 叫 copy-initialization）、[stmt.dcl]/1、[stmt.expr]/1、[expr.ass]/1。

`int i = 10;` 既是声明也是定义，而 `extern int j;` 只是声明（[basic.def]/2）。copy-initialization 也不是调用赋值运算符：内置类型直接初始化，类类型走构造函数或转换函数（[dcl.init]/16）。

## 二、引用是什么

引用是已有对象（或函数）的另一个名字。[dcl.ref]/1 的 Note 原话是 “A reference can be thought of as a name of an object.”

```cpp
#include <iostream>

int main() {
    int i = 10;
    int& r = i;          // r is another name for i; i is not copied
    r = 20;              // same as i = 20
    int* p = &r;         // &r is the address of i
    std::cout << i << ' ' << (p == &i) << '\n';
}
```

```text
20 1
```

和指针对照着记：

| 目的 | 指针 | 引用 |
|---|---|---|
| 绑定到对象 | `int* p = &i;` | `int& r = i;` |
| 访问对象 | `*p` | `r` |
| 修改对象 | `*p = 20;` | `r = 20;` |
| 取对象的地址 | `p` | `&r` |

两个容易出现的误解：

- **“引用就是有限制的指针。”** 当作实现上的类比可以（编译器常用地址来实现引用），但不能当语义定义。语义上引用不是对象：[expr.new]/1 的 Note 明说 “because references are not objects, references cannot be created by new-expressions”，[basic]/3 也把 object 和 reference 分开列。标准没有规定引用占不占存储（[dcl.ref]/4），编译器可以不给它留任何空间。所以 `&r` 取的是被引用对象的地址，没有“引用自己的地址”可取。
- **“标准把引用剥掉，是编译器把引用换成对象或指针。”** 不是。剥掉引用是标准分析表达式的规则，不是运行时的步骤，既不生成指针也不生成新对象，见第三节。

## 三、表达式的类型和值类别：是什么，怎么确定

表达式有两个属性：类型（type）和值类别（value category）。后面的规则（`+` 的操作数、内置 `&` 的操作数、赋值的左操作数、重载决议）都要用到它们，所以标准要先规定，每种表达式是什么类型、什么类别。

### 3.1 类型：为什么说表达式的类型从不是引用类型

[expr]/5：如果表达式一开始的类型是 “reference to T”，在做进一步分析之前，类型先调整为 `T`；表达式指代引用所指的对象或函数，并且是 lvalue 或 xvalue，取决于表达式。

对 `int& r = i;` 里的表达式 `r`，分三步：

1. 变量 `r` 的声明类型是 `int&`（[dcl.ref]/1）。
2. `r` 是变量名，构成 id-expression，表达式的初始类型就是标识符的类型 `int&`（[expr.prim.general]/8）。
3. [expr]/5 把它调整为 `int`，并说明这个表达式指代的是 `i`。

初始类型是引用的表达式，常见的有三种：引用变量的名字；返回引用的函数调用（类型是返回类型，[expr.call]/3）；转换成引用类型的 `static_cast<int&&>(i)`。

为什么选 `T` 而不保留 `int&`，[expr]/5 没有给理由。我的理解（不是标准原话）：这样后面的每条规则只要写“类型为 `T` 的表达式”，不必再加“或 `T` 的引用”。一个看得见的后果是，[expr.ref]/2 要求 `.` 左边的表达式有完整类类型，`S& rs` 的 `rs.m` 之所以合法，是因为表达式 `rs` 的类型是 `S`：

```cpp
struct S { int m; };
S s = {7};
S& rs = s;
int v = rs.m;    // OK: the expression rs has type S, a class type
```

### 3.2 三个类别区分什么

值类别有三种：lvalue、xvalue、prvalue（[basic.lval]/1）。按 C++17 的说法，它们回答两个问题（“身份”一词是 C++17 才用的，N3337 的写法见下）：

1. 表达式有没有“身份”（identity）：求值能不能确定是哪个对象、位域或函数？有的叫 glvalue。
2. 有身份的，能不能按右值处理，也就是对象的资源允许被复用？不能的是 lvalue，能的是 xvalue。

没有身份的是 prvalue：它只是算出一个值，或者按所在的上下文去初始化一个对象。

| 类别 | 有身份 | 可以按右值处理 | 例 |
|---|---|---|---|
| lvalue | 是 | 否 | `i`、`r`、`*p` |
| xvalue | 是 | 是 | `static_cast<int&&>(i)`、`std::move(i)` |
| prvalue | 否 | 是 | `42`、`i + 1` |

“有身份”，cppreference 的 Value categories 页的说法是：能判断两个表达式是不是指同一个实体（比较所指对象的地址只是直观的例子：位域有身份，却没有自己的地址）。`i` 和 `static_cast<int&&>(i)` 都能确定是变量 `i`，所以都有身份；`42` 没有对象可指，它只是个值。“可以按右值处理”是说，移动构造函数、移动赋值运算符这类重载可以绑到它（同一页的说法）。

这是 C++17 的措辞（用了“身份”和“初始化”）。N3337 的 [basic.lval]/1 没有“身份”这个词：lvalue “指代一个对象或函数”，xvalue “也指代一个对象，通常快要结束生命期”，rvalue 是 xvalue、临时对象或“不与对象关联的值”，prvalue 是不是 xvalue 的 rvalue。完整的定义和 N3337 的原文见 [pointer-reference-const.md](pointer-reference-const.md) 的 What i 和 Note。三个类别的划分没有变。N3337 里 class 类型的 prvalue 可以就是一个临时对象，C++17 才改成“用来初始化对象”、临时对象在需要时才物化（第六节），所以不要把“prvalue 没有身份”直接读成“prvalue 不对应任何对象”。

glvalue 和 rvalue 是这三个类别的两个合并名称，不是另外两种类别：

- glvalue = lvalue + xvalue，有身份的。
- rvalue = xvalue + prvalue，可以按右值处理的。

xvalue 同时属于两边。规则里要说“有身份的”就写 glvalue，要说“可以按右值处理的”就写 rvalue，比如能绑到 `T&&` 的是 rvalue（第六节）。这两个集合关系在 N3337 和 C++17 里都成立。

xvalue 的定义里写的是“资源可以被复用（通常因为它快要结束生命期）”，“通常”不是条件：`static_cast<int&&>(i)` 之后 `i` 照常能用，生命期没有变。xvalue 只是告诉后面的规则“这个对象可以按右值处理”，不是对象快没了的证明。可以按右值处理只是语言允许，不保证后面真的会调用移动构造函数，更不保证对象已经被移动。

**为什么要分三类，而不是只分 lvalue 和 rvalue**（设计意图，不是标准原文；cppreference 同一页也是用 “has identity”“can be moved from” 两条独立的性质来讲）：

- 只分两类，`static_cast<int&&>(i)` 和 `42` 会落在同一类，可它们不一样：前者指向已有的 `i`，后者只是个值。同样绑到 `int&&`，前者直接绑到 `i`，后者要先造一个临时对象，第六节的 `f` 和 `d` 就是这两种情况。
- 反过来，lvalue 和 xvalue 都有身份，但有的规则只给 lvalue：内置 `&` 要求 lvalue，所以 `&static_cast<int&&>(i)` 非法（第四节）。有身份不等于什么要求 lvalue 的操作都能用。

所以“有没有身份”和“能不能按右值处理”是两件独立的事，三个类别刚好把它们分开。

### 3.3 值类别：由表达式的形式规定

上一节的两个问题讲的是类别的含义，不是判断办法。判断一个具体的表达式属于哪一类，要看标准对这种形式的表达式是怎么规定的，不是从“能不能取地址、能不能移动”反推。[basic.lval]/1 的 Note 说，每个内置运算符的条文会指明它产生的值的类别和它要求的操作数的类别；自定义运算符是函数，由返回类型和形参类型决定。

常见表达式（N3337）。表里的运算符都指内置运算符；重载的运算符是函数调用，类别看返回类型（返回 `A&` 的 `operator=` 得 lvalue，返回 `A` 的得 prvalue）：

| 表达式 | 类别 | 依据 |
|---|---|---|
| 变量名、函数名 | lvalue | [expr.prim.general]/8 |
| 字面量 `42` | prvalue（字符串字面量是 lvalue） | [expr.prim.general]/1 |
| `*p` | lvalue | [expr.unary.op]/1 |
| `&e` | prvalue | [expr.unary.op]/3 |
| 函数调用 | 返回 `T&`：lvalue；返回 `T&&`（对象）：xvalue；返回 `T`：prvalue | [expr.call]/10 |
| `static_cast<T&&>(e)`，`T` 是对象类型 | xvalue（目标是 `T&` 或函数类型的右值引用：lvalue；目标是非引用的 `T`：prvalue） | [expr.static.cast]/1 |
| `std::move(x)`，`x` 是对象 | xvalue（返回对象类型的右值引用的函数调用） | [expr.call]/10；`std::move` 见 [forward] |
| `x = 1`、`x += 1` | lvalue | [expr.ass]/1 |
| `++x`、`x++` | lvalue、prvalue | [expr.pre.incr]/1、[expr.post.incr]/1 |
| `(e)` | 和 `e` 相同【更正 3】 | [expr.prim.general]/6 |
| `(a, b)` | 和 `b` 相同 | [expr.comma]/1 |
| `a + b`（内置） | prvalue，条文没有单独写，由定义推出【更正 4】 | [basic.lval]/1 |

[expr]/5 里的 “depending on the expression” 不是“没有规则”，而是要按表达式的形式，去用上表里对应的那一条。

### 3.4 类型调整不改类别

[expr]/5 只改类型，不改值类别（这条规则从 N4861 起单列在 [expr.type]；现行草案在那里直接补了 “the value category of the expression is not altered”）。下表是实测，后两列用 `decltype((e))` 读出：lvalue 得 `T&`，xvalue 得 `T&&`，prvalue 得 `T`，这个 `T` 就是表达式的类型。

```cpp
#include <type_traits>

int i = 0;
int&  lref() { return i; }                       // returns int&
int&& rref() { return static_cast<int&&>(i); }   // returns int&&
int   val()  { return 42; }                      // returns int

int&  r = i;           // declared type int&
int&& x = val();       // declared type int&&

static_assert(std::is_same<decltype(x), int&&>::value, "decltype(x): the declared type of x");
static_assert(std::is_same<decltype((x)), int&>::value, "decltype((x)): the expression x is an lvalue");
```

| 表达式 | 声明类型、返回类型或转换目标类型 | 表达式的类型 | 值类别 |
|---|---|---|---|
| `i` | `int` | `int` | lvalue |
| `r` | `int&` | `int` | lvalue |
| `x` | `int&&` | `int` | lvalue |
| `lref()` | `int&` | `int` | lvalue |
| `rref()` | `int&&` | `int` | xvalue |
| `val()` | `int` | `int` | prvalue |
| `static_cast<int&&>(i)` | `int&&`（目标类型） | `int` | xvalue |

怎么读这张表：

- 第二列各不相同，第三列全是 `int`：引用在表达式的类型里被剥掉了。
- 第四列由表达式的形式决定：变量名一律是 lvalue（`r`、`x` 两行一样），调用看返回类型，转换看目标类型。
- 同一个名字 `x`：`decltype(x)` 取变量的声明类型，是 `int&&`（第二列）；`decltype((x))` 读表达式，`x` 是 lvalue，得 `int&`（第四列）。不带括号和带括号读到的不是一个东西（[dcl.type.simple]/4）。
- 类别来自上一节的规则，不是“因为它指代一个已经存在的对象”：`static_cast<int&&>(i)` 也指代已存在的对象，却是 xvalue。【更正 5】
- 所以右值引用变量的名字是 lvalue。这是变量名的规则，不是引用折叠的特殊规定（引用折叠出现在哪里，见第六节）。重载决议看的就是表达式的类别：

```cpp
#include <iostream>

void take(int&)  { std::cout << "int&\n"; }
void take(int&&) { std::cout << "int&&\n"; }

int main() {
    int&& x = 10;
    take(x);                       // the expression x is an lvalue
    take(static_cast<int&&>(x));   // an xvalue
}
```

```text
int&
int&&
```

## 四、值类别有什么用，又不是什么

- “左值 = 能取地址、能（或不能）移动的标签”这种理解不对。类别是对表达式的分类；取地址、引用绑定、重载决议（包括会不会选到移动构造函数）受它影响，这些是后果，不是定义。
- 类别描述表达式，不描述对象：同一个对象可以通过不同类别的表达式访问。`i` 是 lvalue，`static_cast<int&&>(i)` 是 xvalue，指的都是 `i`。C++17 的 [basic.lval]/1 有一句原话：“Despite their names, these terms classify expressions, not values.”
- 类别带来的规则：
  - 内置 `&` 要求操作数是 lvalue：`&r` 合法，`&static_cast<int&&>(i)` 非法。`&r` 整个表达式是 `int*` 的 prvalue，lvalue 的是它的操作数 `r`。位域的 lvalue 是例外，不能取地址（[class.bit]/3）。【更正 6】
  - xvalue 和 prvalue 可以绑定到 `T&&`（第六节）。
  - 重载决议要看实参的类别：同类型时，lvalue 实参绑不了 `T&&`，rvalue 实参在其他条件相当时优先选 `T&&`（第七节）。
  - `std::move(x)` 只是把表达式转成 xvalue，它的 Returns 是 `static_cast<typename remove_reference<T>::type&&>(t)`（[forward]）。xvalue 不等于已经移动，真正的移动发生在随后调用移动构造函数或移动赋值运算符的时候；lvalue 也能被移动，写成 `std::move(s)` 就行。

## 五、怎么分析一个表达式

本节只把前面的规则用起来，概念和依据见各节。

### 分析路线

遇到一段代码，可以按这条路线想。这是帮自己分析的思路，不是标准规定的执行流程；遇到重载运算符，操作数的转换和候选函数的选择要放在一起看。

1. 声明与实体：声明了什么变量或函数，声明类型是什么（第一节）。
2. 表达式：名字出现在哪个表达式里，这个表达式是什么结构（第一节）。
3. 类型与值类别：表达式的类型是什么，初始类型是引用的先按 [expr]/5 调整；值类别按表达式形式的规则判断（第三节）。
4. 运算、转换与重载决议：按运算符的规则、必要的类型转换和重载决议，得出整个表达式的类型和类别（下面的步骤和第七节）。
5. 引用初始化与绑定：引用能不能绑，要不要创建临时对象，临时对象活多久（第六节）。

### 一个表达式：自底向上

路线的第 2 到 4 步，对一个表达式这样做：

1. 按语法确定结构：优先级、结合性和显式括号一起决定怎么分组。括号可以改变分组；单纯把一个表达式 `e` 括起来得到的 `(e)`，类型和值类别都和 `e` 相同（[expr.prim.general]/6）。个别场合括号还影响含义，`decltype(e)` 和 `decltype((e))` 就不同（[dcl.type.simple]/4）。
2. 先分析各操作数的类型和类别，初始类型是引用的先调整。
3. 用最外层运算符的规则，得出整个表达式的类型和类别。
4. 涉及类型转换、重载运算符时再用相应规则：重载运算符是函数调用，按返回类型定类别。

例，`int i = 10; int& r = i;`：

| 表达式 | 分析 | 类型 | 类别 |
|---|---|---|---|
| `r` | 变量名；`int&` 调整为 `int` | `int` | lvalue |
| `&r` | 内置 `&`：操作数是 lvalue，结果是它的地址 | `int*` | prvalue |
| `(&r)` | 括号不改变类型和类别 | `int*` | prvalue |
| `*(&r)` | 内置 `*`：结果是指针所指对象的 lvalue | `int` | lvalue |
| `r + 1` | 先对 `r` 做 lvalue-to-rvalue 转换取出值；`1` 是 prvalue；结果是不对应对象的值 | `int` | prvalue |
| `r = 5` | 内置赋值：结果是指代左操作数的 lvalue | `int` | lvalue |

- `(r = 5) = 6` 合法，因为 `r = 5` 是 lvalue。上表都实测过。
- 整个表达式的类型和类别由最外层运算符的规则决定，一般不是继承某个操作数。但有些规则恰好是“同某个操作数”：括号、逗号运算符，以及 `?:` 在两个操作数是同类别同类型的 glvalue 时（[expr.cond]/4），所以不能说成“从不继承”。【更正 7】

## 六、引用初始化：绑定什么，临时对象怎么来

```cpp
#include <utility>

int n = 10;
int&       a = n;              // OK
// int&    b = 20;             // error: a non-const lvalue reference, and 20 is not an lvalue
const int& c = 20;             // OK: bound to a temporary
int&&      d = 20;             // OK: bound to a temporary
// int&&   e = n;              // error: n is an lvalue
int&&      f = std::move(n);   // OK: bound directly to n
```

[dcl.init.ref]/5 的判断顺序，只列常用的几条路径（GPT 引成 “/5.2.1”“/5.2.2”，那是网页的编号，见【更正 8】）：

1. 引用是 lvalue 引用，初始化器是 lvalue，类型兼容（reference-compatible）：**直接绑定**到这个对象。例：`a`。
2. 否则，引用必须是指向非 volatile 的 const 类型的 lvalue 引用（`const T&`），或者是 rvalue 引用（`T&&`），不然非法。例：`b` 在这里被拒。
3. 初始化器是 xvalue、class prvalue、array prvalue 或 function lvalue，且类型兼容：**直接绑定**到它指代的对象（或它的结果）。例：`f`。
4. 否则，创建一个临时对象，用初始化器按非引用的拷贝初始化来初始化它，引用绑定到临时对象。例：`c`、`d`。例外：引用是 `T&&`，而初始化器是相关类型（reference-related）的 lvalue，非法。例：`e` 在这里被拒。

“直接绑定”（bind directly）是标准术语，意思是引用绑到初始化器本身（第 1、3 条）。第 4 条创建临时对象，不算直接绑定：`d` 绑的是新建的临时对象，不是 `20`。【更正 9】

`int&& rr = 20;` 的全过程：

1. `20` 是 `int` 的 prvalue，不能直接绑定。
2. 走第 4 条：创建一个值为 20 的 `int` 临时对象，`rr` 绑定到它。
3. 临时对象本来在完整表达式结束时销毁；绑定到引用变量后，一般延长到该引用的生命期结束（[class.temporary]/5，例外见下）。创建临时对象和延长它的生命期是两条规则。
4. `rr` 是变量名，表达式 `rr` 是 lvalue，指代那个临时对象。延长生命期并没有把它变成普通局部变量，它还是临时对象。

```cpp
#include <iostream>

int main() {
    int&& rr = 20;       // a temporary int holding 20; rr is bound to it
    rr = 30;             // modifies the temporary
    int* p = &rr;        // the address of the temporary
    std::cout << *p << '\n';
}
```

```text
30
```

延长生命期的规则有四种例外，都不延长到引用的生命期（[class.temporary]/5）：

- 构造函数的 ctor-initializer 里绑定到引用成员：活到构造函数结束。
- 函数调用的引用形参：活到包含这次调用的完整表达式结束。形参的生命期在函数返回时结束（[expr.call]/4），所以临时对象比形参活得久。
- `return` 语句里绑定到返回值：不延长，在 `return` 语句的完整表达式结束时销毁。
- `new` 的初始化器（new-initializer）里绑定到引用：活到包含这个 new-initializer 的完整表达式结束。

注：以上是 N3337 原文的四种例外。第一种后来被 CWG 1696 取消（这个缺陷报告追溯适用于旧版本）：构造函数的 mem-initializer 里把临时对象绑到引用成员，现在是非法程序（C++17 的 [class.base.init]：“A temporary expression bound to a reference member in a mem-initializer is ill-formed.”），C++17 的 [class.temporary] 只剩另外三种。C++20 又加了一种：聚合类用圆括号初始化时，绑到引用成员的临时对象只活到包含这个表达式列表的完整表达式结束（N4861 [class.temporary]/6.10）。

版本差别：C++17 起，prvalue 不再先变成临时对象，而是在需要 glvalue 的地方（比如绑定引用）才经 temporary materialization conversion（[conv.rval]）物化成指代临时对象的 xvalue。这是 C++17 对 prvalue 的整体调整，不只是换了说法。例如拷贝、移动构造函数都 `= delete` 的类 `N`，`N f() { return N(); } N x = f();` 在 `-std=c++11` 下两家编译器都报错，在 `-std=c++17` 下通过（保证的拷贝消除）。对 `int&& rr = 20;` 这样的引用绑定，结果和 C++11 一样：引用绑到临时对象，生命期延长。

### 用右值引用变量初始化另一个引用

`int&& x = fun();` 之后再写 `int& y = x;`，这是“引用的引用”吗？不是。

`int& y = x;` 里，`int&` 是 `y` 的声明类型，`x` 是初始化表达式，不是类型。编译器不会把 `int&` 和 `int&&` 拼在一起，而是看表达式 `x`：它是变量名，是 lvalue（第三节）。`y` 是 lvalue 引用，lvalue 引用绑 lvalue，走判断顺序里的第 1 条，直接绑定到 `x` 指代的对象，也就是那个临时对象。所以 `x` 和 `y` 是同一个对象的两个名字：

```cpp
#include <iostream>

int fun() { return 10; }

int main() {
    int&& x = fun();   // x is bound to a temporary int holding 10
    int& y = x;        // the expression x is an lvalue, so an lvalue reference can bind to it
    // int&& z = x;    // error: the expression x is an lvalue
    y = 20;
    std::cout << x << '\n';
}
```

```text
20
```

`int&& z = x;` 不行：`x` 虽然声明成 `int&&`，表达式 `x` 还是 lvalue，`int&&` 不能绑 lvalue，和开头代码里的 `e` 一样。

临时对象的生命期仍然跟着 `x`：`y` 是用变量名 `x` 初始化的，不会再延长它。C++20 的 [class.temporary]/6 把规则写清楚了：只有绑定的 glvalue 是经过 temporary materialization、括号、数组下标、成员访问、类型转换、`?:`、逗号运算符等途径得到的，才延长；变量名不在其中。

引用折叠出现在别处。C++ 不允许直接写引用的引用（[dcl.ref]/5；`int& & q = x;` 两家编译器都报错）。只有通过 typedef 或 `using`、模板类型参数、`decltype` 间接形成时才会遇到，这时 [dcl.ref]/6 规定折叠：只要有一个是 lvalue 引用，结果就是 lvalue 引用；两个都是 rvalue 引用才得 rvalue 引用。C++17 的原文在这条后面加了一句 “This rule is known as reference collapsing.”，N3337 这一条没有。

```cpp
#include <type_traits>

int&& x = 10;
using R = int&&;

static_assert(std::is_same<R&, int&>::value, "R& collapses to int&");
static_assert(std::is_same<R&&, int&&>::value, "R&& stays int&&");
R& w = x;    // R& is int&: an lvalue reference bound to the lvalue x
```

这里 `R` 是 `int&&`，加上 `&` 形成引用的引用，折叠成 `int&`。`int& y = x;` 里没有任何类型组合，不涉及折叠。

### 为什么这样规定（设计意图，不是标准原文）

标准只规定绑定条件，没有给理由。Stroustrup 的说明和 `show`、`incr` 的例子在 [pointer-reference-const.md](pointer-reference-const.md) 的 How ii.1，这里不重复。三种引用各表达什么意图，可以这样记（GPT 的概括；cppreference 的 Reference declaration 页有相同的用法说明，但两者都不是标准原文）。下表只讲同类型的普通对象，类型不同、类类型的转换函数、函数类型等情况按 [dcl.init.ref]/5 的完整规则（见上面的判断顺序和更正 8）：

| 引用类型 | 能绑定 | 通常能否通过它修改 | 要表达的意图 |
|---|---|---|---|
| `T&` | lvalue | 能 | 要改调用者提供的对象 |
| `const T&` | lvalue 和 rvalue（含临时对象） | 不能 | 只读，不拷贝，左值右值都收 |
| `T&&` | rvalue（xvalue、prvalue） | 能 | 收下右值，可以改它、搬走它的资源 |

- 例：`int i; double&& r = i;` 合法。`int` 和 `double` 不是 reference-related，`i` 被转成一个 `double` 临时对象，`r` 绑到这个临时对象；`const double&` 同理，`double&` 不行。
- `T&` 不绑临时对象，是因为通过它改，改到的是马上消失的临时对象，调用者看不到。`T&&` 同样能改临时对象，并不矛盾：它的用途本来就是收下右值、改它、搬走它的资源，支撑移动构造和移动赋值，而且类型上明说了这一点。
- GPT 还说，`T&` 绑临时对象“也会破坏左值和右值的重载区分”。这是它的推断，没有出处，不要当结论记。【更正 10】
- 右值引用不保证绑的是临时对象，也不保证别处不再访问这个对象。`std::move(n)` 是 xvalue，`int&&` 可以直接绑到 `n`（上面的 `f`），通过它修改，改到的就是 `n`。右值引用只是调用者和函数之间的约定：“这个对象你可以按右值处理”，不是编译器保证的独占访问。
- `const T&` 只保证不能通过这个引用改对象的非 `mutable` 部分（[basic.lval]/8），不保证对象不会被别的途径改。它收的是类型兼容的实参；需要类型转换时（比如第七节的 `show("hello")`），绑的是转换出来的临时对象，不是原来的实参。

## 七、`const T&` 和 `T&&` 都能绑右值时，重载决议选谁

第三节的 `take(int&)`、`take(int&&)` 只用到了“lvalue 只能选 `int&`”。这里补上 `const T&` 也在场的情形。

重载决议分两步（[over.match.viable]、[over.match.best]）：先筛出可行函数（实参能初始化形参），再比较各可行函数的隐式转换序列，选最好的。能绑定，不等于会被选中。有多个形参时，要求每个实参的转换序列都不比对方差，并且至少一个更好（[over.match.best]/1）；下面的例子都只有一个形参，所以只比这一个。

用到的两条排名规则，都在 [over.ics.rank]/3 “标准转换序列 S1 比 S2 好”那一组里：

- 两个都是引用绑定，S1 把 rvalue 绑到 rvalue 引用，S2 把 rvalue 绑到 lvalue 引用：S1 更好（N3337 网页上的编号是 3.1.4）。【更正 11】这条排在“一个是另一个的子序列”“转换等级更好”等几条之后（原文逐条用 “or, if not that” 往下接），前面已经分出高下，就轮不到它。例：`f(const int&)` 和 `f(long&&)`，实参 `5`，`const int&` 是恒等转换，`long&&` 要先把 `int` 转成 `long`，前者等级更好，所以选 `const int&`。
- 两个都是引用绑定，所引用的类型只差顶层 cv，被引用类型 cv 限定更多的那个更差（3.1.6）。

例：`process` 有 `const int&`、`int&`、`int&&` 三个重载：

| 调用 | 实参 | `const int&` | `int&` | `int&&` | 选中 | 为什么 |
|---|---|---|---|---|---|---|
| `process(n)` | lvalue `int` | 可行 | 可行 | 不可行 | `int&` | 3.1.6：`int&` 引用的类型 cv 限定更少 |
| `process(c)`（`const int c`） | lvalue `const int` | 可行 | 不可行 | 不可行 | `const int&` | 只有一个可行 |
| `process(10)` | prvalue | 可行 | 不可行 | 可行 | `int&&` | 3.1.4 |
| `process(std::move(n))` | xvalue | 可行 | 不可行 | 可行 | `int&&` | 3.1.4，xvalue 也是 rvalue |

- 绑定的对象不同：`process(10)` 的 `int&&` 绑到由 `10` 创建的临时对象；`process(std::move(n))` 的 `int&&` 直接绑到 `n`，没有临时对象。`std::move` 只是转换，没有移动任何东西。
- 实际意义：只有 `const T&` 时，函数分不出实参是 lvalue 还是 rvalue。加上 `T&&` 重载，lvalue（调用者可能还要用）和 rvalue（调用者允许按右值处理，可以复用资源）就能分别处理。cppreference 的 Reference declaration 页写的是 “This allows move constructors, move assignment operators, and other move-aware functions … to be automatically selected when suitable.” `const T&` 仍然有用：一个只读接口，左值右值都收，不用写两套。

```cpp
#include <iostream>
#include <string>
#include <utility>

void process(const int&) { std::cout << "const int&\n"; }
void process(int&)       { std::cout << "int&\n"; }
void process(int&&)      { std::cout << "int&&\n"; }

void show(const std::string&) { std::cout << "const std::string&\n"; }
void show(std::string&&)      { std::cout << "std::string&&\n"; }

int main() {
    int n = 10;
    const int c = 10;
    process(n);              // int&
    process(c);              // const int&
    process(10);             // int&&
    process(std::move(n));   // int&&

    std::string s = "hello";
    show(s);                 // const std::string&
    show("hello");           // std::string&&: a temporary std::string is created from the literal
    show(std::move(s));      // std::string&&
}
```

```text
int&
const int&
int&&
int&&
const std::string&
std::string&&
std::string&&
```

`show("hello")` 的两个候选都要先用转换构造函数造出一个临时 `std::string`，用的是同一个构造函数（[over.ics.ref]/2）。比较分两层：先按 [over.ics.rank]/3 里用户定义转换序列那一条（网页编号 3.2），同一个构造函数就比较各自的第二标准转换序列；这两个第二标准转换序列都是引用绑定，再适用 3.1.4（右值引用绑右值更好），选出 `std::string&&`。

## 八、GPT 回答里需要更正的地方

GPT 的核心结论都成立，下面是措辞不准或不严的地方，编号和正文里的【更正 n】对应。

| # | GPT 的说法（出处） | 问题 | 依据 |
|---|---|---|---|
| 1 | “类型和值类别描述的是表达式，不是名字”（回答 3） | 类型也属于对象、引用、函数（GPT 随后讲的声明类型就是这个意思）；只有值类别专属于表达式。GPT 在回答 5 开头已自己改正 | [intro.object]/1、[dcl.ref]/1、[dcl.fct]/1 |
| 2 | “[dcl.decl]/2 … declarator 通过 `*`、`&`、`()` 等修改类型”（回答 5） | 条文对，但原文的例子只有 `*`（pointer to）和 `()`（function returning）；引用的 `&` 由 [dcl.ref]/1 规定 | [dcl.decl]/2、[dcl.ref]/1 |
| 3 | 回答 2 说“按 C++11”，表里却用 C++17 的措辞给 prvalue 下定义；回答 7 给 glvalue、prvalue 的定义（求值确定身份、求值初始化对象）也是 C++17 的措辞；回答 3 说括号表达式的“类型和值类别”相同 | 前两者是 C++17 的措辞：N3337 里 prvalue 是“不是 xvalue 的 rvalue”，glvalue 是“lvalue 或 xvalue”，没有“身份”一词（3.2 已把两种写法对照过）。最后一个在 N3337 写的是“类型和值相同，括号不影响是不是 lvalue”，明写 value category 是 C++17 起（N4140 仍是 C++11 的写法）。结论一致，引用时要注明版本 | [basic.lval]/1、[expr.prim.general]/6、N4659 [expr.prim.paren]/1 |
| 4 | “标准在各表达式的条款里明确规定了值类别”（回答 2） | 多数如此，但不是每个运算符都有明文：N3337 的 [expr.add] 全文没有出现 lvalue、rvalue、prvalue，`a + b` 是 prvalue 靠 [basic.lval]/1 的定义推出（不对应对象的值是 rvalue，又不是 xvalue） | [expr.add]、[basic.lval]/1 |
| 5 | “`r` 指代一个已经存在的对象，因此这个表达式是左值”（回答 1） | 理由不对：`static_cast<int&&>(i)` 也指代已存在的对象，却是 xvalue。`r` 是 lvalue，是因为变量名的规则。GPT 在回答 2 里已自己改正 | [expr.prim.general]/8 |
| 6 | “左值通常可以通过内置 `&` 取地址”（回答 2） | “通常”没错，但没给例外：位域的 lvalue 不能取地址 | [class.bit]/3 |
| 7 | “复合表达式的类型和值类别，并不是简单继承某个操作数”（回答 3） | 多数运算符如此，但括号、逗号运算符、`?:` 的规则恰好是同操作数 | [expr.prim.general]/6、[expr.comma]/1、[expr.cond]/4 |
| 8 | “T& 要求 lvalue；T&& 绑 xvalue 和 prvalue”，条文引成 “/5.2.1”“/5.2.2”（回答 4） | 是简化：类类型经转换函数得到 lvalue 或 xvalue 的情形、function lvalue 绑 `T&&` 的情形都略去了。“5.2.1”“5.2.2” 和 N3337 的网页（timsong-cpp）对得上，但那是网页渲染时加的编号：N3337 自己的源文件里这几条是无编号的嵌套列表，N4659 里对应的那一条（先转成 prvalue 再做 temporary materialization）编号又不同，在 5.2.2.2。引用时写明版本，或者说 “[dcl.init.ref]/5 里 xvalue、class prvalue 那一条”更稳 | [dcl.init.ref]/5 |
| 9 | “局部引用直接绑定临时对象”（回答 3、4） | “bind directly” 是术语，指绑定到初始化器本身；创建临时对象那一条不算直接绑定（[dcl.init.ref]/5 末句）。同一回答前面还说 `20` “不符合直接绑定的条件”，前后术语不一致 | [dcl.init.ref]/5 |
| 10 | “非 const 左值引用绑临时对象……也会破坏左值和右值的重载区分”（回答 5） | GPT 的推断，我没找到出处：标准只有绑定条件，没有给理由；Stroustrup 的原话（[pointer-reference-const.md](pointer-reference-const.md) 引的）只说了“对变量的赋值会变成对快消失的临时对象的赋值”这一条，没提重载区分。不要当结论记 | [dcl.init.ref]/5；TC++PL 4th §7.7.1 |
| 11 | “[over.ics.rank]/3.1.4 … 右值引用绑定右值更好”（回答 6） | 规则本身对。“3.1.4” 是网页对 N3337 的编号（第 3 段里“标准转换序列 S1 比 S2 好”那一组的第 4 项；N4659 前面多了 list-initialization 一组，同一条变成 3.2.3）。GPT 的转述还漏了限制条件：两个绑定都不能是“没有 ref-qualifier 的非静态成员函数的隐含对象形参” | [over.ics.rank]/3 |

出处补充：回答 1 说“C++ 标准明确规定引用不是对象”，是对的，只是没给出处。原话在 [expr.new]/1 的 Note（N3337、N4861、现行草案都有）：“because references are not objects, references cannot be created by new-expressions”。

其余说法逐条核对过，没有发现问题（它们对的结论都已经写在正文里）。要留意的有三处：

- 回答 7：“为什么不能只分左值和右值”是设计意图，不是标准原文，正文已标明。
- 回答 8：`static_assert` 只写一个参数是 C++17 的写法，C++11 要带消息；“`R` 展开后相当于 `int&& & y = x;`”只是示意，这种写法本身非法（[dcl.ref]/5），折叠发生在 `R&` 这个类型形成的时候；物化的说法是 C++17 的，N3337 的说法在第六节。
- 没核对：回答 5 提到 isocpp.org 和 Microsoft Learn 的页面，没有给地址，没法核对；对应的事实我用了标准条文和 cppreference 页的原文。

3.2 的例子、3.4 和第五节的两张表，类型和值类别都是对每个表达式用 `decltype((e))` 读出来的（读法见 3.4）；文中的代码块都编译运行过。

## 九、引用初始化的完整判断阶梯：[dcl.init.ref]/5 逐条读

11-27 又贴来七段 GPT 回答（先五段，后补两段，下面称回答 1 到 7）。问题依次是：①四步判断的先后为什么不能乱，“第三条”到底绑什么；②第二条（5.2）的原文是什么，C++14 和 C++17 各条怎么走；③reference-compatible 是什么，`const int& r = n` 属于哪一条，为什么先查引用的种类；④“lvalue/rvalue × 四种引用”的表，以及“第一条先选中、排除 lvalue 那一行，不满足再进 rvalue 那一行”的理解对不对；⑤`double&& r = i` 是不是“先生成 xvalue 再绑定”；⑥`double&& r1 = d` 违反哪一条，5.2.2 末尾的限制是不是只针对 5.2.2.2；⑦“右值引用不能绑 lvalue”这个记法要不要加限定。第六节只给了简版四步，这里补完整：原文、每一条的例子、版本差别。

- 块引用是原文，前一行写出处；“译”是我的翻译，其余是说明。引文里的交叉引用号和脚注略去。
- 核对口径仍是 N3337（C++11）。N4140（C++14）、N4659（C++17）的差别集中在 9.10。条文小号（5.1.1 等）取自 timsong-cpp 网页，N3337、N4140、N4659 三个版本的编号都对过；N3337 源文件里这些条没有编号（更正 8）。
- 例子和表里的写法都编译过：`// error` 的行取消注释后都报错，其余都通过（g++ 11.4 和 clang 14，c++11/14/17/20，共 8 种组合，结果一致）；9.9 的程序还运行过，输出与文中一致。

### 9.1 先备：两组术语

引用指向的类型写成 “cv1 T1”，初始化器的类型写成 “cv2 T2”。`const double& r = i;` 里，“cv1 T1” 是 `const double`，“cv2 T2” 是 `int`。

**原文**（N3337 [dcl.init.ref]/4）：

> Given types “cv1 T1” and “cv2 T2,” “cv1 T1” is reference-related to “cv2 T2” if T1 is the same type as T2, or T1 is a base class of T2. “cv1 T1” is reference-compatible with “cv2 T2” if T1 is reference-related to T2 and cv1 is the same cv-qualification as, or greater cv-qualification than, cv2.

**译**：T1 与 T2 是同一类型，或 T1 是 T2 的基类，叫 reference-related（引用相关）。在此基础上，cv1 的 cv 限定和 cv2 相同或更多，才叫 reference-compatible（引用兼容）。只许加 cv，不许丢 cv。

| cv1 T1（引用指向） | cv2 T2（初始化器） | related | compatible |
|---|---|---|---|
| `int` | `int` | 是 | 是 |
| `const int` | `int` | 是 | 是（加了 const） |
| `int` | `const int` | 是 | 否（丢了 const） |
| `A`（基类） | `B`（派生类） | 是 | 是 |
| `B` | `A` | 否 | 否 |
| `double` | `int` | 否 | 否 |

同一段的末句还规定：T1 是 T2 的基类时，如果这个基类不可访问或有歧义，需要这个绑定的程序非法。

“bind directly”（直接绑定）也是术语，在第 5 段末句：

> In all cases except the last (i.e., creating and initializing a temporary from the initializer expression), the reference is said to bind directly to the initializer expression.

**译**：除了最后一种情形（创建临时对象并用初始化器初始化它），其余都叫直接绑定。

也就是说，直接绑定是引用绑到初始化器的值，或转换函数的结果上，没有再按 T1 造一个新的临时对象来拷贝初始化。初始化器本身可以就是个临时对象（比如 `f()` 返回的类对象），绑它仍是直接绑定。

### 9.2 阶梯总览

“Otherwise” 把各条连成一条链：前面所有条都不成立，才看下一条。顺序是标准定死的，不是几种方式任选。

| 条 | 看什么 | 成立时 | cppreference 里的位置 |
|---|---|---|---|
| 5.1 | 引用是 lvalue 引用；初始化器是 lvalue（不是位域）且 reference-compatible，或类类型经转换函数得到 lvalue | 直接绑定，结束 | Direct binding 的前两项 |
| 5.2 | 否则，引用本身有没有资格：non-volatile 的 `const T&`，或 `T&&` | 有资格才往下看，没有就非法 | Direct binding 里夹着的 “…the program is ill-formed” 那一项 |
| 5.2.1 | 初始化器是 xvalue、class prvalue、array prvalue 或 function lvalue 且 compatible，或类类型经转换函数得到这些 | 直接绑定，结束 | Direct binding 的后两项（按 until C++17、since C++17 分开写） |
| 5.2.2 | 否则 | 造临时对象，引用绑到它（不算直接绑定）；末尾有两条限制 | Indirect binding，第二句 “In this case, T cannot be reference-related to U.” |

5.1 和 5.2.1 各有两种：初始化器本身就是（5.1.1、5.2.1.1），或类类型经转换函数得到（5.1.2、5.2.1.2）。

通俗地说是四道关：①能不能直接绑 lvalue；②不能的话，这种引用有没有资格去接“不是现成 lvalue 的东西”（`const T&` 和 `T&&` 有，`T&` 没有）；③能不能直接绑右值一侧；④都不行才造临时对象，造的时候对 `T&&` 另有一道限制。cppreference 的 Reference initialization 页开头也是这个次序：“Direct binding is considered first, followed by indirect binding, if neither binding is available, the program is ill-formed.” GPT 说的“间接绑定”就是这页的 Indirect binding；[dcl.init.ref] 里没有这个词，只有 bind directly【更正 15】。

### 9.3 5.1：lvalue 引用绑 lvalue

**原文**（N3337 [dcl.init.ref]/5.1）：

> If the reference is an lvalue reference and the initializer expression
>
> - is an lvalue (but is not a bit-field), and “cv1 T1” is reference-compatible with “cv2 T2,” or
> - has a class type (i.e., T2 is a class type), where T1 is not reference-related to T2, and can be implicitly converted to an lvalue of type “cv3 T3,” where “cv1 T1” is reference-compatible with “cv3 T3” (this conversion is selected by enumerating the applicable conversion functions and choosing the best one through overload resolution),
>
> then the reference is bound to the initializer expression lvalue in the first case and to the lvalue result of the conversion in the second case (or, in either case, to the appropriate base class subobject of the object).

**译**：引用是 lvalue 引用，并且初始化器 ①是 lvalue（不能是位域）且 reference-compatible；或者 ②是类类型，T1 与 T2 不 reference-related，能经转换函数得到一个 lvalue（原文脚注：这要求转换函数返回引用类型），且与它 reference-compatible。① 绑到初始化器本身，② 绑到转换结果；是基类的话，绑到基类子对象。

`rd`、`rcd`、`ra`、`ir` 四行是标准 5.1 的原例（`B` 的转换函数我补了函数体），其余几行是我加的：

```cpp
double d = 2.0;
double& rd = d;                 // rd refers to d
const double& rcd = d;          // rcd refers to d
const int cn = 0;
const int& rcc = cn;            // OK: same cv-qualification
// int& rc = cn;                // error: would drop const, not reference-compatible

struct A { };
int g;
struct B : A { operator int&() { return g; } } b;
A& ra = b;                      // ra refers to A subobject in b
int& ir = B();                  // ir refers to the result of B::operator int&
```

- 5.1 只接住，不排除：能直接绑的 lvalue 它接住，接不住的（包括所有 rvalue 引用）都往下掉。把 “lvalue → `T&&`” 挡住的不是它，是 5.2.2 的末句（9.6）。
- 第二种不要求初始化器本身是 lvalue：`B()` 是 prvalue，也能绑 `int&`，绑的是转换函数返回的 lvalue。

### 9.4 5.2：先查引用本身有没有资格

**原文**（N3337 [dcl.init.ref]/5.2）：

> Otherwise, the reference shall be an lvalue reference to a non-volatile const type (i.e., cv1 shall be const), or the reference shall be an rvalue reference.

**译**：否则，引用必须是指向 non-volatile const 类型的 lvalue 引用（即 cv1 必须是 const），或者必须是 rvalue 引用。

三点：

1. 它查的是**引用的种类**，不看初始化器，也不是一种绑定方式。通过只表示可以接着看 5.2.1、5.2.2，后面仍可能失败（`int&& r = n;`）。GPT 回答 1 的流程图把它画成独立的“第二步”，回答 2 自己改了口，说它是“前置资格条件”，以后者为准【更正 12】。
2. “Otherwise” 接的是 5.1 没接住的**一切**，包括 lvalue 初始化器（`const double& r = i;`、`double&& r = i;`）。所以“5.2 以后只处理 rvalue”不对。
3. 放行的是 `const T&`、`T&&`、`const T&&`。`T&`、`volatile T&`、`const volatile T&` 走到这里（5.1 没接住）就非法，没有别的办法了。

前两行是标准的原例，注释也是原文：

```cpp
int i = 2;
// double& rd2 = 2.0;           // error: not an lvalue and reference not const
// double& rd3 = i;             // error: type mismatch and reference not const
// const volatile int& rv = 10; // error: the referenced type is volatile
const double& rcd = i;          // OK: passes 5.2, then 5.2.2 creates a temporary double
```

### 9.5 5.2.1：直接绑到右值一侧

**原文**（N3337 [dcl.init.ref]/5.2.1）：

> If the initializer expression
>
> - is an xvalue, class prvalue, array prvalue or function lvalue and “cv1 T1” is reference-compatible with “cv2 T2”, or
> - has a class type (i.e., T2 is a class type), where T1 is not reference-related to T2, and can be implicitly converted to an xvalue, class prvalue, or function lvalue of type “cv3 T3”, where “cv1 T1” is reference-compatible with “cv3 T3”,
>
> then the reference is bound to the value of the initializer expression in the first case and to the result of the conversion in the second case (or, in either case, to an appropriate base class subobject). In the second case, if the reference is an rvalue reference and the second standard conversion sequence of the user-defined conversion sequence includes an lvalue-to-rvalue conversion, the program is ill-formed.

**译**：初始化器 ①本身是 xvalue、class prvalue、array prvalue 或 function lvalue，且 reference-compatible；或者 ②是类类型，T1 与 T2 不 reference-related，能经转换函数得到 xvalue、class prvalue 或 function lvalue，且与它 reference-compatible。① 绑到初始化器的值，② 绑到转换结果；是基类的话，绑到基类子对象。在 ② 里，如果引用是 rvalue 引用，而转换序列的第二个标准转换含 lvalue-to-rvalue 转换，程序非法。

四类初始化器各绑到哪：

| 初始化器 | 绑到 | 例 |
|---|---|---|
| xvalue | 它指代的那个对象，不再新建 | `static_cast<int&&>(i2)` 绑到 `i2` |
| class prvalue | 这个类对象；引用类型是基类时，绑到其中的基类子对象 | `B f()` 返回的对象，`const A& rca2 = f();` 绑到其中的 `A` 子对象，没有另造一个 `A` |
| array prvalue | 这个数组对象，少见 | `Arr{1, 2, 3}`（`Arr` 是 `int[3]`） |
| function lvalue | 这个函数 | `void (&&rf)() = func;` |

到 `rri2` 为止是标准的原例，注释也是原文（`f` 和 `X` 的转换函数我补了函数体），后面的 `Arr`、`func` 是我加的：

```cpp
struct A { };
struct B : A { };
B f() { return B(); }
const A& rca2 = f();                // bound to the A subobject of the B rvalue.
A&& rra = f();                      // same as above
struct X {
    operator B() { return B(); }
    operator int&() { static int v = 0; return v; }
} x;
const A& r = x;                     // bound to the A subobject of the result of the conversion
int i2 = 42;
int&& rri = static_cast<int&&>(i2); // bound directly to i2
B&& rrb = x;                        // bound directly to the result of operator B
// int&& rri2 = X();                // error: lvalue-to-rvalue conversion applied to the result of operator int&

typedef int Arr[3];
Arr&& ra2 = Arr{1, 2, 3};           // array prvalue
void func() { }
void (&&rf)() = func;               // function lvalue binds an rvalue reference
```

- **C++11/14 的这一条不含非类 prvalue**：`const int& r = 10;`、`int&& r = 10;` 不在这里，走 5.2.2；C++17 起才改成 “an rvalue”，并进来（9.10）。GPT 把这一条说成“右值一侧的直接绑定”（回答 1 的流程图、回答 4），在 C++11/14 里不能理解成“所有 rvalue”【更正 14】。
- function lvalue 能绑 `T&&` 是这一条的特例，标准只在列表里写了它，没写理由。GPT 的解释是“因为函数不是对象，不存在普通对象意义上的移动、临时对象创建等问题”，这是它的推断，不要当结论记。它举的 array prvalue 例子 `int arr[3]; int (&r)[3] = arr;` 其实是 array lvalue，走 5.1，上面的 `Arr{1, 2, 3}` 才是 array prvalue【更正 16】。
- 绑 class prvalue 时，那个类对象本身是临时对象（`f()` 的结果），引用会延长它的生命期。所以“直接绑定”不等于“没有临时对象”，只是没有再按 T1 造一个新的临时对象来拷贝初始化。

### 9.6 5.2.2：造临时对象，和末尾的两条限制

**原文**（N3337 [dcl.init.ref]/5.2.2）：

> Otherwise, a temporary of type “cv1 T1” is created and initialized from the initializer expression using the rules for a non-reference copy-initialization. The reference is then bound to the temporary. If T1 is reference-related to T2, cv1 shall be the same cv-qualification as, or greater cv-qualification than, cv2. If T1 is reference-related to T2 and the reference is an rvalue reference, the initializer expression shall not be an lvalue.

**译**：否则，创建一个 “cv1 T1” 类型的临时对象，用初始化器按非引用的拷贝初始化规则初始化它，引用绑到这个临时对象。如果 T1 与 T2 reference-related，cv1 的 cv 限定必须和 cv2 相同或更多。如果 T1 与 T2 reference-related，并且引用是 rvalue 引用，初始化器不能是 lvalue。

最后一句就是“lvalue 不能绑 `T&&`”的出处（N4140、N4659 里是 5.2.2.4）。它只拦 related 的类型，不相关的（`int` → `double`）不拦。标准的例子成对给，注释也是原文（`rcv`、`rrd4`、`rrd5` 三行是我加的）：

```cpp
const double& rcd2 = 2;         // rcd2 refers to temporary with value 2.0
double&& rrd = 2;               // rrd refers to temporary with value 2.0
const volatile int cvi = 1;
const volatile int& rcv = cvi;  // OK: same cv-qualification
// const int& r2 = cvi;         // error: type qualifiers dropped
double d2 = 1.0;
// double&& rrd2 = d2;          // error: copying lvalue of related type
int i3 = 2;
double&& rrd3 = i3;             // rrd3 refers to temporary with value 2.0

double&& rrd4 = 2.0;                        // OK: a prvalue, not an lvalue
double&& rrd5 = static_cast<double&&>(d2);  // OK: an xvalue, bound directly to d2
```

- `rrd2` 被拒：`double` 与 `double` related，`d2` 是 lvalue。同一个 `d2` 换成 xvalue（`rrd5`）或 prvalue（`rrd4`）就通过：末句只拦 lvalue，`rrd5` 直接绑到 `d2`，`rrd4` 绑到临时对象。`rrd3` 通过：`double` 与 `int` 不 related。
- 基类也算 related：`struct B : A {}` 时，`B b; A&& r = b;` 非法，`A&& r = B();` 合法（走 5.2.1）。
- 编号随版本变：N3337 的 5.2.2 不分小条；N4140、N4659 拆成 5.2.2.1 到 5.2.2.4（两个版本的差别见 9.10 的表）。以 N4140 为例：5.2.2.1（T1 是类类型：用户定义转换）和 5.2.2.2（T1 不是类类型：造临时对象）是两种做法，其后 “If T1 is reference-related to T2:” 引出 5.2.2.3（cv1 不少于 cv2）和 5.2.2.4（`T&&` 不能配 lvalue）。后两条管整个 5.2.2，不只属于 5.2.2.2，两种做法都要过这一关：T1 是类类型时也一样，上面基类那条的 `B b; A&& r = b;` 就被拒。GPT 引的 “5.2.2.2”“5.2.2.4” 是 N4140 的编号【更正 17】。
- 末句是对程序的静态要求（shall）：`double&& r = d2;` 整句非法，不是造出临时对象之后才发现错。标准对 `rrd2` 的说明只有注释里的 “copying lvalue of related type”，没有再写理由；GPT 回答 6 说它是“为了防止在间接绑定过程中，通过创建临时对象，绕过原本的引用绑定限制”，这是设计意图，没有出处，不要当结论记【更正 18】。

### 9.7 用阶梯走几个例子

下面 `n`、`i` 是 `int` 变量，`struct B : A { };`；按 C++11/14 的走法，C++17 的差别见 9.10。

| 代码 | 5.1 | 5.2 | 5.2.1 | 5.2.2 | 结果 |
|---|---|---|---|---|---|
| `int& r = n;` | 成立 | | | | 直接绑定到 `n` |
| `int& r = 10;` | 不成立：不是 lvalue | 不成立：`int&` 既不是 `const T&`，也不是 `T&&` | | | 非法 |
| `const int& r = 10;` | 不成立 | 放行 | 不成立：`int` 的 prvalue 不在列表里 | 成立：造临时 `int` | 合法，绑到临时对象 |
| `int&& r = std::move(n);` | 不成立：不是 lvalue 引用 | 放行 | 成立：xvalue | | 直接绑定到 `n` |
| `int&& r = n;` | 不成立 | 放行 | 不成立：`n` 是非类类型的 lvalue | 被末句拦住：`int` 与 `int` related，`n` 是 lvalue | 非法 |
| `double&& r = i;` | 不成立 | 放行 | 不成立：`i` 是非类类型的 lvalue | 成立：造临时 `double`；与 `int` 不 related，末句不拦 | 合法，绑到临时 `double` |
| `A&& r = B();` | 不成立 | 放行 | 成立：class prvalue | | 直接绑定到 `A` 子对象 |
| `B b; A&& r = b;` | 不成立 | 放行 | 不成立：`b` 是 lvalue | 被末句拦住：`A` 是 `B` 的基类，related，`b` 是 lvalue | 非法 |

回答 6 用 N4140 的小号把 `double&& r1 = d;` 的路径写细了，`int&& r = n;` 同理：5.1 不成立（不是 lvalue 引用）；5.2 通过（是 rvalue 引用）；5.2.1.1 不成立（`n` 是 lvalue，不在列表里）；5.2.1.2 不成立（`int` 不是类类型）；5.2.2.2 进入（T1 不是类类型，要造临时对象）；5.2.2.3 通过（cv 相同）；5.2.2.4 违反（引用是 rvalue 引用，初始化器是 lvalue），非法。

### 9.8 “lvalue/rvalue × 四种引用”的表：只在 related 时成立

常见的那张表（lvalue 一行 yes、yes、no、no，rvalue 一行 no、yes、yes、yes）是对的，但它只是 related 这一类的结果。补上不 related 的，是这样（每格都实测过）：

| 初始化器 | `T&` | `const T&` | `T&&` | `const T&&` |
|---|---|---|---|---|
| related（同类型或基类）的 lvalue | 可以（5.1） | 可以（5.1） | 不行（5.2.2 末句） | 不行（5.2.2 末句） |
| related 的 rvalue | 不行（5.2） | 可以 | 可以 | 可以 |
| 不 related（`int` → `double`）的 lvalue 或 rvalue | 不行（5.2） | 可以，临时对象 | 可以，临时对象 | 可以，临时对象 |

- 5.1 没有“排除”任何东西。第一行左边两格是 5.1 接住的；右边两格的“不行”，是 9.6 里那句 “…the initializer expression shall not be an lvalue” 拦的。
- “lvalue 一行不满足，就进 rvalue 一行”也不准：5.2 的 “Otherwise” 接的是 5.1 没接住的一切，lvalue 也会走到后面。对不 related 的类型，lvalue 和 rvalue 没有差别，都造临时对象，这就是 `double&& r = i;` 合法的原因。
- 所以“右值引用不能绑 lvalue”要加限定。回答 7 的说法是：对于普通对象，右值引用不能直接绑 lvalue，但 lvalue 可以经类型转换得到右值或临时对象，再初始化右值引用，function lvalue 是例外。方向对，写具体些。不 related 的类型，lvalue 有两条路绑 `T&&`：①造临时对象（`double&& r = i;`，5.2.2）；②类类型的 lvalue 经转换函数得到 xvalue、class prvalue 或 function lvalue（`B&& rrb = x;`，5.2.1 的第二种，代码在 9.5；转换函数返回 lvalue 的不行，`int&& rri2 = X();`）。related 的类型只有一个例外：③function lvalue 本身（`void (&&rf)() = func;`，5.2.1 的第一种）。其余 related 的 lvalue 都不行（9.6 的末句），就是表第一行右边两格。
- 表的前提是 cv1 不少于 cv2。`const T` 的 class prvalue、xvalue 绑 `T&&` 要丢 const，非法（`A&& r = fca();`，`fca` 返回 `const A`）；非类 prvalue 的 cv 在表达式层面就被丢掉了，所以 `const int fci(); int&& r = fci();` 合法（N3337 [basic.lval]/4；N4140、N4659 是 [expr]/6）。GPT 回答 4 说“`const T` 类型的右值不能绑 `T&&`”说宽了【更正 13】。

一句话的模型：标准先试最直接的绑定（5.1）；不行，就按引用的种类筛一遍（5.2）；再试直接绑右值一侧（5.2.1）；最后才造临时对象（5.2.2），造的时候拦住“related 的 lvalue 绑 `T&&`”。

### 9.9 `double&& r = i`：初始化来源和绑到的对象

按 C++11 的阶梯走（9.7 表里那一行）：`r` 绑到一个新的临时 `double`（值是 `2.0`），不是 `i`。要分清两件事：引用是用什么表达式初始化的，和它最后绑到哪个对象。`double&& r = i;` 用 lvalue `i` 初始化，绑到的是新临时对象；`int&& s = std::move(j);` 用 xvalue 初始化，绑到的就是 `j`。程序里的 `a`、`b` 用 `const` 引用演示同一件事（`const int&` 直接绑 `n`，`const double&` 造临时对象）：

```cpp
#include <iostream>
#include <utility>

int main() {
    int n = 1;
    const int& a = n;       // bound directly to n
    const double& b = n;    // bound to a temporary double
    n = 5;
    std::cout << a << ' ' << b << '\n';

    int i = 2;
    double&& r = i;         // a temporary double, not i
    r = 3.5;
    std::cout << i << ' ' << r << '\n';

    int j = 2;
    int&& s = std::move(j); // bound directly to j
    s = 7;
    std::cout << j << '\n';
}
```

```text
5 1
2 3.5
7
```

`a` 直接绑到 `n`，`n` 改成 5 后读到 5；`b` 绑的是临时 `double`，还是 1。`r = 3.5` 改的是临时对象，`i` 不变；`s = 7` 改的就是 `j`。

回答 5 的问题是：是不是“先生成一个 xvalue，再绑到这个 xvalue 上”。这是 C++17 的说法：

**原文**（N4659 [dcl.init.ref]/5.2.2.2）：

> Otherwise, the initializer expression is implicitly converted to a prvalue of type “cv1 T1”. The temporary materialization conversion is applied and the reference is bound to the result.

**原文**（N4659 [conv.rval]/1）：

> A prvalue of type T can be converted to an xvalue of type T. This conversion initializes a temporary object of type T from the prvalue by evaluating the prvalue with the temporary object as its result object, and produces an xvalue denoting the temporary object.

**译**：先把初始化器隐式转换成 “cv1 T1” 类型的 prvalue（`i` 转成值为 `2.0` 的 `double` prvalue），再做 temporary materialization：用这个 prvalue 初始化一个临时对象，并得到指代这个临时对象的 xvalue，`r` 绑到这个 xvalue。C++11/14 的原文（9.6）没有提 xvalue，只说创建临时对象再绑定，两种写法的结果相同。

### 9.10 C++17 起有什么变化

**原文**（N4659 [dcl.init.ref]/5.2.1：第一项，以及两项之后的一段）：

> is an rvalue (but not a bit-field) or function lvalue and “cv1 T1” is reference-compatible with “cv2 T2”, or
>
> …
>
> then the value of the initializer expression in the first case and the result of the conversion in the second case is called the converted initializer. If the converted initializer is a prvalue, its type T4 is adjusted to type “cv1 T4” and the temporary materialization conversion is applied. In any case, the reference is bound to the resulting glvalue (or to an appropriate base class subobject).

**译**：5.2.1.1 的初始化器类别改成 “rvalue（非位域）或 function lvalue”；符合条件的初始化器（或转换结果）叫 converted initializer，它如果是 prvalue，先按引用的 cv 调整类型，再做 temporary materialization，引用绑到得到的 glvalue 上。

| 项 | C++11（N3337） | C++14（N4140） | C++17（N4659） |
|---|---|---|---|
| 5.1、5.2 | 实质相同 | 同左 | 同左 |
| 5.2.1 初始化器类别 | xvalue、class prvalue、array prvalue、function lvalue | 同左，xvalue 加 “but not a bit-field” | rvalue（非位域）或 function lvalue |
| 5.2.1 怎么绑 | 绑到初始化器的值 | 同左 | prvalue 先 temporary materialization，再绑到得到的 glvalue |
| 5.2.2 | 一条：造临时对象并拷贝初始化，后接两条限制 | 拆成 5.2.2.1（T1 是类类型）、5.2.2.2（T1 不是类类型）、5.2.2.3、5.2.2.4（两条限制） | 5.2.2.1：T1 或 T2 是类类型且不 related，用户定义转换；5.2.2.2：否则转成 prvalue 再实质化；5.2.2.3、5.2.2.4 同左 |
| `int&& r = 10;` | 5.2.2，造临时对象，不算直接绑定 | 同左 | 5.2.1，直接绑定（经实质化） |
| 末句 “bind directly” 里排除的“最后一种” | creating and initializing a temporary from the initializer expression | 同左 | implicitly converting the initializer expression to the underlying type of the reference |

同一段代码在 C++11 和 C++17 下都合法，临时对象的生命期也一样（延长到引用的生命期），变的是标准的描述方式，和 “是不是直接绑定” 的分类。第六节的“版本差别”讲了 prvalue 整体的调整。

- N4659 [dcl.init.ref]/4 还给 reference-compatible 加了一种：T2 是 “noexcept function”、T1 是 “function”，且函数类型其余相同。对象类型不受影响。
- C++20 及以后：N4861 起 reference-related 改用 “similar”，5.2 改写成 “Otherwise, if the reference is an lvalue reference to a type that is not const-qualified or is volatile-qualified, the program is ill-formed.”；现行草案把 5.2.2 末尾的两条限制换成 5.4 开头的一句：“Otherwise, T1 shall not be reference-related to T2.” cppreference 的 Indirect binding 里也有这一句：“In this case, T cannot be reference-related to U.”

### 9.11 GPT 回答里需要更正的地方（接第八节的编号）

| # | GPT 的说法（出处） | 问题 | 依据 |
|---|---|---|---|
| 12 | 回答 1 的流程图把 5.2 画成独立的“第二步：非 const 或 volatile 的 lvalue 引用 → 非法”；回答 2 自己改口，说它是“前置资格条件” | 以改口后的为准。5.2 查引用的种类，不看初始化器，不是绑定方式。“非 const 或 volatile 的 lvalue 引用”也含糊，原文是 “lvalue reference to a non-volatile const type” 以外的 lvalue 引用 | [dcl.init.ref]/5.2 |
| 13 | “`const T` 类型的右值不能绑 `T&&`”（回答 4） | 只对 class prvalue 和 xvalue 成立；非类 prvalue 的 cv 被丢掉，`const int fci(); int&& r = fci();` 合法 | N3337 [basic.lval]/4；N4140、N4659 [expr]/6 |
| 14 | 5.2.1 是“rvalue 一侧的直接绑定”（回答 1 流程图的第③步；回答 4：“5.2.1 确实主要处理右值一侧的绑定”） | 在 C++11/14 里，“右值一侧”不等于所有 rvalue：5.2.1 的列表不含非类 prvalue，`int&& r = 10;`、`const int& r = 10;` 走 5.2.2。C++17 起才改成 “an rvalue” | 5.2.1.1 的各版原文（9.10） |
| 15 | “间接绑定”（回答 1、3、5） | [dcl.init.ref] 里没有这个词，只有 bind directly，创建临时对象那一种“不算”。cppreference 的 Reference initialization 页用 Direct binding / Indirect binding 作小节名，所以这个说法有出处，出处是 cppreference，不是标准；笔记里用这个词要写明这一点 | [dcl.init.ref]/5 末句；cppreference |
| 16 | 回答 1 举 `int arr[3]; int (&r)[3] = arr;` 当 array prvalue 的例子；说 function lvalue 能绑 `T&&` 是“因为函数不是对象，不存在普通对象意义上的移动、临时对象创建等问题” | 前者是 array lvalue，走 5.1（GPT 随后也这么说）。后者是 GPT 的推断，标准只在 5.2.1 的列表里写了 function lvalue，没写理由，不要当结论记 | [dcl.init.ref]/5.2.1 |
| 17 | 各回答引的小号（5.1.1、5.2.1.1、5.2.2.2、5.2.2.4 等） | 对得上 N4140 的网页编号，不是错；但 N3337 的 5.2.2 不分小条，N4659 的 5.2.2.2 内容已变，引用时要写版本 | 9.6、9.10；更正 8 |
| 18 | 5.2.2.3、5.2.2.4 “是为了防止在间接绑定过程中，通过创建临时对象，绕过原本的引用绑定限制”（回答 6） | 效果的概括没错，但“为了……”是设计意图，标准没写；标准只在例子的注释里说 “copying lvalue of related type”。不要当结论记 | [dcl.init.ref]/5 的例子注释；9.6 |

其余说法逐条核对过，没有发现问题：5.1、5.2、5.2.1、5.2.2 的原文引用；5.2.1 里 “lvalue-to-rvalue” 的那条限制；function lvalue 绑 `T&&`；N4659 里 reference-compatible 增加 `noexcept` 函数那一种；C++17 里 prvalue 转换再 temporary materialization 的描述；`double&& r = i` 修改 `r` 不影响 `i`；回答 6 里 `double&& r1 = d` 违反 N4140 的 5.2.2.4、两条限制只在 T1 与 T2 related 时检查、`double&& r3 = static_cast<double&&>(d)` 直接绑到 `d`；回答 7 里 function lvalue 可以绑 `T&&`。回答 1 说“cppreference 对这两个时期分别列出了规则”也对：该页 5.2.1 对应的那一条分 until C++17 和 since C++17 两种写法。

## 十、函数返回值与 prvalue 的 result object：从语言到机器

11-30 又贴来四段 GPT 回答（下称回答 1 到 4）。问题依次是：①函数返回值（按值、`T&`、`T&&`）在语言里是什么、机器里怎么实现，并请它指出一段“我对函数返回值的理解”里的问题（10.10 逐条对照）；②C++17 前后 prvalue 有什么不同、为什么改，临时量实质化是什么，保证拷贝消除保证了哪一次，表达式有没有生命周期，prvalue 的定义前后怎么写；③追问：连续几层返回 prvalue 的调用能不能一路不实质化，“创建临时对象”和“产生 xvalue”是不是一回事；④再问：`return` 的操作数怎样初始化返回的引用或 prvalue 结果对象，C++17 前后各怎样，RVO、NRVO 在哪些情况下被允许、被禁止（10.5 的判断表、10.6 的引用表按这个问题整理，逐项的计数在 10.9.1）。GPT 讲的是语言层，机器层只讲到概念；10.8 对着 Itanium C++ ABI、各平台 ABI 的原文补齐，10.9 是编译器和汇编的实测，都不是 GPT 的内容。回答 4 的原文附在最后（10.12）。

- 这套模型是 C++17 才有的，所以本节主要引 N4659（C++17），N3337 的旧写法并排放。块引用是原文，前一行写出处，“译”是我的翻译；引文里的交叉引用号和脚注略去，小号取自 timsong-cpp 网页。第六节已讲的延长生命期的例外、9.9 的 [conv.rval]/1 原文、9.10 的 [dcl.init.ref] 版本差别，这里不重复，只指过去。

- 例子都编译过（g++ 11.4 和 clang 14，`-std=c++11/14/17/20`，`-Wall -Wextra -pedantic-errors -Werror`，共 8 种组合）：`// error` 的行取消注释后都报错；带输出的程序运行过，输出与文中一致。只有 C++17 起才能编译的例子会写明（C++11/14 下两家都报错）。10.9.1 的总表来自那段程序，在 g++、clang × `-O0`、`-O2` × 四个标准 × 是否加 `-fno-elide-constructors` 共 32 种配置下跑过，除总表里标 ※ 的行外结果一致；汇编除注明外是 g++ 11.4 `-O1` 的输出。

- 全节分两部分：10.1 到 10.7 讲语言语义，是正文；10.8 讲 ABI 的原理，10.9 放编译器和汇编的实验（计数总表、程序、地址实验），是扩展。10.10 到 10.12 是对照、更正和原文。

主线（括号里是展开的小节）：

1. 调用表达式的值类别只看返回类型：`T` 是 prvalue，`T&` 是 lvalue，`T&&` 是 xvalue（10.1）。
2. C++17 起，prvalue 是“初始化器”：求值时初始化一个对象，这个对象叫 result object，由使用场合决定。result object 不是临时对象的同义词：`T t = f();` 里它是 `t`（10.2）。
3. return 语句用操作数拷贝初始化这次调用的结果：按值返回时初始化 result object，返回引用时初始化返回的引用（10.3）。
4. 临时对象通常在 prvalue 需要当 glvalue 用（绑定引用、取成员、弃值……）时通过实质化产生；标准还另列了几处创建临时对象的场合，包括为寄存器传递而造的中转对象和抛出异常时造的异常对象（10.4）。
5. 按值返回：操作数是同类型 prvalue 时，C++17 起直接初始化 result object，没有拷贝、移动，也不要求拷贝、移动构造函数，但仍要求析构函数；操作数是自动对象的名字时，NRVO 是允许但可选的优化，不做就隐式移动；其余情况按初始化规则调用构造函数；平凡类型和常量表达式各有一条例外（10.5）。
6. 返回引用不创建对象；拷贝、移动发生在调用者用它初始化新对象的时候；危险在寿命（10.6、10.7）。
7. 机器上：对要穿过 ABI 边界的调用，结果走寄存器还是内存由 ABI 按类型定。Itanium C++ ABI 下，对调用而言非平凡的类传隐藏地址、被调用者直接构造在目的地，各平台的分类和寄存器不同；优化改变的是目的地、次数和栈槽（10.8、10.9）。
8. 最初那段理解哪些对、哪些要改，见 10.10；GPT 回答里不准的地方见 10.11。

### 10.1 先分清几层，再看调用表达式的值类别

“函数怎么返回一个对象”里有几层，各管各的：

| 层 | 管什么 | 出处 |
|---|---|---|
| 语言 | 调用表达式的值类别；结果是不是对象、是哪个对象、活多久；哪些拷贝、移动可以或必须不做 | C++ 标准 |
| C++ ABI | 哪些类的返回值必须由调用者给地址、被调用者构造在那里（“对调用而言非平凡”的类） | Itanium C++ ABI（g++、clang 在 Linux 上用）；Windows 上的 MSVC 另有一套约定 |
| 平台 psABI | 结果走寄存器还是内存；走内存时隐藏指针放在哪个寄存器；各类型怎么分类 | x86-64 System V psABI、AAPCS64、Windows x64 调用约定 |
| 编译器 | 把哪个对象的地址传进去；局部变量能不能直接放在那个地址上（NRVO）；栈槽怎么复用；内联 | 实现自由，受 as-if 规则约束；拷贝省略是标准明文允许的例外【更正 25】 |

对要穿过 ABI 边界的调用（外部可见的函数、函数指针、虚函数、分开编译的调用），走寄存器还是走内存由 ABI 按返回类型静态规定，不是优化决定的：调用者和被调用者互相看不见，只能靠约定，`-O0` 和 `-O2` 一样【更正 24】。优化改变的是最后一行；编译器看得见全部调用的函数（内联了，或者内部链接）不受这个约定约束，依据见 10.8，一个例子见 10.9.3。

语言层的第一件事是调用表达式的值类别：只看返回类型，和 return 后面操作数的类别无关（原文见 3.3）：

| 返回类型 | 调用表达式 |
|---|---|
| `T` | prvalue |
| `T&` | lvalue |
| `T&&` | xvalue |
| `void` | prvalue（cv void，没有 result object，见 10.2） |

下面三个函数的操作数分别是 lvalue、lvalue、xvalue，调用却依次是 prvalue、lvalue、xvalue：

```cpp
#include <type_traits>
#include <utility>

struct T {};
T obj;

T   f1() { return obj; }               // the operand obj is an lvalue
T&  f2() { return obj; }               // the operand obj is an lvalue
T&& f3() { return std::move(obj); }    // the operand std::move(obj) is an xvalue

static_assert(std::is_same<decltype((f1())), T>::value, "f1(): prvalue");
static_assert(std::is_same<decltype((f2())), T&>::value, "f2(): lvalue");
static_assert(std::is_same<decltype((f3())), T&&>::value, "f3(): xvalue");
```

### 10.2 prvalue 与 result object：旧模型和新模型

先对一下几个词：

| 词 | 是什么 | 例 |
|---|---|---|
| 表达式 | 运算符和操作数的序列，指定一次计算；会被求值，不是对象，没有寿命（10.7） | `f()` |
| 值类别 | 表达式的属性（第三节） | `f()` 是 prvalue |
| result object | 角色：被某个 prvalue 初始化的那个对象，由使用场合决定 | `T t = f();` 里是 `t` |
| 临时对象 | 一种具体的对象：prvalue 实质化时新造的对象（它同时是那个 prvalue 的 result object）；标准还列了为寄存器传递而造的中转对象和抛出异常时造的异常对象（下面的 [class.temporary]/1） | `const T& r = f();` 里新造的那个 |

新旧两个模型的对照：

| | C++11/14（N3337） | C++17 起（N4659） |
|---|---|---|
| prvalue 是什么 | 表达式，“pure” rvalue；措辞却把 rvalue 说成“xvalue、临时对象或其子对象、或不与对象关联的值”，表达式和对象混在一起；返回 prvalue 等场合创建临时对象 | 表达式：求值时初始化一个对象，或算出运算符操作数的值；不是对象 |
| 对象何时出现 | 先有临时对象，再拷贝、移动进目标 | 由使用场合决定：谁是 result object 就初始化谁；需要 glvalue 时才实质化 |
| `T t = f();` | 拷贝、移动可以省略但不强制；拷贝、移动构造函数必须可访问、未 delete | 直接用 prvalue 初始化 `t`（[dcl.init]/17.6.1）：没有拷贝，也不要求有拷贝、移动构造函数（平凡类型有例外，10.5） |
| NRVO（`return x;`） | 可选（[class.copy]/31.1） | 仍可选（[class.copy.elision]/1.1；求值常量表达式时不许省略，10.5） |

值类别是表达式的分类，prvalue 在任何一版里都是表达式，不是对象。N3337 的措辞把 rvalue 说成“临时对象”，表达式和对象混在了一起；P0135 也说旧定义难懂（引文在后面）。下面是这张表在条文里的出处。旧模型：

**原文**（N3337 [basic.lval]/1，节选）：

> An rvalue (so called, historically, because rvalues could appear on the right-hand side of an assignment expression) is an xvalue, a temporary object or subobject thereof, or a value that is not associated with an object.
>
> A prvalue (“pure” rvalue) is an rvalue that is not an xvalue.

**译**：rvalue（历史上这样叫，因为 rvalue 可以出现在赋值表达式的右边）是 xvalue、临时对象或其子对象，或者不与对象关联的值。prvalue（“pure” rvalue）是不属于 xvalue 的 rvalue。

**原文**（N3337 [class.temporary]/1，第一句）：

> Temporaries of class type are created in various contexts: binding a reference to a prvalue, returning a prvalue, a conversion that creates a prvalue, throwing an exception, entering a handler, and in some initializations.

**译**：类类型的临时对象在多种场合创建：把引用绑到 prvalue、返回 prvalue、产生 prvalue 的转换、抛出异常、进入处理程序，以及某些初始化。

新模型：

**原文**（N4659 [basic.lval]/1，节选）：

> A glvalue is an expression whose evaluation determines the identity of an object, bit-field, or function.
>
> A prvalue is an expression whose evaluation initializes an object or a bit-field, or computes the value of the operand of an operator, as specified by the context in which it appears.

**译**：glvalue 是求值时确定对象、位域或函数的身份的表达式。prvalue 是求值时初始化一个对象或位域，或者算出运算符操作数的值的表达式，具体由它所在的上下文决定。

N4861（C++20）把后一条改成 “… computes the value of an operand of an operator, as specified by the context in which it appears, or an expression that has type cv void”：“the operand” 变成了 “an operand”，末尾多了 cv void 一项。【更正 20】

**原文**（N4659 [class.temporary]/1，前半）：

> Temporary objects are created
>
> - when a prvalue is materialized so that it can be used as a glvalue,
> - when needed by the implementation to pass or return an object of trivially-copyable type (see below), and
> - when throwing an exception.

**译**：临时对象在这些时候创建：prvalue 实质化，以便当作 glvalue 使用；实现为传入或返回平凡可复制类型的对象而需要时（见下）；抛出异常时。

对照 N3337 的那一句，“returning a prvalue”“a conversion that creates a prvalue”“in some initializations” 不在了，“binding a reference to a prvalue” 换成了更一般的 “a prvalue is materialized”：返回 prvalue 本身不再创建临时对象，这就是 C++17 的改变在条文里的样子。第二条是为寄存器传递留的口子（10.8）。

C++17 新增的是 result object：

**原文**（N4659 [basic.lval]/2）：

> The result object of a prvalue is the object initialized by the prvalue; a prvalue that is used to compute the value of an operand of an operator or that has type cv void has no result object. [Note: Except when the prvalue is the operand of a decltype-specifier, a prvalue of class or array type always has a result object. For a discarded prvalue, a temporary object is materialized; see Clause [expr]. — end note]

**译**：prvalue 的 result object 是被这个 prvalue 初始化的对象；用来算运算符操作数的值的 prvalue、以及 cv void 的 prvalue，没有 result object。Note：除了 decltype 的操作数，类类型或数组类型的 prvalue 恒有 result object；被丢弃的 prvalue 会实质化出一个临时对象。

N4861 把前半句改成 “a non-discarded prvalue that is used to compute the value of an operand of a built-in operator …”（[basic.lval]/5），Note 里写成 “For a discarded prvalue that has type other than cv void, a temporary object is materialized”。

类类型和数组类型恒有，其他类型要看场合：`int` 的 prvalue 做运算符的操作数（`(a + 1) * 3` 里的 `a + 1`）没有 result object，只是个值；`int x = a + 1;` 里 `a + 1` 的 result object 才是 `x`。【更正 19】

result object 不等于临时对象。result object 说的是角色：被这个 prvalue 初始化的那个对象，可以是任何对象；临时对象说的是对象的一种。两者在实质化时重合：`const T& r = f();` 里 `f()` 的 result object 就是新造的临时对象。更常见的情形不重合：`T t = f();` 里 result object 是 `t`，没有临时对象；`return f();` 里是外层那次调用的 result object（10.3、10.5.1）。

为什么改，P0135R0（Richard Smith，2015-09-27）的开头：

**原文**（P0135R0，摘要部分）：

> The approach described herein achieves this not by eliding a copy, but by reworking the definition of the value categories (glvalue versus prvalue) such that it is unnatural to perform the copy in the first place.

**译**：这里的做法不是省略一次拷贝，而是重写值类别（glvalue 与 prvalue）的定义，让“做这次拷贝”本身变得不自然。

- 提案列的理由：不可移动类型没法写工厂函数；性能不能靠可选的省略（有人只好改用输出参数）；“almost always auto” 对不可移动类型不成立（`auto x = make();` 报错）；执行语义不该由实现随意决定。
- 提案还说旧定义难懂：“an expression that creates a temporary object designates an object, so why is it not an lvalue?”（创建临时对象的表达式指代一个对象，为什么它不是 lvalue？）新定义一句话：“prvalues perform initialization, glvalues produce locations.”（prvalue 做初始化，glvalue 产出位置。）
- 值类别的划分结果没变：“it does not change the classification of any existing expression”（不改变任何现有表达式的分类），所以 `T()` 仍是 prvalue，`std::move(x)` 仍是 xvalue。
- 提案只处理“临时对象初始化另一个对象”这一种；NRVO 被明确排除：“the cases where NRVO is possible are subtle and a simple guarantee is difficult to give”（NRVO 适用的情形很微妙，难给出简单的保证），所以 NRVO 仍是可选优化。
- P0135R1 是条文措辞，同时解决 CWG 1565、1590、1599、1697、2022（部分）。它对 [class.temporary]/1 的改动里，“returning a prvalue”“a conversion that creates a prvalue”“in some initializations”“or otherwise avoided”（10.5）都带删除标记，新增的是上面 N4659 的前两条（第三条 “throwing an exception” 原来就有）。
- 微软 C++ 团队博客（Sy Brand，2018-12-11，“Guaranteed Copy Elision Does Not Elide Copies”）：“Not guaranteed copy elision. Deferred temporary materialization.”（与其叫保证拷贝消除，不如叫延迟的临时量实质化。）

### 10.3 return 语句初始化的是“结果”

return 语句做的事，要用到 10.2 的 result object。

**原文**（N4659 [stmt.return]/2）：

> A return statement with any other operand shall be used only in a function whose return type is not cv void; the return statement initializes the glvalue result or prvalue result object of the (explicit or implicit) function call by copy-initialization from the operand. [Note: A return statement can involve an invocation of a constructor to perform a copy or move of the operand if it is not a prvalue or if its type differs from the return type of the function. A copy operation associated with a return statement may be elided or converted to a move operation if an automatic storage duration variable is returned. — end note]

**译**：其他操作数的 return 只能用在返回类型不是 cv void 的函数里；return 语句用操作数**拷贝初始化**这次（显式或隐式）函数调用的 glvalue 结果或 prvalue 的 result object。Note：操作数不是 prvalue、或类型与返回类型不同时，return 可能调用构造函数来拷贝或移动操作数；返回自动存储期变量时，拷贝可以省略，或改成移动。

N4950（C++23）起这一句改成了 “the return statement initializes the returned reference or prvalue result object of the (explicit or implicit) function call by copy-initialization from the operand”（return 语句用操作数拷贝初始化这次函数调用返回的引用或 prvalue 结果对象），意思相同。【更正 27】

N3337 里没有 result object，[stmt.return]/2 是这样写的：

**原文**（N3337 [stmt.return]/2，节选）：

> The value of the expression is implicitly converted to the return type of the function in which it appears. A return statement can involve the construction and copy or move of a temporary object. [Note: A copy or move operation associated with a return statement may be elided or considered as an rvalue for the purpose of overload resolution in selecting a constructor. — end note]

**译**：表达式的值隐式转换成所在函数的返回类型。return 可能涉及临时对象的构造和拷贝或移动。Note：与 return 相关的拷贝或移动操作可以省略，或者在选择构造函数的重载决议里当作 rvalue。

**原文**（N4659 [stmt.return]/3）：

> The copy-initialization of the result of the call is sequenced before the destruction of temporaries at the end of the full-expression established by the operand of the return statement, which, in turn, is sequenced before the destruction of local variables of the block enclosing the return statement.

**译**：结果的拷贝初始化，先于 return 操作数所在完整表达式末尾的临时对象销毁；后者又先于所在块的局部变量销毁。

按返回类型分四种（调用表达式的值类别见 10.1）：

| 返回类型 | return 初始化的是 |
|---|---|
| `T` | 这次调用的 result object |
| `T&` | 返回的引用：绑到操作数指代的对象 |
| `T&&` | 同上 |
| `void` | 没有结果可初始化：cv void 的 prvalue 没有 result object（10.2） |

- /3 规定了先后：结果初始化完成时，return 操作数里的临时对象和块里的局部变量都还没销毁，所以 `return x;` 拷贝或移动 `x` 是安全的；初始化完成之后它们才销毁，所以返回指向它们的引用，调用者拿到的就是悬空引用（10.6）。
- return 的各种操作数怎样初始化结果：返回引用见 10.6 的表，按值返回见 10.5 的判断表（含 C++11/14 与 C++17 的区别，以及 RVO、NRVO 允许、必须、禁止的各种情况），逐项的计数在 10.9.1 的总表。

### 10.4 临时量实质化

[conv.rval]/1 的原文在 9.9，这里补它的 Note 和说明。

**原文**（N4659 [conv.rval]/1 的 Note）：

> If T is a class type (or array thereof), it must have an accessible and non-deleted destructor.

**译**：T 是类类型（或其数组）时，必须有可访问、未 delete 的析构函数。

1. 一次转换做两件事：用这个 prvalue 初始化一个临时对象（它成为这个 prvalue 的 result object），并产出指代该临时对象的 xvalue。“创建临时对象”和“产生 xvalue”是同一个转换的两面，不是先后两步（回答 3 的问题②）。上面 Note 要求有析构函数，是因为造出来的临时对象迟早要被销毁。
2. xvalue 只表示“指代一个资源可复用的对象”（3.2），和创建对象无关：`std::move(obj)` 是 xvalue，没有创建任何对象。xvalue 可以指代已有的对象，也可以指代实质化新造的临时对象。
3. 实测：成员访问的结果是 xvalue，说明 `f()` 在取成员之前已经被实质化；而调用本身仍是 prvalue。

```cpp
#include <type_traits>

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

同一段的 Note 列了发生实质化的场合；条文分散在各处，例如 `typeid` 在 [expr.typeid]/3、`sizeof` 在 [expr.sizeof]/4、弃值表达式在 [expr]/12，各有一句 “the temporary materialization conversion is applied”。下表把那份清单和不实质化的场合放在一起。遇到一个 prvalue，先看它所在的上下文：是在初始化一个对象（result object 就是那个对象），还是需要 glvalue（需要，就一定实质化出新的临时对象），还是只当值用（没有 result object）。表里 `f` 返回 `S`，`S` 有成员 `m`，`Arr` 是 `int[3]`：

| 上下文 | 例 | result object | 实质化？ |
|---|---|---|---|
| 初始化对象 | `S s = f();`、`new S(f())`、成员初始化、按值传参 | 被初始化的那个对象 | 否 |
| `return` 同类型的 prvalue | `return f();` | 外层调用的 result object（10.5） | 否 |
| 绑定引用 | `const S& r = f();`、`S&& r = f();` | 新的临时对象，延寿到引用（第六节） | 是 |
| 赋值 | `s = f();` | 新的临时对象（`operator=` 的引用形参要绑它） | 是 |
| 类 prvalue 取成员 | `f().m` | 新的临时对象，完整表达式末销毁 | 是 |
| 数组 prvalue 取下标，或数组到指针的转换 | `Arr{1, 2, 3}[0]` | 同上 | 是 |
| 用 braced-init-list 初始化 `std::initializer_list<T>` | `std::initializer_list<int> il = {1, 2};` | 新的临时对象（底层数组） | 是 |
| 不求值操作数里的类 prvalue | `typeid(f())`、`sizeof(f())`（`typeid` 的操作数是多态类的 glvalue 时才求值，这里不是） | 无：不求值，`f` 不被调用，运行时没有对象 | 转换照样应用（[expr.typeid]/3、[expr.sizeof]/4），语义限制照样检查（下面的例子） |
| 弃值表达式 | `f();` | 新的临时对象，完整表达式末销毁 | 是 |
| 运算符的操作数（`int`） | `(a + 1) * 3` 里的 `a + 1` | 无 | 只是值，没有对象 |

- `T& r = f();`（`f` 返回 `T`）不合法：非 const 左值引用不能绑 prvalue（第六节）。
- “关键是对象身份吗”：是。glvalue 的定义就是求值要确定对象的身份（3.2）；prvalue 出现在要 glvalue 的位置，就得有个对象来给出身份，这就是实质化。`std::move(obj)` 的操作数本来就是 glvalue，不涉及 prvalue，也不造对象。唯一的例外是 decltype 的操作数里的函数调用，不引入临时对象（N4659 [class.temporary]/1 的 Note）。【更正 21】
- “实质化”说的是抽象机里多了一个临时对象；机器上要不要真占一块存储、占多久，是另一件事：丢弃的 `int` 只剩一条 `call`，类类型的结果要有地址、要析构（10.9.2）。
- 不求值操作数里，函数不被调用、运行时没有对象，但标准仍按“临时对象已创建、随后被销毁”检查语义限制（N3337 [class.temporary]/1 的后半，原文在 10.5.1）。析构函数被 delete 的类，`sizeof(f())`、`typeid(f())` 编译不过；`decltype(f())` 通过，因为 decltype 的操作数里的函数调用不引入临时对象（上面第二条）：

```cpp
#include <typeinfo>

struct D {
    D() {}
    ~D() = delete;
};

D f();

decltype(f()) *p = nullptr;                // OK: no temporary is introduced in the operand of decltype
// unsigned long n = sizeof(f());          // error: the destructor of the temporary is deleted
// const std::type_info& t = typeid(f());  // error: same
```

回答 2 末尾的例子把几种场合放在一起。拷贝、移动构造函数都 `= delete`，所以只在 C++17 起能编译（`-std=c++11/14` 下两家都在 `return T{};` 报错）。构造、析构函数里的输出是我加的，原例只声明了它们：

```cpp
#include <cstdio>

struct T {
    T() { std::puts("  T()"); }
    T(const T&) = delete;
    T(T&&) = delete;
    ~T() { std::puts("  ~T()"); }
};

T make() { return T{}; }

int main() {
    std::puts("T a = make();");        T a = make();
    std::puts("const T& b = make();");  const T& b = make();
    std::puts("T&& c = make();");       T&& c = make();
    std::puts("make();");               make();
    std::puts("end of main");
    (void)a; (void)b; (void)c;
}
```

```text
T a = make();
  T()
const T& b = make();
  T()
T&& c = make();
  T()
make();
  T()
  ~T()
end of main
  ~T()
  ~T()
  ~T()
```

- `T a = make();`：`a` 就是 result object，没有临时对象。
- `b`、`c`：各实质化一个临时对象，延长到 `b`、`c` 的生命期（第六节），main 结束时按构造的逆序销毁。
- `make();`：弃值表达式，实质化出临时对象，在分号处（完整表达式末）销毁。

标准自己的例子在同一段（代码和下面的英文都是原文，缩进是我排的）：

```cpp
class X {
public:
    X(int);
    X(const X&);
    X& operator=(const X&);
    ~X();
};

class Y {
public:
    Y(int);
    Y(Y&&);
    ~Y();
};

X f(X);
Y g(Y);

void h() {
    X a(1);
    X b = f(X(2));
    Y c = g(Y(3));
    a = f(a);
}
```

> X(2) is constructed in the space used to hold f()'s argument and Y(3) is constructed in the space used to hold g()'s argument. Likewise, f()'s result is constructed directly in b and g()'s result is constructed directly in c. On the other hand, the expression a = f(a) requires a temporary for the result of f(a), which is materialized so that the reference parameter of A::operator=(const A&) can bind to it.

**译**：`X(2)` 直接构造在存放 `f()` 实参的空间里，`Y(3)` 同理；`f()` 的结果直接构造在 `b` 里，`g()` 的结果直接构造在 `c` 里。而 `a = f(a)` 要为 `f(a)` 的结果实质化一个临时对象，好让 `operator=` 的引用形参绑到它。

原文最后的 `A::operator=(const A&)`，其中的 `A` 指 `X`。

实质化出来的临时对象活多久：延寿和它的例外见第六节，返回引用时的悬空见 10.6，求值结束与对象寿命结束的区别见 10.7。

### 10.5 按值返回：RVO、NRVO、“保证拷贝消除”和隐式移动

返回类型是类类型 `T` 时，return 的操作数 E 是什么，决定怎样初始化 result object，也决定哪些拷贝、移动可以省、必须省、不能省。下面是判断表。“允许”是标准允许省略、编译器可以不做；“必须”是标准规定的初始化方式，不是省略（所谓“保证拷贝消除”说的就是这一类）；“不能省”是必须调用构造函数。最后一列是 10.9.1 总表里对应的行，带 ※ 的行，g++ 11.4 和 clang 14 的结果不同：

| return 的操作数 E | C++11/14 | C++17 起 | 总表行 |
|---|---|---|---|
| 同类型的 prvalue：`T()`、返回 `T` 的调用、`b ? T() : T()` | 允许省略（31.3，“RVO”）；省不省，拷贝、移动构造函数都必须可用；默认编译都省了 | 必须：prvalue 直接初始化 result object，没有拷贝、移动，也不要求拷贝、移动构造函数（[dcl.init]/17.6.1）；多层 `return g();` 一路连到最终目标 | 1、2、3※ |
| `{}` | 没有拷贝、移动：返回值直接列表初始化；选中的构造函数不能是 explicit | 同左 | 4 |
| 另一个类型的 prvalue，经转换构造函数或转换函数 | 转换的结果是临时对象，它 → 返回值允许省略；`T` 的拷贝、移动构造函数必须可用 | 必须：转换直接初始化 result object（[dcl.init]/17.6.3），`T` 一侧没有拷贝、移动 | 5、6 |
| 派生类的 prvalue：`D()` | 不能省：不是同一个类，用 `T(T&&)` 从 `D` 切片 | 同左 | 7 |
| 自动对象的名字：类型相同（不计 cv）、非 volatile、不是形参，`T x; return x;` | 允许 NRVO（31.1），可选；不省就隐式移动，没有移动构造函数则拷贝 | 同左；求值常量表达式时不许省略 | 8、9、11 |
| 同上，但 `x` 在内层块里、两个变量在不同路径上返回，或写成 `return (x);` | 标准允许，括号则没有明说；实现不一定做：内层块、作用域不重叠，clang 14 做、g++ 11.4 不做；两个变量同时存在，两家都不做；带括号，clang 14 做、g++ 11.4 只在 c++11 下做 | 同左 | 10※、12※、13、14※ |
| 形参：`T p`、`T&& p` | 不允许 NRVO；`T p` 隐式移动；`T&& p` 是引用，按标准没有隐式移动，拷贝 | 同左；C++20 起 `T&& p` 也隐式移动（P1825R0） | 15、16※ |
| 另一个类型的自动对象：派生类 `D d`、另一个类 `W w` | 不允许 NRVO（类型不同）；隐式移动按版本和选中的构造函数而定（10.5.4） | 同左 | 17※、18 |
| 不是自动对象名字的 lvalue：全局变量、`static` 局部变量、成员、引用变量、`*p`、`b ? x : y` 等 | 不允许；拷贝，不能省 | 同左 | 19、22 |
| xvalue：`std::move(x)`、返回 `T&&` 的调用、`std::move(f())` | 不能省；移动（`std::move(x)` 还让 NRVO 不适用） | 同左 | 20、21 |
| 返回类型是 `const T` | 同 NRVO 一行；不省时返回值是 const，第二步（返回值 → `t`）只能拷贝 | 同 NRVO 一行（第二步已不存在） | 23 |

四种最典型的写法，依次对应表里的同类型 prvalue、自动对象的名字、不是名字的 lvalue、xvalue 四行：

```cpp
#include <utility>

struct T {
    T() {}
    T(const T&) {}
    T(T&&) noexcept {}
};

T g;

T f1() { return T{}; }           // a prvalue of the same type: RVO
T f2() { T x; return x; }        // the name of a local variable: NRVO candidate
T f3() { return g; }             // an existing lvalue: copy
T f4() { return std::move(g); }  // an existing xvalue: move
```

默认编译下，C++14 和 C++17 的结果一样：`f1`、`f2` 没有拷贝也没有移动，`f3` 拷贝 1 次，`f4` 移动 1 次（总表第 1、8、19、20 行）。差别要加 `-fno-elide-constructors`（关掉“允许省略”，关不掉 C++17 的 prvalue 规则）才看得出：`f1` 在 C++14 里多出 2 次移动，在 C++17 里仍是 0；`f2` 在 C++17 里剩 1 次移动（只剩“return 的操作数 → 返回值”这一步）。

#### 10.5.1 同类型 prvalue：旧模型的两次省略机会，C++17 的保证

旧模型里，`T t = f();`（`f` 里 `return T();`）有两次拷贝、移动的机会：return 的操作数（临时对象）→ 调用的返回值，返回值（临时对象）→ `t`。标准对这两次都只是“允许省略”，不强制。另外还有 NRVO 一种：

**原文**（N3337 [class.copy]/31，节选）：

> When certain criteria are met, an implementation is allowed to omit the copy/move construction of a class object, even if the copy/move constructor and/or destructor for the object have side effects. … This elision of copy/move operations, called copy elision, is permitted in the following circumstances (which may be combined to eliminate multiple copies):
>
> - in a return statement in a function with a class return type, when the expression is the name of a non-volatile automatic object (other than a function or catch-clause parameter) with the same cv-unqualified type as the function return type, the copy/move operation can be omitted by constructing the automatic object directly into the function's return value
> - …
> - when a temporary class object that has not been bound to a reference would be copied/moved to a class object with the same cv-unqualified type, the copy/move operation can be omitted by constructing the temporary object directly into the target of the omitted copy/move

**译**：满足一定条件时，允许省略类对象的拷贝/移动构造，即使该构造函数和（或）析构函数有副作用。……允许的场合如下（可以叠加，以消除多次拷贝）：①return 语句里，表达式是与返回类型同类型（不计 cv）的非 volatile 自动对象的名字（函数形参和 catch 形参除外），可以把这个自动对象直接构造在函数的返回值里；②……；③没绑过引用的临时类对象要被拷贝/移动到同类型的类对象时，可以把临时对象直接构造在目标里。

①就是 NRVO，上面说的两次机会靠的是③。但省略了，构造函数也得可用：

**原文**（N3337 [class.temporary]/1，后半）：

> Even when the creation of the temporary object is unevaluated or otherwise avoided, all the semantic restrictions shall be respected as if the temporary object had been created and later destroyed. [Note: even if there is no call to the destructor or copy/move constructor, all the semantic restrictions, such as accessibility and whether the function is deleted, shall be satisfied. …]

**译**：即使临时对象的创建是不求值的或者被避免了，所有语义限制也要按“临时对象已创建、随后被销毁”来满足。Note：即使没有调用析构函数或拷贝、移动构造函数，可访问性、函数是否被 delete 这些语义限制也必须满足。

这就是旧版里“拷贝、移动构造函数必须存在”的来源。P0135R0 说的也是这回事：“In practice, implementations always elide copies in the first case, but source code cannot rely on this”（实际上实现总是在第一种场合省略拷贝，但源码不能指望这一点；第一种场合是 “when a temporary object is used to initialize another object”），这和 10.9.1 里 C++11/14 默认编译不产生拷贝、移动的实测一致。N4659 的同一段只剩 “unevaluated”，“or otherwise avoided” 被 P0135R1 删掉了（10.2）；NRVO 还要不要构造函数，现在由 [class.copy.elision]/3 的 Note 规定（见下）。C++17 的规则是：

**原文**（N4659 [dcl.init]/17.6.1）：

> If the initializer expression is a prvalue and the cv-unqualified version of the source type is the same class as the class of the destination, the initializer expression is used to initialize the destination object. [Example: T x = T(T(T())); calls the T default constructor to initialize x. — end example]

**译**：初始化器是 prvalue，且其源类型去掉 cv 后与目标的类是同一个类时，直接用这个初始化器去初始化目标对象。[例：`T x = T(T(T()));` 调用 `T` 的默认构造函数来初始化 `x`。]

所以保证的不是“把拷贝省掉”：没有中间对象，也就没有从它到目标的拷贝或移动，不要求拷贝、移动构造函数存在。cppreference 的 Copy elision 页说得更直白：

**原文**（cppreference，Copy elision 页）：

> This rule does not specify an optimization, and the Standard does not formally describe it as “copy elision” (because nothing is being elided). Instead, the C++17 core language specification of prvalues and temporaries is fundamentally different from that of earlier C++ revisions: there is no longer a temporary to copy/move from.

**译**：这条规则规定的不是优化，标准也不把它正式称为 “copy elision”（因为没有什么被省略）。C++17 对 prvalue 和临时对象的核心语言规定与早先各版有根本差别：不再有一个临时对象可供拷贝或移动。

但析构函数仍然要求。同一页在这条规则的例子后面写道：

**原文**（cppreference，Copy elision 页）：

> The destructor of the type returned must be accessible at the point of the return statement and non-deleted, even though no T object is destroyed.

**译**：返回类型的析构函数必须在 return 语句处可访问、未被 delete，尽管没有 `T` 对象被销毁。

标准里的出处是 N4861 [stmt.return]/2 的 “The destructor for the returned object is potentially invoked”（N4659 里没有这一句），例子是私有析构函数的 `A f() { return A(); }`。实测：析构函数私有或被 delete 时，`return A();` 在 g++ 11.4、clang 14 的 c++11 到 c++20 下都报错；调用 `f()` 的地方也报错，例如 `new D(f())`（它不需要 `D` 自己的析构，仍然报 use of deleted function），这一点我没找到对应的条文。10.5.5 里 NM 那段代码末尾的 `ND` 是对应的例子。

术语：标准的 [class.copy]、[class.copy.elision]、[stmt.return] 里没有 RVO、NRVO 这两个词，只有 copy elision。cppreference 给这两种场合取了名字：

**原文**（cppreference，Copy elision 页）：

> … This variant of copy elision is known as named return value optimization (NRVO).
>
> … This variant of copy elision is known as unnamed return value optimization (URVO). Since C++17, URVO is mandatory and no longer considered a form of copy elision; see below.

**译**：……这一种拷贝省略叫 named return value optimization（NRVO，具名返回值优化）。……这一种拷贝省略叫 unnamed return value optimization（URVO，无名返回值优化）。从 C++17 起 URVO 是强制的，不再算拷贝省略的一种，见下文。

习惯说的 RVO 指的是 URVO 这一种（回答 1 也这样用），即 return 一个临时对象，C++17 起不再是优化；NRVO 还是优化。

两处用到 [dcl.init]/17.6.1：`T t = f();` 直接初始化 `t`；`return` 的操作数是同类型 prvalue 时，它直接初始化这次调用的 result object（10.3）。调用的 result object 又是调用者要初始化的那个对象，所以多层 `return f();` 一路连到最终目标，中间不产生任何对象（回答 3 的问题①）：

```text
T t = h();              h() 的 result object 是 t
    return g();         g() 的 result object 还是 t
        return f();     f() 的 result object 还是 t
            return T(); T() 直接初始化 t
```

#### 10.5.2 其他操作数：[dcl.init]/17.6 的另外两条

前提是初始化关系不被打断。return 的操作数不是同类型 prvalue 的时候，初始化走 [dcl.init]/17.6 的另外两条（17.6.1 在上面）：

**原文**（N4659 [dcl.init]/17.6.2、17.6.3，节选）：

> - Otherwise, if the initialization is direct-initialization, or if it is copy-initialization where the cv-unqualified version of the source type is the same class as, or a derived class of, the class of the destination, constructors are considered. … The constructor so selected is called to initialize the object, with the initializer expression or expression-list as its argument(s). …
> - Otherwise (i.e., for the remaining copy-initialization cases), user-defined conversion sequences that can convert from the source type to the destination type … The function selected is called with the initializer expression as its argument; if the function is a constructor, the call is a prvalue of the cv-unqualified version of the destination type whose result object is initialized by the constructor. The call is used to direct-initialize, according to the rules above, the object that is the destination of the copy-initialization.

**译**：①否则，如果是直接初始化，或者是拷贝初始化而源类型（去掉 cv）与目标的类是同一个类、或是它的派生类，就考虑构造函数。……选中的构造函数被调用来初始化这个对象，实参是初始化器表达式或表达式列表。……②否则（即其余的拷贝初始化情形），枚举能把源类型转换成目标类型的用户定义转换序列……被选中的函数以初始化器表达式为实参被调用；如果它是构造函数，这次调用是目标类型（去掉 cv）的 prvalue，它的 result object 由这个构造函数初始化。这次调用再按上面的规则直接初始化拷贝初始化的目标对象。

所以同类型（或派生类）的 lvalue、xvalue 走第一条，调用拷贝或移动构造函数；类型不同的 prvalue 走第二条：转换构造函数（或转换函数）的这次调用本身是 prvalue，直接初始化返回值。N3337 的 [dcl.init]/16.6.2 同一条的结尾不一样：“In certain cases, an implementation is permitted to eliminate the copying inherent in this direct-initialization”（某些情况下，允许实现省略这次直接初始化里的拷贝），是允许省略，不是直接初始化。

#### 10.5.3 NRVO 的条件

能不能省略，看 NRVO 的条件。C++11/14 的 31.1 在上面，C++17 起是 [class.copy.elision]/1.1，两版相同：

**原文**（N4659 [class.copy.elision]/1.1）：

> in a return statement in a function with a class return type, when the expression is the name of a non-volatile automatic object (other than a function parameter or a variable introduced by the exception-declaration of a handler) with the same type (ignoring cv-qualification) as the function return type, the copy/move operation can be omitted by constructing the automatic object directly into the function call's return object

**译**：return 语句里，函数的返回类型是类类型，表达式是非 volatile 的自动对象的名字（函数形参、以及 handler 的 exception-declaration 引入的变量除外），类型与函数的返回类型相同（不计 cv），这次拷贝/移动操作可以省略：把这个自动对象直接构造在函数调用的返回对象里。

这些条件和 10.9.1 总表的对应：“名字”（12、19、20 行）、“自动对象”（19）、“非 volatile”（10.5.5 的 NM 那段代码里的 `VV`）、“形参除外”（15、16）、“类型相同，不计 cv”（7、9、17、18、23）。

#### 10.5.4 隐式移动：省略不了的时候先试移动

省略不了的时候，`return x;` 不是直接拷贝，而是先试移动：

**原文**（N4659 [class.copy.elision]/3）：

> In the following copy-initialization contexts, a move operation might be used instead of a copy operation:
>
> - If the expression in a return statement is a (possibly parenthesized) id-expression that names an object with automatic storage duration declared in the body or parameter-declaration-clause of the innermost enclosing function or lambda-expression, or
> - …
>
> overload resolution to select the constructor for the copy is first performed as if the object were designated by an rvalue. If the first overload resolution fails or was not performed, or if the type of the first parameter of the selected constructor is not an rvalue reference to the object's type (possibly cv-qualified), overload resolution is performed again, considering the object as an lvalue. [Note: This two-stage overload resolution must be performed regardless of whether copy elision will occur. It determines the constructor to be called if elision is not performed, and the selected constructor must be accessible even if the call is elided. — end note]

**译**：在下面这些拷贝初始化的场合，可以用移动操作代替拷贝操作：①return 语句的表达式是（可带括号的）id-expression，它指代的对象是自动存储期的，声明在最内层外围函数或 lambda 表达式的函数体里，或形参声明子句里；②……。先把这个对象当作 rvalue，做一次选择拷贝用的构造函数的重载决议；如果这次决议失败或没有做，或者选中的构造函数的第一个形参不是该对象类型（可带 cv）的 rvalue 引用，就把对象当作 lvalue 再做一次重载决议。Note：不管是否发生拷贝省略，这个两阶段的重载决议都必须做。它决定在不省略时要调用的构造函数，而被选中的构造函数即使调用被省略，也必须是可访问的。

- `return x;` 不能 NRVO 的时候，不是直接拷贝：先把 `x` 当 rvalue 选构造函数，选出接受 rvalue 引用的（移动构造函数）就移动；选不出，比如类没有移动构造函数，才回头按 lvalue 拷贝（实测：只有拷贝构造函数的类，两条路径返回局部变量，拷贝 1 次，g++、clang，c++11 到 c++20）。形参可以这样隐式移动，不能 NRVO。
- Note 是“NRVO 仍要求拷贝、移动构造函数”的出处：省略与否都要做这次重载决议，选中的构造函数必须可访问。

这条的条件各版不同【更正 31】：

| 版本 | 条文里的条件 | 对选中的构造函数的要求 |
|---|---|---|
| N3337（C++11）[class.copy]/32 | “When the criteria for elision of a copy operation are met or would be met save for the fact that the source object is a function parameter, and the object to be copied is designated by an lvalue”：同类型的自动对象，和同类型的形参 | 选中的构造函数的第一个形参不是该对象类型的 rvalue 引用，就把对象当 lvalue 再选一次 |
| N4140（C++14）[class.copy]/32、N4659（C++17）/3 | “the expression in a return statement is a (possibly parenthesized) id-expression that names an object with automatic storage duration declared in the body or parameter-declaration-clause of the innermost enclosing function or lambda-expression”：类型不必相同（CWG 1579，2014-02 作为 DR） | 同上 |
| N4861（C++20）[class.copy.elision]/3，P1825R0 | “An implicitly movable entity is a variable of automatic storage duration that is either a non-volatile object or an rvalue reference to a non-volatile object type.” | 去掉了对形参类型的检查：第一次选中的构造函数就算数 |
| N4950（C++23）[expr.prim.id.unqual]/3、4 | 符合条件的 id-expression 本身就是 xvalue：“The expression is an xvalue if it is move-eligible” | —— |

实测：C++20 的这条两家都有，g++ 11.4 只在 `-std=c++20` 下，clang 14 在所有标准下都有（所以 10.9.1 总表 16、17 行两家在 C++11 到 17 下的结果不同）。C++23 的这条 clang 14 的 `-std=c++2b` 有：`T&& f(T&& p) { return p; }` 能编译了，`T& f(T x) { return x; }` 变成错误；g++ 11.4 的 `-std=c++2b` 还没有。这条对返回引用也有影响，见 10.6。

#### 10.5.5 不可拷贝、不可移动的类型：直接看差别

不可拷贝、不可移动的类型直接看得出差别。下面这段只在 C++17 起能编译（`-std=c++11/14` 下两家都报错）；三层 prvalue 链、`return U{}`、`return E();` 在 C++17 起通过，`return {};` 在所有标准下都通过，其余几种写法在所有标准下都报错：

```cpp
#include <utility>

struct NM {
    NM() {}
    NM(const NM&) = delete;
    NM(NM&&) = delete;
};

NM f() { return NM(); }
NM g() { return f(); }
NM h() { return g(); }
NM braced() { return {}; }                        // OK in every standard: list-initialization, no copy or move

NM t = h();                                       // C++17: OK; C++11/14: error

struct U {};
struct NT {
    NT(const U&) {}
    NT(const NT&) = delete;
    NT(NT&&) = delete;
};

NT conv() { return U{}; }                         // C++17: OK; C++11/14: error

struct E {                                        // explicit copy and move constructors
    E() {}
    explicit E(const E&) {}
    explicit E(E&&) {}
};

E e() { return E(); }                             // C++17: OK; C++11/14: error, copy-initialization ignores explicit constructors

struct ND {
    ND() {}
    ND(const ND&) = delete;
    ND(ND&&) = delete;
    ~ND() = delete;
};

struct X { explicit X() {} };
struct VV { VV() {} VV(const VV&) {} };

// NM nrvo() { NM x; return x; }                  // error: NRVO is optional, a copy/move constructor must still exist
// NM via_ref() { const NM& r = f(); return r; }  // error: r is an lvalue, a copy is needed
// NM moved = std::move(f());                     // error: an xvalue initializes NM, a move is needed
// NM from_param(NM p) { return p; }              // error: p can only be moved
// NM from_global() { return t; }                 // error: t is an lvalue, a copy is needed
// ND mk() { return ND(); }                       // error: the destructor is deleted, and the return needs it
// E e2() { E x; return x; }                      // error: explicit constructors are not considered either
// X x() { return {}; }                           // error: copy-list-initialization cannot use an explicit constructor
// VV vv() { volatile VV x; return x; }           // error: the copy constructor cannot take a volatile object
```

#### 10.5.6 “保证”和“可选”的边界

“保证”和“可选”的几处边界：

- 平凡类型：[class.temporary]/3（原文在 10.8）允许实现为这类类型造临时对象来存放结果，所以“直接构造在 `t` 里”对它们不是保证，程序和输出在 10.9.2。回答 1 到 4 讲 C++17 的直接初始化时都没提这条口子【更正 26】。
- 常量表达式：求值常量表达式、做常量初始化时，不允许拷贝省略，NRVO 在这里不是“可选”，是“不许”（原文在下面）【更正 32】。
- 基类子对象：初始化基类子对象时没有保证。`struct D : Base { D() : Base(make()) {} };`，`Base` 的拷贝、移动构造函数都 `= delete`，g++ 11.4、clang 14 在 c++11 到 c++20 下都报错（use of deleted function）；换成数据成员 `m(make())`，C++17 起通过。这一条标准条文里没有：现行草案的 [intro.object]/7 只定义了“潜在重叠子对象”这个词（基类子对象，以及声明了 `no_unique_address` 的非静态数据成员）。CWG 2403 记的就是这件事：“All implementations treat #1 as an error, invoking the deleted copy constructor, while #2 is accepted.”（所有实现都把 #1 当错误，调用被 delete 的拷贝构造函数，而 #2 通过。），条文说不清为什么两者要区别对待，状态还是 drafting。cppreference 的 Copy elision 页把它写成了规则：“This can only apply when the object being initialized is known not to be a potentially-overlapping subobject”。`[[no_unique_address]]` 的数据成员：g++ 11.4 和基类一样报错，clang 14 通过。【更正 30】
- 构造函数的限制：复制初始化不考虑 explicit 构造函数。拷贝、移动构造函数都是 explicit 的类，C++11/14 的 `return E();` 编译不过，C++17 起通过，`return x;` 在所有标准下都不行（NM 那段代码里的 `E`）；`return {};` 选到 explicit 的默认构造函数也不行（`X`）；volatile 局部变量不满足 NRVO 的条件，要拷贝，类里没有接受 volatile 的拷贝构造函数就编译不过（`VV`）。
- 移动构造函数被 delete 或私有，拷贝构造函数可用：`return x;` 编译不过。先当 rvalue 选构造函数，选中的就是那个移动构造函数：私有的不可访问（/3 的 Note），被 delete 的一旦选中程序就非良构，都不会退回拷贝。C++11/14 的 `return P();` 也不行（同样选中被 delete 的 `P(P&&)`），C++17 起通过。实测 clang 14 在所有标准下都这样；g++ 11.4 在 c++20 之前对 `return x;` 是例外，退回了拷贝构造函数。
- 带括号的 `return (x);`：31.1（C++17 是 [class.copy.elision]/1.1）写的是“名字”，隐式移动的条文从 C++14 起才写“可带括号的”（10.5.4 的表）；另一边，[expr.prim.paren]/1 有一条一般规则：“The parenthesized expression can be used in exactly the same contexts as those where E can be used, and with the same meaning, except as otherwise indicated.”（带括号的表达式可以用在 E 能用的完全相同的场合，含义相同，另有规定的除外），可以读成括号不影响。标准没有明说，两家实现也不同（总表第 12 行：clang 14 在所有标准下省略，g++ 11.4 只在 c++11 下省略），这里不下结论。

**原文**（N4861 [class.copy.elision]/1，末段）：

> Copy elision is not permitted where an expression is evaluated in a context requiring a constant expression and in constant initialization. [Note: Copy elision might be performed if the same expression is evaluated in another context. — end note]

**译**：在要求常量表达式的上下文里求值表达式时，以及在常量初始化里，不允许拷贝省略。Note：同一个表达式在别的上下文里求值时，可能进行拷贝省略。

N4659 当年写的正相反：“Copy elision is required where an expression is evaluated in a context requiring a constant expression”，CWG 2278 认为这没法做到（NRVO 不可能在所有情况下保证），2019-02 作为缺陷报告改成了 “not permitted”。g++ 11.4、clang 14 也按新规则：`struct A { void* p; constexpr A() : p(this) {} };`，`constexpr A g() { A a; return a; }`，`constexpr A b = g();` 在 c++14、c++17、c++20 下两家都报错（`b.p` 会指向 `g` 里已销毁的 `a`）。

### 10.6 返回引用：lvalue、xvalue 与寿命

返回 `T&`、`T&&` 不创建对象：调用表达式指代一个已有的对象，没有 result object 的问题。拷贝或移动发生在调用者拿它去初始化别的对象的时候：

| 声明 | 调用表达式 | `T t = f();` | `T& r = f();` / `T&& r = f();` |
|---|---|---|---|
| `T& f()` | lvalue | 拷贝构造（lvalue） | `r` 是被引用对象的另一个名字，不调用任何构造函数 |
| `T&& f()` | xvalue | 移动构造（xvalue） | 同上，也不移动任何东西 |

`std::move` 只是转换（[forward] 的 Returns 是 `static_cast`），“搬”发生在后面初始化新对象的时候：

```cpp
#include <cstdio>
#include <utility>

struct C {
    C() {}
    C(const C&) { std::puts("copy"); }
    C(C&&) noexcept { std::puts("move"); }
};

C g;
C&  lv() { return g; }
C&& xv() { return std::move(g); }

int main() {
    C&  r1 = lv();    // no new object: r1 is another name for g
    C&& r2 = xv();    // no new object, nothing is moved: r2 is another name for g
    C c1 = lv();      // an lvalue initializes c1: copy constructor
    C c2 = xv();      // an xvalue initializes c2: move constructor
    (void)r1; (void)r2; (void)c1; (void)c2;
}
```

```text
copy
move
```

返回引用时，return 的操作数按引用初始化的规则绑定到返回的引用（第六节、第九节）。能不能绑，和调用者怎么用无关：

| 返回类型 | 操作数 | 能编译吗 | 说明 |
|---|---|---|---|
| `T&` | lvalue（全局变量、`static` 局部变量……） | 能 | 绑定到它，不创建对象 |
| `T&` | `T&&` 形参 `p`（`T& f(T&& p) { return p; }`） | 能 | `p` 是 lvalue；C++23 起不能编译（下面第二张表） |
| `T&` | xvalue、prvalue、`{}` | 不能 | 非 const 左值引用不能绑 rvalue【更正 28】 |
| `T&` | 按值形参 `x`（`T& f(T x) { return x; }`） | 能，但悬空 | C++23 起不能编译（下面第二张表） |
| `const T&` | lvalue、xvalue | 能 | |
| `const T&` | prvalue、`{}`、转换得到的临时 `T` | 能，但悬空 | 绑到临时对象，在 return 的完整表达式末销毁，不延寿（g++、clang 都警告）；C++26 起非良构 |
| `T&&` | xvalue（`std::move(g)`、`static_cast<T&&>(s)`） | 能 | |
| `T&&` | lvalue（全局变量、局部变量、`T&&` 形参 `p`） | 不能 | rvalue 引用不能绑 lvalue；C++23 起 `p` 例外（下面第二张表） |
| `T&&` | prvalue、`{}` | 能，但悬空 | 同 `const T&` |
| `T&&` | `std::move(局部变量)` | 能，但悬空 | g++ 11.4 警告，clang 14 不警告 |

上表按 C++20 及以前的规则：c++11 到 c++20，g++ 11.4 和 clang 14 的结果一致（除了最后一行的警告）；C++23 的变化在代码后面。C++17 前后没有区别：引用返回不创建对象；绑 prvalue 的写法在 C++11/14 里是创建临时对象，C++17 里是实质化，都是造一个临时 `T` 然后悬空。下面是不涉及悬空的几种，`// error` 的行取消注释后都不能编译：

```cpp
#include <utility>

struct T {};
T g;

T&        a1() { return g; }                  // an lvalue binds to T&: no object is created
const T&  a2() { return std::move(g); }       // const T& also takes an xvalue
T&&       a3() { return std::move(g); }       // an xvalue binds to T&&
T&        a4(T&& p) { return p; }             // p names an object, so it is an lvalue (until C++23)
T&&       a5(T&& p) { return std::move(p); }  // std::move turns it into an xvalue

// T&  e1() { return std::move(g); }          // error: a non-const lvalue reference cannot bind to an xvalue
// T&  e2() { return T(); }                   // error: nor to a prvalue
// T&& e3() { return g; }                     // error: an rvalue reference cannot bind to an lvalue
// T&& e4(T&& p) { return p; }                // error before C++23: p is an lvalue
```

C++23 起（P2266），return 的操作数如果是 move-eligible 的 id-expression（自动存储期的变量或 rvalue 引用形参的名字，条件见 10.5.4 表的最后一行），它本身就是 xvalue（N4950 [expr.prim.id.unqual]/3）。这对返回引用有三个后果，上面的表和代码都按 C++20 及以前的规则：

| 写法 | C++20 及以前 | C++23 起 |
|---|---|---|
| `T& f(T x) { return x; }` | 能编译，悬空 | 不能：`x` 是 xvalue，绑不到 `T&` |
| `T& f(T&& p) { return p; }` | 能编译 | 不能：同上 |
| `T&& f(T&& p) { return p; }` | 不能：`p` 是 lvalue | 能编译：`p` 是 xvalue |

实测：clang 14 的 `-std=c++2b` 实现了 P2266，三条的结果都如表；g++ 11.4 的 `-std=c++2b` 还没有，三条都和 C++20 一样。

返回引用的危险在寿命：引用指向的对象必须比调用者拿到的引用活得久。临时对象怎么活，第六节讲过。下面的程序里，第一段是延寿，第二段是函数形参的例外，第三段是在同一个完整表达式里使用：

```cpp
#include <cstdio>

struct Tr {
    int v;
    explicit Tr(int i) : v(i) { std::printf("Tr(%d)\n", i); }
    ~Tr() { std::printf("~Tr(%d)\n", v); }
};

const Tr& id(const Tr& x) { return x; }

int main() {
    {
        const Tr& r = Tr(1);              // extended: lives as long as r
        std::puts("use r");
        (void)r;
    }
    {
        const Tr& r = id(Tr(2));          // the temporary bound to id's parameter dies at the end of this full-expression
        std::puts("r dangles");           // r refers to a destroyed object: using it is undefined behavior
        (void)r;
    }
    std::printf("%d\n", id(Tr(4)).v);     // fine: used inside the full-expression that created the temporary
}
```

```text
Tr(1)
use r
~Tr(1)
Tr(2)
~Tr(2)
r dangles
Tr(4)
4
~Tr(4)
```

- 第二段：`id(Tr(2))` 返回的引用指向形参 `x`，形参绑的是临时对象，只活到包含这次调用的完整表达式结束（第六节的例外），`r` 随即悬空。
- `const Tr& f() { return Tr(3); }`：return 语句里绑定的临时对象不延寿，在 return 的完整表达式末销毁（第六节），每次调用都返回悬空引用；g++ 11.4、clang 14 都警告。C++26 起这种写法直接是错误（原文在下面，本机编译器太旧，没法验证；cppreference 的 Reference initialization 页有同样的说法）。
- `int& f() { int x = 1; return x; }` 返回的是指向已销毁对象的引用，用它读写是未定义行为。两家 `-Wall` 都警告，实际表现各异：g++ 11.4 在 `-O0` 就把返回值换成 0（空地址），clang 14 返回已出栈的栈地址（`-O0` 是 `rbp-4`，`-O2` 是 `rsp-4`）。

C++26 起的规则，现行草案（eel.is，11-30 取的）[stmt.return]/6：

**原文**（现行草案 [stmt.return]/6）：

> In a function other than an invented function for std::is_convertible, a return statement that binds
>
> - a returned reference or
> - a constituent reference of a returned object
>
> to a temporary expression is ill-formed.

**译**：在 `std::is_convertible` 的虚构函数以外的函数里，return 语句把返回的引用，或者返回的对象的某个成员引用（constituent reference），绑定到临时表达式，程序非良构。

### 10.7 表达式、求值和对象寿命

- 表达式是什么，见第一节：[expr]/1 的 Note 说它是“指定一次计算的运算符和操作数的序列”。表达式不是求值过程，是**会被求值**的东西（回答 2 的问题④）：

**原文**（N4659 [intro.execution]/14，节选）：

> Evaluation of an expression (or a subexpression) in general includes both value computations (including determining the identity of an object for glvalue evaluation and fetching a value previously assigned to an object for prvalue evaluation) and initiation of side effects.

**译**：对表达式（或子表达式）求值，通常既包括值计算（glvalue 求值要确定对象的身份，prvalue 求值要取得此前赋给对象的值），也包括副作用的启动。

- 生命周期属于对象（和引用），不属于表达式。一个表达式可以被求值很多次，也可以一次都不求值：

**原文**（N4659 [expr]/8，第二句）：

> An unevaluated operand is not evaluated.

**译**：未求值操作数不会被求值。

同一段列出了会出现未求值操作数的几处：`typeid`、`sizeof`、`noexcept`、`decltype`。`typeid` 要分开看：操作数是多态类类型的 glvalue 时要求值（要确定动态类型），其余情况才不求值（[expr.typeid]/3）。

```cpp
#include <cstddef>
#include <cstdio>

int f() { std::puts("f called"); return 1; }

int main() {
    std::size_t n = sizeof(f());              // unevaluated operand: f is not called
    bool b = false && f();                    // short-circuit: the right operand is not evaluated
    int k = 0;
    for (int i = 0; i < 3; ++i) k += f();     // the expression f() is evaluated three times
    std::printf("%d\n", k);
    (void)n; (void)b;
}
```

```text
f called
f called
f called
3
```

- 求值结束不等于对象寿命结束：临时对象在完整表达式末销毁（[class.temporary]/4），被引用绑定则延寿（10.4 的 `b`、`c`）。
- 反过来，对象还活着，也不是因为存放它的那块内存没被覆盖，而是语言规定它活着，实现必须让存储在这段寿命里一直有效。
- 没人用的结果：丢弃的 prvalue 也要实质化，类类型的结果照样构造、析构（10.4 示例里的 `make();`）；机器上没有“失效”这个动作，栈槽只是被复用（10.9.2）。

### 10.8 ABI：结果走寄存器还是内存

调用者和被调用者分开编译，只能靠约定，这就是 ABI。约定分两层（10.1）：C++ 的 ABI 定哪些类必须传地址，平台的 psABI 定寄存器和内存怎么用。Itanium C++ ABI（g++、clang 在 Linux 上用）对类类型的返回这样规定：

**原文**（Itanium C++ ABI §3.1.3.1 Non-trivial Return Values，节选）：

> If the return type is a class type that is non-trivial for the purposes of calls, the caller passes an address as an implicit parameter. The callee then constructs the return value into this address. If the return type has a non-trivial destructor, the caller is responsible for destroying the temporary when control is returned to it normally. … The address passed need not be of temporary memory; copy elision may cause it to point anywhere, including to global or heap-allocated memory.

**译**：返回类型是“对调用而言非平凡”的类类型时，调用者把一个地址作为隐含参数传入，被调用者把返回值构造在这个地址上。返回类型的析构函数非平凡时，由调用者在控制正常回到它之后负责销毁。……传入的地址不必是临时内存；拷贝省略可以让它指向任何地方，包括全局或堆内存。

**原文**（同一份 ABI 对 “non-trivial for the purposes of calls” 的定义）：

> A type is considered non-trivial for the purposes of calls if: it has a non-trivial copy constructor, move constructor, or destructor, or all of its copy and move constructors are deleted.

**译**：类型有非平凡的拷贝构造函数、移动构造函数或析构函数，或者拷贝、移动构造函数全被 delete，就是“对调用而言非平凡”。

这个定义是标准里下面这条的补集（ABI 在定义后面自己这么说）：

**原文**（N4659 [class.temporary]/3）：

> When an object of class type X is passed to or returned from a function, if each copy constructor, move constructor, and destructor of X is either trivial or deleted, and X has at least one non-deleted copy or move constructor, implementations are permitted to create a temporary object to hold the function parameter or result object. The temporary object is constructed from the function argument or return value, respectively, and the function's parameter or return object is initialized as if by using the non-deleted trivial constructor to copy the temporary (even if that constructor is inaccessible or would not be selected by overload resolution to perform a copy or move of the object). [Note: This latitude is granted to allow objects of class type to be passed to or returned from functions in registers. — end note]

**译**：类类型 X 的对象传入或返回函数时，如果 X 的每个拷贝构造函数、移动构造函数和析构函数都是平凡的或被 delete，并且至少有一个未 delete 的拷贝或移动构造函数，允许实现创建一个临时对象来存放函数形参或结果对象。这个临时对象由函数实参或返回值构造，函数的形参或返回对象则像是用未 delete 的平凡构造函数拷贝这个临时对象来初始化的（即使那个构造函数不可访问，或重载决议不会选它来拷贝或移动该对象）。Note：给这个余地是为了允许类类型的对象通过寄存器传入、传出函数。

所以对“平凡”的类型，标准明文允许实现造一个临时对象来存放结果，再用平凡拷贝得到真正的返回对象，目的是能用寄存器返回。这是语言层的口子，不只是机器上的细节：程序能观察到（10.9.2 的程序）。对“非平凡”的类型没有这个口子，ABI 也据此规定必须传地址。x86-64 的规则：

**原文**（System V x86-64 psABI，3.2.3 “Returning of Values”）：

> If the type has class MEMORY, then the caller provides space for the return value and passes the address of this storage in %rdi as if it were the first argument to the function. In effect, this address becomes a “hidden” first argument. This storage must not overlap any data visible to the callee through other names than this argument.
>
> On return %rax will contain the address that has been passed in by the caller in %rdi.

**译**：类型属于 MEMORY 类时，调用者提供返回值的空间，并像传第一个实参那样把这块存储的地址放在 %rdi 里；这个地址实际上成了一个“隐藏”的第一个参数。这块存储不能与被调用者经别的名字能看到的任何数据重叠。返回时 %rax 里是调用者经 %rdi 传入的那个地址。

为什么要由调用者给地址，psABI 在参数传递那一条的脚注里说了（脚注挂在“按隐形引用传参”上，末句说返回同理）：

**原文**（psABI 的脚注）：

> An object whose type is non-trivial for the purpose of calls cannot be passed by value because such objects must have the same address in the caller and the callee. Similar issues apply when returning an object from a function.

**译**：对调用而言非平凡的对象不能按值传递，因为这类对象在调用者和被调用者里必须是同一个地址；返回对象时有类似的问题。

这也是被调用者能把对象直接构造在最终目的地的原因：目的地的地址一开始就在它手里。x86-64 Linux 上各返回类型走哪里（g++ 11.4 和 clang 14 在 `-O1` 下的汇编逐项一致；g++ 在 `-O0` 下抽查了 `{long,long}`、`{double,double}`、`{int,double}`、24 字节的类、有用户构造函数的类、有析构函数的类，通道相同；最后两行标准库类型只看了 g++ 和 libstdc++）。判据不是“小型聚合”，而是对调用而言是否平凡，再加大小和字段的分类【更正 23】：

| 返回类型 | 走哪里 |
|---|---|
| `int`、`long`、指针 | `rax`（`int` 用 `eax`） |
| `T&`、`T&&` | `rax`，值是对象的地址：“A return value of reference type is returned as a pointer to the object bound to the reference.”（Itanium ABI §3.1.3.3） |
| `double` | `xmm0` |
| 平凡类，≤ 16 字节：`{int,int}` | `rax` |
| `{long,long}`；`{double,double}`；`{int,double}` | `rax`、`rdx`；`xmm0`、`xmm1`；`rax` 和 `xmm0` |
| 平凡类，> 16 字节：`{long,long,long}` | 内存：`rdi` 是隐藏指针，函数用 `rax` 把它返回，原来的参数顺延（`x` 从 `rdi` 变到 `rsi`） |
| 4 字节，但有非平凡析构函数，或有非平凡拷贝构造函数 | 内存，同上 |
| 有用户提供的构造函数，拷贝和析构平凡：`struct UC { int a; UC(int); }` | `rax`（4 字节，用 `eax`）：构造函数不影响分类 |
| `std::unique_ptr<int>`、`std::string`、`std::vector<int>` | 内存 |
| `std::string_view`、`std::pair<int,int>`、`std::optional<int>` | 寄存器 |

隐藏指针放哪个寄存器，各平台不一样（后两行是 clang 的 aarch64 和 windows-msvc 目标看的汇编，没有真机）：

| 平台 | 返回内存时的隐藏指针 | 成员函数 | 走寄存器的条件 |
|---|---|---|---|
| x86-64 SysV（Linux） | `rdi` | `this` 顺延到 `rsi` | 见上表 |
| AArch64 | `x8` | 不占参数寄存器 | 对调用而言平凡，且按 AAPCS64 的参数传递规则能放进寄存器：复合类型一般不大于 16 字节，浮点或向量的同质聚合（HFA、HVA，至多 4 个成员）例外（clang 实测：24 字节的类、有析构函数的类走 `x8`，`UC` 走寄存器，4 个 `double` 的类走 `d0` 到 `d3`） |
| Win64 | `rcx` | `this` 在 `rcx`，隐藏指针在 `rdx` | 更严，见下 |

**原文**（AAPCS64，Result return）：

> Otherwise, the caller shall reserve a block of memory of sufficient size and alignment to hold the result. The address of the memory block shall be passed as an additional argument to the function in x8.

**译**：否则，调用者要预留一块大小和对齐都足够存放结果的内存，把它的地址作为额外的实参，放在 x8 里传给函数。

“否则”接的是前一条：结果类型按参数传递的规则能放进寄存器的，就返回在同样的寄存器里。

**原文**（Microsoft x64 调用约定，Return values）：

> To return a user-defined type by value in RAX, it must have a length of 1, 2, 4, 8, 16, 32, or 64 bits. It must also have no user-defined constructor, destructor, or copy assignment operator. … Otherwise, the caller must allocate memory for the return value and pass a pointer to it as the first argument. The remaining arguments are then shifted one argument to the right. The same pointer must be returned by the callee in RAX.

**译**：要用 RAX 按值返回用户定义类型，它的长度必须是 1、2、4、8、16、32 或 64 位，并且没有用户定义的构造函数、析构函数和拷贝赋值运算符。……否则，调用者必须为返回值分配内存，并把指向它的指针作为第一个实参传入，其余实参依次右移一位。被调用者必须在 RAX 里返回同一个指针。

同一份源码在 SysV 和 Win64 上走的通道不一样：`UC` 在 Linux 上走 `eax`，在 Windows 上走隐藏指针 `rcx`；`{double,double}` 在 Linux 上走 `xmm0`、`xmm1`，在 Windows 上走内存。所以通道既不是标准的事，也不是优化的事。

“不是优化决定的”可以直接看：`-O0` 下 `{long,long}` 仍返回在 `rax`、`rdx`，`{double,double}` 仍返回在 `xmm0`、`xmm1`，`{long,long,long}` 仍通过 `rdi` 里的隐藏指针写出并用 `rax` 返回（10.9.2 的 `Big t = f();` 在 `-O0` 和 `-O1` 下都传 `&t`）。

但这句话的范围是要穿过 ABI 边界的调用：内联或内部链接的函数可以绕开它，clang 14 `-O2` 的一个实测见 10.9.3。

### 10.9 实验验证：计数总表、调用点、地址和 ABI 的边界

本节放实验：10.9.1 是 10.5 判断表对应的计数程序和总表，10.9.2 是各调用点的汇编和构造函数地址实验，10.9.3 是 ABI 边界的例外。

#### 10.9.1 return 的各种操作数：计数程序和总表

10.5 判断表里每种写法，都用下面的程序在 g++ 11.4、clang 14 上跑过；判断表最后一列的行号就是下面总表的行号。

下面是计数程序。`T` 记下各个构造函数被调用几次（`conv` 是 `T(const U&)`，`wl`、`wr` 是 `T(const W&)`、`T(W&&)`，`copy`、`move` 是拷贝、移动构造），`V`、`D`、`W` 用来试类型不同的操作数；每一行对应下面总表里的一种写法：

```cpp
#include <cstdio>
#include <utility>

#pragma GCC diagnostic ignored "-Wpessimizing-move"

struct U {};
struct W {};

struct T {
    static int conv, wl, wr, copy, move;
    T() {}
    T(const U&) { ++conv; }
    T(const W&) { ++wl; }
    T(W&&) { ++wr; }
    T(const T&) { ++copy; }
    T(T&&) noexcept { ++move; }
    T copy_self() const { return *this; }
    static void reset() { conv = wl = wr = copy = move = 0; }
    static void report(const char* what) {
        std::printf("%-30s conv=%d wl=%d wr=%d copy=%d move=%d\n", what, conv, wl, wr, copy, move);
        reset();
    }
};
int T::conv, T::wl, T::wr, T::copy, T::move;

struct V { operator T() const { return T(); } };   // conversion function returning a prvalue T
struct D : T {};                                   // derived from T
struct Hold { T m; };

T g_t;
T&  g_lref() { return g_t; }
T&& g_rref() { return std::move(g_t); }

T f1() { return T(); }
T g1() { return f1(); }
T h1() { return g1(); }
T r_prvalue()            { return T(); }
T r_cond(bool b)         { return b ? T() : T(); }
T r_braced()             { return {}; }
T r_conv_ctor()          { return U(); }
T r_conv_op()            { return V(); }
T r_derived_prvalue()    { return D(); }
T r_nrvo()               { T x; return x; }
T r_const()              { const T x; return x; }
T r_block()              { { T x; return x; } }
T r_same(bool b)         { T x; if (b) return x; return x; }
T r_paren()              { T x; return (x); }
T r_two(bool b)          { T x, y; if (b) return x; return y; }
T r_disjoint(bool b)     { if (b) { T x; return x; } T y; return y; }
T r_param(T p)           { return p; }
T r_rref_param(T&& p)    { return p; }
T r_derived()            { D d; return d; }
T r_other()              { W w; return w; }
T r_global()             { return g_t; }
T r_static()             { static T s; return s; }
T r_member()             { Hold h; return h.m; }
T r_ref_var()            { T x; T& r = x; return r; }
T r_deref(T* p)          { return *p; }
T r_cond_lv(bool b)      { T x, y; return b ? x : y; }
T r_call_lref()          { return g_lref(); }
T r_move()               { T x; return std::move(x); }
T r_call_rref()          { return g_rref(); }
T r_move_prvalue()       { return std::move(f1()); }
T r_via_ref()            { const T& r = f1(); return r; }
const T r_const_ret()    { T x; return x; }

int main() {
    T::reset();
    { T t = r_prvalue();            T::report("return T();");                 (void)t; }
    { T t = h1();                   T::report("3 layers: h1 -> g1 -> f1");       (void)t; }
    { T t = r_cond(true);           T::report("b ? T() : T()");               (void)t; }
    { T t = r_braced();             T::report("return {};");                  (void)t; }
    { T t = r_conv_ctor();          T::report("U() -> T(const U&)");          (void)t; }
    { T t = r_conv_op();            T::report("V() -> V::operator T()");      (void)t; }
    { T t = r_derived_prvalue();    T::report("D() (derived) as T");          (void)t; }
    { T t = r_nrvo();               T::report("T x; return x;");              (void)t; }
    { T t = r_const();              T::report("const T x; return x;");        (void)t; }
    { T t = r_block();              T::report("x in an inner block");         (void)t; }
    { T t = r_same(true);           T::report("same x on two paths");         (void)t; }
    { T t = r_paren();              T::report("T x; return (x);");            (void)t; }
    { T t = r_two(true);            T::report("x, y: two variables");         (void)t; }
    { T t = r_disjoint(true);       T::report("x, y in disjoint scopes");     (void)t; }
    { T t = r_param(T());           T::report("parameter p");                 (void)t; }
    { T t = r_rref_param(T());      T::report("T&& parameter p");             (void)t; }
    { T t = r_derived();            T::report("D d; return d; as T");         (void)t; }
    { T t = r_other();              T::report("W w; return w; as T");         (void)t; }
    { T t = r_global();             T::report("global");                      (void)t; }
    { T t = r_static();             T::report("static local");                (void)t; }
    { T t = r_member();             T::report("h.m (member of a local)");     (void)t; }
    { T t = r_ref_var();            T::report("reference variable r");        (void)t; }
    { T s; T::reset(); T t = r_deref(&s); T::report("*p");                    (void)t; }
    { T s; T t = s.copy_self();     T::report("*this");                       (void)t; }
    { T t = r_cond_lv(true);        T::report("b ? x : y (lvalues)");         (void)t; }
    { T t = r_call_lref();          T::report("call returning T&");           (void)t; }
    { T x; auto l = [x]() mutable { return x; }; T::reset(); T t = l(); T::report("lambda: captured x"); (void)t; }
    { T t = r_move();               T::report("std::move(x)");                (void)t; }
    { T t = r_call_rref();          T::report("call returning T&&");          (void)t; }
    { T t = r_move_prvalue();       T::report("std::move(f())");              (void)t; }
    { T t = r_via_ref();            T::report("const T& r = f(); return r;"); (void)t; }
    { T t = r_const_ret();          T::report("const T f() { T x; return x;}"); (void)t; }
}
```

默认编译时，编译器在 C++11/14 里也做了省略（`-O0` 也是）。要看旧模型里“拷贝、移动各有几步”，加 `-fno-elide-constructors`（关掉“允许省略”，关不掉 C++17 的 prvalue 规则）。程序开头那行 `#pragma` 关掉的是 `-Wpessimizing-move`：`-Wall` 下 g++ 对 `return std::move(x);`、clang 对它和 `std::move(f())` 都会警告“阻止了拷贝省略”。

程序的输出整理成下面的总表，每行是一种写法。规则列里，“允许省略”是标准允许省掉这次拷贝或移动、编译器可以不做；“必须”是标准规定的初始化方式，不是省略；“不能省”是标准不允许省，必须调用构造函数；“无”是没有这一步。数字列是 `T t = …` 这条语句里各个构造函数被调用的次数，写出来的是非零的项，`0` 表示全是 0。除带 ※ 的行以外，每格在 g++、clang × `-O0`、`-O2` × c++11/14/17/20 的 32 种配置下都相同（c++11 与 c++14、c++17 与 c++20 也相同），表里是 g++ `-O0` 的数：

| # | return 的操作数（返回类型 `T`） | C++11/14 | C++17 起 | C++14 默认 | C++14 -fno-elide | C++17 默认 | C++17 -fno-elide |
|---|---|---|---|---|---|---|---|
| 1 | `return T();` | 允许省略（31.3，“RVO”）：临时对象 → 返回值 | 必须：prvalue 直接初始化返回值（[dcl.init]/17.6.1），无拷贝、移动，不要求构造函数 | 0 | move 2 | 0 | 0 |
| 2 | 3 层：`h1` 里 `return g1();`，`g1` 里 `return f1();`，`f1` 里 `return T();` | 每一层都允许省略 | 必须：一路连到最终目标 | 0 | move 4 | 0 | 0 |
| 3※ | `return b ? T() : T();` | 同 1 | 必须：所选的操作数直接初始化返回值（[expr.cond]/7.1） | 0 | move 2 | 0 | 0 |
| 4 | `return {};` | 无：返回值直接列表初始化，不需要拷贝、移动构造函数；选中的构造函数不能是 explicit | 同左 | 0 | move 1 | 0 | 0 |
| 5 | `return U();`，`T` 有 `T(const U&)` | 转换的结果是临时 `T`，它 → 返回值允许省略；`U` 要实质化 | 必须：转换构造函数直接初始化返回值（[dcl.init]/17.6.3），`T` 一侧无拷贝、移动 | conv 1 | conv 1, move 2 | conv 1 | conv 1 |
| 6 | `return V();`，`V` 有 `operator T()` | 同 5（转换函数的结果是临时 `T`） | 必须：转换函数的结果直接初始化返回值 | 0 | move 3 | 0 | 0 |
| 7 | `return D();`，`D` 派生自 `T` | 不能省：不是同一个类，用 `T(T&&)` 从 `D` 切片 | 同左 | move 1 | move 2 | move 1 | move 1 |
| 8 | `T x; return x;` | NRVO：允许省略（31.1）；不省则隐式移动（/32） | 同左（仍可选，[class.copy.elision]/1.1）；求值常量表达式时不许省 | 0 | move 2 | 0 | move 1 |
| 9 | `const T x; return x;` | 同 8（比较类型时不计 cv）；不省时 `const T&&` 选不了移动构造函数，退回拷贝 | 同左 | 0 | copy 1, move 1 | 0 | copy 1 |
| 10※ | `x` 声明在内层块里 | 同 8（标准不管作用域） | 同左 | move 1 | move 2 | move 1 | move 1 |
| 11 | 两个 return 都返回同一个 `x` | 同 8 | 同左 | 0 | move 2 | 0 | move 1 |
| 12※ | `return (x);` | 31.1 写的是“名字”，没写括号；隐式移动的条文从 C++14 起才写“可带括号的”（N4140 [class.copy]/32）；标准没有明说括号算不算“名字” | 同左 | move 1 | move 2 | move 1 | move 1 |
| 13 | `T x, y;`，一个 return 返回 `x`，另一个返回 `y` | 每个 return 各自满足条件，标准允许；x、y 同时存在，只能挑一个建在返回位置，实现做不到，走隐式移动 | 同左 | move 1 | move 2 | move 1 | move 1 |
| 14※ | 两个局部变量，作用域不重叠，各自 `return` | 标准的规定同 13 | 同左 | move 1 | move 2 | move 1 | move 1 |
| 15 | 形参 `p`（`T p`） | 31.1 明文排除形参；隐式移动适用 | 同左 | move 1 | move 3 | move 1 | move 1 |
| 16※ | `T&&` 形参 `p` | p 是引用，不是对象：没有隐式移动，拷贝 | C++17 同左；C++20 起 rvalue 引用形参也算 implicitly movable entity：移动（P1825R0） | copy 1 | copy 1, move 1 | copy 1 | copy 1 |
| 17※ | 派生类 `D` 的局部变量 `d` | 类型不同，不能 NRVO；先当 rvalue 选到 `T(T&&)`，它的形参不是 `D&&`，退回拷贝 | C++17 同左；C++20 起去掉了这个检查：移动（P1825R0） | copy 1 | copy 1, move 1 | copy 1 | copy 1 |
| 18 | 另一个类 `W` 的局部变量 `w`，`T` 有 `T(W&&)` | 类型不同，不能 NRVO；`T(W&&)` 的形参正是 `W&&`：移动（CWG 1579，N4140 起的写法） | 同左 | wr 1 | wr 1, move 2 | wr 1 | wr 1 |
| 19 | 不是自动对象的名字的 lvalue：全局变量、`static` 局部变量、`h.m`、引用变量 `r`、`*p`、`*this`、`b ? x : y`、返回 `T&` 的调用、lambda 里按值捕获的 `x` | 不满足 NRVO 的条件，也不在隐式移动的范围内：拷贝，不能省 | 同左 | copy 1 | copy 1, move 1 | copy 1 | copy 1 |
| 20 | `std::move(x)`、返回 `T&&` 的调用 | xvalue：移动，不能省（不是“名字”，NRVO 不适用） | 同左 | move 1 | move 2 | move 1 | move 1 |
| 21 | `std::move(f())` | 同 20，`f()` 要先实质化；xvalue 初始化类对象必须调用移动构造函数【更正 22】 | 同左 | move 1 | move 3 | move 1 | move 1 |
| 22 | `const T& r = f(); return r;` | r 是引用变量，属于 19：拷贝；`f()` 在绑定 `r` 时实质化 | 同左 | copy 1 | copy 1, move 2 | copy 1 | copy 1 |
| 23 | `const T f() { T x; return x; }` | x 去掉 cv 后与返回类型相同：NRVO 允许；不省时返回值是 const，第二步（返回值 → `t`）只能拷贝 | 同左（第二步已不存在） | 0 | copy 1, move 1 | 0 | move 1 |

带 ※ 的行，两家编译器（或两个标准）的结果不同，上表是 g++ 11.4：

- 3：C++11/14 的 `-fno-elide` 格，clang 14 是 move 3，g++ 是 move 2。默认编译、C++17 起两家一样。
- 10、14：clang 14 省略（0），g++ 11.4 不省略（move 1）。
- 12：clang 14 在所有标准下省略（0）；g++ 11.4 在 c++11 下省略（0），c++14 起不省略（move 1）。
- 16、17：g++ 11.4 在 c++11、14、17 下拷贝，c++20 下移动；clang 14 在 c++11 到 c++20 下都移动。

其余的说明：

- 1、2：C++14 关掉省略后，链每多一层多一次移动（1 层 2 次，3 层 4 次）：1 层的两次就是旧模型里的两步，return 的操作数 → 返回值、返回值 → `t`。C++17 恒为 0：不是“省掉了”，是这些对象不存在。
- 5、6：C++11/14 里转换的结果也是临时对象，它 → 返回值、返回值 → `t` 两步各有一次移动的机会；C++17 里只有转换本身（5 的 conv 1）。
- 8：NRVO 在 C++17 -fno-elide 下仍有 1 次移动：只剩“操作数 → 返回值”这一步，“返回值 → `t`”已经不存在。所以“C++17 起两步都省了”只对 prvalue 成立。
- 11、13：两个 return 返回同一个变量，两家都省略（11）；两个变量同时存在（13），两家都没省，走隐式移动（10.9.2 的 `r_two` 是它的汇编，那个类没有移动构造函数，所以那一步是拷贝）。10、14 是标准允许、clang 做到了、g++ 没做到的写法。【更正 29】
- 15：C++14 的 `-fno-elide` 是 3 次：实参 `T()` → 形参 `p`、`p` → 返回值、返回值 → `t`。
- 19：这一行的各种写法，程序里每种各有一行，32 种配置下逐格相同。lambda 里按值捕获的 `x` 是闭包对象的成员，不是 lambda 体内声明的自动对象。
- 23：返回类型是 `const T` 时，第二步（返回值 → `t`）因为返回值是 const，C++14 的 `-fno-elide` 里只能拷贝。
- `catch (T e) { return e; }`：1.1 排除 handler 引入的变量，`return e;` 走隐式移动；实测（c++14、c++17，两家）`return` 是一次移动，另外 catch 形参自己从异常对象拷贝初始化一次（共 copy 1、move 1）。

#### 10.9.2 各调用点：result object 落在哪

下表的 `Big` 是 32 字节、有非平凡析构函数的类（走内存），汇编是 g++ 11.4 `-O1`。clang 14 的调用点结构相同（只抽查了 `Big t = f();`、NRVO、两个临时对象）。

| 写法 | result object | 机器里 |
|---|---|---|
| `Big t = f();` | `t` | `mov rdi, rbx`（`rbx` 是 `t` 的地址）后 `call f`，之后没有拷贝；`-O0` 一样：`lea rax, -48[rbp]`、`mov rdi, rax`、`call f` |
| `Big* p = new Big(f());` | 堆上的对象 | `call operator new`，再 `mov rdi, rax`、`call f` |
| `Big g = f();`（命名空间作用域） | 全局对象 | `lea rbp, g[rip]`、`mov rdi, rbp`、`call f`，再用 `__cxa_atexit` 登记析构 |
| `return f();` | 外层调用者给的 result object | 收到的 `rdi` 原样传给 `f`，最后 `mov rax, rbx` 返回它：零拷贝 |
| `f();`（丢弃） | 实质化的临时对象 | 栈槽，`call f`，`call ~Big` |
| `const Big& r = f();` | 实质化的临时对象，延寿 | 和 `Big t = f();` 同样的序列，`~Big` 推迟到 `r` 的作用域末；命名空间作用域：静态对象 `_ZGR5g_ref_` 加 `__cxa_atexit`，`g_ref` 只是指向它的指针 |
| `t = f();` | 实质化的临时对象（赋值不是初始化） | 临时槽，`call f`，把 32 字节拷进 `t`，`call ~Big(临时)`；不会把 `&t` 传进去：赋值不是初始化，而且 psABI 要求这块存储不与被调用者经别的名字能看到的数据重叠（`f` 可能经别的名字访问 `t`） |
| `P2 p = make_p2();`（8 字节的平凡类，走寄存器） | `p`；实现可以先造临时对象，再平凡拷贝（[class.temporary]/3） | `call make_p2`，再把 `rax` 存进 `p`（`mov QWORD PTR [rsp], rax`） |
| `make_p2();`、`make_int();`（丢弃，走寄存器） | 语言上实质化，机器上无需真的存储 | 只剩一条 `call`，`rax` 被忽略 |

`GR` 前缀是 Itanium ABI 给延寿的静态临时对象起名的规则：`<special-name> ::= GR <object name> _`。

最直接的证据是让构造函数记下自己的地址，看它是不是最终对象的地址。`A` 和 `B` 都是 8 字节：`A` 的拷贝、移动构造函数和析构函数都平凡，`B` 的拷贝构造函数是用户提供的；`C` 是 24 字节的平凡类。默认编译（8 种组合；g++、clang 的 `-O0` 到 `-O3` 下 `A`、`B` 也一样）的输出在代码后面：

```cpp
#include <cstdio>

struct A {                      // 8 bytes; copy/move constructors and destructor are trivial
    const A* self;
    A() : self(this) {}
};

struct B {                      // 8 bytes; the copy constructor is user-provided, so not trivial
    const B* self;
    B() : self(this) {}
    B(const B& o) : self(o.self) {}
};

struct C {                      // 24 bytes; trivial
    const C* self;
    long x, y;
    C() : self(this), x(0), y(0) {}
};

A fa() { return A(); }
B fb() { return B(); }
C fc() { return C(); }

int main() {
    A a = fa();
    B b = fb();
    C c = fc();
    std::printf("A (8 bytes, trivial):     constructed at &a: %d\n", a.self == &a);
    std::printf("B (8 bytes, non-trivial): constructed at &b: %d\n", b.self == &b);
    std::printf("C (24 bytes, trivial):    constructed at &c: %d\n", c.self == &c);
}
```

```text
A (8 bytes, trivial):     constructed at &a: 0
B (8 bytes, non-trivial): constructed at &b: 1
C (24 bytes, trivial):    constructed at &c: 1
```

- `B`：非平凡，走内存，被调用者收到的就是 `&b`，`B()` 直接构造在那里，输出 1。
- `A`：平凡，8 字节走 `rax`。`A()` 先构造在 `fa` 自己的栈上（[class.temporary]/3 允许的临时对象），返回时把这 8 个字节放进 `rax`，调用者再存进 `a`，所以构造函数看到的 `this` 不是 `&a`，输出 0。C++11 到 C++20 都是这样：C++17 的“直接初始化目标”对这类类型不是保证。
- `C`：平凡，但 24 字节按 ABI 走内存，两家在 `-O0`、`-O2` 下都构造在目的地，输出 1。这是实现的选择，不是保证：g++ 11.4 的 `-O1` 下 `C` 的输出就是 0。

被调用者一侧，NRVO 在汇编里就是“局部变量直接建在收到的隐藏指针上”（函数名换成了未修饰的写法，注释是我加的）：

```asm
r_nrvo:                          ; Big x; init(x); return x;
    push    rbx
    mov     rbx, rdi             ; rdi: the hidden pointer passed in by the caller
    call    Big::Big()           ; rdi is unchanged: x is built directly in the caller's object
    mov     rdi, rbx
    call    init(Big&)
    mov     rax, rbx             ; return the address; nothing to copy
    pop     rbx
    ret
```

两条路径返回不同的局部变量时，两家编译器都没做 NRVO：`x`、`y` 建在函数自己的栈上，返回处才拷贝进隐藏指针（这个 `Big` 只有拷贝构造函数，没有移动构造函数，所以隐式移动退回成拷贝）：

```asm
r_two:                           ; Big x, y; init(x); init(y); if (b) return x; return y;
    ...
    lea     r13, 32[rsp]         ; x and y live in r_two's own frame
    mov     rdi, r13
    call    Big::Big()           ; x
    mov     r12, rsp
    mov     rdi, r12
    call    Big::Big()           ; y
    ...
    mov     rsi, r13             ; return x: copy x into the object that rbx (the hidden pointer) points to
    mov     rdi, rbx
    call    Big::Big(const Big&)
    ...
```

栈槽的复用是编译器的事，各家不同：`use(Big()); use(Big());` 的两个临时对象，clang 14 的 `-O0` 各用一个栈槽（`[rbp - 32]`、`[rbp - 64]`），g++ 11.4 的 `-O0` 就共用一个（`-48[rbp]`）；`-O1` 起两家都共用一个。栈槽在函数序言里一次性划好，没有“失效”的动作。

#### 10.9.3 ABI 边界的例外：编译器看得见的函数

10.8 说“结果走哪里由 ABI 定”，范围是要穿过 ABI 边界的调用。编译器看得见全部调用的函数（内联了，或者内部链接）不受 ABI 约束：内联之后没有调用，也就没有通道；没内联的，只要程序的可观察行为不变，编译器可以改函数的签名。下面是一个实测，`Q` 是 16 字节的平凡类，按 SysV 应当返回在 `rax`、`rdx`：

```cpp
struct Q { long a, b; };

__attribute__((noinline)) static Q mq(long x) { return {x, x + 1}; }

long use_q(long x) { return mq(x).b; }
```

`-O2` 下两家的结果不同（函数名换成了未修饰的写法，省略了 `endbr64`）：

```asm
; g++ 11.4 -O2: the ABI is kept, a in rax and b in rdx
mq:
    mov     rax, rdi
    lea     rdx, 1[rdi]
    ret
use_q:
    sub     rsp, 8
    call    mq
    add     rsp, 8
    mov     rax, rdx             ; use b
    ret

; clang 14 -O2: mq now returns only b, in rax
mq:
    lea     rax, [rdi + 1]
    ret
use_q:
    jmp     mq
```

g++ 守着 ABI；clang 看出调用者只用 `b`，就把内部函数 `mq` 改成只返回 `b`，放在 `rax`。优化能改变的是目的地是谁、省几次拷贝或移动、栈槽怎么复用，对内部函数还能改它的返回方式。

### 10.10 回到最初的问题：那段理解哪些对、哪些要改

最初那段理解逐条对照（“见”指本节的小节）：

| 最初的说法 | 结论 | 见 |
|---|---|---|
| 函数调用表达式（返回 prvalue）需要有一个结果 | 对。按值返回时，结果是这次调用的 result object；返回 `T&`、`T&&` 时调用是 lvalue、xvalue，没有这回事（回答 1 开头提醒的就是这一点） | 10.1、10.2、10.6 |
| 这个结果具有表达式的 lifetime | 要改：寿命属于对象，不属于表达式。`T t = f();` 里 result object 就是 `t`，按 `t` 的寿命；只有实质化出来的临时对象才有“完整表达式末销毁”或延寿 | 10.4、10.7 |
| 被 `const T&` 绑定，结果的寿命延长到与引用相同 | 对：绑定要实质化出临时对象，延长的是它；有例外（函数形参里绑定的、return 里绑定的） | 10.4、10.6、第六节 |
| C++17 前有 RVO 和 NRVO：return 把对象直接构造在结果里，结果再拷贝或移动到 `t` | 对。描述的是两步各有一次省略机会，都是“允许”，不是“强制” | 10.5 |
| C++17 起，从结果拷贝到 `t` 这步也省了，两步都省了 | 要改：对 prvalue 不是“省了”，是这两步不存在；NRVO（`return x;`）仍是可选优化，没做就还有一次移动 | 10.5 |
| 结果可能是调用者预留的栈空间，调用时把地址传进去；C++17 起可能传 `t` 的地址；也可能走寄存器 | 对，而且是 ABI 规定的：Itanium C++ ABI 下对调用而言非平凡的类传隐藏地址（Windows 的分类不同，10.8），`T t = f();` 传的就是 `&t`（`-O0` 也是）；地址不一定在栈上（`new`、全局对象）；平凡类型可能走寄存器，还可能先造临时对象 | 10.8、10.9 |
| “总之肯定有一个地方存放这个值” | 要加限定：没人用的标量结果，机器上可以不存放；类类型的结果是对象，要构造、要析构 | 10.4、10.9 |
| “具体由编译器优化决定” | 要改：对要穿过 ABI 边界的调用，寄存器还是内存由 ABI 按类型定，`-O0` 也一样；优化决定的是目的地、拷贝移动的次数、栈槽复用；内联或内部链接的函数可以绕开 ABI | 10.8、10.9 |
| 没人用这个结果：寄存器值被替换，栈上的值无效或被重用 | 不对（把机器的事当成对象的寿命）：类类型的结果照常实质化、析构；机器上栈槽只是被复用 | 10.4、10.7、10.9 |
| 有人用，就让这块地址上的值一直有效 | 方向对，说法要改：不是因为内存没被覆盖所以对象活着，是语言规定它活着，实现必须保证存储有效 | 10.7 |
| 不限于 prvalue，还有 lvalue、xvalue | `T&` 是 lvalue，`T&&` 是 xvalue，都不创建对象；调用者拿它初始化新对象时才拷贝、移动；寿命要靠被引用的对象自己 | 10.6 |

### 10.11 GPT 回答里需要更正的地方（接 9.11 的编号）

| # | GPT 的说法（出处） | 问题 | 依据 |
|---|---|---|---|
| 19 | “对象类型的 prvalue（decltype 操作数等特殊情形除外）总是有结果对象”（回答 2、3） | 说宽了：Note 只说类类型和数组类型恒有；`int` 做运算符的操作数时没有 result object | N4659 [basic.lval]/2 |
| 20 | C++14 的定义引成 `A prvalue ("pure" value) is …`；标作 C++17 的定义（回答 2） | N3337 是 “pure” rvalue；那句定义是 N4861（C++20）的措辞，N4659 的写法不同（10.2） | N3337 [basic.lval]/1.5；N4659、N4861 [basic.lval]/1.2 |
| 21 | “需要对象身份 → 可能实质化”，用 `std::move(obj)` 说明并非所有身份需求都创建临时对象（回答 3） | 混了 glvalue 与 prvalue：prvalue 出现在要 glvalue 的场合一定实质化，`std::move(obj)` 的操作数本来就是 glvalue；唯一的例外是 decltype 的操作数 | [expr]/10；N4659 [class.temporary]/1 的 Note |
| 22 | `T obj = std::move(f());` “可能需要移动构造”（回答 3） | 必须：xvalue 初始化类对象要选移动构造函数，省略的几种场合不含它；实测每格都有一次移动 | [dcl.init]/17.6.2；[class.copy.elision]/1；10.9.1 的总表（第 21 行） |
| 23 | 表里“小型聚合类型 → 寄存器”（回答 1） | 判据不是聚合：是“对调用而言是否平凡”加大小和字段分类。有用户提供构造函数的非聚合类 `struct UC { int a; UC(int); }` 在 SysV 上走 `eax`，24 字节的平凡聚合却走内存 | Itanium ABI 的定义；psABI 3.2.3；10.8 的实测 |
| 24 | “这些问题由目标平台的 ABI、编译器实现和优化结果决定”，调用者备空间“是常见 ABI 实现”（回答 1） | 把 ABI 和优化并成一层：对要穿过 ABI 边界的调用，寄存器还是内存由 ABI 按类型规定，对 Itanium C++ ABI 下的非平凡类型是**规定**，不是常见做法，`-O0` 也如此；优化只管目的地和次数（内联、内部链接的函数可以绕开 ABI，10.8） | Itanium ABI §3.1.3.1；psABI 3.2.3；10.8 |
| 25 | “优化可以消除物理上的临时存储，但不能破坏语言规定的可观察行为”（回答 1） | 漏了拷贝省略这个例外：C++11/14 允许省掉带副作用的拷贝、移动构造；C++17 起 prvalue 的那几步根本不存在，NRVO 仍是例外 | N3337 [class.copy]/31；N4659 [class.copy.elision]/1 |
| 26 | C++17 起 prvalue “直接构造在 `obj` 里，不存在中间临时对象”，没有说明例外（回答 1 到 4） | 对大多数类型成立；平凡类型有明文的例外：实现可以造临时对象存放结果，再平凡拷贝，用寄存器返回的小类型就是这样，构造函数看到的 `this` 不是最终对象的地址 | N4659 [class.temporary]/3；10.9 的程序 |
| 27 | “现行标准的规定是：…the return statement initializes the returned reference or prvalue result object…”（回答 4 一） | 引文本身对，但没标版本：这是 C++23（N4950）起的措辞；N4659、N4861 写的是 “the glvalue result or prvalue result object”，意思相同 | N4659、N4861、N4950 的 [stmt.return]/2 |
| 28 | `T& f() { return T{}; }` 列在“RVO 不适用”里，理由是“返回的是引用，不是 prvalue 结果对象”（回答 4 五.1） | 没说它根本编译不过：非 const 左值引用不能绑 prvalue，g++、clang 在 c++11 到 c++20 下都报错；`const T&`、`T&&` 能编译，但悬空（10.6 的表） | [dcl.init.ref]；10.6 |
| 29 | 多个分支分别返回局部对象：“编译器可以针对实际执行的返回路径进行 NRVO”；内层块里的局部对象“允许 NRVO”（回答 4 五.2 的 D、C） | “允许”是标准的话，做没做到是另一回事。它的例子（a、b 同时存在）两家都没省，各一次移动；内层块里只有一个变量、或两个变量的作用域不重叠，clang 14 省，g++ 11.4 不省（10.9.1 总表的 10、13、14 行） | N4659 [class.copy.elision]/1.1；10.9.1 的总表 |
| 30 | “潜在重叠子对象是 C++17 保证直接初始化的一项特殊限制”（回答 4 六.3） | 现象是真的：g++ 11.4、clang 14 对基类子对象都不做保证消除，被 delete 的 `Base(Base&&)` 报错。但标准条文里没有这条限制，[intro.object]/7 只定义了这个词；CWG 2403 记的是“所有实现都报错，条文说不清为什么”，状态 drafting；规则的出处是 cppreference。漏了 `[[no_unique_address]]` 成员：g++ 11.4 同基类，clang 14 通过 | 现行草案 [intro.object]/7；CWG 2403；cppreference；10.5 |
| 31 | 隐式移动只提“C++11 起”和“C++23 又简化”（回答 4 四） | 漏了 C++14（CWG 1579：return 的表达式不再要求与返回类型同类型）和 C++20（P1825R0：rvalue 引用形参也算，并去掉对选中构造函数形参类型的检查）。实测 g++ 11.4 要到 `-std=c++20` 才对 `T&&` 形参、派生类局部变量改成移动，clang 14 在所有标准下都移动 | N3337 [class.copy]/32；N4140 [class.copy]/32；N4861 [class.copy.elision]/3；10.9.1 总表的 16、17 行 |
| 32 | “NRVO 仍然是可选的”（回答 4 三.2、五.3） | 求值常量表达式时不是可选，是不许省略（10.5） | N4861 [class.copy.elision]/1 末段；CWG 2278 |
| 33 | 参考资料里的“C++14 N4659”（回答 4 末尾） | N4659 是 C++17 的草案（`__cplusplus` 为 201703L，上一版是 N4640）；C++14 的草案是 N4140（201402L） | cplusplus/draft 仓库 n4140、n4659 标签的 config.tex |

其余说法逐条核对过，没有发现问题：

- 回答 1：值类别由返回类型定（含 `void f()` 是 prvalue）；return 操作数的类别不影响调用的类别；`T&`、`T&&` 不创建对象，`T t = f()` 分别拷贝、移动；`pass(f())` 的悬空；丢弃的类类型结果实质化并析构；非平凡类用隐藏指针，地址不一定在栈上（`new`、全局）；NRVO 仍可选，`return std::move(x)` 会阻止 NRVO。它那句“操作数不是 prvalue 或类型不同时，return 可能涉及拷贝或移动构造”，照抄的是 [stmt.return]/2 的 Note，没错：实测类型不同时调用的是转换构造函数，C++17 起没有额外的移动。
- 回答 2：C++14 的值类别定义（引文除外）；实质化的三个典型场合（绑定引用、取成员、丢弃）；“表达式会被求值”的纠正和未求值操作数的例子；保证消除只对同类型 prvalue 成立、NRVO 仍可选；微软博客那句话和 P0135 的动机。
- 回答 3：prvalue 链和两个边界；创建临时对象与产生 xvalue 是同一个转换；`std::move(obj)` 是 xvalue 但不创建对象；“关键是初始化关系有没有被打断”。
- 回答 4：`return` 用拷贝初始化来初始化返回的引用或 prvalue 结果对象，拷贝初始化不等于拷贝构造；返回 `T&`、`T&&` 的两个例子，和 `T&& f() { T local; return std::move(local); }` 的悬空；按值返回的四种操作数在 C++11/14 与 C++17 下的分析，包括 `return std::move(T{})` 必须移动；NRVO 的条件表（非 volatile、自动存储期、类型相同不计 cv、不含形参和 handler 形参）；const 局部对象允许 NRVO、不省时退回拷贝；形参不允许 NRVO 但会隐式移动；全局变量、静态局部变量、成员、`*p`、`std::move`、不同类型都不允许 NRVO；NRVO 可选、构造函数仍须可用，C++17 保证的是同类型 prvalue 而不是 NRVO；`const T& f() { return T{}; }` 悬空、C++26 起非良构。
- 没核对：C++26 的返回引用规则（现行草案 [stmt.return]/6 的原文已引，本机编译器太旧）；C++23 的隐式移动只用 clang 14 的 `-std=c++2b` 验证了，g++ 11.4 的 `-std=c++2b` 还没有这一条。

### 10.12 附：回答 4 的原文

11-30 贴来的问题和 GPT 的回答，原样放在这里，没有改动（包括它的图片占位 `[image](…favicons…)`、`&#x20;` 和链接末尾的 `utm_source` 参数）。10.11 的更正 27–33，以及 10.5 的判断表、10.9.1 的总表和 10.6 的引用表，是对它的核对和整理。

**问题**：

````text
### **1. C++ 标准如何描述 return？**

标准 `[stmt.return]` 的核心规定是：



函数的 `return` 语句，会用其操作数通过拷贝初始化（copy-initialization）来初始化函数调用所返回的引用或者 prvalue 结果对象。



并且，如果操作数不是 prvalue，或者它的类型与函数返回类型不同，这个过程可能涉及拷贝或移动构造。

eel.is





试举例说明，return 的操作数如何初始化引用或者prvalue对象，C++17之前和之后的情况都要明确，并且列出RVO和NRVO被允许和被禁止的各个情况。
````

**回答**：

````text
这个问题需要把 `return`**&#x20;语句的初始化规则、函数调用表达式的结果对象，以及 RVO/NRVO 的拷贝消除规则** 放在一起理解。

尤其要注意：`return` 里面的 copy-initialization，并不意味着一定调用拷贝构造函数。它描述的是初始化形式，最终是否调用构造函数、调用哪个构造函数，要看操作数的类型和值类别，以及适用的拷贝消除规则。

我先解释标准中的这句话，再分引用返回、按值返回两条路线对比 C++17 前后，最后给出 RVO/NRVO 的完整判断表。

# **一、先理解标准&#x20;**`[stmt.return]`**&#x20;的规定**

现行标准的规定是：

> A return statement with any other operand shall be used only in a function that has a return type other than cv void; the return statement initializes the returned reference or prvalue result object of the (explicit or implicit) function call by copy-initialization from the operand.

这里有三个关键词：

- operand：`return` 后面的操作数。
- returned reference：函数返回的引用。
- prvalue result object：函数调用的 prvalue 结果对象。

也就是说，`return` 要根据函数的返回类型，初始化相应的返回结果。

[image](https://www.google.com/s2/favicons?domain=https://eel.is\&sz=32)

eel.is+1

我们先分成两条路线：

## **return 的两种初始化目标**

**路线 A：函数按引用返回**

```
T& f();
T&& g();
```

`return` 的操作数用于初始化函数返回的引用。

不创建新的 T 对象，而是让返回引用指代已有对象。

**路线 B：函数按值返回**

```
T f();
```

`return` 的操作数用于初始化函数调用的 prvalue 结果对象。

这个结果对象可能就是调用者最终需要的对象。

还有一个术语上的区别：

**copy-initialization（拷贝初始化）不等于 copy construction（拷贝构造）。**

例如：

```
int x = 10;
```

这是拷贝初始化，但没有拷贝构造函数。

同理：

```
T& f(T& x)
{
    return x;
}
```

这里 `return x` 通过引用初始化规则初始化返回引用，不会调用 `T` 的拷贝构造函数。

# **二、路线 A：函数返回引用，return 如何初始化返回引用？**

先看两个典型例子。

### **1. 返回 T&**

```
T global;

T& f()
{
    return global;
}

int main()
{
    T& ref = f();
}
```

逐步分析：

**第一步：确定返回类型。**

函数返回类型是 `T&`。

因此，函数调用表达式 `f()` 是 lvalue。

**第二步：分析 return 操作数。**

```
return global;
```

`global` 是一个 lvalue，类型为 `T`。

**第三步：初始化返回引用。**

返回类型是 `T&`，操作数 `global` 是可以绑定的 lvalue，因此返回引用绑定到 `global`。

**第四步：调用者使用返回结果。**

```
T& ref = f();
```

`f()` 是 lvalue，`ref` 绑定到同一个 `global` 对象。

整个过程中：

- 没有创建新的 `T` 对象。
- 没有拷贝构造。
- 没有移动构造。
- 没有 RVO 或 NRVO。

### **2. 返回 T&&**

```
T&& f(T& x)
{
    return std::move(x);
}

int main()
{
    T obj;
    T&& ref = f(obj);
}
```

分析：

**第一步：返回类型是&#x20;**`T&&`**。**

因此，函数调用表达式 `f(obj)` 是 xvalue。

**第二步：分析 return 操作数。**

```
std::move(x)
```

它是 xvalue，指代 `x` 所引用的那个对象。

**第三步：初始化返回引用。**

xvalue 可以绑定到 `T&&`，所以函数返回的右值引用继续指代原对象。

**第四步：调用者绑定引用。**

```
T&& ref = f(obj);
```

`f(obj)` 是 xvalue，`ref` 绑定到原来的 `obj`。

仍然没有创建新的 `T` 对象。

### **3. 引用返回的注意事项**

```
T&& f()
{
    T local;
    return std::move(local);
}
```

这段代码不能因为返回类型是右值引用，就认为函数会把 `local` 移动出去。

实际上：

1. `std::move(local)` 是 xvalue。
2. 返回的 `T&&` 绑定到 `local`。
3. 函数退出，`local` 的生命周期结束。
4. 调用者拿到的是悬空引用。

所以，引用返回本质上是返回已有对象的引用，不涉及 RVO/NRVO。

**这里 C++17 前后没有 prvalue 语义变化带来的构造过程差异。**

# **三、路线 B：函数按值返回，return 如何初始化 prvalue 结果对象？**

这是 RVO、NRVO 的主要讨论范围。

为了方便观察，先定义一个类型：

```
struct T
{
    T() { std::cout << "default\n"; }
    T(const T&) { std::cout << "copy\n"; }
    T(T&&) { std::cout << "move\n"; }
    ~T() { std::cout << "destroy\n"; }
};
```

我们分四种操作数来分析。

## **情况 1：return 操作数是同类型 prvalue**

```
T f()
{
    return T{};
}

int main()
{
    T obj = f();
}
```

这是最典型的 RVO 场景。

### **C++11 / C++14**

先看 `return T{};`：

```
T f()
{
    return T{};
}
```

可以把传统模型理解成：

**临时对象 A：T**

**函数返回结果对象 B**

可能通过拷贝或移动初始化；这一步允许 RVO 消除。

如果没有 RVO，可能调用移动构造或拷贝构造。

如果实施 RVO，则直接在结果对象的位置构造，不需要这个中间构造。

然后看调用者：

```
T obj = f();
```

C++11/14 的传统模型下，还可能有：

**函数调用的返回临时对象**

**obj**

这一步也允许省略临时对象到目标对象的拷贝或移动。

因此，在 C++11/14 中：

- `T{}` 到函数返回结果：允许 RVO。
- 函数调用结果到 `obj`：也允许临时对象拷贝消除。

两个消除机会可以组合使用。

如果都没有消除，概念上可能发生两次移动或拷贝。

N4140（C++14 草案）和 cppreference 的 Copy elision 都描述了这种情况。

[image](https://www.google.com/s2/favicons?domain=https://isocpp.org\&sz=32)

isocpp.org+1



### **C++17 及以后**

仍然是：

```
T f()
{
    return T{};
}

T obj = f();
```

但语义已经改变：

**第一步：**

`T{}` 是 prvalue，类型和函数返回类型相同，因此直接初始化函数调用的结果对象。

**第二步：**

`f()` 是 prvalue，它的结果对象就是 `obj`。

所以最终结果是：

```
T{} ────── 初始化 ──────> obj
```

没有独立的中间返回临时对象。

没有从临时对象向返回对象的拷贝或移动，也没有从函数调用返回结果向 `obj` 的拷贝或移动。

这是 C++17 所谓的保证拷贝消除（Guaranteed copy elision）。

严格说，它已经不属于传统的可选 copy elision，而是 prvalue 语义本身的规定。

[image](https://www.google.com/s2/favicons?domain=https://en.cppreference.com\&sz=32)

cppreference.com+1



因此，即使：

```
struct T
{
    T() = default;
    T(const T&) = delete;
    T(T&&) = delete;
    ~T() = default;
};

T f()
{
    return T{};
}

int main()
{
    T obj = f();  // C++17 起合法
}
```

也可以编译，因为没有需要调用拷贝或移动构造函数的地方。

注意：析构函数仍然必须满足相关的可访问性和非删除要求。

## **情况 2：return 操作数是具名局部对象**

```
T f()
{
    T local;
    return local;
}

int main()
{
    T obj = f();
}
```

这是 NRVO 的典型场景。

### **C++11 / C++14**

`local` 是具名局部对象。

`return local;` 需要用这个对象初始化函数返回结果。

传统过程可以理解成：

```
local
  ↓
函数返回结果临时对象
  ↓
obj
```

第一步允许 NRVO：

如果实施 NRVO，`local` 直接构造在函数返回结果的位置。

第二步允许把函数返回结果临时对象直接构造到 `obj` 中。

两步可以组合，因此最后有可能：

```
local 直接构造为 obj
```

如果两步都不消除，则通常需要移动构造；如果移动构造不可用，则可能使用拷贝构造。

### **C++17 及以后**

这里最重要的是：

**NRVO 仍然是可选的。**

先看 NRVO 成功：

```
local 和函数调用结果对象是同一个对象
                 ↓
             obj
```

如果调用者直接以 `obj` 初始化 `f()` 的结果，那么 `local` 和 `obj` 最终就是同一个对象。

再看没有 NRVO：

```
local
  ↓ 移动或拷贝构造
函数调用的结果对象
  ↓ prvalue 直接初始化
obj
```

这里仍然有一次可能发生的移动或拷贝：从 `local` 到函数返回结果对象。

但是，函数调用结果到 `obj` 的那一步，不再需要额外移动或拷贝。

[image](https://www.google.com/s2/favicons?domain=https://dci.dci-gitlab.cines.fr\&sz=32)

dci.dci-gitlab.cines.fr+2

### **一个特别重要的区别**

```
T f()
{
    T local;
    return local;
}
```

即使编译器一定会实施 NRVO，返回所需的拷贝或移动构造函数仍然必须满足相应的可访问性和有效性要求。

例如：

```
struct T
{
    T() = default;
    T(const T&) = delete;
    T(T&&) = delete;
};

T f()
{
    T local;
    return local;  // 错误
}
```

这段代码仍然不合法。

因为 NRVO 是可选的，语言规则仍然需要确定未消除时的返回初始化是否合法。

这一点与 C++17 同类型 prvalue 的保证直接初始化不同。

## **情况 3：return 操作数是 std::move(local)**

```
T f()
{
    T local;
    return std::move(local);
}

int main()
{
    T obj = f();
}
```

这个例子非常重要，因为它说明了为什么不应该在 NRVO 场景中随意添加 `std::move`。

分析：

1. `local` 是 lvalue。
2. `std::move(local)` 是 xvalue。
3. 它不再是直接命名局部对象的表达式，不满足 NRVO 条件。
4. 函数返回结果需要从这个 xvalue 初始化，通常调用移动构造函数。

### **C++11 / C++14**

概念过程：

```
local
  ↓ std::move
xvalue
  ↓ 移动构造
函数返回临时对象
  ↓ 可选的拷贝消除
obj
```

### **C++17 及以后**

```
local
  ↓ std::move
xvalue
  ↓ 移动构造
函数调用的结果对象 obj
```

没有 NRVO，但也没有调用结果再移动到 `obj` 的那一步。

因此：

```
return local;            // 有 NRVO 机会
return std::move(local); // 不满足 NRVO 条件
```

通常第一种更好。

## **情况 4：return 操作数是不同类型的 prvalue**

```
struct U {};
struct T
{
    T(U&&);
};

T f()
{
    return U{};
}
```

这里：

- 函数返回类型是 `T`。
- `return` 操作数是 `U` 类型 prvalue。
- 两者类型不同。

因此，不能套用同类型 prvalue 的保证直接初始化规则。

需要根据从 `U` 到 `T` 的转换规则初始化返回结果对象，可能涉及构造 `T` 的转换构造函数。

即使在 C++17 以后，也不能因为操作数是 prvalue，就认为所有中间构造都消失。

cppreference 有类似的对照：

```
T f()
{
    return U();  // 构造 U，再用它初始化返回的 T
}

T g()
{
    return T();  // 直接构造返回的 T
}
```

[image](https://www.google.com/s2/favicons?domain=https://en.cppreference.com\&sz=32)

cppreference.com+1

# **四、把 return 的几种操作数放在一起对照**

假设函数的返回类型都是 `T`：

| return 操作数              | 操作数值类别                   | C++17 的返回初始化      | NRVO     |
| ----------------------- | ------------------------ | ----------------- | -------- |
| `T{}`                   | prvalue                  | 直接初始化结果对象         | 不属于 NRVO |
| `makeT()`（返回 T）         | prvalue                  | 直接初始化结果对象         | 不属于 NRVO |
| `local`                 | lvalue（符合隐式移动条件时按返回规则处理） | 通常移动/拷贝，或者 NRVO   | 允许       |
| `std::move(local)`      | xvalue                   | 通常移动构造            | 不允许      |
| `global`                | lvalue                   | 通常拷贝构造            | 不允许      |
| `U{}`（U 与 T 不同）         | prvalue                  | 按转换规则初始化 T        | 不允许      |
| `condition ? T{} : T{}` | prvalue（结果为 T）           | 同类型 prvalue 直接初始化 | 不属于 NRVO |
| `{args}`                | braced-init-list         | 对返回结果进行相应的列表初始化   | 不属于 NRVO |

这里有两点需要注意：

- `return local;` 虽然语法上是 lvalue 表达式，但 C++11 起有特殊的隐式移动规则，符合条件时会优先按右值语义进行构造函数重载决议。
- C++23 又简化了隐式移动规则：符合条件的表达式直接按 xvalue 处理。这个改变没有把 NRVO 变成强制优化。

  [image](https://www.google.com/s2/favicons?domain=https://fcntl.cn\&sz=32)

  cppreference.com+1



# **五、RVO 和 NRVO：标准到底允许哪些情况？**

这里首先要明确：

**RVO 和 NRVO 是常用术语，C++ 标准本身统一使用 Copy elision（拷贝消除）来规定相关情形。**

通常我们把它们这样区分：

- RVO（Return Value Optimization）：返回一个未命名的临时对象，常称 URVO。
- NRVO（Named Return Value Optimization）：返回一个具名的局部对象。

两者的核心区别是：`return` 操作数是不是一个满足条件的具名局部对象。

[image](https://www.google.com/s2/favicons?domain=https://en.cppreference.com\&sz=32)

cppreference.com+1



## **1. RVO：返回未命名临时对象**

典型形式：

```
T f()
{
    return T{};
}
```

### **C++11 / C++14：允许，但不强制**

标准允许在一个类类型临时对象将被拷贝或移动到相同类型的另一个对象时，直接在目标对象的位置构造源临时对象。

要求主要是：

1. 源对象是类类型临时对象。
2. 源对象没有绑定到引用。
3. 源对象与目标对象的类型相同，忽略 cv 限定。

因此：

```
T f()
{
    return T{};  // 允许 RVO
}
```

符合条件。

但是：

```
T f()
{
    T local;
    return local;  // 不是 RVO，而是 NRVO 候选
}
```

这里返回的是具名局部对象，不是未命名临时对象。

### **C++17 及以后：同类型 prvalue 必须直接初始化**

```
T f()
{
    return T{};
}
```

函数返回类型与操作数类型相同，且操作数是 prvalue。

不再是允许编译器选择是否进行 RVO，而是由 prvalue 语义直接规定：

**操作数直接初始化函数调用的结果对象。**

如果调用者写：

```
T obj = f();
```

函数调用结果对象又是 `obj`。

因此，从 `T{}` 到最终的 `obj`，中间不需要独立临时对象。

### **RVO 不适用的情形**

| 情况                         | 原因                                    |
| -------------------------- | ------------------------------------- |
| `return local;`            | 是具名局部对象，属于 NRVO 的讨论范围                 |
| `return std::move(local);` | 操作数是 xvalue，不是同类型 prvalue             |
| `return U{};`，函数返回 `T`     | 操作数与返回类型不同，不能使用同类型 prvalue 的保证直接初始化规则 |
| `T& f() { return T{}; }`   | 返回的是引用，不是 prvalue 结果对象                |
| `return std::move(T{});`   | 操作数是 xvalue，不符合 C++17 同类型 prvalue 规则  |

这里特别注意：

```
T f()
{
    return std::move(T{});
}
```

与：

```
T f()
{
    return T{};
}
```

虽然看起来只多了一个 `std::move`，但语义不同。

前者需要将 `T{}` 实质化，再用 xvalue 初始化返回结果，通常会调用移动构造函数；后者可以直接构造返回结果，不需要移动构造。

## **2. NRVO：返回具名局部对象**

标准 `[class.copy.elision]` 规定，满足特定条件时，可以将局部对象直接构造在函数调用的结果对象位置。

要同时满足以下条件：

| 条件         | 具体要求                              |
| ---------- | --------------------------------- |
| 函数返回类型     | 类类型，按值返回                          |
| return 操作数 | 是某个对象的名称                          |
| 对象存储期      | automatic storage duration（自动存储期） |
| 对象 cv 属性   | 非 volatile；const 可以               |
| 对象类型       | 与函数返回类型相同，忽略 cv 限定                |
| 排除对象       | 不能是函数参数或异常处理器参数                   |

[image](https://www.google.com/s2/favicons?domain=https://eel.is\&sz=32)

eel.is+1

最典型的就是：

```
T f()
{
    T local;
    return local;
}
```

### **哪些情况允许 NRVO？**

**A. 普通局部对象**

```
T f()
{
    T local;
    return local;
}
```

允许 NRVO

`local` 是非 volatile、自动存储期的对象，与返回类型相同。

**B. const 局部对象**

```
T f()
{
    const T local;
    return local;
}
```

允许 NRVO

`const` 不会使它失去 NRVO 资格，因为标准要求的是非 volatile，而不是非 const。

不过，如果不进行 NRVO，`const` 可能导致移动构造函数不能被选中，最终使用拷贝构造。

**C. 内层作用域中的局部对象**

```
T f()
{
    {
        T local;
        return local;
    }
}
```

允许 NRVO

虽然 `local` 声明在内层作用域，但它仍然是自动存储期对象，并且满足其他条件。

**D. 多个分支分别返回局部对象**

```
T f(bool condition)
{
    T a;
    T b;

    if (condition)
        return a;

    return b;
}
```

两个 return 都是 NRVO 候选

每个返回语句都满足条件。编译器可以针对实际执行的返回路径进行 NRVO，但标准不要求必须执行。

### **哪些情况不允许 NRVO？**

**A. 返回函数参数**

```
T f(T param)
{
    return param;
}
```

不允许 NRVO

函数参数虽然具有自动存储期，但标准明确排除了函数参数。

不过，`param` 属于隐式移动规则的适用对象，通常仍然会移动构造，而不是一定拷贝。

**B. 返回异常处理器参数**

```
T f()
{
    try
    {
        // ...
    }
    catch (T e)
    {
        return e;
    }
}
```

不允许 NRVO

异常处理器参数也被明确排除。

**C. 返回全局对象或静态局部对象**

```
T global;

T f()
{
    return global;
}
```

或者：

```
T f()
{
    static T local;
    return local;
}
```

不允许 NRVO

它们不是自动存储期对象。

**D. 返回对象的子对象**

```
struct S
{
    T value;
};

T f(S& s)
{
    return s.value;
}
```

不允许 NRVO

`s.value` 是成员访问表达式，不是直接命名一个符合条件的局部对象。

通常需要从这个 lvalue 拷贝构造返回对象。

**E. 返回指针解引用对象**

```
T f(T* p)
{
    return *p;
}
```

不允许 NRVO

`*p` 是解引用表达式，不是符合条件的局部对象名称。

**F. 使用 std::move**

```
T f()
{
    T local;
    return std::move(local);
}
```

不允许 NRVO

因为 `std::move(local)` 已经是 xvalue，不再是直接命名局部对象的表达式。

**G. 返回不同类型的对象**

```
struct Base {};
struct Derived : Base {};

Base f()
{
    Derived local;
    return local;
}
```

不允许 NRVO

局部对象类型是 `Derived`，返回类型是 `Base`，不满足同类型要求。

以上这些情况都不能使用 NRVO 这条规则。

## **3. NRVO 到底是可选还是强制？**

这是 C++17 前后最重要的对比：

| 对比                    | C++11 / C++14  | C++17 及以后             |
| --------------------- | -------------- | --------------------- |
| `return T{};`         | 可选 RVO         | 同类型 prvalue 必须直接初始化   |
| `return local;`       | 可选 NRVO        | 仍然可选 NRVO             |
| NRVO 不发生时             | 通常移动或拷贝到返回结果   | 通常移动或拷贝到返回结果          |
| 返回结果再初始化调用者对象         | 还允许额外的临时对象拷贝消除 | 同类型 prvalue 直接初始化最终目标 |
| 是否允许依赖 NRVO 绕过删除的构造函数 | 不允许            | 仍不允许                  |

所以：

**C++17 强制的是同类型 prvalue 的直接初始化，不是 NRVO。**

[image](https://www.google.com/s2/favicons?domain=https://en.cppreference.com\&sz=32)

cppreference.com+2

还有一个特别容易混淆的地方：

在 C++17 以后，即使没有 NRVO，函数返回给调用者的结果也不需要再额外移动一次。

因此，NRVO 只能决定 `local` 到函数调用结果这一步是否省略。

# **六、几个容易遗漏的边界条件**

这几个细节不影响主线，但会影响你对标准规则的准确理解。

### **1. NRVO 是可选的，构造函数仍要满足要求**

```
T f()
{
    T local;
    return local;
}
```

即使编译器实施 NRVO，相关拷贝或移动构造函数仍然需要满足重载决议和可访问性要求。

而：

```
T f()
{
    return T{};
}
```

C++17 起不需要拷贝或移动构造函数，因为没有相应的拷贝或移动操作。

这两种情况不要混为一谈。

[image](https://www.google.com/s2/favicons?domain=https://devblogs.microsoft.com\&sz=32)

C++ Team Blog+1



### **2. 不要把 RVO 和 NRVO 的条件当作优化器的具体能力限制**

标准规定的是哪些情形允许拷贝消除，以及哪些情形直接受到 prvalue 规则的保证。

例如，多个分支分别返回不同的局部对象，标准允许对应的返回语句成为 NRVO 候选，但编译器不一定全部实施。

具体实现还受编译器能力、代码结构等因素影响。

### **3. 潜在重叠子对象是 C++17 保证直接初始化的一项特殊限制**

例如：

```
struct Base
{
    Base(const Base&);
    Base(Base&&);
};

Base make();

struct Derived : Base
{
    Derived() : Base(make()) {}
};
```

这里初始化的是基类子对象。

基类子对象属于 potentially-overlapping subobject（潜在重叠子对象），不能直接套用普通同类型 prvalue 初始化的保证拷贝消除规则，可能需要移动或拷贝构造。

这一限制不改变 `return T{};` 本身的语义，但会影响调用者的最终初始化目标是否符合保证直接初始化条件。

[image](https://www.google.com/s2/favicons?domain=https://en.cppreference.com\&sz=32)

cppreference.com+1



### **4. 返回引用绑定临时对象的版本变化**

再补一个与引用初始化直接相关的例子：

```
const T& f()
{
    return T{};
}
```

C++11 至 C++23 中，这种写法会产生悬空引用，临时对象不会因为函数返回引用而延长生命周期。

C++26 的现行标准草案进一步规定，函数返回的引用直接绑定到临时对象属于不合法情形。

[image](https://www.google.com/s2/favicons?domain=https://eel.is\&sz=32)

eel.is+1



# **七、最后形成一套判断流程**

以后看到 `return expression;`，建议按下面的顺序判断。

## **return 语句分析流程**

**第一步：看函数返回类型**

T / T& / T&&

**返回引用**

根据引用初始化规则，检查操作数能否绑定。

不涉及 RVO / NRVO

**按值返回**

继续判断操作数的类型和值类别。

涉及 prvalue / RVO / NRVO

**第二步：判断操作数**

- 同类型 prvalue：C++17 起直接初始化函数调用结果对象。
- 满足条件的具名局部对象：允许 NRVO，但不强制。
- 其他 glvalue：按返回类型进行拷贝或移动初始化，适用时考虑隐式移动。
- 类型不同的 prvalue：根据转换规则初始化返回结果。

**第三步：看调用者如何使用函数调用结果**

同类型 prvalue 初始化目标对象、绑定引用、丢弃结果等，会影响结果对象和临时对象的确定。

## **八、我建议你在笔记中最终这样归纳**

这部分知识的主线可以浓缩成下面这段：

**return 语句的初始化**

- 函数按引用返回时，`return` 操作数用于初始化返回引用，按照引用绑定规则确定其指代的对象，不会因此创建新的返回对象。
- 函数按值返回时，`return` 操作数通过拷贝初始化来初始化函数调用的 prvalue 结果对象。这里的拷贝初始化不一定调用拷贝构造函数。

**按值返回的两种典型情况**

1. 返回同类型 prvalue：C++17 起，prvalue 直接初始化返回结果对象，不再需要中间临时对象及其拷贝或移动。这是保证拷贝消除（通常称保证 RVO）。
2. 返回满足条件的具名局部对象：允许 NRVO，将局部对象直接构造在函数调用的结果对象位置。C++17 前后均为可选，未实施时通常通过移动或拷贝初始化返回结果。

**注意：** C++17 保证的是同类型 prvalue 的直接初始化，而不是具名局部对象的 NRVO。

我特别建议你把下面这两段代码作为对照记下来：

```
// RVO：C++17 起保证直接初始化
T f()
{
    return T{};
}

// NRVO：C++17 起仍然可选
T g()
{
    T local;
    return local;
}
```

它们表面上都是返回 `T`，但前者依靠的是 **prvalue 的结果对象语义**，后者依靠的是 **可选的拷贝消除规则**。

这是理解 C++17 函数返回值语义最重要的分界线。

**主要标准依据：**

- `[stmt.return]`：[return 语句](https://eel.is/c%2B%2Bdraft/stmt.return?utm_source=chatgpt.com)
- `[class.copy.elision]`：[拷贝消除](https://eel.is/c%2B%2Bdraft/class?utm_source=chatgpt.com)
- C++14 N4659 / C++17 相关历史规则：[C++17 标准草案资料](https://dci.dci-gitlab.cines.fr/webextranet/_downloads/ff370440f111a21d6c1e44de2fdcfff4/CPP_2017_n4640.pdf?utm_source=chatgpt.com)
- cppreference：[Copy elision](https://en.cppreference.com/cpp/language/copy_elision?utm_source=chatgpt.com)、[return statement](https://fcntl.cn/doc/cppref/en/cpp/language/return.html?utm_source=chatgpt.com)
````

### 10.13 附：回答 5 的原文

12-01 贴来的 GPT 回答（这次没有贴问题），原样放在这里，没有改动（包括它的图片占位 `[image](…favicons…)`、`&#x20;` 和 `timsong-cpp.github.io+5` 这类来源标注）。10.11 还没有为它编更正号。

**回答**：

````text
这次我们完全站在 **C++11/14 的标准语义**上重新走一遍，不借用 C++17 的 `result object` 概念，也不先考虑编译器优化。

你提出的两个问题其实非常关键：

- `T{}` 明明是一个 prvalue，为什么会有临时对象？
- `f()` 也是一个 prvalue，为什么它返回的值又会对应另一个临时对象？

答案是：**C++14 标准在不同规则中，分别规定了这两种临时对象的产生。它们不是同一个对象。**

我们先假设编译器完全不执行拷贝消除，这样最容易看清旧标准的对象模型。

# **一、先明确：这两个是什么表达式？**

代码：

```
T f()
{
    return T{};
}

int main()
{
    T obj = f();
}
```

这里有两个关键表达式：

| 表达式   | 表达式类型 | 值类别     |
| ----- | ----- | ------- |
| `T{}` | `T`   | prvalue |
| `f()` | `T`   | prvalue |

它们都是 prvalue，但对应的临时对象产生于不同的语义规则。

## **1.&#x20;**`T{}`**：创建第一个临时对象 A**

C++14 标准 N4140 `[expr.type.conv]` /3 专门规定：

> a simple-type-specifier or typename-specifier followed by a braced-init-list creates a temporary object of the specified type direct-list-initialized with the specified braced-init-list, and its value is that temporary object as a prvalue.

翻译：

类型说明符后面跟着一个 braced-init-list，会创建一个指定类型的临时对象，并用这个 braced-init-list 对它进行直接列表初始化；该临时对象的值作为一个 prvalue。

[image](https://www.google.com/s2/favicons?domain=https://timsong-cpp.github.io\&sz=32)

timsong-cpp.github.io



这条规定直接适用于：

```
T{}
```

因此：

- `T{}` 是 prvalue 表达式。
- 它会创建一个 `T` 类型的临时对象。
- 该临时对象通过列表初始化构造。
- `T{}` 表达式的值就是这个临时对象的值。

我们把这个临时对象称为 **A**。

**表达式：T**

prvalue

**临时对象 A**

T 类型，由 T 直接列表初始化

所以，第一个临时对象不是因为 return 才产生的，而是 `T{}` 这种表达式形式本身就有明确的临时对象创建规则。

## **2.&#x20;**`f()`**：创建第二个临时对象 B**

现在看函数调用表达式：

```
f()
```

C++14 `[expr.call]` 有两条相关规定：

**[expr.call]/3：**

函数调用表达式的类型是被调用函数的返回类型（这里忽略虚函数的特殊情况）。

**[expr.call]/10：**

函数调用表达式：

- 返回左值引用时是 lvalue。
- 返回对象的右值引用时是 xvalue。
- 其他情况是 prvalue。

所以：

```
T f();
```

对应的：

```
f()
```

就是 `T` 类型的 prvalue。

[image](https://www.google.com/s2/favicons?domain=https://timsong-cpp.github.io\&sz=32)

timsong-cpp.github.io



那么，为什么它又会产生一个临时对象？

这里看 `[class.temporary]` /1：

> Temporaries of class type are created in various contexts: ... returning a prvalue ...

翻译：

类类型临时对象会在多种语境中创建，其中包括**返回一个 prvalue**。

这条规定意味着：函数按值返回一个类类型 prvalue 时，会涉及一个承载函数返回结果的临时对象。

而函数调用表达式的规则 `[expr.call]` 也专门规定，通常在函数调用是对象类型 prvalue 时引入临时对象；`decltype` 操作数等特殊语境除外。

[image](https://www.google.com/s2/favicons?domain=https://timsong-cpp.github.io\&sz=32)

timsong-cpp.github.io+1



因此：

```
f()
```

是一个 prvalue 函数调用表达式，它的返回结果对应一个临时对象。

我们把这个临时对象称为 **B**。

**表达式：f()**

prvalue

**临时对象 B**

T 类型，用于承载函数返回的对象值

这里特别注意：

`f()` 是表达式，不是对象。

B 才是对象。

另外，B 不是 A。A 是函数体内 `T{}` 创建的临时对象，B 是函数返回给调用者的临时对象。

至此，你原来表格里的两句话就有了明确的标准依据：

| 原来的描述             | 对应的标准依据                                            |
| ----------------- | -------------------------------------------------- |
| `T{}` 求值产生临时对象 A  | N4140 `[expr.type.conv]` /3                        |
| `f()` 返回值对应临时对象 B | N4140 `[class.temporary]` /1、`[expr.call]` /10、/11 |

# **二、A 是如何变成 B 的？中间发生了什么？**

现在看：

```
T f()
{
    return T{};
}
```

C++14 `[stmt.return]` /2 规定：

> The value of the expression is returned to the caller of the function. The value of the expression is implicitly converted to the return type of the function in which it appears.

并且明确说明：

> A return statement can involve the construction and copy or move of a temporary object.

翻译：

`return` 表达式的值返回给调用者，并转换为函数的返回类型。这个过程可能涉及临时对象的构造，以及对临时对象的拷贝或移动。

[image](https://www.google.com/s2/favicons?domain=https://timsong-cpp.github.io\&sz=32)

timsong-cpp.github.io



现在代入我们的例子：

```
T f()
{
    return T{};
}
```

- 操作数 `T{}` 是 prvalue。
- 函数返回类型是 `T`。
- `T{}` 创建了临时对象 A。
- 函数需要将这个值返回给调用者。
- 返回值对应临时对象 B。

在不执行拷贝消除的情况下，需要从 A 初始化 B。

由于 A 是一个右值，通常会选择移动构造函数；如果移动构造不可用，则可能选择拷贝构造函数。

过程是：

## **函数内部：A → B**

**表达式 T**

prvalue

**临时对象 A**

return 操作数对应的临时对象

移动 / 拷贝构造

return 操作数 → 函数返回值

**临时对象 B**

f() 返回值对应的临时对象

这里就是 RVO（更准确地说是 URVO）的机会。

C++14 `[class.copy]` /31.3 规定：

当一个没有绑定引用的临时类对象将被拷贝或移动到同类型类对象时，允许省略这次拷贝或移动，直接在目标对象的位置构造源临时对象。

[image](https://www.google.com/s2/favicons?domain=https://timsong-cpp.github.io\&sz=32)

timsong-cpp.github.io



所以，A 到 B 这一步：

- 不消除：从 A 移动或拷贝构造 B。
- 实施 RVO：A 直接在 B 的位置构造，两者视为同一个对象。

**但 C++14 不保证这一步一定省略。**

# **三、B 又是如何变成 obj 的？**

函数执行完毕，控制权回到调用者：

```
T obj = f();
```

这次我们关注的是 B。

C++14 `[class.temporary]` /2 有一个非常值得看的标准示例，和我们的问题几乎完全相同：

```
class X {
public:
    X(int);
    X(const X&);
    X& operator=(const X&);
    ~X();
};

X f(X);

void h()
{
    X a(1);
    X b = f(X(2));
}
```

标准原文对 `X b = f(X(2))` 的解释是：

> Also, a temporary might be used to hold the result of f(X(2)) before copying it to b using X's copy constructor; alternatively, f()'s result might be constructed in b.

翻译：

可以先用一个临时对象保存 `f(X(2))` 的返回结果，再通过拷贝构造函数初始化 `b`；也可以直接在 `b` 的位置构造函数返回结果。

[image](https://www.google.com/s2/favicons?domain=https://timsong-cpp.github.io\&sz=32)

timsong-cpp.github.io



这句话非常重要，因为它直接回答了：

**在 C++14 中，函数调用的返回结果可以先由一个独立临时对象 B 承载，再用于初始化目标对象 obj。**

所以我们的例子：

```
T obj = f();
```

在不执行拷贝消除的情况下：

1. `f()` 的结果由临时对象 B 承载。
2. 使用 B 初始化 `obj`。
3. 通常调用移动构造函数或拷贝构造函数。

得到：

## **调用者：B → obj**

**临时对象 B**

f() 的返回结果

移动 / 拷贝构造

函数返回值 → obj

**obj**

调用者最终要的对象

这一步也有拷贝消除的机会。

根据同一条 `[class.copy]` /31.3：

B 没有绑定引用，类型为 `T`，目标 `obj` 也是 `T`，所以允许直接在 `obj` 的位置构造 B。

这是第二次可选的拷贝消除。

## **四、现在把整个 C++14 过程连起来**

我们假设：

```
struct T
{
    T() {}
    T(const T&) {}
    T(T&&) {}
    ~T() {}
};

T f()
{
    return T{};
}

int main()
{
    T obj = f();
}
```

不执行任何拷贝消除时，整个过程是：

## **C++14 完整对象模型**

**第一阶段：进入函数 f()**

`T{}`：prvalue 表达式

**A：临时对象**

调用默认构造函数

**第二阶段：执行 return**

移动构造

**B：函数返回值临时对象**

由 A 移动构造

return 完整表达式结束，A 析构。

**第三阶段：回到调用者**

移动构造

**obj：最终目标对象**

由 B 移动构造

调用者完整表达式结束，B 析构。

**第四阶段：离开 main**

`obj` 析构。

因此，不进行拷贝消除时：

| 对象    | 来源           | 用途                | 生命周期           |
| ----- | ------------ | ----------------- | -------------- |
| A     | `T{}`        | return 操作数对应的临时对象 | return 完整表达式结束 |
| B     | 函数返回 prvalue | 承载 `f()` 的返回结果    | 调用者完整表达式结束     |
| `obj` | 调用者定义的变量     | 最终目标对象            | 离开所在作用域        |

如果移动构造函数可用，构造过程通常是：

```
1. 构造 A
2. A 移动构造 B
3. A 析构
4. B 移动构造 obj
5. B 析构
6. 离开 main，obj 析构
```

这样就能明确区分：

- `T{}`：第一个 prvalue 表达式。
- `f()`：第二个 prvalue 表达式。
- A：第一个表达式对应的临时对象。
- B：函数返回值对应的临时对象。
- `obj`：最终目标对象。

注意：我们这里说的是**不进行拷贝消除时的语言语义模型**，不是说 C++14 每次执行都真的创建 A、B，再移动两次。

# **五、为什么 C++14 可以有这些临时对象，而 C++17 不再需要？**

现在回到你最后一个问题。

> 为什么不会像 C++17 以后一样，不建立这些对象？

因为 **C++14 和 C++17 对 prvalue 的定义，以及临时对象的创建规则，本身就不一样。**

不是 C++14 编译器没有能力把它们直接构造到 `obj`，而是旧标准的语言语义原本就采用了临时对象模型。

我们并排看一下标准规定。

| 语义问题          | C++11/14（N4140）                          | C++17（N4659）                                 |
| ------------- | ---------------------------------------- | -------------------------------------------- |
| `T{}`         | `[expr.type.conv]/3`：创建临时对象，表达式的值是这个对象   | `[expr.type.conv]/2`：prvalue 的结果对象由初始化器直接初始化 |
| 返回 prvalue    | `[class.temporary]/1`：返回 prvalue 时创建临时对象 | 不再以返回 prvalue 作为一般的临时对象创建场合                  |
| 函数调用 prvalue  | `[expr.call]/11`：通常引入临时对象                | 不再有这条一般的临时对象引入规则                             |
| prvalue 初始化目标 | 可以通过临时对象和拷贝消除实现                          | 同类型类 prvalue 直接初始化目标对象                       |
| 拷贝消除          | 允许，但不是强制                                 | 同类型 prvalue 直接初始化不再依赖拷贝消除                    |

[image](https://www.google.com/s2/favicons?domain=https://timsong-cpp.github.io\&sz=32)

timsong-cpp.github.io+5

C++17 还通过 `[basic.lval]` 引入了 result object 的定义，并通过 `[stmt.return]` 明确规定 return 初始化函数调用的 prvalue 结果对象。

[image](https://www.google.com/s2/favicons?domain=https://www.open-std.org\&sz=32)

open-std.org+1



所以，两代标准的差异不是：

```
C++14：有两个临时对象
C++17：编译器把两个临时对象优化掉
```

而是：

```
C++14：
语言语义规定了临时对象的创建，
标准允许拷贝消除。

C++17：
语言语义改变了，
不再需要这些中间临时对象。
```

这就是为什么 C++17 不需要 RVO 来保证这两步直接初始化。

# **六、最后用一个不可移动类型验证**

这也是最直观的区别。

```
struct T
{
    T() = default;
    T(const T&) = delete;
    T(T&&) = delete;
};

T f()
{
    return T{};
}

int main()
{
    T obj = f();
}
```

**C++14：不合法。**

为什么？

按照旧模型：

- `T{}` 创建临时对象 A。
- 返回 prvalue 时需要函数返回临时对象 B。
- `obj` 还需要由函数调用的返回临时对象初始化。

标准允许消除这些拷贝或移动，但 `[class.temporary]/1` 明确规定，即使临时对象的创建被省略，也必须满足仿佛临时对象已创建、随后销毁时的语义限制，包括构造函数是否可访问、是否被删除。

因此，不能依靠可选的 RVO 绕过被删除的构造函数。

[image](https://www.google.com/s2/favicons?domain=https://timsong-cpp.github.io\&sz=32)

timsong-cpp.github.io+1



**C++17：合法。**

因为：

- `T{}` 直接初始化 `f()` 的结果对象。
- `f()` 的结果对象就是 `obj`。
- 不需要从 A 移动到 B，也不需要从 B 移动到 `obj`。

根本不存在这两次拷贝或移动操作。

# **七、我建议你把 C++14 的这段语义这样记下来**

**C++11/14：按值返回同类型临时对象**

以：

```
T f()
{
    return T{};
}

T obj = f();
```

为例：

1. `T{}` 是 prvalue 表达式，根据 `[expr.type.conv]/3` 创建临时对象 A。
2. 函数返回 prvalue，根据 `[class.temporary]/1`，返回结果对应临时对象 B。`return` 可能涉及从 A 到 B 的拷贝或移动构造。
3. `f()` 是 prvalue 函数调用表达式，其返回结果由 B 承载。
4. 调用者使用 B 初始化 `obj`，可能发生从 B 到 `obj` 的拷贝或移动构造。
5. `[class.copy]/31.3` 允许省略 A 到 B、B 到 `obj` 的两次拷贝或移动，这两个消除机会可以组合。

**最重要的理解：**

C++14 的旧模型中，`T{}` 和 `f()` 虽然都是 prvalue，但它们分别对应不同的临时对象。表达式和对象不是一回事，而临时对象的创建是旧标准明确规定的。

C++17 则重新定义了 prvalue 的语义，允许这些 prvalue 沿着初始化链直接初始化最终目标对象，不再需要先创建 A、B，再通过可选拷贝消除把它们合并。

你现在可以把这段知识浓缩成一个非常清晰的对照：

## **C++14 vs C++17：核心差异**

**C++14：对象先产生，再允许消除拷贝**

`T{}` → 临时对象 A

`f()` → 返回临时对象 B

`obj` → 最终对象

两次拷贝消除都允许，但不强制。

**C++17：prvalue 直接初始化最终目标**

`T{}` → prvalue

`f()` → prvalue

**obj**

两个 prvalue 的结果对象都是 obj

没有独立的中间返回临时对象，不依赖 RVO。

**我认为这次最重要的收获是：你终于知道 C++14 的两个临时对象分别从哪里来，而不是只知道它们可以被优化掉。** 这样再看 C++17 的 result object，就能真正理解标准为什么要重新定义 prvalue，而不是把它简单理解成一次更强的编译器优化。
````
