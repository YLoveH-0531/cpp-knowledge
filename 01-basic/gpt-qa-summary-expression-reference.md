# 表达式、值类别与引用：GPT 问答的整理

## 一、先分清：名字、实体、表达式、声明

这几个词常被混着用，先分开，后面的问题大多就清楚了。它们不是上下级关系：声明引入名字，并给变量、函数指定类型；名字出现在表达式的位置，才构成有类型、有值类别的表达式；表达式又能出现在声明里（比如初始化器）。

| 概念 | 例子 | 有类型吗 | 有值类别吗 |
|---|---|---|---|
| 名字（name） | `i`、`r`、`A`（类名）、`N`（命名空间名） | 没有（见下） | 没有 |
| 实体（entity） | 对象 `i`、引用 `r`、函数、类型、命名空间 | 对象、引用、函数等有（声明类型） | 没有 |
| 表达式（expression） | `r`、`&r`、`r + 1`、`42` | 有（表达式的类型） | 有 |
| 声明、语句 | `int i = 10;`、`i = 10;` | 整条没有 | 整条没有，但里面含有表达式 |

- 实体的清单在 [basic]/3：value、object、reference、function、enumerator、type、class member、template、namespace 等。名字是标识符、运算符函数名、转换函数名、模板标识（template-id）等的一次使用，它指代某个实体或标签（[basic]/4）。表达式是“指定一次计算的运算符和操作数的序列”（[expr]/1 的 Note）。
- 名字本身不等于表达式，要看它出现在哪、指代什么。变量名、函数名、枚举项名出现在表达式的位置，标准叫 id-expression，这时才有类型和值类别：变量、函数、数据成员的名字得 lvalue，枚举项得 prvalue（[expr.prim.general]/8）；指代函数模板特化的 template-id（如 `f<int>`）也能构成表达式。类名 `A`、命名空间名 `N` 在通常的类型和命名空间语境里不是表达式。
- 标准里说的 “the type of the identifier”，指的是名字所指代的实体的类型（[dcl.ref]/1、[expr.prim.general]/8）。
- 表达式不一定是一个名字：`42` 里没有名字；`i + 1`、`&i` 里有名字 `i`，但它只是子表达式，整个表达式的类型和值类别要按运算符的规则另算。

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
| `(e)` | 和 `e` 相同 | [expr.prim.general]/6 |
| `(a, b)` | 和 `b` 相同 | [expr.comma]/1 |
| `a + b`（内置） | prvalue，条文没有单独写，由定义推出 | [basic.lval]/1 |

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
- 类别来自上一节的规则，不是“因为它指代一个已经存在的对象”：`static_cast<int&&>(i)` 也指代已存在的对象，却是 xvalue。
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
  - 内置 `&` 要求操作数是 lvalue：`&r` 合法，`&static_cast<int&&>(i)` 非法。`&r` 整个表达式是 `int*` 的 prvalue，lvalue 的是它的操作数 `r`。位域的 lvalue 是例外，不能取地址（[class.bit]/3）。
  - xvalue 和 prvalue 可以绑定到 `T&&`（第六节）。
  - 重载决议要看实参的类别：同类型时，lvalue 实参绑不了 `T&&`，rvalue 实参在其他条件相当时优先选 `T&&`（第七节）。
  - `std::move(x)` 只是把表达式转成 xvalue，它的 Returns 是 `static_cast<typename remove_reference<T>::type&&>(t)`（[forward]）。xvalue 不等于已经移动，真正的移动发生在随后调用移动构造函数或移动赋值运算符的时候；lvalue 也能被移动，写成 `std::move(s)` 就行。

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

[dcl.init.ref]/5 的判断顺序，只列常用的几条路径（GPT 引成 “/5.2.1”“/5.2.2”，那是网页的编号）：

1. 引用是 lvalue 引用，初始化器是 lvalue，类型兼容（reference-compatible）：**直接绑定**到这个对象。例：`a`。
2. 否则，引用必须是指向非 volatile 的 const 类型的 lvalue 引用（`const T&`），或者是 rvalue 引用（`T&&`），不然非法。例：`b` 在这里被拒。
3. 初始化器是 xvalue、class prvalue、array prvalue 或 function lvalue，且类型兼容：**直接绑定**到它指代的对象（或它的结果）。例：`f`。
4. 否则，创建一个临时对象，用初始化器按非引用的拷贝初始化来初始化它，引用绑定到临时对象。例：`c`、`d`。例外：引用是 `T&&`，而初始化器是相关类型（reference-related）的 lvalue，非法。例：`e` 在这里被拒。

“直接绑定”（bind directly）是标准术语，意思是引用绑到初始化器本身（第 1、3 条）。第 4 条创建临时对象，不算直接绑定：`d` 绑的是新建的临时对象，不是 `20`。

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

标准只规定绑定条件，没有给理由。Stroustrup 的说明和 `show`、`incr` 的例子在 [pointer-reference-const.md](pointer-reference-const.md) 的 How ii.1，这里不重复。三种引用各表达什么意图，可以这样记（GPT 的概括；cppreference 的 Reference declaration 页有相同的用法说明，但两者都不是标准原文）。下表只讲同类型的普通对象，类型不同、类类型的转换函数、函数类型等情况按 [dcl.init.ref]/5 的完整规则（见上面的判断顺序）：

| 引用类型 | 能绑定 | 通常能否通过它修改 | 要表达的意图 |
|---|---|---|---|
| `T&` | lvalue | 能 | 要改调用者提供的对象 |
| `const T&` | lvalue 和 rvalue（含临时对象） | 不能 | 只读，不拷贝，左值右值都收 |
| `T&&` | rvalue（xvalue、prvalue） | 能 | 收下右值，可以改它、搬走它的资源 |

- 例：`int i; double&& r = i;` 合法。`int` 和 `double` 不是 reference-related，`i` 被转成一个 `double` 临时对象，`r` 绑到这个临时对象；`const double&` 同理，`double&` 不行。
- `T&` 不绑临时对象，是因为通过它改，改到的是马上消失的临时对象，调用者看不到。`T&&` 同样能改临时对象，并不矛盾：它的用途本来就是收下右值、改它、搬走它的资源，支撑移动构造和移动赋值，而且类型上明说了这一点。
- 右值引用不保证绑的是临时对象，也不保证别处不再访问这个对象。`std::move(n)` 是 xvalue，`int&&` 可以直接绑到 `n`（上面的 `f`），通过它修改，改到的就是 `n`。右值引用只是调用者和函数之间的约定：“这个对象你可以按右值处理”，不是编译器保证的独占访问。
- `const T&` 只保证不能通过这个引用改对象的非 `mutable` 部分（[basic.lval]/8），不保证对象不会被别的途径改。它收的是类型兼容的实参；需要类型转换时（比如第七节的 `show("hello")`），绑的是转换出来的临时对象，不是原来的实参。

## 七、`const T&` 和 `T&&` 都能绑右值时，重载决议选谁

第三节的 `take(int&)`、`take(int&&)` 只用到了“lvalue 只能选 `int&`”。这里补上 `const T&` 也在场的情形。

重载决议分两步（[over.match.viable]、[over.match.best]）：先筛出可行函数（实参能初始化形参），再比较各可行函数的隐式转换序列，选最好的。能绑定，不等于会被选中。有多个形参时，要求每个实参的转换序列都不比对方差，并且至少一个更好（[over.match.best]/1）；下面的例子都只有一个形参，所以只比这一个。

用到的两条排名规则，都在 [over.ics.rank]/3 “标准转换序列 S1 比 S2 好”那一组里：

- 两个都是引用绑定，S1 把 rvalue 绑到 rvalue 引用，S2 把 rvalue 绑到 lvalue 引用：S1 更好（N3337 网页上的编号是 3.1.4）。这条排在“一个是另一个的子序列”“转换等级更好”等几条之后（原文逐条用 “or, if not that” 往下接），前面已经分出高下，就轮不到它。例：`f(const int&)` 和 `f(long&&)`，实参 `5`，`const int&` 是恒等转换，`long&&` 要先把 `int` 转成 `long`，前者等级更好，所以选 `const int&`。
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

## 九、引用初始化的完整判断阶梯：[dcl.init.ref]/5 逐条读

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

通俗地说是四道关：①能不能直接绑 lvalue；②不能的话，这种引用有没有资格去接“不是现成 lvalue 的东西”（`const T&` 和 `T&&` 有，`T&` 没有）；③能不能直接绑右值一侧；④都不行才造临时对象，造的时候对 `T&&` 另有一道限制。cppreference 的 Reference initialization 页开头也是这个次序：“Direct binding is considered first, followed by indirect binding, if neither binding is available, the program is ill-formed.” GPT 说的“间接绑定”就是这页的 Indirect binding；[dcl.init.ref] 里没有这个词，只有 bind directly。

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

1. 它查的是**引用的种类**，不看初始化器，也不是一种绑定方式。通过只表示可以接着看 5.2.1、5.2.2，后面仍可能失败（`int&& r = n;`）。GPT 回答 1 的流程图把它画成独立的“第二步”，回答 2 自己改了口，说它是“前置资格条件”，以后者为准。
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

- **C++11/14 的这一条不含非类 prvalue**：`const int& r = 10;`、`int&& r = 10;` 不在这里，走 5.2.2；C++17 起才改成 “an rvalue”，并进来（9.10）。GPT 把这一条说成“右值一侧的直接绑定”（回答 1 的流程图、回答 4），在 C++11/14 里不能理解成“所有 rvalue”。
- function lvalue 能绑 `T&&` 是这一条的特例，标准只在列表里写了它，没写理由。GPT 的解释是“因为函数不是对象，不存在普通对象意义上的移动、临时对象创建等问题”，这是它的推断，不要当结论记。它举的 array prvalue 例子 `int arr[3]; int (&r)[3] = arr;` 其实是 array lvalue，走 5.1，上面的 `Arr{1, 2, 3}` 才是 array prvalue。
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
- 编号随版本变：N3337 的 5.2.2 不分小条；N4140、N4659 拆成 5.2.2.1 到 5.2.2.4（两个版本的差别见 9.10 的表）。以 N4140 为例：5.2.2.1（T1 是类类型：用户定义转换）和 5.2.2.2（T1 不是类类型：造临时对象）是两种做法，其后 “If T1 is reference-related to T2:” 引出 5.2.2.3（cv1 不少于 cv2）和 5.2.2.4（`T&&` 不能配 lvalue）。后两条管整个 5.2.2，不只属于 5.2.2.2，两种做法都要过这一关：T1 是类类型时也一样，上面基类那条的 `B b; A&& r = b;` 就被拒。GPT 引的 “5.2.2.2”“5.2.2.4” 是 N4140 的编号。
- 末句是对程序的静态要求（shall）：`double&& r = d2;` 整句非法，不是造出临时对象之后才发现错。标准对 `rrd2` 的说明只有注释里的 “copying lvalue of related type”，没有再写理由；GPT 回答 6 说它是“为了防止在间接绑定过程中，通过创建临时对象，绕过原本的引用绑定限制”，这是设计意图，没有出处，不要当结论记。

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

## 十、prvalue 标准变迁和在 return 语义上下文的解释

### 10.1 prvalue 的语义模型：C++11/14 的临时对象，C++17 的 result object

因果链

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

#### 10.1.1 几个词

| 词 | 是什么 | 例 |
|---|---|---|
| 表达式 | 运算符和操作数的序列，指定一次计算；会被求值，不是对象，没有寿命 | `f()` |
| 值类别 | 表达式的属性（第三节） | `f()` 是 prvalue |
| result object | 角色：被某个 prvalue 初始化的那个对象，由使用场合决定 | `T t = f();` 里是 `t` |
| 临时对象 | 一种具体的对象：prvalue 实质化时新造的对象（它同时是那个 prvalue 的 result object）；标准还列了为寄存器传递而造的中转对象和抛出异常时造的异常对象（下面的 [class.temporary]/1） | `const T& r = f();` 里新造的那个 |

#### 10.1.2 旧模型：N3337 的条文

值类别是表达式的分类，所以 prvalue 本该是表达式，不是对象；N3337 的措辞却把 rvalue 说成“临时对象”，表达式和对象混在了一起（见上面的因果链）。

**原文**（N3337 [basic.lval]/1，节选）：

> An rvalue (so called, historically, because rvalues could appear on the right-hand side of an assignment expression) is an xvalue, a temporary object or subobject thereof, or a value that is not associated with an object.
>
> A prvalue (“pure” rvalue) is an rvalue that is not an xvalue.

**译**：rvalue（历史上这样叫，因为 rvalue 可以出现在赋值表达式的右边）是 xvalue、临时对象或其子对象，或者不与对象关联的值。prvalue（“pure” rvalue）是不属于 xvalue 的 rvalue。

**原文**（N3337 [class.temporary]/1，第一句）：

> Temporaries of class type are created in various contexts: binding a reference to a prvalue, returning a prvalue, a conversion that creates a prvalue, throwing an exception, entering a handler, and in some initializations.

**译**：类类型的临时对象在多种场合创建：把引用绑到 prvalue、返回 prvalue、产生 prvalue 的转换、抛出异常、进入处理程序，以及某些初始化。

#### 10.1.3 新模型：N4659 的条文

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

对照 N3337 的那一句，“returning a prvalue”“a conversion that creates a prvalue”“in some initializations” 不在了，“binding a reference to a prvalue” 换成了更一般的 “a prvalue is materialized”：返回 prvalue 本身不再创建临时对象，这就是 C++17 的改变在条文里的样子。第二条是为寄存器传递留的口子（10.4）。

#### 10.1.4 result object

C++17 新增的是 result object：

**原文**（N4659 [basic.lval]/2）：

> The result object of a prvalue is the object initialized by the prvalue; a prvalue that is used to compute the value of an operand of an operator or that has type cv void has no result object. [Note: Except when the prvalue is the operand of a decltype-specifier, a prvalue of class or array type always has a result object. For a discarded prvalue, a temporary object is materialized; see Clause [expr]. — end note]

**译**：prvalue 的 result object 是被这个 prvalue 初始化的对象；用来算运算符操作数的值的 prvalue、以及 cv void 的 prvalue，没有 result object。Note：除了 decltype 的操作数，类类型或数组类型的 prvalue 恒有 result object；被丢弃的 prvalue 会实质化出一个临时对象。

N4861 把前半句改成 “a non-discarded prvalue that is used to compute the value of an operand of a built-in operator …”（[basic.lval]/5），Note 里写成 “For a discarded prvalue that has type other than cv void, a temporary object is materialized”。

类类型和数组类型恒有，其他类型要看场合：`int` 的 prvalue 做运算符的操作数（`(a + 1) * 3` 里的 `a + 1`）没有 result object，只是个值；`int x = a + 1;` 里 `a + 1` 的 result object 才是 `x`。

result object 不等于临时对象。result object 说的是角色：被这个 prvalue 初始化的那个对象，可以是任何对象；临时对象说的是对象的一种。两者在实质化时重合：`const T& r = f();` 里 `f()` 的 result object 就是新造的临时对象。更常见的情形不重合：`T t = f();` 里 result object 是 `t`，没有临时对象；`return f();` 里是外层那次调用的 result object（10.2）。

#### 10.1.5 临时量实质化

**原文**（N4659 [conv.rval]/1，小节标题 Temporary materialization conversion）：

> A prvalue of type T can be converted to an xvalue of type T. This conversion initializes a temporary object of type T from the prvalue by evaluating the prvalue with the temporary object as its result object, and produces an xvalue denoting the temporary object. T shall be a complete type.

**译**：T 类型的 prvalue 可以转换成 T 类型的 xvalue。这个转换从该 prvalue 初始化一个 T 类型的临时对象（求值该 prvalue，以这个临时对象作为它的 result object），并产出指代该临时对象的 xvalue。T 必须是完整类型。

**原文**（N4659 [conv.rval]/1 的 Note）：

> If T is a class type (or array thereof), it must have an accessible and non-deleted destructor; see [class.dtor].

**译**：T 是类类型（或其数组）时，必须有可访问、未 delete 的析构函数；见 [class.dtor]。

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

同一段的 Note 列了发生实质化的场合：绑定引用、类 prvalue 的成员访问、数组 prvalue 的数组转指针或下标、用 braced-init-list 初始化 `std::initializer_list`、某些不求值的操作数（`typeid`、`sizeof`）、弃值表达式。遇到一个 prvalue，先看它所在的上下文：在初始化某个对象，result object 就是那个对象，不新造；上面这些场合才实质化出新的临时对象；只当值用的，没有 result object。

### 10.2 return 语句初始化的是“结果”

return 语句做的事，要用到 10.1.4 的 result object。

**原文**（N4659 [stmt.return]/2）：

> A return statement with any other operand shall be used only in a function whose return type is not cv void; the return statement initializes the glvalue result or prvalue result object of the (explicit or implicit) function call by copy-initialization from the operand. [Note: A return statement can involve an invocation of a constructor to perform a copy or move of the operand if it is not a prvalue or if its type differs from the return type of the function. A copy operation associated with a return statement may be elided or converted to a move operation if an automatic storage duration variable is returned. — end note]

**译**：其他操作数的 return 只能用在返回类型不是 cv void 的函数里；return 语句用操作数**拷贝初始化**这次（显式或隐式）函数调用的 glvalue 结果或 prvalue 的 result object。Note：操作数不是 prvalue、或类型与返回类型不同时，return 可能调用构造函数来拷贝或移动操作数；返回自动存储期变量时，拷贝可以省略，或改成移动。

按返回类型分四种（调用表达式的值类别见 3.3）：

| 返回类型 | return 初始化的是 |
|---|---|
| `T` | 这次调用的 result object |
| `T&` | 返回的引用：绑到操作数指代的对象 |
| `T&&` | 同上 |
| `void` | 没有结果可初始化：cv void 的 prvalue 没有 result object（10.1.4） |

### 10.3 按值返回：RVO、NRVO、“保证拷贝消除”和隐式移动

返回类型是类类型 `T` 时，return 的操作数 E 是什么，决定怎样初始化 result object，也决定哪些拷贝、移动可以省、必须省、不能省。下面是判断表。“允许”是标准允许省略、编译器可以不做；“必须”是标准规定的初始化方式，不是省略（所谓“保证拷贝消除”说的就是这一类）；“不能省”是必须调用构造函数。

| return 的操作数 E | C++11/14 | C++17 起 |
|---|---|---|
| 同类型的 prvalue：`T()`、返回 `T` 的调用、`b ? T() : T()` | 允许省略（[class.copy]/31.3，“RVO”）；省不省，拷贝、移动构造函数都必须可用；默认编译都省了 | 必须：prvalue 直接初始化 result object，没有拷贝、移动，也不要求拷贝、移动构造函数（[dcl.init]/17.6.1；平凡类型有例外，见 10.4）；多层 `return g();` 一路连到最终目标 |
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

### 10.4 ABI：结果走寄存器还是内存

“函数怎么返回一个对象”里有几层，各管各的。调用者和被调用者分开编译，只能靠约定；下表列出各层，其中 C++ ABI 和平台 psABI 两层按返回类类型对象的情形展开：

| 层 | 管什么 | 出处 |
|---|---|---|
| 语言 | 调用表达式的值类别；结果是不是对象、是哪个对象、活多久；哪些拷贝、移动可以或必须不做；“平凡”的类（拷贝、移动构造函数和析构函数都平凡或被 delete，且至少有一个拷贝或移动构造函数未被 delete）：允许实现另造临时对象再平凡拷贝，以便用寄存器返回；C++17 的直接初始化对这类类型有例外 | C++ 标准；“平凡”的类一条见 [class.temporary]/3（N4659），动机见 CWG 1590 |
| C++ ABI | “对调用而言非平凡”的类（拷贝、移动构造函数或析构函数非平凡，或拷贝、移动构造函数全被 delete；是上一行的补集）：调用者传入一个地址，被调用者把返回值构造在这个地址上，析构由调用者负责；其余的类按 psABI 分类 | Itanium C++ ABI §3.1.3.1（g++、clang 在 Linux 上用）；Windows 上的 MSVC 另有一套约定 |
| 平台 psABI：x86-64 System V | 按大小和成员分类：整数类走 rax、rdx，浮点类走 xmm0、xmm1；大于 16 字节的（向量类型除外）和对调用而言非平凡的类走内存：隐藏指针放 rdi，其余参数顺延，返回时 rax 带回这个地址 | x86-64 System V psABI §3.2.3 |
| 平台 psABI：AArch64 | 按参数传递的规则：不大于 16 字节的复合类型走 x0、x1，浮点或向量的同质聚合（至多 4 个成员）走 v0–v3；其余走内存：地址放 x8，不占参数寄存器，被调用者不必保留它 | AAPCS64（Result return） |
| 平台 psABI：Windows x64 | 标量不大于 64 位走 rax，浮点、向量走 xmm0；用户定义的类型只有长度 1、2、4、8 字节且属于 C++03 POD 一类（无用户定义的构造、析构、拷贝赋值，无基类和虚函数，无私有、保护或引用类型的非静态数据成员）才走 rax；其余走内存：隐藏指针是第一个参数，放 rcx，返回时 rax 带回这个地址 | Microsoft x64 调用约定（Return values） |
| 编译器 | 把哪个对象的地址交给隐藏指针：`T t = f();` 传 `&t`，`return f();` 把收到的地址原样传下去；`return x;` 能否让 `x` 直接就在那个地址上（NRVO，可选）；栈槽怎么复用；内联后没有调用，约定不再约束 | 实现自由，受 as-if 规则约束；拷贝省略是标准明文允许的例外 |

## 十二、引用初始化 [dcl.init.ref]：C++14 与 C++17 逐条对照

本节回答三件事：C++14 的引用初始化规则每一条是什么、有什么典型例子和边角；C++17 同样；最后 C++17 相对 C++14 变了什么。规则全部用原文，配中文翻译。

结论先放在前面，细节在后面：**C++17 对引用初始化的改动，文字上很多，行为上几乎没有。** 本节有 14 个例子在两个版本里走的条款不同，按条文字面，其中只有一个的结果变了：`const int& r3 = a`（N4140 字面合法，N4659 病态），而它的来源是 C++14 之后追溯适用的 CWG 1571，不是 C++17。真正变的是：谁来造临时对象（从引用规则里挪到通用的“临时量实质化”），以及标量 prvalue 从“间接绑定”改成“直接绑定”。

### 12.1 先读这里

**版本和来源：**

- **C++14 = N4140，C++17 = N4659**，都取自 `cplusplus/draft` 仓库同名标签，再用 timsong-cpp 网页核对小条号。
- **N4140 之后追溯适用的缺陷报告（DR）**：N4140 是 2014-10 的稿，CWG 1571（2014-11 成为 DR）没有进去；CWG 2352（2019-02 成为 DR）更晚。编译器按 DR 追溯处理，所以 `-std=c++14` 编出来的行为是“含 DR”的，和 N4140 字面不同的地方单列在 12.2.8。
- **不在本节范围**：用花括号初始化引用（[dcl.init.list]）、绑定到引用的临时对象的生存期（[class.temporary]）、重载决议里给引用绑定评级（[over.ics.ref]）。[dcl.init.ref]/6 自己也只是一条指向 [class.temporary] 的 Note。

**引文、译文、术语：**

- 引文用块引用，**逐字取自两个版本的网页**：只合并了换行、去掉了引号内多余的空格；交叉引用 `[xxx]` 保留，脚注号写成 `[107]`，脚注文字单列；标准自带的例子不放在引文里，单独列成“标准原例”，原样。
- 译文是我译的。术语：reference-related（引用相关）、reference-compatible（引用兼容）、bind directly（直接绑定）、converted initializer（转换后的初始化器）、temporary materialization conversion（临时量实质化转换）。lvalue、xvalue、prvalue、glvalue 不译。
- 条号用网页编号：5.1、5.1.1、5.2.2.4 等。

**例子怎么读：**

- 标准自己的例子标“标准原例”，原样贴。我补的例子编号 E01 起，每个边角一个，一条语句，需要的声明写在块开头。
- 注释格式 `// E05 5.1.1（直接）说明`。**条款号是我按条文推的**，编译器看不出一个例子走了哪条；凡是能用“是不是别名”“拷贝了几次”观察到的地方，另做了实验（12.2.7 末尾）。`error:` 开头的行表示病态。
- “直接”“间接”按 [dcl.init.ref]/5 末句：**5.1.1、5.1.2、5.2.1.1、5.2.1.2 是直接绑定，5.2.2 整条（5.2.2.1 和 5.2.2.2）是间接绑定**。末句说“除最后一种外”，这个“最后一种”是 /5 里 If/Otherwise 链的最后一条，即 5.2.2；依据见 12.2.7。另外要分清两个词：5.2.2.1 里的 direct-initialize the reference（直接初始化）是初始化的形式，/5 末句的 bind directly（直接绑定）是绑定的分类，两回事。
- **编号不连续**：标准原例已经覆盖的位置（比如 5.2 的 `rd2`、`rd3`）不再另给编号，所以 E 编号中间有空缺。
- **编译核对**：g++ 11.4 和 clang 14 各跑 `-std=c++11/14/17/20`，共 8 种组合，`-fsyntax-only`（只做语义检查，不链接）。每个代码块先把 `error` 行全部注释掉，必须 8 种组合全过；再把每条 `error` 行单独打开，必须 8 种组合全失败。带输出的程序真运行，输出贴在后面。
- **8 种组合的结果完全一致**：因为编译器按 DR 追溯处理，切换 `-std` 并不改变这些例子的接受或拒绝。唯一的例外是 12.4.4 里的 noexcept 反向绑定。

### 12.2 C++14（N4140）

#### 12.2.1 /1–/3：声明形式、不能重新绑定、哪里可以不写初始化器

**原文**（N4140 [dcl.init.ref]/1）：

> A variable declared to be a T& or T&&, that is, “reference to type T” ([dcl.ref]), shall be initialized by an object, or function, of type T or by an object that can be converted into a T.

**译**：声明为 `T&` 或 `T&&`（即“T 的引用”）的变量，必须用 T 类型的对象或函数来初始化，或者用一个能转换成 T 的对象来初始化。

标准原例（N4140 /1，原样）：

```cpp
int g(int);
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

**原文**（/2）：

> A reference cannot be changed to refer to another object after initialization. Note that initialization of a reference is treated very differently from assignment to it. Argument passing ([expr.call]) and function value return ([stmt.return]) are initializations.

**译**：引用初始化之后，不能再改成指向别的对象。注意，引用的初始化和对引用赋值是两回事，处理方式完全不同。传参（[expr.call]）和函数返回值（[stmt.return]）都是初始化。

**原文**（/3）：

> The initializer can be omitted for a reference only in a parameter declaration ([dcl.fct]), in the declaration of a function return type, in the declaration of a class member within its class definition ([class.mem]), and where the extern specifier is explicitly used.

**译**：引用只有这几处可以省略初始化器：形参声明（[dcl.fct]）、函数返回类型的声明、类定义里的成员声明（[class.mem]），以及显式用了 `extern` 说明符的地方。

标准原例（N4140 /3，原样）：

```cpp
int& r1;                        // error: initializer missing
extern int& r2;                 // OK
```

把四处都写出来（我补的）：

```cpp
void f(int& p);          // 形参
int& g();                // 函数返回类型
struct S { int& m; };    // 类内成员（要在构造函数里初始化）
extern int& r2;          // extern
int& r1;                 // error: 其余地方必须有初始化器
```

#### 12.2.2 /4：reference-related 与 reference-compatible

**原文**（N4140 [dcl.init.ref]/4）：

> Given types “cv1 T1” and “cv2 T2,” “cv1 T1” is reference-related to “cv2 T2” if T1 is the same type as T2, or T1 is a base class of T2. “cv1 T1” is reference-compatible with “cv2 T2” if T1 is reference-related to T2 and cv1 is the same cv-qualification as, or greater cv-qualification than, cv2. In all cases where the reference-related or reference-compatible relationship of two types is used to establish the validity of a reference binding, and T1 is a base class of T2, a program that necessitates such a binding is ill-formed if T1 is an inaccessible (Clause [class.access]) or ambiguous ([class.member.lookup]) base class of T2.

**译**：给定类型“cv1 T1”和“cv2 T2”：如果 T1 与 T2 是同一类型，或 T1 是 T2 的基类，则“cv1 T1”与“cv2 T2” reference-related（引用相关）。如果 T1 与 T2 reference-related，并且 cv1 与 cv2 的 cv 限定相同或更多，则“cv1 T1”与“cv2 T2” reference-compatible（引用兼容）。凡是用 reference-related 或 reference-compatible 关系来判定一个引用绑定是否合法、并且 T1 是 T2 的基类时，如果 T1 是 T2 的不可访问（[class.access]）或有歧义（[class.member.lookup]）的基类，则需要这种绑定的程序是病态的。

几种典型关系各一个例子：

| cv1 T1 | cv2 T2 | reference-related | reference-compatible |
|---|---|---|---|
| `int` | `int` | 是 | 是 |
| `const int` | `int` | 是 | 是（cv1 更多） |
| `int` | `const int` | 是 | 否（cv1 更少） |
| `A` | `B`（B 派生自 A） | 是 | 是 |
| `B` | `A` | 否 | 否 |
| `double` | `int` | 否 | 否 |
| `const int* const` | `int*` | 否（CWG 2352 之后：是） | 否（CWG 2352 之后：是） |

基类不可访问或有歧义的两个例子：

```cpp
struct A { };
struct P { };
struct Q : private P { };
Q q;
struct R1 : A { };
struct R2 : A { };
struct T : R1, R2 { };
T t;

P& r03 = q;                              // error: E03 P 是 Q 的不可访问基类，病态（5.1.1 + /4 末句）
A& r04 = t;                              // error: E04 A 是 T 的有歧义基类，病态（5.1.1 + /4 末句）
```

#### 12.2.3 /5 的判断顺序

/5 是核心，先看总体，再逐条。

**原文**（N4140 [dcl.init.ref]/5，引言）：

> A reference to type “cv1 T1” is initialized by an expression of type “cv2 T2” as follows:

**译**：用类型为“cv2 T2”的表达式初始化类型为“cv1 T1”的引用，按如下方式进行：

判断顺序（我画的图，不是原文；括号里是“直接绑定？”）：

```text
引用 cv1 T1 ← 初始化表达式（cv2 T2）
│
├─ 5.1  引用是 lvalue 引用？
│    ├─ 5.1.1 表达式是 lvalue（非位域），且 reference-compatible ………… 绑到该 lvalue（直接）
│    └─ 5.1.2 T2 是类，经转换函数得到 reference-compatible 的 lvalue …… 绑到转换结果（直接）
│
├─ 5.2  否则：只有“非 volatile 的 const lvalue 引用”或“rvalue 引用”才能往下，其余病态
│    ├─ 5.2.1.1 xvalue（非位域）/ 类 prvalue / 数组 prvalue / 函数 lvalue，且 reference-compatible …… 绑到它（直接）
│    ├─ 5.2.1.2 T2 是类，转换函数给出 xvalue / 类 prvalue / 函数 lvalue，且 reference-compatible …… 绑到转换结果（直接）
│    └─ 5.2.2 否则
│         ├─ 5.2.2.1 T1 是类：按拷贝初始化的用户定义转换规则，结果直接初始化引用 ………… 间接
│         ├─ 5.2.2.2 T1 非类：造 cv1 T1 的临时对象，拷贝初始化，引用绑到临时对象 …… 间接
│         └─ 若 T1 与 T2 reference-related：还要满足 5.2.2.3（cv1 不少于 cv2）和 5.2.2.4（rvalue 引用不能绑 lvalue）
```

#### 12.2.4 5.1：lvalue 引用绑 lvalue

**原文**（N4140 [dcl.init.ref]/5.1）：

> (5.1) If the reference is an lvalue reference and the initializer expression
>
> - (5.1.1) is an lvalue (but is not a bit-field), and “cv1 T1” is reference-compatible with “cv2 T2,” or
> - (5.1.2) has a class type (i.e., T2 is a class type), where T1 is not reference-related to T2, and can be converted to an lvalue of type “cv3 T3,” where “cv1 T1” is reference-compatible with “cv3 T3”[107] (this conversion is selected by enumerating the applicable conversion functions ([over.match.ref]) and choosing the best one through overload resolution ([over.match])),
>
> then the reference is bound to the initializer expression lvalue in the first case and to the lvalue result of the conversion in the second case (or, in either case, to the appropriate base class subobject of the object). [ Note: The usual lvalue-to-rvalue ([conv.lval]), array-to-pointer ([conv.array]), and function-to-pointer ([conv.func]) standard conversions are not needed, and therefore are suppressed, when such direct bindings to lvalues are done. — end note ]

脚注 107：

> This requires a conversion function ([class.conv.fct]) returning a reference type.

**译**：(5.1) 引用是 lvalue 引用，并且初始化表达式：(5.1.1) 是 lvalue（但不是位域），且“cv1 T1”与“cv2 T2” reference-compatible；或者 (5.1.2) 是类类型（即 T2 是类类型），T1 与 T2 不 reference-related，并且能被转换成类型为“cv3 T3”的 lvalue，其中“cv1 T1”与“cv3 T3” reference-compatible[107]（这个转换通过枚举适用的转换函数、再经重载决议选出最佳者得到）；那么，第一种情况下引用绑定到初始化表达式这个 lvalue，第二种情况下绑定到转换结果这个 lvalue（两种情况下都可能绑到该对象的相应基类子对象）。[注：这样直接绑定 lvalue 时，通常的左值到右值、数组到指针、函数到指针这几种标准转换用不着，因此被抑制。]

脚注 107 译：这要求有一个返回引用类型的转换函数。

标准原例（N4140 5.1，原样）：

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

**5.1.1 的边角**（我补的，每个一个）：

```cpp
struct A { };
struct B : A { };
struct F { int b : 3; };
void fn();
void fnx() noexcept;
int i = 0;
A a;
B b;
const int ci = 1;
double d = 2.0;
F f{};
int* p = nullptr;

int& r05 = i;                            // E05 5.1.1（直接）非类 lvalue
A& r06 = a;                              // E06 5.1.1（直接）类 lvalue
A& r07 = b;                              // E07 5.1.1（直接）派生类 lvalue 绑基类引用：绑到 b 的 A 子对象
const double& r08 = d;                   // E08 5.1.1（直接）加 const（cv1 比 cv2 多）仍 reference-compatible
int& r09 = ci;                           // error: E09 cv1 比 cv2 少，5.1.1 不满足；落到 5.2：非 const 的 lvalue 引用，病态（5.1.1 不满足 → 5.2）
void (&r10)() = fn;                      // E10 5.1.1（直接）函数是 lvalue
const char (&r11)[6] = "hello";          // E11 5.1.1（直接）字符串字面量是数组 lvalue，直接绑到字面量本身
int& r12a = f.b;                         // error: E12a 位域 lvalue 被 5.1.1 排除；落到 5.2：非 const 引用，病态（5.1.1 不满足 → 5.2）
const int*& r13a = p;                    // error: E13a const int* 与 int* 不是同一类型，不 reference-related；落到 5.2，病态（5.1.1 不满足 → 5.2）
void (&r50)() = fnx;                     // E50 5.1.1（直接）noexcept 不是类型的一部分，两边类型相同
```

**5.1.2 的边角**（我补的；`int& ir = B();` 已在标准原例里）：

```cpp
struct A { };
struct B : A { };
struct S2 { operator B&(); };
S2 s2;
struct E1 { explicit operator int&(); };
E1 e1;

A& r15 = s2;                             // E15 5.1.2（直接）转换函数返回 lvalue B，绑到它的 A 子对象
int& r16a = e1;                          // error: E16a explicit 转换函数不参与拷贝初始化；落到 5.2，病态（5.1.2 不满足 → 5.2）
int& r16b(e1);                           // E16b 5.1.2（直接）直接初始化时 explicit 转换函数也是候选（[over.match.ref]/1）
```

#### 12.2.5 5.2：只有 const 引用和 rvalue 引用才能往下

**原文**（N4140 [dcl.init.ref]/5.2，只取它自己的这一句，5.2.1 和 5.2.2 在后面两节）：

> (5.2) Otherwise, the reference shall be an lvalue reference to a non-volatile const type (i.e., cv1 shall be const), or the reference shall be an rvalue reference.

**译**：(5.2) 否则，引用必须是“指向非 volatile 的 const 类型的 lvalue 引用”（即 cv1 必须是 const），或者必须是 rvalue 引用。

标准原例（N4140 5.2，原样）：

```cpp
double& rd2 = 2.0;              // error: not an lvalue and reference not const
int  i = 2;
double& rd3 = i;                // error: type mismatch and reference not const
```

我补的：

```cpp
const volatile int& r18 = 42;            // error: E18 cv1 是 const volatile，不是“非 volatile 的 const”（5.2）
```

#### 12.2.6 5.2.1：初始化表达式已经是（或经转换函数得到）rvalue 一侧的东西

**原文**（N4140 [dcl.init.ref]/5.2.1）：

> (5.2.1) If the initializer expression
>
> - (5.2.1.1) is an xvalue (but not a bit-field), class prvalue, array prvalue or function lvalue and “cv1 T1” is reference-compatible with “cv2 T2”, or
> - (5.2.1.2) has a class type (i.e., T2 is a class type), where T1 is not reference-related to T2, and can be converted to an xvalue, class prvalue, or function lvalue of type “cv3 T3”, where “cv1 T1” is reference-compatible with “cv3 T3” (see [over.match.ref]),
>
> then the reference is bound to the value of the initializer expression in the first case and to the result of the conversion in the second case (or, in either case, to an appropriate base class subobject). In the second case, if the reference is an rvalue reference and the second standard conversion sequence of the user-defined conversion sequence includes an lvalue-to-rvalue conversion, the program is ill-formed.

**译**：(5.2.1) 如果初始化表达式：(5.2.1.1) 是 xvalue（但不是位域）、类 prvalue、数组 prvalue 或函数 lvalue，并且“cv1 T1”与“cv2 T2” reference-compatible；或者 (5.2.1.2) 是类类型（T2 是类类型），T1 与 T2 不 reference-related，并且能被转换成类型为“cv3 T3”的 xvalue、类 prvalue 或函数 lvalue，其中“cv1 T1”与“cv3 T3” reference-compatible（见 [over.match.ref]）；那么，第一种情况下引用绑定到初始化表达式的值，第二种情况下绑定到转换结果（两种情况下都可能绑到相应的基类子对象）。在第二种情况下，如果引用是 rvalue 引用，并且用户定义转换序列的第二个标准转换序列包含左值到右值转换，则程序病态。

标准原例（N4140 5.2.1，原样）：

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
int&& rri2 = X();                   // error: lvalue-to-rvalue conversion applied to the
                                    // result of operator int&
```

**5.2.1.1 的边角**（我补的）：

```cpp
#include <utility>
struct A { };
A fa();
void fn();
A a;
using A3 = int[3];
struct N { N() { } N(const N&) = delete; N(N&&) = delete; };

A&& r20 = std::move(a);                  // E20 5.2.1.1（直接）类 xvalue
A&& r21a = A{};                          // E21a 5.2.1.1（直接）类 prvalue（C++17：实质化后绑定）
const A& r21b = fa();                    // E21b 5.2.1.1（直接）const lvalue 引用绑类 prvalue，同样 5.2.1.1
A3&& r23 = A3{1, 2, 3};                  // E23 5.2.1.1（直接）数组 prvalue
void (&&r24)() = fn;                     // E24 5.2.1.1（直接）rvalue 引用绑函数 lvalue：5.2.1.1 的 function lvalue
const N& r27 = N();                      // E27 5.2.1.1（直接）直接绑定，不需要拷贝/移动构造函数
```

**5.2.1.2 的边角**（我补的；`const A& r = x`、`B&& rrb = x`、`int&& rri2 = X()` 已在标准原例里）：

```cpp
struct A { };
struct XV { operator A&&() const; };
XV xv;
using FT = void();
struct FL { operator FT&() const; };
FL fl;

A&& r31 = xv;                            // E31 5.2.1.2（直接）转换函数返回 xvalue
void (&&r32)() = fl;                     // E32 5.2.1.2（直接）转换函数返回函数 lvalue
```

#### 12.2.7 5.2.2：否则造临时对象

**原文**（N4140 [dcl.init.ref]/5.2.2）：

> (5.2.2) Otherwise:
>
> - (5.2.2.1) If T1 is a class type, user-defined conversions are considered using the rules for copy-initialization of an object of type “cv1 T1” by user-defined conversion ([dcl.init], [over.match.copy]); the program is ill-formed if the corresponding non-reference copy-initialization would be ill-formed. The result of the call to the conversion function, as described for the non-reference copy-initialization, is then used to direct-initialize the reference. The program is ill-formed if the direct-initialization does not result in a direct binding or if it involves a user-defined conversion.
> - (5.2.2.2) If T1 is a non-class type, a temporary of type “cv1 T1” is created and copy-initialized ([dcl.init]) from the initializer expression. The reference is then bound to the temporary.
>
> If T1 is reference-related to T2:
>
> - (5.2.2.3) cv1 shall be the same cv-qualification as, or greater cv-qualification than, cv2; and
> - (5.2.2.4) if the reference is an rvalue reference, the initializer expression shall not be an lvalue.

**译**：(5.2.2) 否则：(5.2.2.1) 如果 T1 是类类型，则按“用用户定义转换拷贝初始化一个 cv1 T1 类型的对象”的规则（[dcl.init]、[over.match.copy]）考虑用户定义转换；如果对应的非引用拷贝初始化是病态的，则程序病态。对转换函数的调用结果（如同非引用拷贝初始化里描述的那样）随后被用来直接初始化（direct-initialize）这个引用。如果这次直接初始化没有产生直接绑定，或者涉及用户定义转换，则程序病态。(5.2.2.2) 如果 T1 是非类类型，则创建一个“cv1 T1”类型的临时对象，并用初始化表达式拷贝初始化（[dcl.init]）它，引用随后绑定到这个临时对象。如果 T1 与 T2 reference-related：(5.2.2.3) cv1 必须与 cv2 的 cv 限定相同或更多；并且 (5.2.2.4) 如果引用是 rvalue 引用，初始化表达式不能是 lvalue。

**原文**（N4140 [dcl.init.ref]/5 末句）：

> In all cases except the last (i.e., creating and initializing a temporary from the initializer expression), the reference is said to bind directly to the initializer expression.

**译**：除最后一种情况（即从初始化表达式创建并初始化一个临时对象）以外，其余情况都称引用“直接绑定”（bind directly）到初始化表达式。

**“最后一种”指哪一条**：指 /5 里 If/Otherwise 链的最后一条，也就是 5.2.2 整条，5.2.2.1 和 5.2.2.2 都在里面。所以直接绑定只有 5.1.1、5.1.2、5.2.1.1、5.2.1.2 四条，5.2.2.1 和 5.2.2.2 都是间接绑定。三条依据：

1. N3337 和 N4140 的末句逐字相同；CWG 1604 把原来不分条的最后一条拆成 5.2.2.1 和 5.2.2.2 时（草案提交 `5e4389db4`），没有改末句，所以两个子条款都还在“最后一条”里。
2. [over.match.copy]/1 有一条 Note，把类类型的这条路径（5.2.2.1）叫 indirect binding：

   > **原文**（N4140 [over.match.copy]/1 的 Note；N4659 相同）：The conversion performed for indirect binding to a reference to a possibly cv-qualified class type is determined in terms of a corresponding non-reference copy-initialization.

   **译**：为绑定到（可能带 cv 的）类类型引用而进行的间接绑定，所做的转换按对应的非引用拷贝初始化来确定。

3. [over.ics.ref] 把直接绑定和间接绑定的隐式转换序列分开规定：

   > **原文**（N4659 [over.ics.ref]/1，第一句）：When a parameter of reference type binds directly ([dcl.init.ref]) to an argument expression, the implicit conversion sequence is the identity conversion, unless the argument expression has a type that is a derived class of the parameter type, in which case the implicit conversion sequence is a derived-to-base Conversion ([over.best.ics]).
   >
   > **原文**（N4659 [over.ics.ref]/2，前两句）：When a parameter of reference type is not bound directly to an argument expression, the conversion sequence is the one required to convert the argument expression to the referenced type according to [over.best.ics]. Conceptually, this conversion sequence corresponds to copy-initializing a temporary of the referenced type with the argument expression.

   **译**：（/1）参数是引用类型并且直接绑定到实参表达式时，隐式转换序列是恒等转换；如果实参的类型是形参类型的派生类，则是派生到基类的转换。（/2）参数是引用类型但没有直接绑定到实参表达式时，转换序列就是按 [over.best.ics] 把实参表达式转换成被引用类型所需要的那个序列；概念上，这个序列相当于用实参表达式拷贝初始化一个被引用类型的临时对象。

这三条之外，5.2.2.1 末句的 “The program is ill-formed if the direct-initialization does not result in a direct binding” 说的是**第二步**：转换结果去初始化引用，这一步落到 5.2.1.1，直接绑到那个类 prvalue；它不是整条路径的归类。

第 3 条可以用重载决议验证：如果 `const X&` 经转换构造函数绑 `0` 算直接绑定，[over.ics.ref]/1 会给它恒等转换，它就会比 `int→long` 的转换更好；实际选的是 `f(long)`，说明它的隐式转换序列是用户定义转换序列，走的是 /2。

```cpp
#include <cstdio>
struct X { X(int) {} };
void f(const X&) { std::puts("f(const X&)"); }
void f(long)     { std::puts("f(long)"); }
int main() { f(0); }
```

```text
f(long)
```

标准原例（N4140 5.2.2，原样）：

```cpp
struct Banana { };
struct Enigma { operator const Banana(); };
void enigmatic() {
  typedef const Banana ConstBanana;
  Banana &&banana1 = ConstBanana(); // ill-formed
  Banana &&banana2 = Enigma();      // ill-formed
}

const double& rcd2 = 2;         // rcd2 refers to temporary with value 2.0
double&& rrd = 2;               // rrd refers to temporary with value 2.0
const volatile int cvi = 1;
const int& r2 = cvi;            // error: type qualifiers dropped
double d2 = 1.0;
double&& rrd2 = d2;             // error: copying lvalue of related type
int i3 = 2;
double&& rrd3 = i3;             // rrd3 refers to temporary with value 2.0
```

**5.2.2.1 的边角**（我补的）：

```cpp
struct C1 { C1(int); };
struct X3 { };
struct C2 { C2(const X3&); };
X3 x3;
struct C3 { explicit C3(int); };
struct S1 { operator int() const; };
S1 s1;
struct C4 { C4(int); C4(const C4&) = delete; C4(C4&&) = delete; };

const C1& r33a = 42;                     // E33a 5.2.2.1（间接）T1 是类：转换构造函数造出 C1，结果直接初始化引用
C1&& r33b = 42;                          // E33b 5.2.2.1（间接）rvalue 引用同理
const C2& r34 = x3;                      // E34 5.2.2.1（间接）类到类：C2 的转换构造函数
const C3& r35 = 42;                      // error: E35 对应的拷贝初始化 C3 c = 42 病态（explicit），所以引用初始化也病态（5.2.2.1）
const C1& r36 = s1;                      // error: E36 S1→int→C1 要两次用户定义转换（5.2.2.1）
const C4& r37 = 42;                      // E37 5.2.2.1（间接）拷贝/移动都被删也行：转换结果直接初始化引用，没有第二个临时对象（CWG 1604，N4140 已含）
```

**5.2.2.2 的边角**（我补的；`rcd2`、`rrd`、`rrd3` 已在标准原例里）：

```cpp
#include <utility>
struct F { int b : 3; };
int fi();
const int fci();
F f{};
int* p = nullptr;
struct Y { operator int() const; };
Y y;

int&& r30 = y;                           // E30 5.2.2.2（间接）转换函数给出的是标量 prvalue(int)，不在 5.2.1.2 的清单里；T1 非类 → 5.2.2.2 造临时 int
double&& r38 = y;                        // E38 5.2.2.2（间接）T1 非类 → 5.2.2.2：造 double 临时对象，用 y 拷贝初始化（operator int，再 int→double）
const int& r12b = f.b;                   // E12b 5.2.2.2（间接）位域 lvalue 排除在 5.1.1 外：造临时 int，r12b 是副本
int&& r25 = std::move(f).b;              // E25 5.2.2.2（间接）位域 xvalue 被 5.2.1.1 排除：造临时 int
const int* const& r13b = p;              // E13b 5.2.2.2（间接）原文：const int* 与 int* 不 reference-related，造临时指针（但 CWG 2352 之后直接绑定 p，见 12.2.8）
const int& r41a = 42;                    // E41a 5.2.2.2（间接）标量 prvalue 不在 5.2.1.1 清单里：造临时 int 并拷贝初始化
int&& r41b = fi();                       // E41b 5.2.2.2（间接）同上
int&& r26b = fci();                      // E26b 5.2.2.2（间接）非类 prvalue 的 cv 被丢掉（[expr]/6），按 int prvalue 处理；与 E26a 对照
```

**5.2.2.3 的边角**（我补的；`cvi` 和 Banana 几个已在标准原例里）：

```cpp
struct A { };
const A fca();

A&& r26a = fca();                        // error: E26a const 类 prvalue：cv1 比 cv2 少，最后被 5.2.2.3 拦下（5.2.1.1 不满足 → 5.2.2.1 + 5.2.2.3）
```

**5.2.2.4 的边角**（我补的；`rrd2` 已在标准原例里）：

```cpp
struct A { };
struct B : A { };
A a;
B b;

A&& r47 = a;                             // error: E47 lvalue 不能绑 rvalue 引用（T1 与 T2 同类型，reference-related）（5.2.2.1 + 5.2.2.4）
A&& r48 = b;                             // error: E48 派生类 lvalue 也不行（A 是 B 的基类，reference-related）（5.2.2.1 + 5.2.2.4）
```

**“直接”和“间接”能观察到的差别**：只在初始化表达式有身份（lvalue、xvalue）时看得见——直接绑定是原对象的别名，间接绑定是副本。下面四个引用把别名和副本摆在一起：

```cpp
#include <cstdio>
#include <utility>
struct F { int b : 3; };
int main() {
    short s = 1;
    int   i = 1;
    F     f{}; f.b = 1;
    const short& a = s;                       // 5.1.1：直接绑定，a 就是 s
    const int&   b = s;                       // 5.2.2.2：造临时 int，b 是副本
    int&&        c = static_cast<int&&>(i);   // 5.2.1.1：xvalue，直接绑定，c 就是 i
    int&&        d = std::move(f).b;          // 位域 xvalue 不能直接绑：造临时 int
    s = 2; i = 2; f.b = 2;
    std::printf("a=%d b=%d c=%d d=%d\n", a, b, c, d);
}
```

```text
a=2 b=1 c=2 d=1
```

#### 12.2.8 N4140 之后追溯适用的 DR：字面和编译器行为不一样的两处

**CWG 1571**（2014-11 成为 DR，状态 CD4）。N4140 字面上，转换函数返回 `volatile int&` 时，`const int&` 能经 5.2.2.2 造临时 int 绑上去；CWG 1571 页面对这个例子的原话是 “allowed!”，工作组认为应当是错误。改后（N4659 的标准例子）它是病态的，原因是 5.2.2.1 把转换结果拿回去重新走一遍 /5，撞上 5.2.2.3。g++ 11.4 和 clang 14 在 `-std=c++11` 起就拒绝它，说明编译器按 DR 追溯处理：

```cpp
struct V { operator volatile int&(); } v;
const int& r44 = v;     // error: N4140 字面合法；CWG 1571 之后病态（cv-qualifier dropped）
```

**CWG 2352**（2019-02 成为 DR，状态 CD5；N4140 和 N4659 都没有）。它把 reference-related 从“同一类型或基类”改成“similar 类型或基类”，使 `const int* const&` 能直接绑到 `int*` 的 lvalue：

**原文**（N4861 [dcl.init.ref]/4，CWG 2352 之后）：

> Given types “cv1 T1” and “cv2 T2”, “cv1 T1” is reference-related to “cv2 T2” if T1 is similar ([conv.qual]) to T2, or T1 is a base class of T2. “cv1 T1” is reference-compatible with “cv2 T2” if a prvalue of type “pointer to cv2 T2” can be converted to the type “pointer to cv1 T1” via a standard conversion sequence ([conv]). In all cases where the reference-compatible relationship of two types is used to establish the validity of a reference binding and the standard conversion sequence would be ill-formed, a program that necessitates such a binding is ill-formed.

**译**：给定类型“cv1 T1”和“cv2 T2”：如果 T1 与 T2 similar（[conv.qual]），或 T1 是 T2 的基类，则“cv1 T1”与“cv2 T2” reference-related。如果类型为“指向 cv2 T2 的指针”的 prvalue 能经标准转换序列转换成“指向 cv1 T1 的指针”，则“cv1 T1”与“cv2 T2” reference-compatible。凡是用 reference-compatible 关系来判定引用绑定是否合法、并且标准转换序列会是病态的，则需要这种绑定的程序病态。

按 N4140 和 N4659 的字面，E13b 的 `const int* const& r13b = p;` 会造一个临时指针（5.2.2.2）；按 CWG 2352，它直接绑定到 `p`。g++ 11.4 和 clang 14 在 `c++11` 到 `c++20` 八种组合下都是后者：

```cpp
#include <cstdio>
int main() {
    int i = 0;
    int* p = &i;
    const int* const& e = p;     // 原文：造临时指针；CWG 2352 之后：直接绑定到 p
    p = nullptr;
    std::printf("e_is_null=%d\n", e == nullptr);
}
```

```text
e_is_null=1
```

输出 1，说明 `e` 是 `p` 的别名。如果按 N4140 或 N4659 的字面，它会是 0。

### 12.3 C++17（N4659）

结构和 12.2 一一对应。每条规则里和 C++14 不同的地方，在译文里用 ★ 标出。例子是同一批：同一个例子换了条款号的，注释里写 ★，对照见 12.4。

#### 12.3.1 /1–/3

**原文**（N4659 [dcl.init.ref]/1）：

> A variable whose declared type is “reference to type T” shall be initialized.

**译**：★ 声明类型为“T 的引用”的变量必须被初始化。（C++14 是“用 T 类型的对象或函数，或能转换成 T 的对象来初始化”，P0012R1 把它简化了。）

标准原例（N4659 /1，原样；和 C++14 的唯一区别是 `g` 多了 `noexcept`）：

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

**原文**（/2）：

> A reference cannot be changed to refer to another object after initialization. [ Note: Assignment to a reference assigns to the object referred to by the reference ([expr.ass]). — end note ] Argument passing and function value return are initializations.

**译**：引用初始化之后，不能再改成指向别的对象。★ [注：对引用赋值，是给引用所指的对象赋值（[expr.ass]）。] 传参和函数返回值都是初始化。（C++14 里“引用的初始化和赋值处理方式完全不同”是正文，这里改成了真正的 Note，意思没变。）

**原文**（/3）：

> The initializer can be omitted for a reference only in a parameter declaration ([dcl.fct]), in the declaration of a function return type, in the declaration of a class member within its class definition ([class.mem]), and where the extern specifier is explicitly used.

**译**：引用只有这几处可以省略初始化器：形参声明（[dcl.fct]）、函数返回类型的声明、类定义里的成员声明（[class.mem]），以及显式用了 `extern` 说明符的地方。（与 C++14 逐字相同。）

标准原例和我补的四处写法，与 12.2.1 相同，不再重复。

#### 12.3.2 /4：reference-related 与 reference-compatible

**原文**（N4659 [dcl.init.ref]/4）：

> Given types “cv1 T1” and “cv2 T2”, “cv1 T1” is reference-related to “cv2 T2” if T1 is the same type as T2, or T1 is a base class of T2. “cv1 T1” is reference-compatible with “cv2 T2” if
>
> - (4.1) T1 is reference-related to T2, or
> - (4.2) T2 is “noexcept function” and T1 is “function”, where the function types are otherwise the same,
>
> and cv1 is the same cv-qualification as, or greater cv-qualification than, cv2. In all cases where the reference-related or reference-compatible relationship of two types is used to establish the validity of a reference binding, and T1 is a base class of T2, a program that necessitates such a binding is ill-formed if T1 is an inaccessible or ambiguous ([class.member.lookup]) base class of T2.

**译**：给定类型“cv1 T1”和“cv2 T2”：如果 T1 与 T2 是同一类型，或 T1 是 T2 的基类，则“cv1 T1”与“cv2 T2” reference-related（引用相关）。如果 (4.1) T1 与 T2 reference-related，或者 ★(4.2) T2 是“noexcept 函数”而 T1 是“函数”、二者的函数类型在其他方面相同，并且 cv1 与 cv2 的 cv 限定相同或更多，则“cv1 T1”与“cv2 T2” reference-compatible（引用兼容）。凡是用 reference-related 或 reference-compatible 关系来判定一个引用绑定是否合法、并且 T1 是 T2 的基类时，如果 T1 是 T2 的不可访问或有歧义（[class.member.lookup]）的基类，则需要这种绑定的程序是病态的。

和 C++14 比，实质区别只有 ★(4.2)：noexcept 在 C++17 成了类型的一部分，所以要专门写一条，让 `void (&)()` 还能绑到 `noexcept` 函数上。

| cv1 T1 | cv2 T2 | reference-related | reference-compatible |
|---|---|---|---|
| `int` | `int` | 是 | 是 |
| `const int` | `int` | 是 | 是（cv1 更多） |
| `int` | `const int` | 是 | 否（cv1 更少） |
| `A` | `B`（B 派生自 A） | 是 | 是 |
| `B` | `A` | 否 | 否 |
| `double` | `int` | 否 | 否 |
| `void()` | `void() noexcept` | 否 | ★ 是（4.2） |
| `void() noexcept` | `void()` | 否 | 否 |

基类不可访问或有歧义的两个例子（与 C++14 相同）：

```cpp
struct A { };
struct P { };
struct Q : private P { };
Q q;
struct R1 : A { };
struct R2 : A { };
struct T : R1, R2 { };
T t;

P& r03 = q;                              // error: E03 P 是 Q 的不可访问基类，病态（5.1.1 + /4 末句）
A& r04 = t;                              // error: E04 A 是 T 的有歧义基类，病态（5.1.1 + /4 末句）
```

#### 12.3.3 /5 的判断顺序

**原文**（N4659 [dcl.init.ref]/5，引言）：

> A reference to type “cv1 T1” is initialized by an expression of type “cv2 T2” as follows:

**译**：用类型为“cv2 T2”的表达式初始化类型为“cv1 T1”的引用，按如下方式进行：

判断顺序（我画的图，不是原文；★ 是和 C++14 不同的地方）：

```text
引用 cv1 T1 ← 初始化表达式（cv2 T2）
│
├─ 5.1  引用是 lvalue 引用？（与 C++14 同，只是 reference-compatible 多了 noexcept 函数一种）
│    ├─ 5.1.1 表达式是 lvalue（非位域），且 reference-compatible ………… 绑到该 lvalue（直接）
│    └─ 5.1.2 T2 是类，经转换函数得到 reference-compatible 的 lvalue …… 绑到转换结果（直接）
│
├─ 5.2  否则：只有“非 volatile 的 const lvalue 引用”或“rvalue 引用”才能往下，其余病态（与 C++14 同）
│    ├─ 5.2.1.1 ★ rvalue（非位域）/ 函数 lvalue，且 reference-compatible
│    ├─ 5.2.1.2 ★ T2 是类，转换函数给出 rvalue / 函数 lvalue，且 reference-compatible
│    │      → ★ 以上两条得到“转换后的初始化器”；若是 prvalue：类型调整为 cv1 T4，再施行临时量实质化；绑到得到的 glvalue（直接）
│    └─ 5.2.2 否则
│         ├─ 5.2.2.1 ★ T1 或 T2 是类，且二者不 reference-related：用户定义转换，结果直接初始化引用，这次不再考虑用户定义转换 …… 间接
│         ├─ 5.2.2.2 ★ 否则：把初始化表达式隐式转换成 cv1 T1 的 prvalue，施行临时量实质化，引用绑到结果 …… 间接
│         └─ 若 T1 与 T2 reference-related：还要满足 5.2.2.3 和 5.2.2.4（与 C++14 同）
```

#### 12.3.4 5.1：lvalue 引用绑 lvalue

**原文**（N4659 [dcl.init.ref]/5.1）：

> (5.1) If the reference is an lvalue reference and the initializer expression
>
> - (5.1.1) is an lvalue (but is not a bit-field), and “cv1 T1” is reference-compatible with “cv2 T2”, or
> - (5.1.2) has a class type (i.e., T2 is a class type), where T1 is not reference-related to T2, and can be converted to an lvalue of type “cv3 T3”, where “cv1 T1” is reference-compatible with “cv3 T3”[106] (this conversion is selected by enumerating the applicable conversion functions ([over.match.ref]) and choosing the best one through overload resolution),
>
> then the reference is bound to the initializer expression lvalue in the first case and to the lvalue result of the conversion in the second case (or, in either case, to the appropriate base class subobject of the object). [ Note: The usual lvalue-to-rvalue, array-to-pointer, and function-to-pointer standard conversions are not needed, and therefore are suppressed, when such direct bindings to lvalues are done. — end note ]

脚注 106：

> This requires a conversion function returning a reference type.

**译**：(5.1) 引用是 lvalue 引用，并且初始化表达式：(5.1.1) 是 lvalue（但不是位域），且“cv1 T1”与“cv2 T2” reference-compatible；或者 (5.1.2) 是类类型（即 T2 是类类型），T1 与 T2 不 reference-related，并且能被转换成类型为“cv3 T3”的 lvalue，其中“cv1 T1”与“cv3 T3” reference-compatible[106]（这个转换通过枚举适用的转换函数、再经重载决议选出最佳者得到）；那么，第一种情况下引用绑定到初始化表达式这个 lvalue，第二种情况下绑定到转换结果这个 lvalue（两种情况下都可能绑到该对象的相应基类子对象）。[注：这样直接绑定 lvalue 时，通常的左值到右值、数组到指针、函数到指针这几种标准转换用不着，因此被抑制。]

脚注 106 译：这要求有一个返回引用类型的转换函数。

和 C++14 比，这一条只是去掉了几处交叉引用，意思没变；reference-compatible 的定义在 /4 里多了 noexcept 那一种。

标准原例（N4659 5.1，原样；与 C++14 逐字相同）：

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

**5.1.1 的边角**（同一批例子；E50 是 C++17 这条独有的变化）：

```cpp
struct A { };
struct B : A { };
struct F { int b : 3; };
void fn();
void fnx() noexcept;
int i = 0;
A a;
B b;
const int ci = 1;
double d = 2.0;
F f{};
int* p = nullptr;

int& r05 = i;                            // E05 5.1.1（直接）非类 lvalue
A& r06 = a;                              // E06 5.1.1（直接）类 lvalue
A& r07 = b;                              // E07 5.1.1（直接）派生类 lvalue 绑基类引用：绑到 b 的 A 子对象
const double& r08 = d;                   // E08 5.1.1（直接）加 const（cv1 比 cv2 多）仍 reference-compatible
int& r09 = ci;                           // error: E09 cv1 比 cv2 少，5.1.1 不满足；落到 5.2：非 const 的 lvalue 引用，病态（5.1.1 不满足 → 5.2）
void (&r10)() = fn;                      // E10 5.1.1（直接）函数是 lvalue
const char (&r11)[6] = "hello";          // E11 5.1.1（直接）字符串字面量是数组 lvalue，直接绑到字面量本身
int& r12a = f.b;                         // error: E12a 位域 lvalue 被 5.1.1 排除；落到 5.2：非 const 引用，病态（5.1.1 不满足 → 5.2）
const int*& r13a = p;                    // error: E13a const int* 与 int* 不是同一类型，不 reference-related；落到 5.2，病态（5.1.1 不满足 → 5.2）
void (&r50)() = fnx;                     // E50 5.1.1 经 /4.2（直接）★ noexcept 是类型的一部分：靠 /4.2 的 reference-compatible 才合法
```

**5.1.2 的边角**：

```cpp
struct A { };
struct B : A { };
struct S2 { operator B&(); };
S2 s2;
struct E1 { explicit operator int&(); };
E1 e1;

A& r15 = s2;                             // E15 5.1.2（直接）转换函数返回 lvalue B，绑到它的 A 子对象
int& r16a = e1;                          // error: E16a explicit 转换函数不参与拷贝初始化；落到 5.2，病态（5.1.2 不满足 → 5.2）
int& r16b(e1);                           // E16b 5.1.2（直接）直接初始化时 explicit 转换函数也是候选（[over.match.ref]/1）
```

#### 12.3.5 5.2：只有 const 引用和 rvalue 引用才能往下

**原文**（N4659 [dcl.init.ref]/5.2，只取它自己的这一句）：

> (5.2) Otherwise, the reference shall be an lvalue reference to a non-volatile const type (i.e., cv1 shall be const), or the reference shall be an rvalue reference.

**译**：(5.2) 否则，引用必须是“指向非 volatile 的 const 类型的 lvalue 引用”（即 cv1 必须是 const），或者必须是 rvalue 引用。（与 C++14 逐字相同。）

标准原例（N4659 5.2，原样；与 C++14 相同）：

```cpp
double& rd2 = 2.0;              // error: not an lvalue and reference not const
int  i = 2;
double& rd3 = i;                // error: type mismatch and reference not const
```

```cpp
const volatile int& r18 = 42;            // error: E18 cv1 是 const volatile，不是“非 volatile 的 const”（5.2）
```

#### 12.3.6 5.2.1：初始化表达式是 rvalue（或经转换函数得到 rvalue）

**原文**（N4659 [dcl.init.ref]/5.2.1）：

> (5.2.1) If the initializer expression
>
> - (5.2.1.1) is an rvalue (but not a bit-field) or function lvalue and “cv1 T1” is reference-compatible with “cv2 T2”, or
> - (5.2.1.2) has a class type (i.e., T2 is a class type), where T1 is not reference-related to T2, and can be converted to an rvalue or function lvalue of type “cv3 T3”, where “cv1 T1” is reference-compatible with “cv3 T3” (see [over.match.ref]),
>
> then the value of the initializer expression in the first case and the result of the conversion in the second case is called the converted initializer. If the converted initializer is a prvalue, its type T4 is adjusted to type “cv1 T4” ([conv.qual]) and the temporary materialization conversion is applied. In any case, the reference is bound to the resulting glvalue (or to an appropriate base class subobject).

**译**：(5.2.1) 如果初始化表达式：(5.2.1.1) ★ 是 rvalue（但不是位域）或函数 lvalue，并且“cv1 T1”与“cv2 T2” reference-compatible；或者 (5.2.1.2) 是类类型（T2 是类类型），T1 与 T2 不 reference-related，并且能被转换成类型为“cv3 T3”的 ★ rvalue 或函数 lvalue，其中“cv1 T1”与“cv3 T3” reference-compatible（见 [over.match.ref]）；那么 ★ 第一种情况下初始化表达式的值、第二种情况下转换的结果，称为 converted initializer（转换后的初始化器）。如果转换后的初始化器是 prvalue，则把它的类型 T4 调整为“cv1 T4”（[conv.qual]），并施行临时量实质化转换。无论哪种情况，引用都绑定到得到的 glvalue（或相应的基类子对象）。

★ 与 C++14 比，这一条有三处变化：清单从“xvalue、类 prvalue、数组 prvalue”改成“rvalue”（净增的是标量 prvalue）；C++14 末尾那句“rvalue 引用且第二个标准转换序列含左值到右值转换则病态”删掉了；新增“转换后的初始化器”和“prvalue 先调整 cv、再实质化”。

标准原例（N4659 5.2.1，原样；C++14 的这个例子末尾有 `int&& rri2 = X();`，N4659 把它挪到了 5.2.2 的例子里）：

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

**5.2.1.1 的边角**（同一批例子；带 ★ 的是条款归属从 5.2.2.2 挪过来的）：

```cpp
#include <utility>
struct A { };
A fa();
int fi();
const int fci();
void fn();
A a;
using A3 = int[3];
struct N { N() { } N(const N&) = delete; N(N&&) = delete; };

A&& r20 = std::move(a);                  // E20 5.2.1.1（直接）类 xvalue（rvalue 里含 xvalue）
A&& r21a = A{};                          // E21a 5.2.1.1（直接）类 prvalue：实质化后绑定
const A& r21b = fa();                    // E21b 5.2.1.1（直接）const lvalue 引用绑类 prvalue，同样 5.2.1.1
A3&& r23 = A3{1, 2, 3};                  // E23 5.2.1.1（直接）数组 prvalue
void (&&r24)() = fn;                     // E24 5.2.1.1（直接）rvalue 引用绑函数 lvalue：5.2.1.1 的 function lvalue
const N& r27 = N();                      // E27 5.2.1.1（直接）直接绑定，不需要拷贝/移动构造函数
const int& r41a = 42;                    // E41a 5.2.1.1（直接）★ 5.2.1.1 现在写“rvalue”：直接绑定，实质化（cv1 T4 = const int）
int&& r41b = fi();                       // E41b 5.2.1.1（直接）★ 同上
int&& r26b = fci();                      // E26b 5.2.1.1（直接）★ 非类 prvalue 的 cv 被丢掉（[expr]/6），按 int prvalue：直接绑定；与 E26a 对照
```

**5.2.1.2 的边角**：

```cpp
struct A { };
struct XV { operator A&&() const; };
XV xv;
using FT = void();
struct FL { operator FT&() const; };
FL fl;
struct Y { operator int() const; };
Y y;

A&& r31 = xv;                            // E31 5.2.1.2（直接）转换函数返回 xvalue
void (&&r32)() = fl;                     // E32 5.2.1.2（直接）转换函数返回函数 lvalue
int&& r30 = y;                           // E30 5.2.1.2（直接）★ 5.2.1.2 现在写“rvalue”，int prvalue 也算：直接绑定，实质化
```

#### 12.3.7 5.2.2：否则

**原文**（N4659 [dcl.init.ref]/5.2.2）：

> (5.2.2) Otherwise:
>
> - (5.2.2.1) If T1 or T2 is a class type and T1 is not reference-related to T2, user-defined conversions are considered using the rules for copy-initialization of an object of type “cv1 T1” by user-defined conversion ([dcl.init], [over.match.copy], [over.match.conv]); the program is ill-formed if the corresponding non-reference copy-initialization would be ill-formed. The result of the call to the conversion function, as described for the non-reference copy-initialization, is then used to direct-initialize the reference. For this direct-initialization, user-defined conversions are not considered.
> - (5.2.2.2) Otherwise, the initializer expression is implicitly converted to a prvalue of type “cv1 T1”. The temporary materialization conversion is applied and the reference is bound to the result.
>
> If T1 is reference-related to T2:
>
> - (5.2.2.3) cv1 shall be the same cv-qualification as, or greater cv-qualification than, cv2; and
> - (5.2.2.4) if the reference is an rvalue reference, the initializer expression shall not be an lvalue.

**译**：(5.2.2) 否则：(5.2.2.1) ★ 如果 T1 或 T2 是类类型，且 T1 与 T2 不 reference-related，则按“用用户定义转换拷贝初始化一个 cv1 T1 类型的对象”的规则（[dcl.init]、[over.match.copy]、[over.match.conv]）考虑用户定义转换；如果对应的非引用拷贝初始化是病态的，则程序病态。对转换函数的调用结果（如同非引用拷贝初始化里描述的那样）随后被用来直接初始化这个引用。★ 对这次直接初始化，不再考虑用户定义转换。(5.2.2.2) ★ 否则，把初始化表达式隐式转换成“cv1 T1”类型的 prvalue，施行临时量实质化转换，引用绑定到结果上。如果 T1 与 T2 reference-related：(5.2.2.3) cv1 必须与 cv2 的 cv 限定相同或更多；并且 (5.2.2.4) 如果引用是 rvalue 引用，初始化表达式不能是 lvalue。

**原文**（N4659 [dcl.init.ref]/5 末句）：

> In all cases except the last (i.e., implicitly converting the initializer expression to the underlying type of the reference), the reference is said to bind directly to the initializer expression.

**译**：★ 除最后一种情况（即把初始化表达式隐式转换成引用的 underlying type，也就是被引用的类型）以外，其余情况都称引用“直接绑定”（bind directly）到初始化表达式。

“最后一种”仍指 5.2.2 整条（理由同 12.2.7）：括号里的“隐式转换成被引用的类型”正好概括了 5.2.2.1（用户定义转换）和 5.2.2.2（标准转换）两条，所以两条都是间接绑定。这是我对括号措辞的读法，标准没有另外解释。

标准原例（N4659 5.2.2，原样；比 C++14 多了 `Alaska`、`r3`、`rri2` 三处，`cvi`、`rrd2` 两行的注释措辞也改了）：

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

**5.2.2.1 的边角**（同一批例子；E38 是 C++14 里走 5.2.2.2、C++17 里走 5.2.2.1 的）：

```cpp
struct C1 { C1(int); };
struct X3 { };
struct C2 { C2(const X3&); };
X3 x3;
struct C3 { explicit C3(int); };
struct S1 { operator int() const; };
S1 s1;
struct C4 { C4(int); C4(const C4&) = delete; C4(C4&&) = delete; };
struct Y { operator int() const; };
Y y;

const C1& r33a = 42;                     // E33a 5.2.2.1（间接）T1 是类：转换构造函数造出 C1，结果直接初始化引用
C1&& r33b = 42;                          // E33b 5.2.2.1（间接）rvalue 引用同理
const C2& r34 = x3;                      // E34 5.2.2.1（间接）类到类：C2 的转换构造函数
const C3& r35 = 42;                      // error: E35 对应的拷贝初始化 C3 c = 42 病态（explicit），所以引用初始化也病态（5.2.2.1）
const C1& r36 = s1;                      // error: E36 S1→int→C1 要两次用户定义转换（5.2.2.1）
const C4& r37 = 42;                      // E37 5.2.2.1（间接）拷贝/移动都被删也行：转换结果直接初始化引用，没有第二个临时对象（CWG 1604，N4140 已含）
double&& r38 = y;                        // E38 5.2.2.1（间接）★ T2 是类 → 5.2.2.1（CWG 1571 把“T2 是类”也并进来）；转换结果 int 再走 5.2.2.2
```

**5.2.2.2 的边角**：

```cpp
#include <utility>
struct F { int b : 3; };
F f{};
int* p = nullptr;

const int& r12b = f.b;                   // E12b 5.2.2.2（间接）位域 lvalue 排除在 5.1.1 外：造临时 int，r12b 是副本
int&& r25 = std::move(f).b;              // E25 5.2.2.2（间接）位域 xvalue 被 5.2.1.1 排除：造临时 int
const int* const& r13b = p;              // E13b 5.2.2.2（间接）原文：const int* 与 int* 不 reference-related，造临时指针（但 CWG 2352 之后直接绑定 p，见 12.2.8）
```

**5.2.2.3 的边角**：

```cpp
struct A { };
const A fca();

A&& r26a = fca();                        // error: E26a const 类 prvalue：cv1 比 cv2 少，最后被 5.2.2.3 拦下（经 5.2.2.2）（5.2.1.1 不满足 → 5.2.2.2 + 5.2.2.3）
```

**5.2.2.4 的边角**（E47、E48 在 C++14 里先走 5.2.2.1，C++17 里走 5.2.2.2，都被 5.2.2.4 拦下）：

```cpp
struct A { };
struct B : A { };
A a;
B b;

A&& r47 = a;                             // error: E47 ★ 同样被拦，但经 5.2.2.2（5.2.2.1 要求 T1 与 T2 不 reference-related）（5.2.2.2 + 5.2.2.4）
A&& r48 = b;                             // error: E48 ★ 同 E47：经 5.2.2.2（5.2.2.2 + 5.2.2.4）
```

CWG 1571 和 CWG 2352 的两个字面差别（`const int& r3 = a`、`const int* const& e = p`）见 12.2.8，这里不重复。别名与副本的对照程序在 12.2.7 末尾，输出在 C++17 下不变：`a=2 b=1 c=2 d=1`。

### 12.4 C++17 相对 C++14 的变化

#### 12.4.1 逐例对照：条款归属变了的

下表是 14 个“C++14 和 C++17 走的条款不同”的例子（“标准例”指标准自己的例子）。“结果”一列是**合法还是病态**，也是 g++ 11.4 和 clang 14 在 8 种组合下的统一结果。条款归属是我按条文推的，编译器看不出。

| 编号 | 例子 | C++14 走哪条 | C++17 走哪条 | 直接绑定？（14→17） | 结果 | 说明 |
|---|---|---|---|---|---|---|
| E50 | `void (&r50)() = fnx;` | 5.1.1 | 5.1.1 经 /4.2 | 直接 | 合法 | ★ noexcept 是类型的一部分：靠 /4.2 的 reference-compatible 才合法 |
| E26a | `A&& r26a = fca();` | 5.2.1.1 不满足 → 5.2.2.1 + 5.2.2.3 | 5.2.1.1 不满足 → 5.2.2.2 + 5.2.2.3 | —（病态） | 病态 | const 类 prvalue：cv1 比 cv2 少，最后被 5.2.2.3 拦下 |
| 标准例 | `int&& rri2 = X();  // X::operator int&` | 5.2.1.2 末句（例子注释） | 5.2.2.1 → 5.2.2.4 | —（病态） | 病态 | 标准例；N4140 注释：lvalue-to-rvalue conversion applied to the result of operator int&；N4659 注释：result of conversion function is lvalue of related type |
| 标准例 | `Banana&& banana3 = Alaska();  // operator Banana&()` | 5.2.1.2 末句 | 5.2.2.1 → 5.2.2.4 | —（病态） | 病态 | N4659 新增的标准例（CWG 1571） |
| E47 | `A&& r47 = a;` | 5.2.2.1 + 5.2.2.4 | 5.2.2.2 + 5.2.2.4 | —（病态） | 病态 | ★ 同样被拦，但经 5.2.2.2（5.2.2.1 要求 T1 与 T2 不 reference-related） |
| E48 | `A&& r48 = b;` | 5.2.2.1 + 5.2.2.4 | 5.2.2.2 + 5.2.2.4 | —（病态） | 病态 | ★ 同 E47：经 5.2.2.2 |
| 标准例 | `Banana&& banana1 = ConstBanana();` | 5.2.2.1 + 5.2.2.3 | 5.2.2.2 + 5.2.2.3 | —（病态） | 病态 | 标准 5.2.2 例 |
| 标准例 | `Banana&& banana2 = Enigma();  // operator const Banana()` | 5.2.2.1（直接绑定不成立） | 5.2.2.1 → 5.2.2.3 | —（病态） | 病态 | 标准 5.2.2 例 |
| E26b | `int&& r26b = fci();` | 5.2.2.2 | 5.2.1.1 | 间接 → 直接 | 合法 | ★ 非类 prvalue 的 cv 被丢掉（[expr]/6），按 int prvalue：直接绑定；与 E26a 对照 |
| E30 | `int&& r30 = y;` | 5.2.2.2 | 5.2.1.2 | 间接 → 直接 | 合法 | ★ 5.2.1.2 现在写“rvalue”，int prvalue 也算：直接绑定，实质化 |
| E38 | `double&& r38 = y;` | 5.2.2.2 | 5.2.2.1 | 间接 | 合法 | ★ T2 是类 → 5.2.2.1（CWG 1571 把“T2 是类”也并进来）；转换结果 int 再走 5.2.2.2 |
| E41a | `const int& r41a = 42;` | 5.2.2.2 | 5.2.1.1 | 间接 → 直接 | 合法 | ★ 5.2.1.1 现在写“rvalue”：直接绑定，实质化（cv1 T4 = const int） |
| E41b | `int&& r41b = fi();` | 5.2.2.2 | 5.2.1.1 | 间接 → 直接 | 合法 | ★ 同上 |
| 标准例 | `const int& r3 = a;  // A::operator volatile int&()` | N4140 字面：5.2.2.2，合法；DR 之后：5.2.2.1 → 5.2.2.3，病态 | 5.2.2.1 → 5.2.2.3 | —（病态） | 病态 | CWG 1571（DR，追溯适用） |

读这张表要抓住三点：

1. **标量 prvalue 从间接变直接**（E41a、E41b、E26b、E30）：C++14 的 5.2.1.1 只收“xvalue、类 prvalue、数组 prvalue、函数 lvalue”，标量 prvalue 只好走 5.2.2.2 造临时对象；C++17 的 5.2.1.1 改成“rvalue”，标量 prvalue 也算，于是直接绑定。
2. **5.2.2.1 的范围扩大了**（E38、E47、E48）：C++14 写“T1 是类类型”，C++17 写“T1 或 T2 是类类型，且二者不 reference-related”。T2 是类的非类目标（E38）归进来；T1 与 T2 同类的拷贝（E47、E48）反而出去，改走 5.2.2.2——但都被 5.2.2.4 拦下，结果没变。
3. **转换函数返回 lvalue 的 rvalue 引用绑定**（标准例 `rri2`、`banana3`）：C++14 靠 5.2.1.2 末句拦，C++17 删了这句，改成“转换结果再回到 /5 走一遍”，被 5.2.2.4 拦下；结果仍是病态。

唯一一个**按字面结果变了**的是 `const int& r3 = a`（转换函数返回 `volatile int&`）：N4140 字面合法，N4659 病态。它的来源是 CWG 1571，是 C++14 之后追溯适用的 DR，不是 C++17 的新规则；g++ 和 clang 在 `c++11` 就拒绝，见 12.2.8。

#### 12.4.2 逐例对照：条款归属没变的

共 45 个。这些例子在两个版本里走同一条，只是 C++17 的措辞里多了实质化等步骤（5.2.1.x 的类 prvalue、数组 prvalue 绑定时，C++17 里先实质化再绑定，行为一致）。

| 编号 | 例子 | C++14 走哪条 | C++17 走哪条 | 直接绑定？（14→17） | 结果 | 说明 |
|---|---|---|---|---|---|---|
| E03 | `P& r03 = q;` | 5.1.1 + /4 末句 | 5.1.1 + /4 末句 | —（病态） | 病态 | P 是 Q 的不可访问基类，病态 |
| E04 | `A& r04 = t;` | 5.1.1 + /4 末句 | 5.1.1 + /4 末句 | —（病态） | 病态 | A 是 T 的有歧义基类，病态 |
| E05 | `int& r05 = i;` | 5.1.1 | 5.1.1 | 直接 | 合法 | 非类 lvalue |
| E06 | `A& r06 = a;` | 5.1.1 | 5.1.1 | 直接 | 合法 | 类 lvalue |
| E07 | `A& r07 = b;` | 5.1.1 | 5.1.1 | 直接 | 合法 | 派生类 lvalue 绑基类引用：绑到 b 的 A 子对象 |
| E08 | `const double& r08 = d;` | 5.1.1 | 5.1.1 | 直接 | 合法 | 加 const（cv1 比 cv2 多）仍 reference-compatible |
| E09 | `int& r09 = ci;` | 5.1.1 不满足 → 5.2 | 5.1.1 不满足 → 5.2 | —（病态） | 病态 | cv1 比 cv2 少，5.1.1 不满足；落到 5.2：非 const 的 lvalue 引用，病态 |
| E10 | `void (&r10)() = fn;` | 5.1.1 | 5.1.1 | 直接 | 合法 | 函数是 lvalue |
| E11 | `const char (&r11)[6] = "hello";` | 5.1.1 | 5.1.1 | 直接 | 合法 | 字符串字面量是数组 lvalue，直接绑到字面量本身 |
| E12a | `int& r12a = f.b;` | 5.1.1 不满足 → 5.2 | 5.1.1 不满足 → 5.2 | —（病态） | 病态 | 位域 lvalue 被 5.1.1 排除；落到 5.2：非 const 引用，病态 |
| E13a | `const int*& r13a = p;` | 5.1.1 不满足 → 5.2 | 5.1.1 不满足 → 5.2 | —（病态） | 病态 | const int\* 与 int\* 不是同一类型，不 reference-related；落到 5.2，病态 |
| 标准例 | `A& ra = b;` | 5.1.1 | 5.1.1 | 直接 | 合法 | 标准 5.1 例：绑到 A 子对象 |
| 标准例 | `double& rd3 = i;` | 5.1.1 不满足 → 5.2 | 5.1.1 不满足 → 5.2 | —（病态） | 病态 | 标准 5.2 例 |
| E15 | `A& r15 = s2;` | 5.1.2 | 5.1.2 | 直接 | 合法 | 转换函数返回 lvalue B，绑到它的 A 子对象 |
| E16a | `int& r16a = e1;` | 5.1.2 不满足 → 5.2 | 5.1.2 不满足 → 5.2 | —（病态） | 病态 | explicit 转换函数不参与拷贝初始化；落到 5.2，病态 |
| E16b | `int& r16b(e1);` | 5.1.2 | 5.1.2 | 直接 | 合法 | 直接初始化时 explicit 转换函数也是候选（[over.match.ref]/1） |
| 标准例 | `int& ir = B();  // B::operator int&` | 5.1.2 | 5.1.2 | 直接 | 合法 | 标准 5.1 例：class prvalue 经转换函数得到 lvalue |
| E18 | `const volatile int& r18 = 42;` | 5.2 | 5.2 | —（病态） | 病态 | cv1 是 const volatile，不是“非 volatile 的 const” |
| 标准例 | `double& rd2 = 2.0;` | 5.2 | 5.2 | —（病态） | 病态 | 标准 5.2 例 |
| E20 | `A&& r20 = std::move(a);` | 5.2.1.1 | 5.2.1.1 | 直接 | 合法 | 类 xvalue |
| E21a | `A&& r21a = A{};` | 5.2.1.1 | 5.2.1.1 | 直接 | 合法 | 类 prvalue（C++17：实质化后绑定） |
| E21b | `const A& r21b = fa();` | 5.2.1.1 | 5.2.1.1 | 直接 | 合法 | const lvalue 引用绑类 prvalue，同样 5.2.1.1 |
| E23 | `A3&& r23 = A3{1, 2, 3};` | 5.2.1.1 | 5.2.1.1 | 直接 | 合法 | 数组 prvalue |
| E24 | `void (&&r24)() = fn;` | 5.2.1.1 | 5.2.1.1 | 直接 | 合法 | rvalue 引用绑函数 lvalue：5.2.1.1 的 function lvalue |
| E27 | `const N& r27 = N();` | 5.2.1.1 | 5.2.1.1 | 直接 | 合法 | 直接绑定，不需要拷贝/移动构造函数 |
| 标准例 | `int&& rri = static_cast<int&&>(i2);` | 5.2.1.1 | 5.2.1.1 | 直接 | 合法 | 标准 5.2.1 例：xvalue，bound directly to i2 |
| 标准例 | `const A& rca2 = f();  // f 返回 B` | 5.2.1.1 | 5.2.1.1 | 直接 | 合法 | 标准 5.2.1 例：绑到 B 右值的 A 子对象 |
| E31 | `A&& r31 = xv;` | 5.2.1.2 | 5.2.1.2 | 直接 | 合法 | 转换函数返回 xvalue |
| E32 | `void (&&r32)() = fl;` | 5.2.1.2 | 5.2.1.2 | 直接 | 合法 | 转换函数返回函数 lvalue |
| 标准例 | `const A& r = x;  // X::operator B()` | 5.2.1.2 | 5.2.1.2 | 直接 | 合法 | 标准 5.2.1 例：绑到转换结果的 A 子对象 |
| 标准例 | `B&& rrb = x;  // X::operator B()` | 5.2.1.2 | 5.2.1.2 | 直接 | 合法 | 标准 5.2.1 例：bound directly to the result of operator B |
| E33a | `const C1& r33a = 42;` | 5.2.2.1 | 5.2.2.1 | 间接 | 合法 | T1 是类：转换构造函数造出 C1，结果直接初始化引用 |
| E33b | `C1&& r33b = 42;` | 5.2.2.1 | 5.2.2.1 | 间接 | 合法 | rvalue 引用同理 |
| E34 | `const C2& r34 = x3;` | 5.2.2.1 | 5.2.2.1 | 间接 | 合法 | 类到类：C2 的转换构造函数 |
| E35 | `const C3& r35 = 42;` | 5.2.2.1 | 5.2.2.1 | —（病态） | 病态 | 对应的拷贝初始化 C3 c = 42 病态（explicit），所以引用初始化也病态 |
| E36 | `const C1& r36 = s1;` | 5.2.2.1 | 5.2.2.1 | —（病态） | 病态 | S1→int→C1 要两次用户定义转换 |
| E37 | `const C4& r37 = 42;` | 5.2.2.1 | 5.2.2.1 | 间接 | 合法 | 拷贝/移动都被删也行：转换结果直接初始化引用，没有第二个临时对象（CWG 1604，N4140 已含） |
| E12b | `const int& r12b = f.b;` | 5.2.2.2 | 5.2.2.2 | 间接 | 合法 | 位域 lvalue 排除在 5.1.1 外：造临时 int，r12b 是副本 |
| E13b | `const int* const& r13b = p;` | 5.2.2.2 | 5.2.2.2 | 间接 | 合法 | 原文：const int\* 与 int\* 不 reference-related，造临时指针（但 CWG 2352 之后直接绑定 p，见 12.2.8） |
| E25 | `int&& r25 = std::move(f).b;` | 5.2.2.2 | 5.2.2.2 | 间接 | 合法 | 位域 xvalue 被 5.2.1.1 排除：造临时 int |
| 标准例 | `const double& rcd2 = 2;` | 5.2.2.2 | 5.2.2.2 | 间接 | 合法 | 标准 5.2.2 例：temporary with value 2.0 |
| 标准例 | `double&& rrd = 2;` | 5.2.2.2 | 5.2.2.2 | 间接 | 合法 | 标准 5.2.2 例 |
| 标准例 | `double&& rrd3 = i3;  // int i3` | 5.2.2.2 | 5.2.2.2 | 间接 | 合法 | 标准 5.2.2 例：lvalue 绑 T&& 在不 reference-related 时合法 |
| 标准例 | `const int& r2 = cvi;  // const volatile int` | 5.2.2.2 + 5.2.2.3 | 5.2.2.2 + 5.2.2.3 | —（病态） | 病态 | 标准 5.2.2 例 |
| 标准例 | `double&& rrd2 = d2;` | 5.2.2.2 + 5.2.2.4 | 5.2.2.2 + 5.2.2.4 | —（病态） | 病态 | 标准 5.2.2 例 |

#### 12.4.3 文字改动清单（N4140 到 N4659，按出处）

逐词比较两个版本 [dcl.init.ref] 的 /1 到 /6，归并成 11 处文字改动。出处是对着 `cplusplus/draft` 仓库的提交补丁和 CWG 页面核的：P0012R1 是提交 `6e75f2d58`（2015-10-29），P0135R1 是 `611f4c675`（2016-06-28），GB-19 是 `e8e467290`（2016-11-21，提交标题 “NB GB-19 (C++17 CD) Missing cv-qualification when materializing a temporary object”），/2 的 Note 是编辑性提交 `bcef6cb3c`（2015-05-10）；CWG 1571 的增删我读了它页面里的 `<ins>`/`<del>` 标记。

| # | 位置 | 改了什么 | 出处 | 对结果的影响 |
|---|---|---|---|---|
| 1 | /1 | “用 T 类型的对象或函数，或能转换成 T 的对象来初始化”简化成“必须被初始化”；例子里 `g` 加 `noexcept` | P0012R1 | 无 |
| 2 | /2 | 正文“引用的初始化和赋值处理方式完全不同”改成真正的 Note；交叉引用去掉 | 编辑性 | 无 |
| 3 | /4 | reference-compatible 加 (4.2)：`noexcept` 函数与同类型的函数 | P0012R1 | 无（见下） |
| 4 | 5.2.1.1 | “xvalue（非位域）、类 prvalue、数组 prvalue 或函数 lvalue” → “rvalue（非位域）或函数 lvalue” | P0135R1 | 标量 prvalue 由间接变直接；结果不变 |
| 5 | 5.2.1.2 | 转换函数的结果清单同样改成“rvalue 或函数 lvalue”（P0135R1 的原稿写的是“an rvalue”，N4659 的最终措辞保留了“函数 lvalue”） | P0135R1 及其后的措辞修订 | 同上 |
| 6 | 5.2.1 正文 | “引用绑定到……”改成“转换后的初始化器；若是 prvalue，类型调整为 cv1 T4 并实质化；绑到得到的 glvalue” | P0135R1，措辞经 GB-19 修订 | 无（“造临时对象”挪到通用机制） |
| 7 | 5.2.1.2 末句 | 删掉“rvalue 引用且第二个标准转换序列含左值到右值转换则病态”；例子 `rri2` 挪到 5.2.2 | CWG 1571 | 由 5.2.2.4 接手，结果不变 |
| 8 | 5.2.2.1 | “T1 是类”→“T1 或 T2 是类，且 T1 与 T2 不 reference-related”，加引 [over.match.conv]；末句换成“这次直接初始化不再考虑用户定义转换” | CWG 1571 | 见 `const int& r3 = a`：字面结果由合法变病态（追溯适用） |
| 9 | 5.2.2.2 | “T1 是非类：造临时对象并拷贝初始化”→“否则：转成 prvalue，实质化，绑到结果” | CWG 1571（“否则”）加 P0135R1（实质化） | 无 |
| 10 | /5 末句 | 括号里的“(i.e., creating and initializing a temporary…)”改成“(i.e., implicitly converting the initializer expression to the underlying type of the reference)” | P0135R1 | 无 |
| 11 | 例子 | 新增 `Alaska`、`r3`，`rri2` 挪到 5.2.2 并换注释，`rrd2` 的注释由 “copying lvalue of related type” 改成 “initializer is lvalue of related type”；`cvi` 的注释由 “type qualifiers dropped” 改成 “cv-qualifier dropped” | 前几项 CWG 1571；`cvi` 的注释措辞是编辑性改动 | 无 |

补充三点：CWG 1571 页面写“Moved to DR at the November, 2014 meeting”，而 N4140 是 2014-10 的稿，所以 N4140 没有。P0135R1 的 5.2.1 原稿只写“after applying the temporary materialization conversion”，“converted initializer”和“cv1 T4”是 GB-19 的提交补上的。P0012R1 的补丁里 /1 的新句子是 “A variable whose declared type is “reference to type T” shall be initialized.”，/4 的 (4.1)、(4.2) 也在这个提交里。

#### 12.4.4 noexcept：C++17 唯一写进规则里的新概念

C++14 里 `noexcept` 不是类型的一部分，`void (&r)() = fnx;`（E50）两边类型相同，直接合法。C++17 里 `noexcept` 进了类型，`void()` 与 `void() noexcept` 不再是同一类型，所以 /4 加 (4.2) 保住这个绑定。反方向呢：

```cpp nocheck
void g();
void (&r51)() noexcept = g;     // 病态：目标比源更严格
```

- **C++14 文字**：

  > **原文**（N4140 [except.spec]/5）：A similar restriction applies to assignment to and initialization of pointers to functions, pointers to member functions, and references to functions: the target entity shall allow at least the exceptions allowed by the source value in the assignment or initialization.

  **译**：对函数指针、成员函数指针和函数引用的赋值与初始化也适用类似的限制：目标实体必须允许源值在这次赋值或初始化中允许的至少全部异常。

  所以反向绑定病态。
- **C++17 文字**：`void() noexcept` 与 `void()` 不 reference-compatible，落到 5.2：非 const 的 lvalue 引用，病态。
- **实测**（g++ 11.4 / clang 14 × c++11/14/17/20，8 种组合）：g++ 在 c++11 和 c++14 **没有任何诊断**，在 c++17 和 c++20 报错；clang 四种都报错（c++11/14 报 “target exception specification is not superset of source”，c++17/20 报类型不相关）。这是本节唯一一处 8 种组合结果不一致的例子，所以上面这个代码块（标了 `nocheck`）没有参加统一校验。

#### 12.4.5 结论：行为上到底变了什么

1. **接受与拒绝的结果：没有变。** 59 个例子（含标准例）8 种组合的结果统一；条款归属变了的那些，两个版本最后都是同样的合法或病态。字面结果变的只有 `const int& r3 = a`，来源是 CWG 1571，追溯适用到 C++11/14。
2. **“谁造临时对象”变了。** 两个版本对 prvalue 的定义不同：

   > **原文**（N4140 [basic.lval]/1）：An rvalue (so called, historically, because rvalues could appear on the right-hand side of an assignment expression) is an xvalue, a temporary object ([class.temporary]) or subobject thereof, or a value that is not associated with an object.
   >
   > **原文**（N4659 [basic.lval]/1）：A prvalue is an expression whose evaluation initializes an object or a bit-field, or computes the value of the operand of an operator, as specified by the context in which it appears.

   **译**：（N4140）rvalue 是 xvalue、临时对象或其子对象、或不关联对象的值。（N4659）prvalue 是这样一种表达式：它的求值初始化一个对象或位域，或计算某个运算符的操作数的值，具体由它所在的上下文决定。

   C++14：类 prvalue、数组 prvalue 属于“临时对象”，所以 5.2.1.1 能列出它们直接绑；标量 prvalue 属于“不关联对象的值”，只好走 5.2.2.2 造临时对象。C++17：prvalue 只是初始化某个对象的表达式，不再是对象，所以引用规则统一写成“转换后的初始化器若是 prvalue，调整 cv，施行临时量实质化”。每次绑定右值，仍然只造一个对象（`-fno-elide-constructors` 下 `T&& r = T{};` 与 `const T& r = 42;` 八种组合都是 1 次构造、0 次拷贝、0 次移动）。
3. **标量 prvalue 从间接绑定变成直接绑定。** 这是 /5 末句里“直接绑定”这个标签唯一实质变了的地方。P0135R1 自己在 5.2.1 的修改处留了一条 Drafting note：

   > **原文**（P0135R1）：Drafting note: this means that some cases now bind directly that did not before: `X &&a = X(); // binds directly` / `int &&b = int(); // used to not bind directly, now does`. This does not appear to affect any of the places where we use the term "bind directly".

   **译**：Drafting note：这意味着有些情形现在直接绑定了，以前不是：`X &&a = X();` 直接绑定；`int &&b = int();` 以前不直接绑定，现在直接绑定。这似乎不影响我们用到 “bind directly” 这个词的任何地方。
4. **5.2.2.1 的范围改了，是 CWG 1571 不是 C++17。** 它也是唯一一处让字面结果变化的改动。
5. **noexcept 进入 reference-compatible**，是 C++17 类型系统带来的，只补了一条兼容规则。
6. **N4659 之后**：CWG 2352（2019）又把 reference-related 改成“similar 类型”，让 `const int* const&` 能直接绑到 `int*`，编译器已按它追溯适用（见 12.2.8）。

对象初始化（`A a = f();`）在 C++17 才真正变了（保证消除，不再要求拷贝或移动构造函数可用），那是 prvalue 重新定义的主要效果，不属于引用初始化。

#### 12.4.6 我没有验证的几件事

- 每个例子的“走哪条”，除了能观察别名或副本的几处，都是我按条文推的。N4140 里个别例子的归属（`int&& rri2 = X();`、`Banana&& banana3 = Alaska();`）条文和例子对不太上，我是按 5.2.1.2 末句的用意归的，标准例子的注释也指向这一句；CWG 1571 重写这一段，大概与此有关，但这是我的推测。
- “C++14 把类 prvalue 当成临时对象”是我对 N4140 [basic.lval]/1 那句定义的概括；表达式本身严格说不是对象，这句话只是说明旧清单为什么只列类和数组。

## 十四、引用初始化补充：初始化表达式本身是引用，以及第十二节没覆盖的表达式、写法和位置

本节回答一件事：第十二节“每条规则一个例子”够不够。盘点结果是**不够**。第十二节的初始化表达式基本只有这几种：非引用变量、字面量、`std::move(x)`、返回对象的函数调用、函数名、类的转换函数，外加位域成员 `f.b`。没有“用引用初始化引用”，没有返回引用的函数调用，没有 `a[0]`、`s.m`、`i++` 这类常见的表达式形式；也没有按“引用在哪里被初始化”走一遍（传参、返回、引用成员、聚合、花括号）。12.1 把花括号初始化划在范围外，这次也补进来。本节全部补上，规则仍用原文加中文翻译。

**结论先放前面：**

1. **规则里没有“用引用初始化引用”这一类。** [expr]/5 规定：表达式的类型如果最初是“T 的引用”，分析之前先改成 T，值类别是 lvalue 或 xvalue。所以 [dcl.init.ref]/5 看到的 T2 从来不是引用类型，`int& r2 = r1;`（r1 是引用）和 `int& r2 = x;`（x 是对象）走同一条规则。14.4 的 64 个组合实测里，引用变量那几行和普通变量那几行完全一样。
2. **唯一容易错的是“有名字的 rvalue 引用是 lvalue”。** `int&& rr = 1; int&& r2 = rr;` 病态，因为表达式 `rr` 是 lvalue，和 `rr` 的声明类型是不是 `int&&` 无关。`decltype(rr)` 是 `int&&`（声明类型），`decltype((rr))` 是 `int&`（表达式的类别），问的不是同一件事（14.2）。
3. **值类别看表达式的形式，不看变量怎么声明。** 函数调用返回 `T&` 是 lvalue、返回 `T&&` 是 xvalue、返回 `T` 是 prvalue；引用成员 `s.r` 永远是 lvalue，哪怕写成 `std::move(s).r`（14.6、14.7）。
4. **类型不同时，“用引用初始化引用”绑到的是副本。** `int& r1 = x; const long& r2 = r1;`：`int` 和 `long` 不是同一类型，要造一个临时 `long`，`r2` 不是 `x` 的别名，`x` 之后再变，`r2` 不跟着变（14.3）。把这种写法放进 `return` 或引用成员，就成了悬空引用（14.8.4、14.8.5）。
5. **C++14 和 C++17：** 本节所有例子，接受还是拒绝的结果没有因版本而变。条款归属变的只有两类：标量 prvalue（和 12.4 一样）、花括号初始化引用的措辞（P0135R1 改写，行为没变）。**一组字面差别**：把临时对象绑到引用成员。mem-initializer 里，N4140 字面合法，CWG 1696（追溯适用的缺陷报告）之后病态；默认成员初始化器里也是，CWG 1696 还给聚合初始化加了一条。g++ 11.4 对前两种不照办，clang 14 照办（14.8.5、14.10）。

### 14.1 先读这里

**盘点：第十二节漏了什么，本节补什么。**

- 初始化表达式本身是引用：引用变量、返回引用的函数调用、引用成员（14.2–14.4、14.6）。
- 其他表达式形式：解引用、下标、成员访问、自增自减、赋值、逗号、条件运算符、转换（14.7）。
- 类型方面：基类引用和派生类引用互相初始化、指针、数组、字符串字面量、函数、`void`、类型不同（14.5）。
- 写法：`=`、圆括号、花括号，以及花括号初始化引用要走的 [dcl.init.list]（14.8.2）。
- 位置：按 [dcl.init]/15–16 的清单逐项走一遍，传参、返回、引用成员（mem-initializer、聚合）、`catch`（14.8）。
- 引用折叠与转发引用：`T&&` 为什么有时能绑 lvalue（14.9）。

**仍然不写的：**

- 绑到引用上的临时对象活多久（[class.temporary]）。只在出现悬空引用时点一下。
- 重载决议里给引用绑定评级（[over.ics.ref]），比如 `f(T&)` 和 `f(T&&)` 同时存在时选哪个。
- `static_cast`、函数式转换里的引用。它们有自己的规则（[expr.static.cast]/2–4），只有 /4 才回到引用初始化。lambda 捕获、结构化绑定也不写。
- `new`：不能创建引用，`new int&(x)` 病态（实测 8 种组合都报错）。

**版本和来源：**

- 同第十二节：**C++14 = N4140，C++17 = N4659**，取自 timsong-cpp 的网页版（小条号按网页编号）。
- 本节新引用的条文：[expr]/5、[expr.prim.general]/8（N4659 是 [expr.prim.id.unqual]/1）、[expr.call]/10（N4659 是 /11）、[expr.ref]/4、[dcl.type.simple]/4、[dcl.init]/15–17、[dcl.init.list]/3、[dcl.fct.default]/5、[stmt.return]/2、[conv]/3、[class.temporary]、[class.base.init]、[dcl.init.aggr]、[except.handle]、[dcl.ref]/1 和 /6、[temp.deduct.call]/3。
- **N4140 之后追溯适用的缺陷报告**：CWG 1696（2014-11 成为 DR），影响引用成员（14.8.5）。

**引文、译文：**

- 引文逐字取自网页：只合并换行、去掉引号内多余的空格，交叉引用保留（N4659 的网页对有些交叉引用没有显示，按网页）。
- [dcl.init]/15–16 里单独成行的 `T x = a;` 等代码形式，网页解析时会丢，我对着标准源码补回来，写成行内代码。
- 同一条在两个版本里逐字相同的，只引一次，并注明；有差别的两个版本都引，差别处在译文里标 ★。
- 译文是我译的。术语沿用第十二节。

**例子怎么读：**

- 例子每个一条语句，需要的声明写在块开头。这次不再编号，注释里直接写“类别：条款（直接/间接）”。`error:` 开头的行表示病态。
- **条款号是我按条文推的**，编译器看不出一个例子走了哪条。✓/✗ 和值类别是实测的（后者用 `decltype((e))`，见 14.7）。
- “直接”“间接”的用法同 12.1：5.1.1、5.1.2、5.2.1.1、5.2.1.2 是直接绑定，5.2.2 整条是间接绑定。
- **编译核对**：同 12.1，g++ 11.4 和 clang 14 各跑 `-std=c++11/14/17/20`，共 8 种组合，`-fsyntax-only`。每个代码块先把 `error` 行全部注释掉，8 种组合全过；再把每条 `error` 行单独打开，8 种组合全失败。带输出的程序真运行，输出贴在后面。**g++ 和 clang 本身有分歧的几处（14.8.2、14.8.5）不进自动核对的块**，单独标 `nocheck` 并写明谁接受谁拒绝。

### 14.2 初始化表达式本身是引用：标准怎么说

先看四条规则。它们回答的是：一个引用变量、一次返回引用的调用、一个引用成员，作为表达式，类型是什么、是 lvalue 还是 xvalue。

**原文**（N4140 [expr]/5）：

> If an expression initially has the type “reference to T” ([dcl.ref], [dcl.init.ref]), the type is adjusted to T prior to any further analysis. The expression designates the object or function denoted by the reference, and the expression is an lvalue or an xvalue, depending on the expression.

**译**：如果一个表达式最初的类型是“T 的引用”（[dcl.ref]、[dcl.init.ref]），则在做任何进一步分析之前，类型先调整为 T。这个表达式指称引用所代表的那个对象或函数，并且它是 lvalue 还是 xvalue，视表达式而定。

**原文**（N4659 [expr]/5）：

> If an expression initially has the type “reference to T” ([dcl.ref], [dcl.init.ref]), the type is adjusted to T prior to any further analysis. The expression designates the object or function denoted by the reference, and the expression is an lvalue or an xvalue, depending on the expression. [ Note: Before the lifetime of the reference has started or after it has ended, the behavior is undefined (see [basic.life]). — end note ]

**译**：正文与 N4140 逐字相同。★ 多一个 Note：在引用的生存期开始之前或结束之后，行为未定义（见 [basic.life]）。

**原文**（N4140 [expr.prim.general]/8，节选最后三句）：

> The type of the expression is the type of the identifier. The result is the entity denoted by the identifier. The result is an lvalue if the entity is a function, variable, or data member and a prvalue otherwise.

**译**：表达式的类型就是标识符的类型。结果是标识符所指的实体。如果该实体是函数、变量或数据成员，则结果是 lvalue，否则是 prvalue。

**原文**（N4659 [expr.prim.id.unqual]/1，节选最后三句；网页上这一段在 [expr.prim.id] 页里）：

> The type of the expression is the type of the identifier. The result is the entity denoted by the identifier. The expression is an lvalue if the entity is a function, variable, or data member and a prvalue otherwise; it is a bit-field if the identifier designates a bit-field ([dcl.struct.bind]).

**译**：表达式的类型就是标识符的类型。结果是标识符所指的实体。如果该实体是函数、变量或数据成员，则表达式是 lvalue，否则是 prvalue；★ 如果标识符指的是位域，则它是位域（[dcl.struct.bind]）。（只有最后半句是新的，它引用了 [dcl.struct.bind]，即结构化绑定。）

**原文**（N4140 [expr.call]/10；N4659 是 [expr.call]/11，逐字相同）：

> A function call is an lvalue if the result type is an lvalue reference type or an rvalue reference to function type, an xvalue if the result type is an rvalue reference to object type, and a prvalue otherwise.

**译**：函数调用：如果结果类型是左值引用类型，或者是函数的右值引用类型，则是 lvalue；如果结果类型是对象类型的右值引用类型，则是 xvalue；其余情况是 prvalue。

**原文**（N4659 [expr.ref]/4 的第一句；N4140 只有引号内的逗号不同）：

> If E2 is declared to have type “reference to T”, then E1.E2 is an lvalue; the type of E1.E2 is T. Otherwise, one of the following rules applies.

**译**：如果 E2 声明的类型是“T 的引用”，则 E1.E2 是 lvalue，E1.E2 的类型是 T。否则，适用下面几条之一。（这一句对引用成员最重要，14.6 要用。）

这四条合起来就是“用引用初始化引用”的全部理论：

1. [expr]/5：表达式不会有引用类型。引用变量 `lr`（声明为 `int&`）当表达式用，类型是 `int`。所以 [dcl.init.ref]/5 里的 “cv2 T2” 永远不是引用。
2. [expr.prim.general]/8：命名变量的表达式是 lvalue。引用变量也是变量，所以 `lr`、`rr` 都是 lvalue。**`rr` 的声明类型是 `int&&` 并不改变它是 lvalue。** 这就是 `int&& r2 = rr;` 病态的原因。
3. [expr.call]/10：函数调用的类别看返回类型：`T&` 是 lvalue，`T&&` 是 xvalue，`T` 是 prvalue。`std::move(x)` 返回 `T&&`，所以是 xvalue。
4. [expr.ref]/4：引用成员 `s.r` 是 lvalue。

下面的 `decltype` 是区分“声明类型”和“表达式类别”的最直接办法。`decltype(e)` 的规则如下（[dcl.type.simple]/4）：

**原文**（N4140 [dcl.type.simple]/4）：

> For an expression e, the type denoted by decltype(e) is defined as follows:
>
> - (4.1) if e is an unparenthesized id-expression or an unparenthesized class member access ([expr.ref]), decltype(e) is the type of the entity named by e. If there is no such entity, or if e names a set of overloaded functions, the program is ill-formed;
> - (4.2) otherwise, if e is an xvalue, decltype(e) is T&&, where T is the type of e;
> - (4.3) otherwise, if e is an lvalue, decltype(e) is T&, where T is the type of e;
> - (4.4) otherwise, decltype(e) is the type of e.
>
> The operand of the decltype specifier is an unevaluated operand (Clause [expr]).
>
> [ Note: The rules for determining types involving decltype(auto) are specified in [dcl.spec.auto]. — end note ]

**译**：对表达式 e，decltype(e) 表示的类型定义如下：(4.1) 如果 e 是不带括号的 id-expression 或不带括号的类成员访问（[expr.ref]），decltype(e) 是 e 所命名的实体的类型；如果没有这样的实体，或者 e 命名了一组重载函数，程序病态；(4.2) 否则，如果 e 是 xvalue，decltype(e) 是 T&&，T 是 e 的类型；(4.3) 否则，如果 e 是 lvalue，decltype(e) 是 T&，T 是 e 的类型；(4.4) 否则，decltype(e) 就是 e 的类型。decltype 说明符的操作数是不求值操作数（[expr] 章）。

**原文**（N4659 [dcl.type.simple]/4）：

> For an expression e, the type denoted by decltype(e) is defined as follows:
>
> - (4.1) if e is an unparenthesized id-expression naming a structured binding ([dcl.struct.bind]), decltype(e) is the referenced type as given in the specification of the structured binding declaration;
> - (4.2) otherwise, if e is an unparenthesized id-expression or an unparenthesized class member access, decltype(e) is the type of the entity named by e. If there is no such entity, or if e names a set of overloaded functions, the program is ill-formed;
> - (4.3) otherwise, if e is an xvalue, decltype(e) is T&&, where T is the type of e;
> - (4.4) otherwise, if e is an lvalue, decltype(e) is T&, where T is the type of e;
> - (4.5) otherwise, decltype(e) is the type of e.
>
> The operand of the decltype specifier is an unevaluated operand.
>
> [ Note: The rules for determining types involving decltype(auto) are specified in [dcl.spec.auto]. — end note ]

**译**：★ 多一条 (4.1)：如果 e 是不带括号的、命名结构化绑定的 id-expression（[dcl.struct.bind]），decltype(e) 是结构化绑定声明里规定的被引用类型。其余四条与 N4140 的 (4.1)–(4.4) 一一对应（编号顺延为 4.2–4.5），意思相同。

所以 `decltype(rr)` 走“不带括号的 id-expression”这一条，得到 `rr` 的声明类型；`decltype((rr))` 带了括号，按表达式的类别走。

```cpp
#include <type_traits>
#include <utility>

int x = 0;
int& lr = x;
int&& rr = 1;
static_assert(std::is_same<decltype(lr),   int&>::value,  "");   // 声明类型：int&
static_assert(std::is_same<decltype((lr)), int&>::value,  "");   // 表达式类别：lvalue → int&
static_assert(std::is_same<decltype(rr),   int&&>::value, "");   // 声明类型：int&&
static_assert(std::is_same<decltype((rr)), int&>::value,  "");   // 表达式类别：lvalue → int&，不是 int&&
static_assert(std::is_same<decltype(std::move(rr)), int&&>::value, "");   // xvalue → int&&

int&& r1 = rr;              // error: rr 是 lvalue，不能绑 rvalue 引用（5.2.2.2 + 5.2.2.4）
int&& r2 = std::move(rr);   // 5.2.1.1（直接）：xvalue
int&  r3 = rr;              // 5.1.1（直接）：lvalue 引用可以绑它，绑到 rr 所绑的那个临时对象
```

### 14.3 例子一：绑到哪里，是别名还是副本

先说一个事实：**引用不是对象，没有自己的地址**，所以“引用的引用”不存在。`int& r2 = r1;` 不是“r2 绑到 r1”，而是“r2 绑到 r1 所绑的那个对象”。标准 /1 的例子里就有这一行：`int& rr = r;  // rr refers to what r refers to, that is, to i`（见 12.2.1）。

下面的程序把这个事实和“类型不同就是副本”都量出来：

```cpp
#include <iostream>

int main() {
  int x = 0;
  int& r1 = x;
  int& r2 = r1;             // r2 绑到 x，不是绑到 r1
  const int& r3 = r1;       // 同样绑到 x
  int&& rr = 1;
  int& r4 = rr;             // rr 是 lvalue：r4 绑到 rr 所绑的那个临时对象
  const long& r5 = r1;      // int 与 long 不同类型：造临时 long，r5 是 x 此刻的副本
  x = 5;
  std::cout << (&r2 == &x) << (&r3 == &x) << (&r4 == &rr) << ' ' << r3 << ' ' << r5 << '\n';
}
```

```text
111 5 0
```

读输出：前三个 `1` 说明 `r2`、`r3` 都是 `x` 的别名，`r4` 和 `rr` 是同一个对象的别名；后面 `r3` 是 5，跟着 `x` 变了；`r5` 还是 0，是造出来那一刻 `x` 的副本。8 种组合输出相同。

### 14.4 例子二：16 种初始化表达式 × 4 种引用，共 64 格

四种目标引用：`int&`、`const int&`、`int&&`、`const int&&`。初始化表达式 16 种，按类别分成 5 组。**同一组里的几个表达式行为完全一样**：引用变量（`lr`、`rr`、`clr`、`crr`）和普通变量（`x`、`cx`）一样；返回引用的调用（`fl()`、`fx()` 等）和对应的引用变量、`std::move(...)` 一样。这就是前面结论 1 的实测证据。

格子里 ✓ 表示能初始化，✗ 表示病态；条款号是我按条文推的，✓/✗ 是实测的（每格单独编译，8 种组合一致）：

| 初始化表达式的类别 | 包括 | `int&` | `const int&` | `int&&` | `const int&&` |
|---|---|---|---|---|---|
| lvalue `int` | `x`、`lr`、`rr`、`fl()` | ✓ 5.1.1 | ✓ 5.1.1 | ✗ 5.2.2.2 + 5.2.2.4 | ✗ 5.2.2.2 + 5.2.2.4 |
| lvalue `const int` | `cx`、`clr`、`crr`、`fcl()` | ✗ 5.1.1 不满足 → 5.2 | ✓ 5.1.1 | ✗ 5.2.2.3、5.2.2.4 | ✗ 5.2.2.2 + 5.2.2.4 |
| xvalue `int` | `std::move(lr)`、`std::move(rr)`、`fx()` | ✗ 5.2 | ✓ 5.2.1.1 | ✓ 5.2.1.1 | ✓ 5.2.1.1 |
| xvalue `const int` | `std::move(clr)`、`fcx()` | ✗ 5.2 | ✓ 5.2.1.1 | ✗ 5.2.1.1 不满足 → 5.2.2.3 | ✓ 5.2.1.1 |
| prvalue `int` | `fp()`、`fcp()`、`1` | ✗ 5.2 | ✓ C++14：5.2.2.2；C++17：5.2.1.1 | ✓ C++14：5.2.2.2；C++17：5.2.1.1 | ✓ C++14：5.2.2.2；C++17：5.2.1.1 |

读表的几个要点：

1. **lvalue 只能绑 lvalue 引用**（前两行的 `int&&`、`const int&&` 列）。包括 rvalue 引用变量的名字。
2. **非 const 的 lvalue 引用（`int&` 列）只有第一行是 ✓**：只能绑 lvalue，而且 cv 不能比初始化表达式少，所以第二行的 `const int` lvalue 也不行。xvalue 和 prvalue 都被 5.2 拦下。
3. **const lvalue 引用对这几类 `int` 表达式全能绑**（`const int&` 列全是 ✓）。lvalue 和 xvalue 直接绑；prvalue 在 C++14 里走 5.2.2.2（间接，造临时 int 并拷贝初始化），在 C++17 里走 5.2.1.1（直接，实质化），结果相同。
4. **rvalue 引用只能绑 xvalue 和 prvalue**，而且 cv 要够：`int&&` 绑不了 `const int` 的 xvalue（`std::move(clr)`、`fcx()`），因为 5.2.1.1 要求 reference-compatible，退到 5.2.2.2 又被 5.2.2.3 拦下。
5. **`fcp()` 返回 `const int`，却和 `fp()` 同一行**：非类 prvalue 的 cv 在分析之前就被丢掉（[expr]/6，两个版本都有），按 `int` prvalue 处理。

下面四个块是上表的可编译版本，每块一种目标引用，16 个初始化表达式各一行。注释写“类别：条款”。

目标 `int&`：

```cpp
#include <utility>
int x = 0;
const int cx = 0;
int& lr = x;
const int& clr = x;
int&& rr = 1;
const int&& crr = 1;
int& fl();
const int& fcl();
int&& fx();
const int&& fcx();
int fp();
const int fcp();

int& t01 = x;               // lvalue：5.1.1（直接）
int& t02 = lr;              // lvalue（引用变量）：5.1.1（直接）
int& t03 = rr;              // lvalue（rvalue 引用变量，名字是 lvalue）：5.1.1（直接）
int& t04 = fl();            // lvalue（返回 int& 的调用）：5.1.1（直接）
int& t05 = cx;              // error: const lvalue：5.1.1 不满足（cv 少）→ 5.2，非 const 引用
int& t06 = clr;             // error: 同上
int& t07 = crr;             // error: 同上
int& t08 = fcl();           // error: 同上
int& t09 = std::move(lr);   // error: xvalue：5.2，非 const lvalue 引用不能绑 rvalue
int& t10 = std::move(rr);   // error: 同上
int& t11 = fx();            // error: 同上
int& t12 = std::move(clr);  // error: const xvalue：同上
int& t13 = fcx();           // error: 同上
int& t14 = fp();            // error: prvalue：5.2，同上
int& t15 = fcp();           // error: 同上
int& t16 = 1;               // error: 同上
```

目标 `const int&`（全部合法）：

```cpp
#include <utility>
int x = 0;
const int cx = 0;
int& lr = x;
const int& clr = x;
int&& rr = 1;
const int&& crr = 1;
int& fl();
const int& fcl();
int&& fx();
const int&& fcx();
int fp();
const int fcp();

const int& t01 = x;               // lvalue：5.1.1（直接）
const int& t02 = lr;              // lvalue（引用变量）：5.1.1（直接）
const int& t03 = rr;              // lvalue（rvalue 引用变量）：5.1.1（直接）
const int& t04 = fl();            // lvalue（返回 int& 的调用）：5.1.1（直接）
const int& t05 = cx;              // const lvalue：5.1.1（直接）
const int& t06 = clr;             // 同上
const int& t07 = crr;             // 同上
const int& t08 = fcl();           // 同上
const int& t09 = std::move(lr);   // xvalue：5.2.1.1（直接）
const int& t10 = std::move(rr);   // 同上
const int& t11 = fx();            // 同上
const int& t12 = std::move(clr);  // const xvalue：5.2.1.1（直接）
const int& t13 = fcx();           // 同上
const int& t14 = fp();            // prvalue：C++14 5.2.2.2（间接）；C++17 5.2.1.1（直接）
const int& t15 = fcp();           // 同上；cv 在分析前被丢掉（[expr]/6），按 int prvalue
const int& t16 = 1;               // 同上
```

目标 `int&&`：

```cpp
#include <utility>
int x = 0;
const int cx = 0;
int& lr = x;
const int& clr = x;
int&& rr = 1;
const int&& crr = 1;
int& fl();
const int& fcl();
int&& fx();
const int&& fcx();
int fp();
const int fcp();

int&& t01 = x;               // error: lvalue：5.2.2.2 + 5.2.2.4
int&& t02 = lr;              // error: 同上，引用变量也是 lvalue
int&& t03 = rr;              // error: 同上，rvalue 引用变量的名字也是 lvalue
int&& t04 = fl();            // error: 同上
int&& t05 = cx;              // error: const lvalue：5.2.2.3、5.2.2.4 都不满足
int&& t06 = clr;             // error: 同上
int&& t07 = crr;             // error: 同上
int&& t08 = fcl();           // error: 同上
int&& t09 = std::move(lr);   // xvalue：5.2.1.1（直接）
int&& t10 = std::move(rr);   // 同上
int&& t11 = fx();            // 同上
int&& t12 = std::move(clr);  // error: const xvalue：5.2.1.1 不满足（cv1 少）→ 5.2.2.2 + 5.2.2.3
int&& t13 = fcx();           // error: 同上
int&& t14 = fp();            // prvalue：C++14 5.2.2.2（间接）；C++17 5.2.1.1（直接）
int&& t15 = fcp();           // 同上；cv 在分析前被丢掉，按 int prvalue
int&& t16 = 1;               // 同上
```

目标 `const int&&`：

```cpp
#include <utility>
int x = 0;
const int cx = 0;
int& lr = x;
const int& clr = x;
int&& rr = 1;
const int&& crr = 1;
int& fl();
const int& fcl();
int&& fx();
const int&& fcx();
int fp();
const int fcp();

const int&& t01 = x;               // error: lvalue：5.2.2.2 + 5.2.2.4
const int&& t02 = lr;              // error: 同上
const int&& t03 = rr;              // error: 同上，rvalue 引用变量的名字也是 lvalue
const int&& t04 = fl();            // error: 同上
const int&& t05 = cx;              // error: const lvalue：cv 够，但是 lvalue，5.2.2.4
const int&& t06 = clr;             // error: 同上
const int&& t07 = crr;             // error: 同上
const int&& t08 = fcl();           // error: 同上
const int&& t09 = std::move(lr);   // xvalue：5.2.1.1（直接）
const int&& t10 = std::move(rr);   // 同上
const int&& t11 = fx();            // 同上
const int&& t12 = std::move(clr);  // const xvalue：5.2.1.1（直接）
const int&& t13 = fcx();           // 同上
const int&& t14 = fp();            // prvalue：C++14 5.2.2.2（间接）；C++17 5.2.1.1（直接）
const int&& t15 = fcp();           // 同上
const int&& t16 = 1;               // 同上
```

### 14.5 其他类型：类、指针、数组、函数、void、类型不同

第十二节的 E 例子大多是 `int` 和一个简单类 `A`。下面按类型补全，初始化表达式都用引用变量，和 14.4 对上。

**类：基类引用和派生类引用互相初始化。** 派生类到基类可以，反过来不行：

```cpp
#include <utility>
struct B { };
struct D : B { };
D d;
D& rd = d;
B& rb = d;                      // rb 的类型是 B&，实际绑着 d 的 B 子对象

B&        c1 = rd;              // 5.1.1（直接）：D 的 lvalue 绑基类引用，绑到 d 的 B 子对象
const B&  c2 = rd;              // 5.1.1（直接）
D&        c3 = rb;              // error: B 不是 D 的基类，不 reference-related；5.1.1 不满足 → 5.2，非 const 引用
const D&  c4 = rb;              // error: 5.2.2.1：要有 B 到 D 的用户定义转换，没有
B&&       c5 = rd;              // error: lvalue 不能绑 rvalue 引用（C++14 5.2.2.1 + 5.2.2.4；C++17 5.2.2.2 + 5.2.2.4，同 E48）
B&&       c6 = std::move(rd);   // 5.2.1.1（直接）：xvalue，绑到 d 的 B 子对象
D&&       c7 = std::move(rb);   // error: 5.2.1.1 不满足 → 5.2.2.1：没有 B 到 D 的转换
```

**指针的引用。** `int*&` 要求类型严格相同；`const int*` 和 `int*` 不是同一类型：

```cpp
#include <utility>
int x = 0;
int* p = &x;

int*&              p1  = p;              // 5.1.1（直接）
int* const&        p2  = p;              // 5.1.1（直接）：cv1 更多
const int* const&  p3  = p;              // 原文：const int* 与 int* 不 reference-related，造临时指针（间接）；CWG 2352 之后直接绑定 p，见 12.2.8（同 E13b）
const int*&        p4  = p;              // error: const int* 与 int* 不同类型，非 const 引用（同 E13a）
long*&             p5  = p;              // error: 无关类型
int*&&             p6  = p;              // error: lvalue 不能绑 rvalue 引用
int*&&             p7  = std::move(p);   // 5.2.1.1（直接）：xvalue
int*&              p8  = &x;             // error: &x 是 prvalue，非 const 引用
int* const&        p9  = &x;             // prvalue：C++14 5.2.2.2（间接）；C++17 5.2.1.1（直接）
int*&&             p10 = &x;             // 同上
```

**数组、字符串字面量、函数。** 数组和函数要退化成指针时，得到的是 prvalue，只有 const lvalue 引用和 rvalue 引用接得住，而且接住的是临时指针，不是原来的数组或函数：

```cpp
#include <utility>
int a3[3] = {};
void fn();

int (&q1)[3]          = a3;                 // 5.1.1（直接）：数组 lvalue
const int (&q2)[3]    = a3;                 // 5.1.1（直接）：cv1 更多
int (&&q3)[3]         = a3;                 // error: lvalue 不能绑 rvalue 引用
int (&&q4)[3]         = std::move(a3);      // 5.2.1.1（直接）：数组 xvalue
int* const&           q5 = a3;              // 数组到指针转换得到 prvalue int*，造临时指针：5.2.2.2（间接，两个版本相同）
int*&                 q6 = a3;              // error: 要先转成 prvalue int*，非 const lvalue 引用绑不了
int*&&                q7 = a3;              // 同 q5：lvalue 能绑 rvalue 引用，只要 int* 与 int[3] 不 reference-related
const char* const&    q8 = "abc";           // 同 q5：字符串字面量退化成指针，造临时指针
const char*&          q9 = "abc";           // error: 同 q6
char (&q10)[4]        = "abc";              // error: 字符串字面量的类型是 const char[4]，丢了 const
const char (&q11)[4]  = "abc";              // 5.1.1（直接）：同 E11
void (&q12)()         = fn;                 // 5.1.1（直接）：函数 lvalue
void (&&q13)()        = fn;                 // 5.2.1.1（直接）：函数 lvalue 可以绑 rvalue 引用（同 E24）
void (* const& q14)() = fn;                 // 函数到指针转换，造临时指针：5.2.2.2（间接）
void (*& q15)()       = fn;                 // error: 同 q6
```

**`void` 和类型不同。** `void` 表达式没有值，什么引用都初始化不了。类型不同要造临时对象，所以得到副本：

```cpp
void v();
int x = 0;
long lg = 0;

const int& u1 = v();            // error: void 表达式没有值，不能初始化引用
int&& u2 = v();                 // error: 同上
const long& u3 = x;             // 5.2.2.2（间接）：int 与 long 不同类型，造临时 long，u3 是副本，不是 x 的别名
long& u4 = x;                   // error: 要造临时对象，非 const 引用不能绑
long&& u5 = x;                  // 5.2.2.2（间接）：lvalue 能绑 rvalue 引用，因为 long 与 int 不 reference-related（同标准例 rrd3）
const int& u6 = lg;             // 5.2.2.2（间接）：long 转 int 可能截断，但这里没有花括号，没有窄化限制
```

### 14.6 成员访问：引用成员、const 对象、位域

引用成员有一个特别的地方：**对象的 const 和值类别都不传给它**。先看 [expr.ref]/4.2（14.2 引过第一句）：

**原文**（N4659 [expr.ref]/4.2；N4140 逐字相同）：

> (4.2) If E2 is a non-static data member and the type of E1 is “cq1 vq1 X”, and the type of E2 is “cq2 vq2 T”, the expression designates the named member of the object designated by the first expression. If E1 is an lvalue, then E1.E2 is an lvalue; otherwise E1.E2 is an xvalue. Let the notation vq12 stand for the “union” of vq1 and vq2; that is, if vq1 or vq2 is volatile, then vq12 is volatile. Similarly, let the notation cq12 stand for the “union” of cq1 and cq2; that is, if cq1 or cq2 is const, then cq12 is const. If E2 is declared to be a mutable member, then the type of E1.E2 is “vq12 T”. If E2 is not declared to be a mutable member, then the type of E1.E2 is “cq12 vq12 T”.

**译**：(4.2) 如果 E2 是非静态数据成员，E1 的类型是“cq1 vq1 X”，E2 的类型是“cq2 vq2 T”，则表达式指称第一个表达式所指对象的那个命名成员。如果 E1 是 lvalue，则 E1.E2 是 lvalue；否则 E1.E2 是 xvalue。记 vq12 为 vq1 与 vq2 的“并”，即 vq1 或 vq2 有 volatile，则 vq12 是 volatile；类似地，记 cq12 为 cq1 与 cq2 的“并”，即 cq1 或 cq2 有 const，则 cq12 是 const。如果 E2 声明为 mutable 成员，则 E1.E2 的类型是“vq12 T”；如果 E2 不是 mutable 成员，则 E1.E2 的类型是“cq12 vq12 T”。

所以非引用成员 `s.m`：对象是 const，成员就是 const（cq12）；对象是 xvalue，成员就是 xvalue。引用成员 `s.r` 走 /4 的第一句，**直接是 lvalue，类型就是 T**，没有 cq12，也不看 E1 是什么类别。

```cpp
#include <utility>
struct S { int m; int& r; };
int x = 0;
S s{0, x};
const S cs{0, x};

int&        m1 = s.m;                 // 5.1.1（直接）：s.m 是 lvalue int
int&        m2 = cs.m;                // error: cs 是 const，cs.m 是 const int（/4.2 的 cq12）
int&        m3 = cs.r;                // 5.1.1（直接）：引用成员不继承对象的 const，cs.r 是 lvalue int（/4 第一句）
const int&  m4 = cs.m;                // 5.1.1（直接）
int&&       m5 = std::move(s).m;      // 5.2.1.1（直接）：std::move(s) 是 xvalue，非引用成员 s.m 也是 xvalue（/4.2）
int&&       m6 = std::move(s).r;      // error: 引用成员：对象是 xvalue 也不管，仍是 lvalue（/4 第一句）
int&        m7 = std::move(s).r;      // 5.1.1（直接）：正因为它是 lvalue
```

位域（和 12.2.4、12.2.7 的 E12a、E12b、E25 是同一批，这里补上 `int&& b3`）：

```cpp
#include <utility>
struct Bf { int bf : 3; };
Bf bfs{};

int&        b1 = bfs.bf;              // error: 位域 lvalue 被 5.1.1 排除，落到 5.2：非 const 引用（同 E12a）
const int&  b2 = bfs.bf;              // 5.2.2.2（间接）：造临时 int，b2 是副本（同 E12b）
int&&       b3 = bfs.bf;              // error: bfs.bf 是 lvalue，5.2.2.2 + 5.2.2.4
int&&       b4 = std::move(bfs).bf;   // 5.2.2.2（间接）：xvalue 位域被 5.2.1.1 排除，造临时 int（同 E25）
```

### 14.7 值类别速查：31 种表达式

前面几节的例子都在问“初始化表达式是 lvalue、xvalue 还是 prvalue”，下面把常见的表达式形式集中列出来。**每个表达式的类别都是实测的**：用 `decltype((e))`（带两层括号），结果是 `T&` 的是 lvalue，`T&&` 的是 xvalue，`T` 的是 prvalue（依据是 14.2 引的 [dcl.type.simple]/4）。对每个表达式分别断言三种结果，只有一种成立，8 种组合一致。“依据”一栏的条文号我对着两个版本的原文核过；没有专门一句话的，表里直接写明。

| 表达式 | 值类别 | 依据 |
|---|---|---|
| `i` | lvalue | 命名变量的 id-expression，14.2 引的 [expr.prim.general]/8 |
| `lr` | lvalue | 同上：引用变量也是变量 |
| `rr` | lvalue | 同上：**rvalue 引用变量的名字也是 lvalue** |
| `(i)` | lvalue | 括号不改变值类别，N4140 [expr.prim.general]/6，N4659 [expr.prim.paren]/1 |
| `*p` | lvalue | 间接寻址的结果是 lvalue，[expr.unary.op]/1 |
| `arr[0]` | lvalue | `E1[E2]` 按定义等同 `*((E1)+(E2))`，[expr.sub]/1 |
| `s.m` | lvalue | E1 是 lvalue → E1.E2 是 lvalue，[expr.ref]/4.2 |
| `s.r` | lvalue | E2 声明为引用 → lvalue，[expr.ref]/4 第一句 |
| `cs.r` | lvalue | 同上；类型是 `int`，对象的 const 不传给引用成员 |
| `std::move(s).m` | xvalue | E1 是 xvalue → E1.E2 是 xvalue，[expr.ref]/4.2 |
| `std::move(s).r` | lvalue | **引用成员：不管对象是什么类别，都是 lvalue**，[expr.ref]/4 第一句 |
| `S{0, i}.m` | xvalue | E1 是 prvalue → E1.E2 是 xvalue，[expr.ref]/4.2 |
| `++i` | lvalue | 结果是更新后的操作数，是 lvalue，[expr.pre.incr]/1 |
| `i++` | prvalue | 值是操作数原值的副本（[expr.post.incr]/1 的 Note） |
| `i = 1` | lvalue | 返回指向左操作数的 lvalue，[expr.ass]/1 |
| `i += 1` | lvalue | 同上，复合赋值也是 |
| `-i` | prvalue | “下列一元运算符的结果都是 prvalue”，[expr.unary.op]/2 |
| `i + 1` | prvalue | [expr.add]/3 只说“结果是和”，没有专门说类别；按 prvalue 的定义（12.4.5 引过的 [basic.lval]/1） |
| `(i, j)` | lvalue | 结果与右操作数同类别，[expr.comma]/1 |
| `c ? i : j` | lvalue | 同类别、同类型的 glvalue → 结果是那个类别，N4140 [expr.cond]/4，N4659 /5 |
| `c ? i : 1` | prvalue | 类别不同 → 否则是 prvalue（i 被拷贝），N4140 [expr.cond]/5，N4659 /6 |
| `fl()` | lvalue | 返回左值引用的调用，14.2 引的 [expr.call]/10 |
| `fx()` | xvalue | 返回对象类型的右值引用的调用，同上 |
| `fp()` | prvalue | 返回非引用类型的调用，同上 |
| `std::move(i)` | xvalue | `std::move` 是库函数，返回 `T&&`，按 [expr.call]/10 是 xvalue |
| `static_cast<int&&>(i)` | xvalue | 转换到对象类型的 rvalue 引用 → xvalue，[expr.static.cast]/1 |
| `static_cast<int&>(i)` | lvalue | 转换到 lvalue 引用 → lvalue，[expr.static.cast]/1 |
| `static_cast<int>(i)` | prvalue | 转换到非引用类型 → prvalue，[expr.static.cast]/1 |
| `42` | prvalue | 除字符串字面量外，字面量都是 prvalue，N4140 [expr.prim.general]/1，N4659 [expr.prim.literal]/1 |
| `bfs.bf` | lvalue | 位域成员：lvalue，但 5.1.1 把位域排除在外 |
| `std::move(bfs).bf` | xvalue | 位域成员：xvalue，5.2.1.1 把位域排除在外，所以造临时对象 |

几个最容易看走眼的：

1. `i++` 是 prvalue，`++i` 是 lvalue。
2. `c ? i : j` 是 lvalue，`c ? i : 1` 是 prvalue。后者的结果是 `i` 的**副本**，绑到的不是 `i`。
3. `std::move(s).r` 是 lvalue，`std::move(s).m` 是 xvalue。
4. `rr`（rvalue 引用变量的名字）是 lvalue，`std::move(rr)` 才是 xvalue。

```cpp
#include <utility>
int i = 0, j = 0;
bool c = true;

int&        e1 = ++i;                 // 5.1.1（直接）：++i 是 lvalue
int&        e2 = i++;                 // error: i++ 是 prvalue（旧值的副本）
int&&       e3 = i++;                 // prvalue：C++14 5.2.2.2（间接）；C++17 5.2.1.1（直接）
int&        e4 = (i = 1);             // 5.1.1（直接）：赋值表达式是 lvalue
int&        e5 = (i, j);              // 5.1.1（直接）：逗号表达式与右操作数同类别，这里是 lvalue j
int&        e6 = c ? i : j;           // 5.1.1（直接）：两个同类型 lvalue → lvalue
int&        e7 = c ? i : 1;           // error: 一个 lvalue 一个 prvalue → prvalue
const int&  e8 = c ? i : 1;           // 合法，但绑到的是 i 的副本（见下面的程序）
```

```cpp
#include <iostream>

int main() {
  int i = 1, j = 2;
  bool c = true;
  int& a = c ? i : j;         // 两个都是 int lvalue：结果是 lvalue，绑到 i
  const int& b = c ? i : 3;   // 3 是 prvalue：结果是 prvalue，b 绑到 i 的副本
  i = 9;
  std::cout << (&a == &i) << (&b == &i) << ' ' << a << ' ' << b << '\n';
}
```

```text
10 9 1
```

读输出：`a` 是 `i` 的别名（`1`），`b` 不是（`0`）；`i` 改成 9 以后 `a` 是 9，`b` 还是造出来那一刻的 1。8 种组合输出相同。

### 14.8 初始化的写法与位置

前面各节的例子几乎都是 `T& r = e;` 这一种写法。标准在 [dcl.init]/15–16 里把“哪些地方发生拷贝初始化、哪些地方发生直接初始化”列了清单，下面按这张清单逐项走一遍，看哪些能初始化引用。

#### 14.8.1 [dcl.init]/15–16 的清单

**原文**（N4140 [dcl.init]/15）：

> The initialization that occurs in the form `T x = a;` as well as in argument passing, function return, throwing an exception ([except.throw]), handling an exception ([except.handle]), and aggregate member initialization ([dcl.init.aggr]) is called copy-initialization. [ Note: Copy-initialization may invoke a move ([class.copy]). — end note ]

**译**：以 `T x = a;` 这种形式发生的初始化，以及传参、函数返回、抛出异常（[except.throw]）、处理异常（[except.handle]）和聚合成员初始化（[dcl.init.aggr]），称为拷贝初始化（copy-initialization）。[注：拷贝初始化可能调用移动（[class.copy]）。]

**原文**（N4140 [dcl.init]/16）：

> The initialization that occurs in the forms `T x(a);` `T x{a};` as well as in new expressions ([expr.new]), static_cast expressions ([expr.static.cast]), functional notation type conversions ([expr.type.conv]), and base and member initializers ([class.base.init]) is called direct-initialization.

**译**：以 `T x(a);`、`T x{a};` 这两种形式发生的初始化，以及 new 表达式（[expr.new]）、static_cast 表达式（[expr.static.cast]）、函数式记法的类型转换（[expr.type.conv]）、基类和成员的初始化器（[class.base.init]），称为直接初始化（direct-initialization）。

**原文**（N4659 [dcl.init]/15）：

> The initialization that occurs in the = form of a brace-or-equal-initializer or condition ([stmt.select]), as well as in argument passing, function return, throwing an exception, handling an exception, and aggregate member initialization, is called copy-initialization. [ Note: Copy-initialization may invoke a move ([class.copy]). — end note ]

**译**：★ 以 brace-or-equal-initializer 或 condition 的 `=` 形式发生的初始化，以及传参、函数返回、抛出异常、处理异常和聚合成员初始化，称为拷贝初始化。[注：拷贝初始化可能调用移动（[class.copy]）。]（C++14 只写 `T x = a;` 这一种形式，N4659 改成按“= 形式”的出处来说。）

**原文**（N4659 [dcl.init]/16）：

> The initialization that occurs in the forms `T x(a);` `T x{a};` as well as in new expressions, static_cast expressions, functional notation type conversions, mem-initializers, and the braced-init-list form of a condition is called direct-initialization.

**译**：★ 以 `T x(a);`、`T x{a};` 这两种形式发生的初始化，以及 new 表达式、static_cast 表达式、函数式记法的类型转换、mem-initializer（成员初始化器）和 condition 的 braced-init-list 形式，称为直接初始化。（C++14 写“基类和成员的初始化器”，N4659 改称 mem-initializer，并多了 condition 的花括号形式。）

逐项看哪些能初始化引用：

| [dcl.init] 里列的初始化 | 能初始化引用吗 | 本节哪里 |
|---|---|---|
| `T x = a;`（= 形式） | 能 | 第十二节全部，14.2–14.7 |
| `T x(a);`、`T x{a};`（圆括号、花括号） | 能 | 14.8.2 |
| 传参 | 能 | 14.8.3 |
| 函数返回 | 能 | 14.8.4 |
| 抛出异常 | 不能：初始化的是异常对象，不是引用 | — |
| 处理异常（`catch`） | 能：`catch (T& e)` 的 `e` 是引用 | 14.8.6 |
| 聚合成员初始化 | 能：引用成员 | 14.8.5 |
| mem-initializer（成员初始化器） | 能：引用成员 | 14.8.5 |
| new 表达式 | 不能：不能 `new` 一个引用，下面第一行病态 | — |
| `static_cast`、函数式记法的转换 | 能，但各有专门规则 | 不展开（14.11） |

```cpp
int x = 0;
int& p = *new int&(x);      // error: new 不能用于引用类型
```

#### 14.8.2 `=`、`()`、`{}`

**圆括号和等号**走同一套规则：目标类型是引用，见 [dcl.init.ref]。已知的差别在 explicit：直接初始化时 explicit 转换函数也是候选（[over.match.ref]/1，12.2.4 的 E16a、E16b）。**花括号**不同：[dcl.init]/17 把花括号排在前面，先按列表初始化走：

**原文**（N4140 [dcl.init]/17，引言和前两条）：

> The semantics of initializers are as follows. The destination type is the type of the object or reference being initialized and the source type is the type of the initializer expression. If the initializer is not a single (possibly parenthesized) expression, the source type is not defined.
>
> (17.1) If the initializer is a (non-parenthesized) braced-init-list, the object or reference is list-initialized ([dcl.init.list]).
>
> (17.2) If the destination type is a reference type, see [dcl.init.ref].

**译**：初始化器的语义如下。目标类型是被初始化的对象或引用的类型，源类型是初始化表达式的类型。如果初始化器不是单个（可以带圆括号的）表达式，则源类型没有定义。(17.1) 如果初始化器是（不带圆括号的）花括号初始化列表，则对象或引用做列表初始化（[dcl.init.list]）。(17.2) 如果目标类型是引用类型，见 [dcl.init.ref]。

**原文**（N4659 [dcl.init]/17，引言和前两条）：

> The semantics of initializers are as follows. The destination type is the type of the object or reference being initialized and the source type is the type of the initializer expression. If the initializer is not a single (possibly parenthesized) expression, the source type is not defined.
>
> (17.1) If the initializer is a (non-parenthesized) braced-init-list or is = braced-init-list, the object or reference is list-initialized.
>
> (17.2) If the destination type is a reference type, see [dcl.init.ref].

**译**：引言同 N4140。★ (17.1) 多了“或者是 `= 花括号初始化列表`”，把 `int& r = {x};` 这种带等号的写法明写了进去（N4140 只写“花括号初始化列表”）；(17.2) 逐字相同。

17.1 排在 17.2 前面，所以**只要写了花括号，就先走 [dcl.init.list]，不直接走 [dcl.init.ref]**。[dcl.init.list]/3 的各条依次判断，引用类型的目标只会落在其中两条（其余几条要求 T 是聚合、类、字符数组、`initializer_list` 或枚举，引用类型都不是）：

**原文**（N4140 [dcl.init.list]/3，引言和涉及引用的 3.5、3.6）：

> List-initialization of an object or reference of type T is defined as follows:
>
> (3.5) Otherwise, if the initializer list has a single element of type E and either T is not a reference type or its referenced type is reference-related to E, the object or reference is initialized from that element; if a narrowing conversion (see below) is required to convert the element to T, the program is ill-formed.
>
> (3.6) Otherwise, if T is a reference type, a prvalue temporary of the type referenced by T is copy-list-initialized or direct-list-initialized, depending on the kind of initialization for the reference, and the reference is bound to that temporary. [ Note: As usual, the binding will fail and the program is ill-formed if the reference type is an lvalue reference to a non-const type. — end note ]

**译**：对类型为 T 的对象或引用做列表初始化，定义如下：(3.5) 否则，如果初始化列表只有一个元素，其类型为 E，并且 T 不是引用类型、或者它所引用的类型与 E reference-related，则对象或引用用这个元素初始化；如果把这个元素转换成 T 需要窄化转换（见下文），程序病态。(3.6) 否则，如果 T 是引用类型，则一个类型为 T 所引用类型的 prvalue 临时对象，按照对这个引用的初始化种类，做拷贝列表初始化或直接列表初始化，然后把引用绑定到这个临时对象。[注：和平常一样，如果引用类型是指向非 const 类型的 lvalue 引用，绑定会失败，程序病态。]

**原文**（N4659 [dcl.init.list]/3，引言和涉及引用的 3.8、3.9）：

> List-initialization of an object or reference of type T is defined as follows:
>
> (3.8) Otherwise, if the initializer list has a single element of type E and either T is not a reference type or its referenced type is reference-related to E, the object or reference is initialized from that element (by copy-initialization for copy-list-initialization, or by direct-initialization for direct-list-initialization); if a narrowing conversion (see below) is required to convert the element to T, the program is ill-formed.
>
> (3.9) Otherwise, if T is a reference type, a prvalue of the type referenced by T is generated. The prvalue initializes its result object by copy-list-initialization or direct-list-initialization, depending on the kind of initialization for the reference. The prvalue is then used to direct-initialize the reference. [ Note: As usual, the binding will fail and the program is ill-formed if the reference type is an lvalue reference to a non-const type. — end note ]

**译**：(3.8) ★ 否则，如果初始化列表只有一个元素，其类型为 E，并且 T 不是引用类型、或者它所引用的类型与 E reference-related，则对象或引用用这个元素初始化（拷贝列表初始化时按拷贝初始化，直接列表初始化时按直接初始化）；如果把这个元素转换成 T 需要窄化转换，程序病态。(3.9) ★ 否则，如果 T 是引用类型，则生成一个类型为 T 所引用类型的 prvalue。这个 prvalue 按照对这个引用的初始化种类，用拷贝列表初始化或直接列表初始化来初始化它的结果对象。然后用这个 prvalue 直接初始化引用。[注：同 N4140。]（编号后移是因为前面多了几条。两处改动：3.8 括号里写明了“元素按哪种初始化”；3.9 用 P0135R1 的 prvalue 说法重写，不再说“绑定到临时对象”，而是“prvalue 直接初始化引用”。行为没有变。）

标准原例（N4140 /3.6 和 N4659 /3.9 逐字相同，原样；缺 `#include`，所以不进自动核对。我另外补上 `<initializer_list>` 和 `<string>` 编译过，注释写 OK 的 8 种组合都过，写 error 的 8 种组合都不过）：

```cpp nocheck
struct S {
  S(std::initializer_list<double>); // #1
  S(const std::string&);            // #2
  // ...
};
const S& r1 = { 1, 2, 3.0 };        // OK: invoke #1
const S& r2 { "Spinach" };          // OK: invoke #2
S& r3 = { 1, 2, 3 };                // error: initializer is not an lvalue
const int& i1 = { 1 };              // OK
const int& i2 = { 1.1 };            // error: narrowing
const int (&iar)[2] = { 1, 2 };     // OK: iar is bound to temporary array
```

三个要点：

1. **单元素且 reference-related，直接用这个元素初始化引用**（3.5/3.8）：`int& r{x};` 绑到 `x` 本身，不造临时对象。
2. **否则一律造临时对象，再列表初始化**（3.6/3.9）：包括空花括号，`const int& r{};` 是临时 `int` 值初始化为 0；包括类型不同的单元素，`const long& r{x};`。临时对象上的窄化是错误。
3. **explicit 构造函数看“初始化种类”**：`const E& u{1};` 是引用的直接列表初始化，临时对象也直接列表初始化，explicit 构造函数可选；`const E& u = {1};` 是拷贝列表初始化，选中 explicit 构造函数就病态。

例子（每一行都在 8 种组合下核对过）：

```cpp
struct Ag { int a; int b; };
int x = 0;

int&        l1{x};              // 3.5/3.8：单元素且 reference-related → 直接用 x 初始化，绑到 x，再按 5.1.1
int&        l2 = {x};           // 同上（拷贝列表初始化）
int&&       l3{1};              // 3.6/3.9：造临时 int，列表初始化为 1，绑上去
const int&  l4{1};              // 同上
const int&  l5{};               // 3.6/3.9：空花括号：临时 int 值初始化为 0
const long& l6{x};              // 3.6/3.9：int 与 long 不 reference-related，造临时 long，由 {x} 列表初始化（int→long 不是窄化）
const Ag&   l7{1, 2};           // 3.6/3.9：临时 Ag 聚合初始化
int&        l8{1};              // error: 临时对象，不能绑非 const lvalue 引用
int&        l9{};               // error: 同上
long&       l10{x};             // error: long 与 int 不 reference-related，造临时 long，不能绑非 const lvalue 引用
int&&       l11{x};             // error: 3.5/3.8 用 x 初始化 int&&，x 是 lvalue
const int&  l12{1.5};           // error: 窄化：临时 int 由 {1.5} 列表初始化（标准 /3 例子里的 i2）
const int&  l13 = 1.5;          // 对照：没有花括号就没有窄化限制（5.2.2.2）
```

explicit 的三种情况（后两行和 12.2.7 的 E35 同类，圆括号和等号都不让 explicit 参与，因为 5.2.2.1 按拷贝初始化考虑用户定义转换）：

```cpp
struct E { explicit E(int); };
const E& u2 = {1};   // error: 拷贝列表初始化选中 explicit 构造函数
const E& u3(1);      // error: 圆括号：走 5.2.2.1，按拷贝初始化考虑，explicit 不参与
const E& u4 = 1;     // error: 同 u3（同 E35）
```

第四种写法，按两个版本的字面应该合法，但 g++ 和 clang 不一致，所以不进自动核对：

```cpp nocheck
struct E { explicit E(int); };
const E& u1{1};   // N4140 /3.6、N4659 /3.9：合法（引用的直接列表初始化 → 临时 E 直接列表初始化 → explicit 构造函数可选）
                  // g++ 11.4：4 个 -std 都拒绝（当拷贝列表初始化处理）；clang 14：4 个 -std 都接受
```

#### 14.8.3 传参和默认实参

[dcl.init.ref]/2（12.2.1 引过）说传参是初始化。每个形参用对应的实参表达式初始化，规则和 `T& r = e;` 完全一样，只是初始化表达式换成了实参。**最常踩的是转发**：函数里的 rvalue 引用形参有名字，是 lvalue，传给下一个要 `T&&` 的函数得 `std::move`。

```cpp
#include <utility>
int x = 0;
void lv(int&);
void clv(const int&);
void rv(int&&);

void t1() {
  lv(x);                  // 5.1.1（直接）
  lv(1);                  // error: 非 const lvalue 引用不能绑 prvalue
  clv(1);                 // prvalue：C++14 5.2.2.2；C++17 5.2.1.1
  rv(1);                  // 同上
  rv(x);                  // error: lvalue 不能绑 rvalue 引用
  rv(std::move(x));       // 5.2.1.1（直接）：xvalue
}

void t2(int&& p) {
  rv(p);                  // error: p 有名字，是 lvalue（14.2）
  rv(std::move(p));       // 5.2.1.1（直接）
  lv(p);                  // 5.1.1（直接）：lvalue 引用可以绑它
  clv(p);                 // 5.1.1（直接）
}

void t3(int& p) {
  rv(p);                  // error: p 是引用变量，作为表达式是 lvalue
}
```

默认实参也是初始化，规则是：

**原文**（N4140 [dcl.fct.default]/5 第一句；N4659 同，只差末尾的交叉引用）：

> The default argument has the same semantic constraints as the initializer in a declaration of a variable of the parameter type, using the copy-initialization semantics ([dcl.init]).

**译**：默认实参与“声明一个形参类型的变量时的初始化器”有相同的语义约束，使用拷贝初始化的语义（[dcl.init]）。

```cpp
void d1(const int& = 1);  // prvalue：C++14 5.2.2.2；C++17 5.2.1.1
void d2(int& = 1);        // error: 非 const lvalue 引用不能绑 prvalue，声明处就报错
void d3(int&& = 1);       // 同 d1
```

#### 14.8.4 返回语句

**原文**（N4140 [stmt.return]/2，节选）：

> The value of the expression is implicitly converted to the return type of the function in which it appears.

**译**：表达式的值被隐式转换成它所在函数的返回类型。

“隐式转换”的意思由 [conv]/3 定义：

**原文**（[conv]/3，N4140 和 N4659 逐字相同）：

> An expression e can be implicitly converted to a type T if and only if the declaration T t=e; is well-formed, for some invented temporary variable t ([dcl.init]).

**译**：表达式 e 可以隐式转换成类型 T，当且仅当声明 `T t=e;` 合法，其中 t 是虚构的临时变量（[dcl.init]）。

所以返回类型是 `T&` 时，“隐式转换”就是做 `T& t = 操作数;`，也就是引用初始化。

**原文**（N4659 [stmt.return]/2，节选）：

> A return statement with any other operand shall be used only in a function whose return type is not cv void; the return statement initializes the glvalue result or prvalue result object of the (explicit or implicit) function call by copy-initialization from the operand.

**译**：★ 带其他操作数的 return 语句只能用在返回类型不是 cv void 的函数里；return 语句用操作数，通过拷贝初始化，来初始化这次（显式或隐式的）函数调用的 glvalue 结果或 prvalue 结果对象。（C++14 说“隐式转换成返回类型”，C++17 改成“拷贝初始化函数调用的结果”，是 P0135R1 一路的说法；对引用返回类型，两个版本都是用操作数初始化那个引用。）

返回引用的函数，`return` 就是一次引用初始化，初始化表达式是 `return` 后面的操作数。**悬空引用是这里最容易出的事故**：绑到返回值上的临时对象不延长生存期。[class.temporary] 里“引用绑定到临时对象”的那一段，两个版本都完整列出来，14.8.5 还要用：

**原文**（N4140 [class.temporary]/5，引言和四个例外）：

> The second context is when a reference is bound to a temporary.[117] The temporary to which the reference is bound or the temporary that is the complete object of a subobject to which the reference is bound persists for the lifetime of the reference except:
>
> (5.1) A temporary bound to a reference member in a constructor's ctor-initializer ([class.base.init]) persists until the constructor exits.
>
> (5.2) A temporary bound to a reference parameter in a function call ([expr.call]) persists until the completion of the full-expression containing the call.
>
> (5.3) The lifetime of a temporary bound to the returned value in a function return statement ([stmt.return]) is not extended; the temporary is destroyed at the end of the full-expression in the return statement.
>
> (5.4) A temporary bound to a reference in a new-initializer ([expr.new]) persists until the completion of the full-expression containing the new-initializer.
>
> [ Note: This may introduce a dangling reference, and implementations are encouraged to issue a warning in such a case. — end note ]

**译**：第二种情况是引用绑定到临时对象[117]。引用所绑定的临时对象，或者引用所绑定的子对象所属的完整对象的那个临时对象，在引用的生存期内一直存在，但有下面几个例外：(5.1) 绑定到构造函数 ctor-initializer 里引用成员上的临时对象，存在到构造函数退出。(5.2) 绑定到函数调用中引用形参上的临时对象，存在到包含该调用的完整表达式结束。(5.3) 绑定到函数 return 语句返回值上的临时对象，生存期不延长；这个临时对象在 return 语句所在的完整表达式结束时销毁。(5.4) 绑定到 new-initializer 里引用上的临时对象，存在到包含该 new-initializer 的完整表达式结束。[注：这可能产生悬空引用，鼓励实现在这种情况下给出警告。]

**原文**（N4659 [class.temporary]/6，引言和三个例外）：

> The third context is when a reference is bound to a temporary.[116] The temporary to which the reference is bound or the temporary that is the complete object of a subobject to which the reference is bound persists for the lifetime of the reference except:
>
> (6.1) A temporary object bound to a reference parameter in a function call persists until the completion of the full-expression containing the call.
>
> (6.2) The lifetime of a temporary bound to the returned value in a function return statement is not extended; the temporary is destroyed at the end of the full-expression in the return statement.
>
> (6.3) A temporary bound to a reference in a new-initializer persists until the completion of the full-expression containing the new-initializer.
>
> [ Note: This may introduce a dangling reference, and implementations are encouraged to issue a warning in such a case. — end note ]

**译**：第三种情况是引用绑定到临时对象[116]。……引言逐字同 N4140，只是“第二种”改成“第三种”（前面的情形多了一种）。(6.1) 意思同 N4140 的 5.2。(6.2) 同 5.3。(6.3) 同 5.4，包括那条 Note。★ **N4140 的 5.1 没有了**：它被 CWG 1696 删掉，换成 [class.base.init] 里的病态规则（14.8.5）。

```cpp
#include <utility>
int& f1(int& p)        { return p; }                // 5.1.1（直接）：p 是 lvalue
int& f2()              { return 1; }                // error: 非 const lvalue 引用不能绑 prvalue
const int& f3()        { return 1; }                // 能编译，但返回的是悬空引用：临时 int 在 return 语句结束时销毁（5.3/6.2）
int&& f4(int&& p)      { return p; }                // error: p 有名字，是 lvalue
int&& f5(int&& p)      { return std::move(p); }     // 5.2.1.1（直接）：xvalue
int& f6(int&& p)       { return p; }                // 5.1.1（直接）：lvalue 引用绑 lvalue p
const long& f7(int& p) { return p; }                // 能编译，但悬空：int→long 造了临时 long，return 语句结束时销毁
int& f8(const int& p)  { return p; }                // error: 丢掉 const
```

`f3`、`f7` 在 g++ 和 clang 里打开 `-Wall -Wextra` 都会警告（g++ `-Wreturn-local-addr`，clang `-Wreturn-stack-address`）。`f7` 就是 14.3 里 `const long& r5 = r1;` 的返回版：“用 `int&` 初始化 `const long&`”造了副本，副本在函数返回时没了。

#### 14.8.5 引用成员：mem-initializer、聚合、默认成员初始化器

引用成员有三种初始化方式。

**mem-initializer**（构造函数的初始化列表）。**原文**（N4140 [class.base.init]/7 第一句；N4659 同，后面多一个例子）：

> The expression-list or braced-init-list in a mem-initializer is used to initialize the designated subobject (or, in the case of a delegating constructor, the complete class object) according to the initialization rules of [dcl.init] for direct-initialization.

**译**：mem-initializer 里的表达式列表或花括号初始化列表，按 [dcl.init] 里直接初始化的规则，用来初始化指定的子对象（如果是委托构造函数，则是整个类对象）。

**聚合初始化。** **原文**（N4140 [dcl.init.aggr]/2）：

> When an aggregate is initialized by an initializer list, as specified in [dcl.init.list], the elements of the initializer list are taken as initializers for the members of the aggregate, in increasing subscript or member order. Each member is copy-initialized from the corresponding initializer-clause. If the initializer-clause is an expression and a narrowing conversion ([dcl.init.list]) is required to convert the expression, the program is ill-formed. [ Note: If an initializer-clause is itself an initializer list, the member is list-initialized, which will result in a recursive application of the rules in this section if the member is an aggregate. — end note ]

**译**：用初始化列表初始化聚合时（见 [dcl.init.list]），初始化列表的元素依次作为聚合各成员的初始化器，按下标或成员的递增顺序。每个成员用对应的 initializer-clause 做拷贝初始化。如果 initializer-clause 是表达式，并且转换它需要窄化转换（[dcl.init.list]），程序病态。[注：如果某个 initializer-clause 本身是初始化列表，则该成员做列表初始化；如果该成员本身是聚合，就递归应用本节的规则。]

**原文**（N4659 [dcl.init.aggr]/3）：

> When an aggregate is initialized by an initializer list as specified in [dcl.init.list], the elements of the initializer list are taken as initializers for the elements of the aggregate, in order. Each element is copy-initialized from the corresponding initializer-clause. If the initializer-clause is an expression and a narrowing conversion is required to convert the expression, the program is ill-formed. [ Note: If an initializer-clause is itself an initializer list, the element is list-initialized, which will result in a recursive application of the rules in this section if the element is an aggregate. — end note ]

**译**：★ 只有措辞变了：“成员”改成“元素”（因为数组元素也算），没有“按下标或成员的递增顺序”，其余意思相同。

先看两种方式里一定合法、实测 8 种组合一致的例子：

```cpp
#include <utility>
int x = 0;

struct M1 { int& r;       M1(int& p)  : r(p) { } };               // 5.1.1（直接）：p 是 lvalue，r 绑到调用者传进来的对象
struct M2 { int& r;       M2()        : r(1) { } };               // error: 非 const lvalue 引用不能绑 prvalue
struct M3 { int&& r;      M3(int&& p) : r(p) { } };               // error: p 有名字，是 lvalue
struct M4 { int&& r;      M4(int&& p) : r(std::move(p)) { } };    // 5.2.1.1（直接）：xvalue
struct M5 { int& r;       M5(int& p)  : r{p} { } };               // 花括号形式：3.5/3.8，再按 5.1.1
struct M6 { int& r;       M6(int p)   : r(p) { } };               // 能编译：r 绑到形参 p，构造函数返回后悬空（p 是 lvalue，不是临时对象）
struct M7 { const int& r; M7(int p)   : r(p) { } };               // 同 M6

struct A1 { int& r; };
struct A2 { const int& r; };
struct A3 { int&& r; };
A1 a1{x};                 // 5.1.1（直接）：聚合成员用对应的初始化子拷贝初始化
A1 a2{1};                 // error: 非 const lvalue 引用不能绑 prvalue
A2 a3{1};                 // prvalue：造临时 int 绑上去
A3 a4{1};                 // 同上
A3 a5{x};                 // error: x 是 lvalue
A3 a6{std::move(x)};      // 5.2.1.1（直接）
```

`M6`、`M7` 在 clang 里开 `-Wall -Wextra` 会警告 `-Wdangling-field`，g++ 不警告。

**引用成员绑临时对象：这是本节唯一一组 C++14 和 C++17 字面上不同的行为，都出自 CWG 1696。** 先看 mem-initializer 里：如果初始化引用成员的表达式要造临时对象（`r(1)`，或者 `const long& r` 用 `int&` 初始化），按 N4140 字面，临时对象活到构造函数退出（上面引的 5.1），合法，只是之后悬空；N4659 把它改成病态：

**原文**（N4659 [class.base.init]/8）：

> A temporary expression bound to a reference member in a mem-initializer is ill-formed.

**译**：mem-initializer 里把临时表达式绑到引用成员，程序病态。

标准原例（N4659 /8，原样）：

```cpp nocheck
struct A {
  A() : v(42) { }   // error
  const int& v;
};
```

这是 CWG 1696（2014-11 成为 DR）的改动。CWG 页面上的决议文字有四处：删掉 N4140 [class.temporary]/5.1；在 [class.base.init] 里加上面这一条（/8）；再加一条管默认成员初始化器（/11，见下）；给 [dcl.init.aggr] 加一条管聚合初始化的（/9，见下）。它是缺陷报告，按惯例追溯适用，所以按理 `-std=c++11/14` 下也应该病态。实测：clang 14 的 4 个 `-std` 都拒绝，g++ 11.4 的 4 个 `-std` 都接受，没有诊断。所以下面这两个不进自动核对：

```cpp nocheck
struct M8 { const int& r;  M8() : r(1) { } };              // N4140 字面合法；CWG 1696 之后病态。g++ 接受，clang 拒绝
struct M9 { const long& r; M9(int& p) : r(p) { } };        // 同上：p 是 int&，初始化 const long& 要造临时 long
```

**默认成员初始化器**（`= …` 写在成员声明里）。N4659 另有一条：

**原文**（N4659 [class.base.init]/11）：

> A temporary expression bound to a reference member from a default member initializer is ill-formed.

**译**：默认成员初始化器里把临时表达式绑到引用成员，程序病态。

标准原例（N4659 /11，原样）：

```cpp nocheck
struct A {
  A() = default;        // OK
  A(int v) : v(v) { }   // OK
  const int& v = 42;    // OK
};
A a1;                   // error: ill-formed binding of temporary to reference
A a2(1);                // OK, unfortunately
```

注意是“用到它”的时候才病态：`A a1;` 用了默认成员初始化器，病态；`A a2(1);` 的构造函数自己初始化了 `v`，默认成员初始化器没被用到，合法（但 `v` 绑到形参，悬空）。实测：clang 14 拒绝 `A a1;`（4 个 `-std` 都拒绝），g++ 11.4 都接受；`A a2(1);` 两家都接受。N4140 里没有这一条（CWG 1696 的另一半）。

**聚合初始化里的默认成员初始化器**，CWG 1696 加的第四处：

**原文**（N4659 [dcl.init.aggr]/9）：

> If a reference member is initialized from its default member initializer and a potentially-evaluated subexpression thereof is an aggregate initialization that would use that default member initializer, the program is ill-formed.

**译**：如果引用成员用它的默认成员初始化器初始化，并且这个默认成员初始化器里有一个潜在求值的子表达式，是会用到这个默认成员初始化器的聚合初始化，则程序病态。

标准原例（N4659 /9，原样；两个成员，所以 `A{a,a}` 才是合法的聚合初始化）：

```cpp nocheck
struct A;
extern A a;
struct A {
  const A& a1 { A{a,a} };     // OK
  const A& a2 { A{} };        // error
};
A a{a,a};                     // OK
```

实测：`-std=c++14/17/20` 下 g++ 和 clang 都拒绝 `a2` 那行，理由是“类还没定义完就要用默认成员初始化器”，不一定是靠 /9 这条；把 `a2` 那行换成合法写法，`a1` 那行两家都过。`-std=c++11` 下带默认成员初始化器的类不是聚合，整个例子不成立。这一处两家没有偏差，本节不深究。N4140 没有 /9 这一条。

#### 14.8.6 `catch` 子句

处理异常是拷贝初始化清单里的一项。`catch (T& e)` 里 `e` 是引用，用异常对象初始化：

**原文**（N4140 [except.handle]/1 的第二句；N4659 逐字相同）：

> The exception-declaration shall not denote an incomplete type, an abstract class type, or an rvalue reference type.

**译**：exception-declaration 不能表示不完整类型、抽象类类型或 rvalue 引用类型。

**原文**（N4140 [except.handle]/16；N4659 是 /15，只差括号里的交叉引用）：

> The variable declared by the exception-declaration, of type cv T or cv T&, is initialized from the exception object, of type E, as follows:
>
> - (16.1) if T is a base class of E, the variable is copy-initialized ([dcl.init]) from the corresponding base class subobject of the exception object;
> - (16.2) otherwise, the variable is copy-initialized ([dcl.init]) from the exception object.
>
> The lifetime of the variable ends when the handler exits, after the destruction of any automatic objects initialized within the handler.

**译**：exception-declaration 所声明的变量，类型是 cv T 或 cv T&，按下面的方式用类型为 E 的异常对象初始化：(16.1) 如果 T 是 E 的基类，变量由异常对象对应的基类子对象拷贝初始化（[dcl.init]）；(16.2) 否则，变量由异常对象拷贝初始化。变量的生存期在处理程序退出时结束，在处理程序内初始化的任何自动对象销毁之后。

```cpp
struct E { };
struct DE : E { };
void c1() { try { throw DE{}; } catch (E& e) { (void)e; } }          // 16.1：E 是 DE 的基类，引用绑到异常对象的 E 子对象
void c2() { try { throw DE{}; } catch (const DE& e) { (void)e; } }   // 16.2
void c3() { try { } catch (int&&) { } }                              // error: catch 的参数不能是 rvalue 引用（/1）
```

### 14.9 引用折叠与转发引用：`T&&` 为什么有时能绑 lvalue

前面的例子里，`int&&` 永远绑不了 lvalue（14.4 第三、四块）。但模板里的 `T&&`、`auto&&` 却能绑 lvalue。原因不在 [dcl.init.ref]，在这两处：引用折叠决定“引用的引用”变成什么类型，模板推导决定 `T` 是什么。折叠之后，目标引用的类型已经变了，初始化走的还是 14.4 的那张表。

**原文**（[dcl.ref]/1 的一句，N4140；N4659 只少了 decltype-specifier 后面的交叉引用）：

> Cv-qualified references are ill-formed except when the cv-qualifiers are introduced through the use of a typedef-name ([dcl.typedef], [temp.param]) or decltype-specifier ([dcl.type.simple]), in which case the cv-qualifiers are ignored.

**译**：带 cv 限定的引用是病态的，除非这些 cv 限定是通过 typedef-name（[dcl.typedef]、[temp.param]）或 decltype-specifier（[dcl.type.simple]）带进来的，这时 cv 限定被忽略。

**原文**（N4140 [dcl.ref]/6）：

> If a typedef-name ([dcl.typedef], [temp.param]) or a decltype-specifier ([dcl.type.simple]) denotes a type TR that is a reference to a type T, an attempt to create the type “lvalue reference to cv TR” creates the type “lvalue reference to T”, while an attempt to create the type “rvalue reference to cv TR” creates the type TR.

**译**：如果 typedef-name（[dcl.typedef]、[temp.param]）或 decltype-specifier（[dcl.type.simple]）表示的类型 TR 是“T 的引用”，那么试图构造“cv TR 的 lvalue 引用”，得到的是“T 的 lvalue 引用”；而试图构造“cv TR 的 rvalue 引用”，得到的是 TR。

**原文**（N4659 [dcl.ref]/6）：

> If a typedef-name ([dcl.typedef], [temp.param]) or a decltype-specifier denotes a type TR that is a reference to a type T, an attempt to create the type “lvalue reference to cv TR” creates the type “lvalue reference to T”, while an attempt to create the type “rvalue reference to cv TR” creates the type TR. [ Note: This rule is known as reference collapsing. — end note ]

**译**：★ 正文除少一个交叉引用外逐字相同。多一个 Note：这条规则叫引用折叠（reference collapsing）。

折叠的结果只有一张表：**只有“右值引用的右值引用”还是右值引用，其余都是左值引用。**

```cpp
#include <type_traits>

using LR = int&;
using RR = int&&;
static_assert(std::is_same<LR&,  int&>::value,  "");   // 左值引用 + & → int&
static_assert(std::is_same<LR&&, int&>::value,  "");   // 左值引用 + && → int&
static_assert(std::is_same<RR&,  int&>::value,  "");   // 右值引用 + & → int&
static_assert(std::is_same<RR&&, int&&>::value, "");   // 只有这一种得到 int&&

int x = 0;
const int cx = 0;
LR&&      c1 = x;      // 5.1.1（直接）：类型是 int&，绑 lvalue
RR&       c2 = x;      // 5.1.1（直接）：类型是 int&
RR&&      c3 = x;      // error: 类型是 int&&，lvalue 不能绑
RR&&      c4 = 1;      // prvalue：C++14 5.2.2.2；C++17 5.2.1.1
const LR  c5 = x;      // 5.1.1（直接）：const 被忽略（[dcl.ref]/1），c5 的类型是 int&
const LR  c6 = cx;     // error: const 被忽略，c6 是 int&，绑不了 const int
```

**模板推导**决定 `T` 是什么：

**原文**（N4140 [temp.deduct.call]/3）：

> If P is a cv-qualified type, the top level cv-qualifiers of P's type are ignored for type deduction. If P is a reference type, the type referred to by P is used for type deduction. If P is an rvalue reference to a cv-unqualified template parameter and the argument is an lvalue, the type “lvalue reference to A” is used in place of A for type deduction.

**译**：如果 P 带 cv 限定，推导时忽略 P 的类型的顶层 cv 限定。如果 P 是引用类型，推导时使用 P 所引用的类型。如果 P 是指向不带 cv 的模板形参的 rvalue 引用，并且实参是 lvalue，则推导时用“A 的 lvalue 引用”来代替 A。

**原文**（N4659 [temp.deduct.call]/3）：

> If P is a cv-qualified type, the top-level cv-qualifiers of P's type are ignored for type deduction. If P is a reference type, the type referred to by P is used for type deduction.
>
> A forwarding reference is an rvalue reference to a cv-unqualified template parameter that does not represent a template parameter of a class template (during class template argument deduction ([over.match.class.deduct])). If P is a forwarding reference and the argument is an lvalue, the type “lvalue reference to A” is used in place of A for type deduction.

**译**：★ 前两句除了 `top level` 与 `top-level` 的连字符，逐字相同。新增术语：forwarding reference（转发引用）是指向不带 cv 的模板形参的 rvalue 引用，并且这个模板形参不是类模板的模板形参（指类模板实参推导期间）。如果 P 是转发引用，并且实参是 lvalue，则推导时用“A 的 lvalue 引用”代替 A。（C++14 里叫“指向不带 cv 的模板形参的 rvalue 引用”，没有名字；对函数模板，两个版本的行为一样。）

合起来：`template <class T> void f(T&& t)`，设实参的类型是 `U`。实参是 lvalue 时 `T` 推导成 `U&`，参数类型 `T&&` 折叠成 `U&`，**参数 `t` 是一个 lvalue 引用**，初始化走 5.1.1（直接）。实参是 rvalue 时 `T` 推导成 `U`，参数类型是 `U&&`，走 5.2.1.1（直接）。`auto&&` 的推导规则和它一样（[dcl.spec.auto] 指到 [temp.deduct.call]，我没引原文，下面用实测验证）。

```cpp
#include <type_traits>
#include <utility>

int x = 0;
int& lr = x;
int&& rr = 1;

auto&& d1 = x;              // int&
auto&& d2 = lr;             // int&
auto&& d3 = rr;             // int&：rr 的名字是 lvalue
auto&& d4 = 1;              // int&&
auto&& d5 = std::move(x);   // int&&
auto&  d6 = lr;             // int&
auto&  d7 = 1;              // error: auto& 推出 int&，不能绑 prvalue
const auto& d8 = 1;         // const int&
static_assert(std::is_same<decltype(d1), int&>::value,  "");
static_assert(std::is_same<decltype(d2), int&>::value,  "");
static_assert(std::is_same<decltype(d3), int&>::value,  "");
static_assert(std::is_same<decltype(d4), int&&>::value, "");
static_assert(std::is_same<decltype(d5), int&&>::value, "");
static_assert(std::is_same<decltype(d6), int&>::value,  "");
static_assert(std::is_same<decltype(d8), const int&>::value, "");
```

函数模板里看 `T` 到底推成了什么：

```cpp
#include <iostream>
#include <type_traits>
#include <utility>

template <class T>
void f(T&&) {
  std::cout << (std::is_lvalue_reference<T>::value ? "T=左值引用" : "T=非引用")
            << (std::is_lvalue_reference<T&&>::value ? "  参数类型=左值引用" : "  参数类型=右值引用") << '\n';
}

int main() {
  int x = 0;
  int& lr = x;
  int&& rr = 1;
  f(x);               // lvalue
  f(lr);              // lvalue（引用变量）
  f(rr);              // lvalue：rr 的名字是 lvalue
  f(1);               // prvalue
  f(std::move(x));    // xvalue
}
```

```text
T=左值引用  参数类型=左值引用
T=左值引用  参数类型=左值引用
T=左值引用  参数类型=左值引用
T=非引用  参数类型=右值引用
T=非引用  参数类型=右值引用
```

前三行都是左值引用：**实参是 `rr` 也一样，因为 `rr` 这个表达式是 lvalue**。这就是为什么转发时要用 `std::forward<T>(t)` 而不是直接写 `t`：`t` 在函数体里有名字，永远是 lvalue（`std::forward` 在库里，本文不展开）。8 种组合输出相同。

### 14.10 这批新例子里，C++14 和 C++17 的差别

结论：**本节自动核对的所有块，8 种组合（`-std=c++11/14/17/20`）的结果完全一致，没有任何一个例子因 `-std` 不同而接受或拒绝的结果不同。** 条文上有差别的地方列在下面：

| # | 例子 / 条文 | C++14（N4140） | C++17（N4659） | 接受/拒绝有没有变 |
|---|---|---|---|---|
| 1 | 标量 prvalue 初始化 const lvalue 引用或 rvalue 引用：14.4 的 `fp()`、`fcp()`、`1`，14.5 的 `&x`，14.7 的 `i++` | 5.2.2.2（间接） | 5.2.1.1（直接） | 没变（同 12.4.1） |
| 2 | 花括号初始化引用，单元素（14.8.2） | [dcl.init.list]/3.5 | /3.8，括号里写明“拷贝列表初始化按拷贝初始化、直接列表初始化按直接初始化” | 没变 |
| 3 | 花括号初始化引用，造临时对象（14.8.2） | /3.6：prvalue 临时对象做列表初始化，引用绑定到它 | /3.9：prvalue 初始化它的结果对象，再直接初始化引用 | 没变（P0135R1 的 prvalue 说法） |
| 4 | [dcl.init]/17.1 | “花括号初始化列表” | 加上“或 `= 花括号初始化列表`” | 没变 |
| 5 | return 语句（14.8.4） | [stmt.return]/2：隐式转换成返回类型 | [stmt.return]/2：拷贝初始化函数调用的结果 | 没变 |
| 6 | mem-initializer 把临时对象绑到引用成员（14.8.5） | [class.temporary]/5.1：合法，临时对象活到构造函数退出 | [class.base.init]/8：病态 | **字面上变了**：CWG 1696，2014-11 成为 DR，追溯适用；g++ 11.4 不照办 |
| 7 | 默认成员初始化器把临时对象绑到引用成员（14.8.5） | 没有专门规定 | [class.base.init]/11：用到时病态 | 同上（CWG 1696 的另一半） |
| 8 | 引用成员的默认成员初始化器里，又有一次会用到该默认成员初始化器的聚合初始化（14.8.5） | 没有专门规定 | [dcl.init.aggr]/9：病态 | 同上（CWG 1696 的第四处），两家编译器都拒绝标准例里的 error 行 |
| 9 | 命名位域的 id-expression（14.2） | [expr.prim.general]/8 没提位域 | [expr.prim.id.unqual]/1：位域，引用 [dcl.struct.bind] | 本节例子没用到（结构化绑定带来的） |
| 10 | [dcl.type.simple]/4（14.2） | 四条 | 多一条：命名结构化绑定的 id-expression | 本节例子没用到 |
| 11 | [dcl.ref]/6（14.9） | 没有 Note | 加 Note：“引用折叠” | 没变 |
| 12 | [temp.deduct.call]/3（14.9） | “指向不带 cv 的模板形参的 rvalue 引用” | 起名 forwarding reference，并排除类模板实参推导里的类模板形参 | 对函数模板没变 |
| 13 | [expr]/5（14.2） | 没有 Note | 加 Note：引用生存期开始前或结束后，行为未定义 | 没变 |
| 14 | [dcl.init]/15–16（14.8.1） | `T x = a;` 一种形式；基类和成员的初始化器 | brace-or-equal-initializer 或 condition 的 `=` 形式；mem-initializer、condition 的花括号形式 | 没变 |

和第十二节的结论合起来：**C++14 到 C++17，引用初始化在条文字面上结果变了的只有两处，都是追溯适用的缺陷报告：第十二节的 CWG 1571（`const int& r3 = a`），和本节的 CWG 1696（引用成员绑临时对象）；其余都是措辞改写。**

### 14.11 没验证的、没写的、编译器偏差

**没验证的：**

1. **条款号**同 12.1：我按条文推的，编译器看不出一个例子走了哪条。
2. **“N4140 字面”的判断**（14.10 第 6 行）来自我读 N4140 [class.temporary]/5.1，没有任何编译器按 N4140 字面处理（编译器都按 DR）。
3. **14.7 表里的“依据”一栏**，条文号对着两个版本的原文核过，但除 [expr.ref]/4、[expr.call]、[expr.prim.general]/8 外没逐条引原文；类别本身是实测的。
4. **`auto&&` 的推导规则**（[dcl.spec.auto]）我没引原文，只用 `static_assert` 实测。
5. **生存期**只引了 [class.temporary] 里的例外列表，没写其余部分，也没用生存期探针实测过哪个版本的临时对象活多久。

**编译器偏差**（都不在自动核对的块里，已在正文标出）：

- **g++ 11.4**：`const E& u{1};`（E 的构造函数是 explicit）4 个 `-std` 都拒绝。按 N4140 /3.6、N4659 /3.9 的字面它合法，clang 14 接受。
- **g++ 11.4**：mem-initializer 或默认成员初始化器把临时对象绑到引用成员，不报错。按 CWG 1696 它病态，clang 14 拒绝。
- **g++ 11.4**：`const int& o{lg};`（`lg` 是 `long` 变量）只警告窄化，clang 14 报错；按 [dcl.init.list] 它是窄化，病态。所以 14.8.2 的窄化例子只用常量 `1.5`。
- 本节测过的其余例子，clang 14 和 g++ 11.4 的结果一致，也和我读出的条文一致。

**没写的：**

- 绑到引用上的临时对象活多久（只在 14.8.4、14.8.5 引了例外列表）、重载决议里给引用绑定评级。
- `static_cast`、函数式转换里的引用（14.8.1 的表里只标了“各有专门规则”）。例如 `static_cast<int&&>(x)` 能把 lvalue 变成 xvalue，靠的是 [expr.static.cast]/3，不是引用初始化。
- lambda 捕获里的引用、结构化绑定里的引用。
- `decltype(auto)`：g++ 11.4 和 clang 14 对 `decltype(auto) a = (rr);`（`rr` 是 rvalue 引用变量）推导出的类型不一致，我没去核实谁对，所以不写。
- 本节没有和第九节、第十二节去重。要去重的话我只列清单，由你动手。

## 十五、引用初始化规则从 C++11 到 C++17 的变迁：每次改了什么，为什么改

12-08 他让我删掉第十一、十三节（GPT 几则回答的核对；编号不重排，所以现在是十、十二、十四、十五），并问了四个问题：

- **a.** C++17 的 5.2.1 把标量 prvalue 也纳入进来，设计思路是什么？为什么统一成 rvalue？
- **b.** C++17 把 5.2.2.1 统一成“T1 或 T2 是类”，原因是什么？为什么这样做？
- **c.** 5.2.1.2 里“源是类类型就考虑用户定义转换”，和 5.2.2 里的转换不是一样的吗？为什么要分开，一个直接绑定、一个间接绑定？设计思路是什么？
- **d.** 从 C++11 到 C++17 的完整规则变迁史：每个变化的原因，带标准原文和翻译，必要时配例子。

本节先按时间把每个变化讲清（15.3），再用这条时间线回答 a、b、c（15.4 到 15.6），最后是一览表（15.7）。已删的第十一节里核对过的出处、第十三节里的结论，在这里按时间线重新整理，并补上 C++11 到 C++14 的一段。

### 15.1 先读这里

**四个问题的短答**（依据和例子在后面）：

1. **a：为什么把标量 prvalue 并进 5.2.1。** C++14 有两套办法让引用绑到 prvalue：类和数组的 prvalue 本身就是临时对象，直接绑定（5.2.1.1）；标量 prvalue 不是对象，要靠 5.2.2.2 在绑定时造一个临时对象再拷贝初始化。P0135 把模型改成“prvalue 只负责初始化，位置由用到它的上下文给”，也就是实质化（temporary materialization）。于是“绑引用时造临时对象”从标量专用，变成所有类型共用的唯一办法，5.2.1.1 里的“xvalue、class prvalue、array prvalue”合并成一个 “rvalue”。P0135R0 的原话是：这条规则标准里本来就有，是为非类、非数组类型的 prvalue 准备的，改后对类和非类类型“统一”了（15.4）。
2. **b：为什么 5.2.2.1 改成“T1 或 T2 是类”。** N4140 里，只有 T1 是类才走 5.2.2.1；T1 是非类、T2 是类（经转换函数）的情形落到 5.2.2.2，直接造临时对象并拷贝初始化，转换函数的结果的 cv 限定和 lvalue 属性没人检查，出现反常：`const int& ir2a = a;` 允许，`const int& ir1a = a.operator volatile int&();` 却报错（CWG 1571）。改成“T1 或 T2 是类”后，凡是可能经用户定义转换的情形都走 5.2.2.1：先选转换，再把调用的结果拿回去重新走一遍 /5，cv 限定和“右值引用不能绑 lvalue”就统一作用到这个结果上（15.5）。
3. **c：5.2.1.2 和 5.2.2.1 的转换为什么要分，直接和间接为什么分。** 两者用到的转换**不是同一批**：5.2.1.2 只看初始化器的类的转换函数，并且要求返回的东西能直接给引用绑（[over.match.ref]），引用绑到转换函数返回的那个东西本身；5.2.2.1 按“拷贝初始化一个 cv1 T1 对象”的规则选（[over.match.copy]、[over.match.conv]），候选里还有 T1 的转换构造函数，造的是新对象。直接是“别名一个现成的东西”，间接是“造一个新的临时对象”。顺序是先试直接，再试间接；而且重载决议里两者的隐式转换序列也不同（[over.ics.ref]）（15.6）。
4. **d：变迁史** 在 15.3，一览表在 15.7。

**版本和来源：**

- **C++11 = N3337，C++14 = N4140，C++17 = N4659**。条文取自草案仓库 cplusplus/draft 三个标签的 .tex 源，小条号用 timsong-cpp 网页的编号（N3337 的网页也有 5.1.1、5.2.1.1 这样的小条号）。
- **每处改动出自哪里**：用草案仓库里相应文件在两个标签之间的提交（提交标题带 CWG 编号或提案编号），再对着缺陷报告页面和提案原稿核对。本节写的提交日期是 GitHub 上显示的提交日期，不是缺陷报告通过的日期。查不到出处的，我写“没找到”。
- **缺陷报告（DR）追溯适用**：DR 通过之后，按惯例对旧标准一并适用，所以“哪一版草案里有这个改动”和“哪一版的语言行为变了”不是一回事。CWG 1571 在 2014-11 才成为 DR，N4140（2014-10）里没有，但 g++ 11.4 和 clang 14 在 `-std=c++11` 下就按它办。本节例子在 8 种组合下（两家各跑 c++11/14/17/20）接受或拒绝的结果都一致；变的是**条文怎么写、一个例子归哪一条**，几处“字面变了而编译器没变”的在 15.7 的表里单列。

**例子怎么读：**

- “直接”“间接”的用法同 12.1：按 [dcl.init.ref]/5 末句，5.1.1、5.1.2、5.2.1.1、5.2.1.2 是直接绑定，5.2.2 整条是间接绑定。
- 每个代码块先把 `error` 行全部注释掉，8 种组合必须全过；再把每条 `error` 行单独打开，8 种组合必须全失败。带输出的程序真运行，输出贴在后面。结果因编译器或 `-std` 而异的，标 `nocheck` 并写明。
- **条款号是我按条文推的**，编译器看不出一个例子走了哪条。
- 引文逐字取自网页（N4659 的网页对有些交叉引用没有显示，按网页）。缺陷报告页面和提案稿的引文也逐字取自原页；缺陷报告页面上的小节号用的是现行草案的编号（例如 9.5.4 就是 [dcl.init.ref]）。译文是我译的，术语沿用前面各节。

### 15.2 三个版本并排：改动索引

下表只列**有差别的地方**。9.10 有一张更短的同类表；本表在它的基础上加了出处，也加了相关的 [over.match.*] 和 [dcl.init.list]。N4140、N4659 的全文在 12.2、12.3。方括号里是出处，15.3 逐条讲。

| 位置 | N3337（C++11） | N4140（C++14） | N4659（C++17） |
|---|---|---|---|
| /1 | “shall be initialized by an object, or function, of type T or by an object that can be converted into a T” | 同 N3337 | “shall be initialized”，不再说用什么初始化 [P0012R1] |
| /4 reference-compatible | cv1 不少于 cv2；另有一句 “reference-compatible with added qualification” | 删掉那一句 [CWG 1401] | 加一项：T2 是 noexcept 函数，T1 是同一个（不带 noexcept 的）函数类型 [P0012R1] |
| 5.1.2 | “can be implicitly converted to an lvalue” | “can be converted to an lvalue” [CWG 1287] | 同 N4140 |
| 5.2.1.1 | xvalue、class prvalue、array prvalue 或 function lvalue | xvalue 加 “(but not a bit-field)” [CWG 1295] | “rvalue (but not a bit-field) or function lvalue” [P0135R1] |
| 5.2.1.2 | “implicitly converted to an xvalue, class prvalue, or function lvalue” | 去掉 implicitly，加 “(see [over.match.ref])” [CWG 1287] | “converted to an rvalue or function lvalue” [P0135R1；function lvalue 由编辑性提交补回] |
| 5.2.1 结尾 | “bound to the value …”，另有一句“右值引用 + lvalue-to-rvalue 转换则非良构” | 同 N3337 | 删掉那句 [CWG 1571]；改成 converted initializer，prvalue 先调 cv 再实质化，引用绑到所得 glvalue [P0135R1、GB-19] |
| 5.2.2 | 不分条：造“cv1 T1”临时对象，按非引用拷贝初始化 | 拆成 5.2.2.1（T1 是类）、5.2.2.2（T1 是非类）、5.2.2.3、5.2.2.4 [CWG 1604] | 5.2.2.1 改为“T1 或 T2 是类，且 T1 与 T2 不 reference-related”，末句改为“这次直接初始化不再考虑用户定义转换”；5.2.2.2 改为 “Otherwise”：转成 prvalue、实质化 [CWG 1571、P0135R1] |
| /5 末句 | “(i.e., creating and initializing a temporary from the initializer expression)” | 同 N3337 | “(i.e., implicitly converting the initializer expression to the underlying type of the reference)” [P0135R1] |
| [over.match.ref]/1 | “except that for copy-initialization, only the non-explicit …”；“(when [dcl.init.ref] requires an lvalue result)” | explicit 转换函数只在直接初始化时算候选 [CWG 1392]；候选条件按“正在初始化哪种引用”写 [CWG 1328] | 同 N4140（措辞改成 “reference to cv1 T”） |
| [over.match.copy]/1 | 无 | 加 Note：“indirect binding … determined in terms of a corresponding non-reference copy-initialization” [CWG 1604] | 同 N4140 |
| [dcl.init.list] 里的引用一条 | “a prvalue temporary … is list-initialized” | “copy-list-initialized or direct-list-initialized, depending on the kind of initialization for the reference” [CWG 1494] | “a prvalue … is generated … The prvalue is then used to direct-initialize the reference” [P0135R1] |

### 15.3 变迁时间线：每个变化的原文、原因、例子

每个变化按同一个格式写：改了什么（前后条文对照，原文加译文）→ 为什么（缺陷报告或提案自己的话，原文加译文）→ 例子。

#### 15.3.1 起点：C++03 到 C++11，CWG 391：class prvalue 必须直接绑定

N3337 的 5.2.1.1 里 “class prvalue” 直接绑定、不拷贝，出自 CWG 391。C++03 对“类类型的右值”的写法，就是 CWG 391 的决议里**被删掉**的那一段：

**原文**（CWG 391 页面，决议里被删掉的文字）：

> in one of the following ways (the choice is implementation-defined): The reference is bound to the object represented by the rvalue (see 7.2.1 [basic.lval]) or to a sub-object within that object. A temporary of type "cv1 T2" [sic] is created, and a constructor is called to copy the entire rvalue object into the temporary. The reference is bound to the temporary or to a sub-object within the temporary. The constructor that would be used to make the copy shall be callable whether or not the copy is actually done.

**译**：按以下方式之一绑定（选哪一种由实现定义）：引用绑定到该右值所表示的对象（见 [basic.lval]），或绑定到该对象内的子对象；或者，创建一个“cv1 T2”类型的临时对象（原页标注 [sic]），调用一个构造函数把整个右值对象拷贝进这个临时对象，引用绑定到这个临时对象或它内部的子对象。无论拷贝实际有没有做，用来做这次拷贝的构造函数都必须是可调用的。

意思是：C++03 允许实现把整个右值拷贝进一个临时对象，再绑到临时对象上，并且要求那个拷贝构造函数无论实际拷不拷都必须可调用。CWG 391 的决议把这一段整个删掉，改成引用直接绑到右值所表示的对象上。

**为什么**。页面上的 Rationale 说明了当初为什么留这个自由：

> The intention of the current wording is to provide the implementation freedom to construct an rvalue of class type at an arbitrary location and copy it zero or more times before binding any reference to it.

**译**：现行措辞的本意，是给实现留出自由：可以在任意位置构造一个类类型的右值，并在把任何引用绑定到它之前把它拷贝零次或多次。

2003-10 的会议记录还没有改的意思：

> We ended up feeling that this is just one of a number of cases of optimizations that are widely done by compilers and allowed but not required by the standard. We don't see any strong reason to require compilers to do this particular optimization.

**译**：我们最后觉得，这只是编译器广泛采用、标准允许但不要求的若干优化之一。我们看不出有什么强烈的理由要求编译器做这一项优化。

2004-03 的会议记录改了主意：

> After discussing issue 450, we found ourselves reconsidering this, and we are now inclined to make a change to require the direct binding in all cases, with no restriction on long-lived references.

**译**：讨论过 issue 450 之后，我们重新考虑了这件事，现在倾向于作一个修改：所有情形下都要求直接绑定，对生存期长的引用也不加限制。

页面上的状态是 CD1，写着 “[Voted into WP at October 2005 meeting.]”，所以 C++11（N3337）已经是新写法。

**例子。** 拷贝构造函数私有（C++03 要求它可调用）：

```cpp nocheck
struct N { N() {} private: N(const N&); };   // 拷贝构造函数私有，只声明
const N& r = N();
```

C++03 病态，C++11 起合法。实测：clang 14 在 `-std=c++98`、`-std=c++03` 加 `-pedantic-errors` 时报 `C++98 requires an accessible copy constructor for class 'N' when binding a reference to a temporary; was private`；只加 `-pedantic` 是警告（`-Wbind-to-temporary-copy`），什么选项都不加没有提示。g++ 11.4 在 `-std=c++98`、`-std=c++03` 加 `-pedantic-errors` 下都通过，在 `-std=c++98` 下加 `-pedantic -Wall -Wextra` 也没有任何提示（它在 C++98/03 模式下也不要求拷贝构造函数可访问）。`-std=c++11` 起两家都不报。所以上面这个块不进自动核对。

C++11 起，拷贝、移动构造函数都 `= delete` 也合法：

```cpp
struct N { N() {} N(const N&) = delete; N(N&&) = delete; };

const N& r1 = N();     // 5.2.1.1：class prvalue 直接绑定，不需要拷贝、移动构造函数
N&& r2 = N();          // 同上
```

#### 15.3.2 C++11 到 C++14（N3337 到 N4140）

N3337（2012-01）到 N4140（2014-10）之间，[dcl.init.ref] 及相关条文的改动，用草案仓库里相应文件的提交核对（提交标题都带 CWG 编号）：

- ① CWG 1295：`9206eec93`（2012-02）。
- ② CWG 1401：`19899488a`（2012-11）。
- ③ CWG 1392：`fd7c98bd5`（2012-11）；CWG 1328：`0eb790db7`（2013-05）。
- ④ CWG 1287：`8aeadddf5`（2013-10）。
- ⑤ CWG 1494：`cb61c9b43`（2013-05）。
- ⑥ CWG 1604：`5e4389db4`（2014-02），后续修正 `4d392eef0`。

##### ① CWG 1295：位域的 xvalue 不能直接绑定

**原文**（N3337 [dcl.init.ref]/5.2.1.1）：

> (5.2.1.1) is an xvalue, class prvalue, array prvalue or function lvalue and “cv1 T1” is reference-compatible with “cv2 T2”, or

**译**：(5.2.1.1) 是 xvalue、class prvalue、数组 prvalue 或函数 lvalue，并且“cv1 T1”与“cv2 T2”reference-compatible，或者

**原文**（N4140 [dcl.init.ref]/5.2.1.1）：

> (5.2.1.1) is an xvalue (but not a bit-field), class prvalue, array prvalue or function lvalue and “cv1 T1” is reference-compatible with “cv2 T2”, or

**译**：(5.2.1.1) 是 xvalue（但不是位域）、class prvalue、数组 prvalue 或函数 lvalue，并且“cv1 T1”与“cv2 T2”reference-compatible，或者

**为什么**：

> According to 9.5.4 [dcl.init.ref] paragraph 5, ref is bound to the bit-field xvalue.

**译**：按 [dcl.init.ref] 第 5 段，ref 绑定到这个位域 xvalue。

引用不能直接绑到位域（[dcl.ref] 的 Note 也这么说），所以这句字面本身说不通。修改把位域 xvalue 排除出 5.2.1.1，落到 5.2.2，造一个临时对象；lvalue 的位域 5.1.1 早就排除了。页面状态 CD3，“Voted into the WP at the February, 2012 meeting; moved to DR at the October, 2012 meeting.”。

**例子**：位域 xvalue 绑 const 引用，之后改位域，看引用有没有跟着变：

```cpp
#include <cstdio>

struct X { unsigned bitfield : 4; };

int main() {
  X x = {1};
  unsigned const& ref = static_cast<X&&>(x).bitfield;   // 位域 xvalue 被 5.2.1.1 排除，造临时对象
  x.bitfield = 2;
  std::printf("%u\n", ref);
}
```

```text
1
```

输出 `1`：`ref` 是副本，不是位域的别名；8 种组合输出相同。

##### ② CWG 1401：删掉没人用的术语

**原文**（N3337 [dcl.init.ref]/4，N4140 已删）：

> For purposes of overload resolution, cases for which cv1 is greater cv-qualification than cv2 are identified as reference-compatible with added qualification (see [over.ics.rank]).

**译**：为了重载决议，cv1 的 cv 限定多于 cv2 的情形，称为 reference-compatible with added qualification（见 [over.ics.rank]）。

同时删掉的还有 N3337 [over.ics.ref]/5：

**原文**（N3337 [over.ics.ref]/5，N4140 已删）：

> The binding of a reference to an expression that is reference-compatible with added qualification influences the rank of a standard conversion; see [over.ics.rank] and [dcl.init.ref].

**译**：把引用绑定到一个与它 reference-compatible with added qualification 的表达式，会影响一个标准转换的等级；见 [over.ics.rank] 和 [dcl.init.ref]。

**为什么**。这个缺陷报告原本的问题是 reference-compatible 不包括“相似类型”更深层的 cv 增加：

> The definition of reference-compatible types in 9.5.4 [dcl.init.ref] paragraph 4 allows the types to differ in top-level cv-qualification, but it does not encompass the deeper added cv-qualification permitted for “similar types” (7.3.6 [conv.qual]). This seems surprising and could lead to errors resulting from the fact that the reference will be bound to a temporary and not to the original object in the initializer.

**译**：[dcl.init.ref] 第 4 段对 reference-compatible 的定义，允许两个类型在顶层 cv 限定上不同，却没有包括“相似类型”（[conv.qual]）所允许的更深层的 cv 增加。这看起来出人意料，而且会导致错误，因为引用会绑到一个临时对象上，而不是初始化器里的原对象。

最后没有做实质修改，只删了那个术语：

> CWG decided not to make a substantive change for this issue, but the investigation discovered that the term defined by these two citations is not actually used and could be removed.

**译**：CWG 决定对这个问题不做实质性修改，但调查中发现，这两处引文定义的那个术语其实没有被使用，可以删掉。

没有例子：行为没有变化。原来的问题（“相似类型”）要到 CWG 2352 才解决，见 15.3.4。

##### ③ CWG 1392 和 CWG 1328：[over.match.ref] 里怎么选候选转换函数

5.1.2、5.2.1.2 说“能转换成……”，转换用的是 [over.match.ref]。N3337 到 N4140，它的 1.1 改了两处：explicit 转换函数的处理（CWG 1392），候选条件的写法（CWG 1328）。

**原文**（N3337 [over.match.ref]/1.1）：

> (1.1) The conversion functions of S and its base classes are considered, except that for copy-initialization, only the non-explicit conversion functions are considered. Those that are not hidden within S and yield type “lvalue reference to cv2 T2” (when [dcl.init.ref] requires an lvalue result) or “cv2 T2” or “rvalue reference to cv2 T2” (when [dcl.init.ref] requires an rvalue result), where “cv1 T” is reference-compatible ([dcl.init.ref]) with “cv2 T2”, are candidate functions.

**译**：(1.1) 考虑 S 及其基类的转换函数，但对拷贝初始化只考虑非 explicit 的转换函数。那些没有被 S 里的名字隐藏、并且返回类型是“cv2 T2 的 lvalue 引用”（当 [dcl.init.ref] 要求 lvalue 结果时），或“cv2 T2”或“cv2 T2 的 rvalue 引用”（当 [dcl.init.ref] 要求 rvalue 结果时），并且“cv1 T”与“cv2 T2”reference-compatible（[dcl.init.ref]）的转换函数，是候选函数。

**原文**（N4140 [over.match.ref]/1.1）：

> (1.1) The conversion functions of S and its base classes are considered. Those non-explicit conversion functions that are not hidden within S and yield type “lvalue reference to cv2 T2” (when initializing an lvalue reference or an rvalue reference to function) or “cv2 T2” or “rvalue reference to cv2 T2” (when initializing an rvalue reference or an lvalue reference to function), where “cv1 T” is reference-compatible ([dcl.init.ref]) with “cv2 T2”, are candidate functions. For direct-initialization, those explicit conversion functions that are not hidden within S and yield type “lvalue reference to cv2 T2” or “cv2 T2” or “rvalue reference to cv2 T2,” respectively, where T2 is the same type as T or can be converted to type T with a qualification conversion ([conv.qual]), are also candidate functions.

**译**：(1.1) 考虑 S 及其基类的转换函数。那些非 explicit、没有被 S 里的名字隐藏、并且返回类型是“cv2 T2 的 lvalue 引用”（当初始化的是 lvalue 引用，或函数的 rvalue 引用时），或“cv2 T2”或“cv2 T2 的 rvalue 引用”（当初始化的是 rvalue 引用，或函数的 lvalue 引用时），并且“cv1 T”与“cv2 T2”reference-compatible（[dcl.init.ref]）的转换函数，是候选函数。对直接初始化，那些没有被 S 里的名字隐藏、返回类型相应地是“cv2 T2 的 lvalue 引用”“cv2 T2”或“cv2 T2 的 rvalue 引用”，并且 T2 与 T 是同一类型、或能经限定转换（[conv.qual]）变成类型 T 的 explicit 转换函数，也是候选函数。

**为什么（CWG 1392）**：[over.match.conv]（非引用的初始化）里，直接初始化时，explicit 转换函数只有返回类型是 T、或能经限定转换变成 T 的才算候选；[over.match.ref] 原来对 explicit 转换函数没有这个限制，只要求 reference-compatible：

> By contrast, 12.2.2.7 [over.match.ref], dealing with reference binding, requires only that the type returned be reference-compatible with the target, permitting both qualification conversions and derived-to-base conversions. This discrepancy is presumably unintentional.

**译**：相比之下，处理引用绑定的 [over.match.ref] 只要求返回的类型与目标 reference-compatible，既允许限定转换，也允许派生类到基类的转换。这个差异大概是无意的。

**为什么（CWG 1328）**：

> According to 12.2.2.7 [over.match.ref] paragraph 1, the determination of the candidate functions is based on whether 9.5.4 [dcl.init.ref] requires an lvalue result or an rvalue result. It is not sufficiently clear exactly what this means, particularly with respect to function lvalues and rvalues.

**译**：按 [over.match.ref] 第 1 段，候选函数的确定取决于 [dcl.init.ref] 要求的是 lvalue 结果还是 rvalue 结果。这到底是什么意思说得不够清楚，尤其是涉及函数的 lvalue 和 rvalue 的时候。

**例子**：explicit 转换函数，直接初始化和拷贝初始化不同；explicit 且要派生类到基类的转换，也不收：

```cpp
struct A {}; struct B : A {};
struct E { explicit operator int&(); };      // explicit
struct S { explicit operator B&(); };        // explicit，返回派生类的 lvalue
struct S2 { operator B&(); };                // 非 explicit
E e; S s; S2 s2;

int& r1 = e;      // error: 拷贝初始化，explicit 转换函数不是候选
int& r2(e);       // 合法：直接初始化，explicit 转换函数也是候选
A& r3(s);         // error: explicit 的只收“T2 与 T 同类型，或能经限定转换变成 T”，B 到 A 是派生类到基类
A& r4(s2);        // 合法：非 explicit 的只要求 reference-compatible，派生类到基类也行
```

CWG 1328 还给 [over.match.best] 加了一条决胜规则（现在的 /1.5）和一个标准例子，正是“候选条件按正在初始化哪种引用来选”的用处：函数类型的引用，lvalue 引用选返回 lvalue 引用的转换函数，rvalue 引用选返回 rvalue 引用的。下面是这个标准例子（[over.match.best]/1.5 的例子，N4140、N4659 都有，N3337 没有），我补了函数体让它能运行：

```cpp nocheck
#include <cstdio>

int fn() { return 0; }
typedef int Fn();

template <class T> struct A {
  operator T&()  { std::puts("#1"); return fn; }
  operator T&&() { std::puts("#2"); return static_cast<T&&>(fn); }
};

int main() {
  A<Fn> a;
  Fn& lf = a;       // 标准例子的注释：调 #1
  Fn&& rf = a;      // 标准例子的注释：调 #2
  (void)lf; (void)rf;
}
```

```text
#1
#2
```

输出是 g++ 11.4 的（4 个 `-std` 都过）。clang 14 在 4 个 `-std` 下都对 `Fn&& rf = a;` 报 `reference initialization of type 'Fn &&' (aka 'int (&&)()') with initializer of type 'A<Fn>' (aka 'A<int ()>') is ambiguous`，与标准例子的注释不符，是 clang 14 的偏差，所以这个块不进自动核对。

##### ④ CWG 1287：去掉 5.1.2、5.2.1.2 里的 “implicitly”

**原文**（N3337 [dcl.init.ref]/5.1.2）：

> (5.1.2) has a class type (i.e., T2 is a class type), where T1 is not reference-related to T2, and can be implicitly converted to an lvalue of type “cv3 T3,” where “cv1 T1” is reference-compatible with “cv3 T3”[106] (this conversion is selected by enumerating the applicable conversion functions ([over.match.ref]) and choosing the best one through overload resolution ([over.match])),

**译**：(5.1.2) 具有类类型（即 T2 是类类型），T1 与 T2 不 reference-related，并且能被隐式转换成类型为“cv3 T3”的 lvalue，且“cv1 T1”与“cv3 T3”reference-compatible[106]（这个转换是这样选的：枚举适用的转换函数（[over.match.ref]），再通过重载决议选出最好的一个（[over.match]）），

**原文**（N4140 [dcl.init.ref]/5.1.2）：

> (5.1.2) has a class type (i.e., T2 is a class type), where T1 is not reference-related to T2, and can be converted to an lvalue of type “cv3 T3,” where “cv1 T1” is reference-compatible with “cv3 T3”[107] (this conversion is selected by enumerating the applicable conversion functions ([over.match.ref]) and choosing the best one through overload resolution ([over.match])),

**译**：(5.1.2) 具有类类型（即 T2 是类类型），T1 与 T2 不 reference-related，并且能被转换成类型为“cv3 T3”的 lvalue，且“cv1 T1”与“cv3 T3”reference-compatible[107]（这个转换是这样选的：枚举适用的转换函数（[over.match.ref]），再通过重载决议选出最好的一个（[over.match]）），

5.2.1.2 同样去掉 “implicitly”，并加上 “(see [over.match.ref])”：

**原文**（N3337 [dcl.init.ref]/5.2.1.2）：

> (5.2.1.2) has a class type (i.e., T2 is a class type), where T1 is not reference-related to T2, and can be implicitly converted to an xvalue, class prvalue, or function lvalue of type “cv3 T3”, where “cv1 T1” is reference-compatible with “cv3 T3”,

**译**：(5.2.1.2) 具有类类型（即 T2 是类类型），T1 与 T2 不 reference-related，并且能被隐式转换成类型为“cv3 T3”的 xvalue、class prvalue 或函数 lvalue，且“cv1 T1”与“cv3 T3”reference-compatible，

**原文**（N4140 [dcl.init.ref]/5.2.1.2）：

> (5.2.1.2) has a class type (i.e., T2 is a class type), where T1 is not reference-related to T2, and can be converted to an xvalue, class prvalue, or function lvalue of type “cv3 T3”, where “cv1 T1” is reference-compatible with “cv3 T3” (see [over.match.ref]),

**译**：(5.2.1.2) 具有类类型（即 T2 是类类型），T1 与 T2 不 reference-related，并且能被转换成类型为“cv3 T3”的 xvalue、class prvalue 或函数 lvalue，且“cv1 T1”与“cv3 T3”reference-compatible（见 [over.match.ref]），

**为什么**：

> In 9.5.5 [dcl.init.list] paragraph 5, both the cases in which a reference can be bound to the result of a conversion function use the phrase “can be implicitly converted to...” This is confusing, as it could be read as excluding explicit conversion functions. However, that appears not to be the intent, as 12.2.2.7 [over.match.ref], which is cited in these cases, allows explicit conversion functions for direct-initialization.

**译**：在 [dcl.init.list]（原页这里写的是 [dcl.init.list]，按上下文，也按页面自己的小节标题，应是 [dcl.init.ref]）第 5 段里，两处“引用可以绑定到转换函数的结果”的情形，用的都是“can be implicitly converted to...”这个说法。这容易让人困惑，因为它可以被读成排除 explicit 转换函数。但这似乎不是本意，因为这两处引用的 [over.match.ref] 对直接初始化是允许 explicit 转换函数的。

没有单独的例子：行为没有变，③ 里的 `int& r2(e);` 就是这件事。

##### ⑤ CWG 1494：花括号初始化引用时，临时对象是哪一种列表初始化

**原文**（N3337 [dcl.init.list]/3.5）：

> Otherwise, if T is a reference type, a prvalue temporary of the type referenced by T is list-initialized, and the reference is bound to that temporary.

**译**：(3.5) 否则，如果 T 是引用类型，则对 T 所引用类型的一个 prvalue 临时对象做列表初始化，引用绑定到这个临时对象。

**原文**（N4140 [dcl.init.list]/3.6）：

> Otherwise, if T is a reference type, a prvalue temporary of the type referenced by T is copy-list-initialized or direct-list-initialized, depending on the kind of initialization for the reference, and the reference is bound to that temporary.

**译**：(3.6) 否则，如果 T 是引用类型，则对 T 所引用类型的一个 prvalue 临时对象做 copy-list-initialization 或 direct-list-initialization（取决于对引用做的是哪一种初始化），引用绑定到这个临时对象。

**为什么**：

> This does not say whether the initialization of the temporary is direct-list-initialization, copy-list-initialization, or the same kind of list-initialization as the top-level initialization.

**译**：这没有说明临时对象的初始化是 direct-list-initialization、copy-list-initialization，还是与最外层初始化同一种列表初始化。

这一条会改变 explicit 构造函数的结果。`= {…}` 是拷贝列表初始化：

```cpp
struct E { explicit E(int); };

const E& v = {1};     // error: 拷贝列表初始化，不能选 explicit 构造函数
```

`const E& u{1};` 是直接列表初始化，按 N4140 3.6、N4659 3.9 合法，实测 g++ 11.4 和 clang 14 不一致（14.8.2 讲过）：

```cpp nocheck
const E& u{1};        // 标准：合法。g++ 11.4：4 个 -std 都拒绝；clang 14：4 个 -std 都接受
```

##### ⑥ CWG 1604：拆开 5.2.2，转换的结果直接初始化引用

**原文**（N3337 [dcl.init.ref]/5.2.2）：

> (5.2.2) Otherwise, a temporary of type “cv1 T1” is created and initialized from the initializer expression using the rules for a non-reference copy-initialization ([dcl.init]). The reference is then bound to the temporary. If T1 is reference-related to T2, cv1 shall be the same cv-qualification as, or greater cv-qualification than, cv2. If T1 is reference-related to T2 and the reference is an rvalue reference, the initializer expression shall not be an lvalue.

**译**：(5.2.2) 否则，创建一个“cv1 T1”类型的临时对象，用初始化表达式按非引用拷贝初始化的规则（[dcl.init]）初始化它，然后把引用绑定到这个临时对象。如果 T1 与 T2 reference-related，cv1 必须与 cv2 的 cv 限定相同或更多。如果 T1 与 T2 reference-related 并且引用是 rvalue 引用，初始化表达式不能是 lvalue。

**原文**（N4140 [dcl.init.ref]/5.2.2）：

> (5.2.2) Otherwise:
>
> - (5.2.2.1) If T1 is a class type, user-defined conversions are considered using the rules for copy-initialization of an object of type “cv1 T1” by user-defined conversion ([dcl.init], [over.match.copy]); the program is ill-formed if the corresponding non-reference copy-initialization would be ill-formed. The result of the call to the conversion function, as described for the non-reference copy-initialization, is then used to direct-initialize the reference. The program is ill-formed if the direct-initialization does not result in a direct binding or if it involves a user-defined conversion.
> - (5.2.2.2) If T1 is a non-class type, a temporary of type “cv1 T1” is created and copy-initialized ([dcl.init]) from the initializer expression. The reference is then bound to the temporary.
>
> If T1 is reference-related to T2:
>
> - (5.2.2.3) cv1 shall be the same cv-qualification as, or greater cv-qualification than, cv2; and
> - (5.2.2.4) if the reference is an rvalue reference, the initializer expression shall not be an lvalue.

**译**：(5.2.2) 否则：(5.2.2.1) 如果 T1 是类类型，则按“用用户定义转换拷贝初始化一个 cv1 T1 类型的对象”的规则（[dcl.init]、[over.match.copy]）考虑用户定义转换；如果对应的非引用拷贝初始化是病态的，则程序病态。对转换函数的调用结果（如同非引用拷贝初始化里描述的那样）随后被用来直接初始化这个引用。如果这次直接初始化没有产生直接绑定，或者涉及用户定义转换，则程序病态。(5.2.2.2) 如果 T1 是非类类型，则创建一个“cv1 T1”类型的临时对象，并用初始化表达式拷贝初始化（[dcl.init]）它，引用随后绑定到这个临时对象。如果 T1 与 T2 reference-related：(5.2.2.3) cv1 必须与 cv2 的 cv 限定相同或更多；并且 (5.2.2.4) 如果引用是 rvalue 引用，初始化表达式不能是 lvalue。

同时在 [over.match.copy]/1 加了一条 Note，管这条路径叫“间接绑定”：

**原文**（N4140 [over.match.copy]/1 里的 Note）：

> [ Note: The conversion performed for indirect binding to a reference to a possibly cv-qualified class type is determined in terms of a corresponding non-reference copy-initialization. — end note ]

**译**：[注：为绑定到（可能带 cv 的）类类型引用而做的间接绑定，所执行的转换按对应的非引用拷贝初始化来确定。]

**为什么**。CWG 1604 页面指出，N3337 的“按非引用拷贝初始化的规则造临时对象”，按字面要造两个临时对象：

> the specification requires creation of a temporary X(0), copying that tempoary to another temporary (subject to copy elision), and binding the reference to that second temporary. In the example above, because the copy constructor is deleted, the example is ill-formed, although current implementations fail to diagnose it as an error.

**译**：规范要求创建一个临时对象 X(0)，把它拷贝到另一个临时对象（可以做拷贝消除），再把引用绑定到第二个临时对象。在上面的例子里，因为拷贝构造函数被删除，这个例子是病态的，尽管现有的实现并没有把它诊断成错误。

（页面上的 X 是 `struct X { X(int) {} X(X const &) = delete; };`，例子是 `X const &x = 0;`。）拆出 5.2.2.1 以后，“转换的结果”直接初始化引用，不再有第二个临时对象，所以拷贝、移动构造函数被删也行。页面状态 C++14，“Moved to DR at the February, 2014 meeting.”。

**例子**：拷贝、移动构造函数都被删，三种写法都合法（rvalue 引用同一条）：

```cpp
struct C1 { C1(int) {} C1(const C1&) = delete; C1(C1&&) = delete; };

const C1& r1 = 42;      // 5.2.2.1：C1(int) 造出结果，结果直接初始化引用，没有第二个对象
const C1& r2(42);       // 圆括号，同一条
C1&& r3 = 42;           // rvalue 引用，同一条
```

把调用数出来：关掉复制消除（`-fno-elide-constructors`），拷贝、移动构造函数都打印。A 是引用，B 是手写“先造结果，再直接初始化引用”，C 是对象：

```cpp
#include <cstdio>

struct C1 {
  C1(int) { std::puts("C1(int)"); }
  C1(const C1&) { std::puts("C1(const C1&)"); }
  C1(C1&&) { std::puts("C1(C1&&)"); }
  ~C1() { std::puts("~C1()"); }
};

int main() {
  std::puts("A: const C1& r = 42;");
  { const C1& r = 42; (void)r; }
  std::puts("B: const C1& r(C1(42));");
  { const C1& r(C1(42)); (void)r; }
  std::puts("C: C1 x = 42;");
  { C1 x = 42; (void)x; }
}
```

| 写法 | c++11/14（4 个组合） | c++17/20（4 个组合） |
|---|---|---|
| `const C1& r = 42;` | `C1(int)`、`~C1()` | `C1(int)`、`~C1()` |
| `const C1& r(C1(42));` | `C1(int)`、`~C1()` | `C1(int)`、`~C1()` |
| `C1 x = 42;` | `C1(int)`、`C1(C1&&)`、`~C1()`、`~C1()` | `C1(int)`、`~C1()` |

引用（A、B）在 8 个组合里都只有一个 C1，对象（C）在 c++11/14 里多一次移动：对象要把“调用的结果”再初始化给目标对象（[dcl.init]/17，用户定义转换那一条），引用只是绑上去。**按 N3337 的字面，A 应该和 C 一样多一次移动**，这正是 CWG 1604 说的“双临时对象”；两家编译器在 `-std=c++11` 下 A 也没有，说明它们把 CWG 1604 追溯到了所有 `-std`。

#### 15.3.3 C++14 到 C++17（N4140 到 N4659）

N4140（2014-10）到 N4659（2017-03）之间，[dcl.init.ref] 的文字改动来自四个源头，加上一些编辑性改动（草案仓库提交核对）：

- ⑦ CWG 1571，连带 CWG 1572：`831ce3a24`（2014-11）。
- ⑧ P0012R1（异常说明进入类型系统）：`6e75f2d58`（2015-11）。
- ⑨ P0135R1（保证拷贝消除，简化值类别）：`611f4c675`（2016-06）。
- ⑩ GB-19（C++17 CD 的国家机构意见）：`e8e467290`（2016-11）。
- ⑪ 编辑性改动。

##### ⑦ CWG 1571（连带 CWG 1572）：5.2.2.1 管到“T1 或 T2 是类”

改了四处：

1. 5.2.2.1 的条件，由“T1 是类类型”改成“T1 或 T2 是类类型，且 T1 与 T2 不 reference-related”，并加引 [over.match.conv]。
2. 5.2.2.1 的末句，由“直接初始化没有产生直接绑定、或涉及用户定义转换，则病态”改成“这次直接初始化不再考虑用户定义转换”。
3. 5.2.2.2 的开头，由“如果 T1 是非类类型”改成 “Otherwise”。
4. 5.2.1 末尾的一句话删掉。

N4140 的 5.2.2.1、5.2.2.2 见 ⑥。N4659 的 5.2.2.1：

**原文**（N4659 [dcl.init.ref]/5.2.2.1）：

> (5.2.2.1) If T1 or T2 is a class type and T1 is not reference-related to T2, user-defined conversions are considered using the rules for copy-initialization of an object of type “cv1 T1” by user-defined conversion ([dcl.init], [over.match.copy], [over.match.conv]); the program is ill-formed if the corresponding non-reference copy-initialization would be ill-formed. The result of the call to the conversion function, as described for the non-reference copy-initialization, is then used to direct-initialize the reference. For this direct-initialization, user-defined conversions are not considered.

**译**：(5.2.2.1) 如果 T1 或 T2 是类类型，并且 T1 与 T2 不 reference-related，则按“用用户定义转换拷贝初始化一个 cv1 T1 类型的对象”的规则（[dcl.init]、[over.match.copy]、[over.match.conv]）考虑用户定义转换；如果对应的非引用拷贝初始化是病态的，则程序病态。对转换函数的调用结果（如同非引用拷贝初始化里描述的那样）随后被用来直接初始化这个引用。对这次直接初始化，不再考虑用户定义转换。

N4140 5.2.1 末尾被删的那一句（N3337 也有）：

**原文**（N4140 [dcl.init.ref]/5.2.1 末句，N4659 已删）：

> In the second case, if the reference is an rvalue reference and the second standard conversion sequence of the user-defined conversion sequence includes an lvalue-to-rvalue conversion, the program is ill-formed.

**译**：在第二种情形里，如果引用是 rvalue 引用，并且用户定义转换序列的第二个标准转换序列包含 lvalue-to-rvalue 转换，则程序非良构。

**为什么**。CWG 1571 页面的问题陈述：

> In the case of indirect reference binding, 9.5.4 [dcl.init.ref] paragraph 5 only requires that the cv-qualification of the referred-to type be the same or greater than that of the initializer expression when the types are reference-related. This leads to the following anomaly:

**译**：在间接引用绑定的情形下，[dcl.init.ref] 第 5 段只在两个类型 reference-related 时才要求被引用类型的 cv 限定不少于初始化表达式的 cv 限定。这导致下面的反常：

页面的例子是 `A` 有 `operator volatile int &()`，`a` 是 `A` 的对象，两行初始化的注释分别写 “error!”（`const int & ir1a = a.operator volatile int&();`）和 “allowed!”（`const int & ir2a = a;`）。2013-04 的会议记录：

> CWG felt that the declaration of ir2a should also be an error.

**译**：CWG 认为 ir2a 的声明也应该是错误。

**为什么会反常**（这是我对页面那句话的展开）：`ir2a` 的 T1 是 `int`（非类），N4140 里走 5.2.2.2，造一个 `int` 临时对象、由 `a` 拷贝初始化；转换函数返回的 `volatile int` lvalue 只是被读一下，它的 cv 限定没有机会和引用比较。`ir1a` 是直接拿调用的结果去初始化引用，结果是 `volatile int` lvalue，`const int&` 绑不上。改成“T1 或 T2 是类”以后，`ir2a` 也走 5.2.2.1：先选转换函数，再把调用的结果（`volatile int` lvalue）拿回去重新走一遍 /5，撞上 5.2.2.3。两种写法的结果因此一致。

CWG 1572 是同一件事的另一面：

> In fact, according to 12.2.2.7 [over.match.ref] (as clarified by the proposed resolution of issue 1328, although the intent was arguably the same for the previous wording), X::operator int&() is not a candidate for the initialization of rri2, so the case falls into the last bullet, creating an int temporary.

**译**：事实上，按 [over.match.ref]（经 issue 1328 的决议澄清，虽然此前措辞的本意大概也一样），X::operator int&() 不是 rri2 初始化的候选函数，所以这个例子落到最后一条，造一个 int 临时对象。

这里的 rri2 是标准原例 `int&& rri2 = X();`（`operator int&()`），旧注释说它是 “error: lvalue-to-rvalue conversion applied to the result of operator int&”。页面还写：

> It is not clear whether the lvalue-to-rvalue conversion whose prohibition is intended to be illustrated by that example could actually occur, given the specification of candidate functions in 12.2.2.7 [over.match.ref].

**译**：考虑到 [over.match.ref] 对候选函数的规定，不清楚这个例子想说明其被禁止的那个 lvalue-to-rvalue 转换到底会不会真的发生。

CWG 1572 的决议只有一句：“This issue is resolved by the resolution of issue 1571.”（草案提交说明写 “Also fixes CWG1572”）。N4659 的标准原例把这行的注释改成了 “error: result of conversion function is lvalue of related type”（这个例子也从 5.2.1 的例子挪到了 5.2.2 的例子里，`X` 只剩 `operator int&()`），按条文读，是因为 5.2.2.1 把结果拿回去重新走一遍 /5，撞上 5.2.2.4。页面状态：CWG 1571 和 CWG 1572 都是 CD4，“Moved to DR at the November, 2014 meeting.”。

**例子**（`V`、`Z`、`XI` 是三个带转换函数的类）：

```cpp
struct V { operator volatile int&(); } v;
struct A {};
struct Z { operator A&(); } z;
struct XI { operator int&(); };

const int  c1  = v;                              // 合法：非引用的拷贝初始化，经转换函数读 volatile 对象
const int& ir1 = v.operator volatile int&();     // error: 直接用调用的结果初始化引用，丢了 volatile
const int& ir2 = v;                              // error: 5.2.2.1：结果是 volatile int 的 lvalue，再走一遍 /5，撞 5.2.2.3
const A&   a2  = z;                              // 合法：5.1.2，直接绑到转换函数返回的 lvalue
A&&        a3  = z;                              // error: 5.2.2.1：结果是 A 的 lvalue，再走一遍 /5，撞 5.2.2.4
int&&      i3  = XI();                           // error: 同上
```

| 写法 | N4140 字面 | N4659 | 8 种组合（实测） |
|---|---|---|---|
| `const int c1 = v;` | 合法 | 合法 | 合法 |
| `const int& ir1 = v.operator volatile int&();` | 病态 | 病态 | 病态 |
| `const int& ir2 = v;` | 合法（CWG 1571 页面写 “allowed!”） | 病态 | 病态 |
| `const A& a2 = z;` | 合法 | 合法 | 合法 |
| `A&& a3 = z;` | 病态 | 病态 | 病态 |
| `int&& i3 = XI();` | 合法（CWG 1572 的分析：落到最后一条，造 int 临时对象） | 病态 | 病态 |

“N4140 字面”一栏是按条文和缺陷报告页面的说法写的，不是编译器结果；“8 种组合”一栏是实测。`ir2`、`i3` 两行字面变了而编译器没变：g++ 11.4 和 clang 14 在 `-std=c++11` 起就拒绝它们，说明编译器按 DR 追溯处理（和 12.2.8 的 `const int& r3 = a` 同类）。

##### ⑧ P0012R1：/1 简化，reference-compatible 加一项 noexcept 函数

P0012R1 在 [dcl.init.ref] 里改了两处：/1，/4（/1 的例子也改了：`int g(int);` 变成 `int g(int) noexcept;`）。

**原文**（N4140 [dcl.init.ref]/1，N3337 相同）：

> A variable declared to be a T& or T&&, that is, “reference to type T” ([dcl.ref]), shall be initialized by an object, or function, of type T or by an object that can be converted into a T.

**译**：声明为 T& 或 T&&，也就是“T 类型的引用”（[dcl.ref]）的变量，必须用 T 类型的对象或函数，或用能转换成 T 的对象来初始化。

**原文**（N4659 [dcl.init.ref]/1）：

> A variable whose declared type is “reference to type T” shall be initialized.

**译**：声明的类型是“T 类型的引用”（[dcl.ref]）的变量，必须被初始化。

旧 /1 要求用“类型为 T 的对象或函数”初始化。noexcept 进了函数类型以后，/1 自己的例子里 `int g(int) noexcept; ... int (&rg)(int) = g;` 的 `g` 的类型是“noexcept 函数”，不是 `int(int)`，与旧 /1 的字面冲突。P0012R1 把 /1 简化成“必须被初始化”，怎么初始化交给 /4、/5。这一层是我按条文推的，页面上没有更多说明。

**原文**（N4659 [dcl.init.ref]/4）：

> Given types “cv1 T1” and “cv2 T2”, “cv1 T1” is reference-related to “cv2 T2” if T1 is the same type as T2, or T1 is a base class of T2. “cv1 T1” is reference-compatible with “cv2 T2” if
>
> - (4.1) T1 is reference-related to T2, or
> - (4.2) T2 is “noexcept function” and T1 is “function”, where the function types are otherwise the same,
>
> and cv1 is the same cv-qualification as, or greater cv-qualification than, cv2. In all cases where the reference-related or reference-compatible relationship of two types is used to establish the validity of a reference binding, and T1 is a base class of T2, a program that necessitates such a binding is ill-formed if T1 is an inaccessible or ambiguous ([class.member.lookup]) base class of T2.

**译**：给定类型“cv1 T1”和“cv2 T2”，如果 T1 与 T2 是同一类型，或 T1 是 T2 的基类，则“cv1 T1”与“cv2 T2”reference-related。如果 (4.1) T1 与 T2 reference-related，或者 (4.2) T2 是“noexcept 函数”而 T1 是“函数”、两个函数类型除此之外相同，并且 cv1 的 cv 限定与 cv2 相同或更多，则“cv1 T1”与“cv2 T2”reference-compatible。在所有用 reference-related 或 reference-compatible 关系来确定引用绑定是否有效的情形里，如果 T1 是 T2 的基类，而这个绑定需要 T1 是 T2 的不可访问或有歧义（[class.member.lookup]）的基类，则程序病态。

**为什么**。P0012R1 的版本记录里有一条：

> actually address reference initialization in 8.5.3 [dcl.init.ref] (thanks to Alisdair Meredith)

**译**：真正处理 [dcl.init.ref] 里的引用初始化（感谢 Alisdair Meredith）。

这一条在“与 N4533 相比的变化”之下。由条文可见：noexcept 进了函数类型以后，`void(&)()` 和 `void(&)() noexcept` 成了不同的类型，(4.2) 让“把 noexcept 函数绑到不带 noexcept 的函数引用”仍然 reference-compatible，旧代码不被打破。这一层因果是我按条文推的，页面上没有更多说明。

```cpp
void f() noexcept;
void (&r)() = f;      // 合法：(4.2)；C++14 里 noexcept 不属于类型，本来就是同一个类型
```

反方向 `void g(); void (&r)() noexcept = g;` 不是这条放行的，C++14 就由 [except.spec]/5 拦着；g++ 11.4 在 c++11/14 下不诊断，见 12.4.4。

##### ⑨ P0135R1：5.2.1 改成 rvalue，引用绑 prvalue 一律实质化

**原文**（N4659 [dcl.init.ref]/5.2.1）：

> (5.2.1) If the initializer expression
>
> - (5.2.1.1) is an rvalue (but not a bit-field) or function lvalue and “cv1 T1” is reference-compatible with “cv2 T2”, or
> - (5.2.1.2) has a class type (i.e., T2 is a class type), where T1 is not reference-related to T2, and can be converted to an rvalue or function lvalue of type “cv3 T3”, where “cv1 T1” is reference-compatible with “cv3 T3” (see [over.match.ref]),
>
> then the value of the initializer expression in the first case and the result of the conversion in the second case is called the converted initializer. If the converted initializer is a prvalue, its type T4 is adjusted to type “cv1 T4” ([conv.qual]) and the temporary materialization conversion is applied. In any case, the reference is bound to the resulting glvalue (or to an appropriate base class subobject).

**译**：(5.2.1) 如果初始化表达式 (5.2.1.1) 是 rvalue（但不是位域）或函数 lvalue，并且“cv1 T1”与“cv2 T2”reference-compatible，或者 (5.2.1.2) 具有类类型（即 T2 是类类型），T1 与 T2 不 reference-related，并且能被转换成类型为“cv3 T3”的 rvalue 或函数 lvalue，且“cv1 T1”与“cv3 T3”reference-compatible（见 [over.match.ref]），则：第一种情形里初始化表达式的值、第二种情形里转换的结果，称为转换后的初始化器（converted initializer）。如果转换后的初始化器是 prvalue，它的类型 T4 调整为“cv1 T4”（[conv.qual]），并施行临时量实质化转换。无论哪种情形，引用都绑定到所得的 glvalue（或绑定到合适的基类子对象）。

**原文**（N4659 [dcl.init.ref]/5.2.2.2）：

> (5.2.2.2) Otherwise, the initializer expression is implicitly converted to a prvalue of type “cv1 T1”. The temporary materialization conversion is applied and the reference is bound to the result.

**译**：(5.2.2.2) 否则，把初始化表达式隐式转换成类型为“cv1 T1”的 prvalue。施行临时量实质化转换，引用绑定到结果。

**原文**（N4659 [dcl.init.ref]/5 末句）：

> In all cases except the last (i.e., implicitly converting the initializer expression to the underlying type of the reference), the reference is said to bind directly to the initializer expression.

**译**：除最后一种情形（即把初始化表达式隐式转换成该引用的 underlying type）以外，其余情形都称引用“直接绑定”到初始化表达式。

**原文**（N4659 [dcl.init.list]/3.9，N4140 是 3.6）：

> Otherwise, if T is a reference type, a prvalue of the type referenced by T is generated. The prvalue initializes its result object by copy-list-initialization or direct-list-initialization, depending on the kind of initialization for the reference. The prvalue is then used to direct-initialize the reference.

**译**：(3.9) 否则，如果 T 是引用类型，则生成一个 T 所引用类型的 prvalue。这个 prvalue 按 copy-list-initialization 或 direct-list-initialization（取决于对引用做的是哪一种初始化）初始化它的结果对象。然后用这个 prvalue 直接初始化这个引用。

出处是 P0135R1，草案提交 `611f4c675`。设计思路和 P0135 自己的话在 15.4。

##### ⑩ GB-19：实质化的临时对象要带上引用的 cv

P0135R1 原稿在 5.2.1 末尾只写了实质化：

**原文**（P0135R1，[dcl.init.ref] 5.2.1 末尾）：

> then the reference is bound to the value of the initializer expression in the first case and to the result of the conversion in the second case (or, in either case, to an appropriate base class subobject) after applying the temporary materialization conversion ([conv.rval]).

**译**：则引用绑定到：第一种情形里初始化表达式的值，第二种情形里转换的结果（或者两种情形里，绑定到合适的基类子对象），在施行临时量实质化转换（[conv.rval]）之后。

C++17 CD 的国家机构意见 GB-19 之后，改成上面 ⑨ 里 N4659 的写法：先有 converted initializer，prvalue 的类型 T4 调整为“cv1 T4”，再实质化。草案提交 `e8e467290` 的说明（作者日期 2016-11-21，提交日期 2016-11-25）：

> NB GB-19 (C++17 CD) Missing cv-qualification when materializing a temporary object
>
> Added type quotes around cv1 T4 for consistency with nearby text.

**译**：NB GB-19（C++17 CD）：实质化临时对象时漏了 cv 限定。为了和附近的文字一致，给 cv1 T4 加了类型引号。

我没有找到 GB-19 的意见原文，只有这条提交说明和 diff，关于原因我只能引到这里。我的读法：实质化出来的临时对象的类型要带上引用的 cv，`const A& r = A{};` 绑到的才是 `const A` 类型的临时对象，和 C++14 里标量走 5.2.2.2 时造“cv1 T1”类型的临时对象一致；这一层是推测。

##### ⑪ 编辑性改动

N4140 到 N4659 之间还有几处只改写法、不改规则的提交：

- `bcef6cb3c`（2015-11）：“[dcl.init.ref] Replace normative note with actual note.”，/2 里的说明改成正式的 Note。
- `a10b517ae`（2016-07）：“[dcl.init.ref] Add back function lvalues to [dcl.init.ref]/5.2.1.2”，说明写 “Restore some words accidentally removed in the application of P0135R1 to the working draft.”。就是 5.2.1.2 里的 “or function lvalue”，P0135R1 的应用把它误删了。
- `752303398`（2016-11）：“[over.match] 'underlying type' for a reference is undefined”，[over.match.ref]、[over.ics.ref] 里的 “underlying type” 改成 “reference to cv1 T”、“referenced type”。[dcl.init.ref]/5 的末句还留着 “underlying type of the reference”。

#### 15.3.4 C++17 之后：CWG 2352，相似类型也 reference-related

N4659 之后还有一个追溯适用的缺陷报告，改的就是 ② 里提过的“相似类型”问题：

**原文**（CWG 2352 页面）：

> What is returned is a reference to a temporary instead of binding directly to ptr. The rules for reference-related types should say that T is reference-related to U if U\* can be converted to T\* by a qualification conversion.

**译**：返回的是一个指向临时对象的引用，而不是直接绑定到 ptr。reference-related 类型的规则应该写成：如果 `U*` 能经限定转换变成 `T*`，则 `T` 与 `U` reference-related。

页面状态 CD5，“[Accepted as a DR at the February, 2019 meeting.]”。N4140、N4659 都没有它。完整的条文、例子和编译器行为见 12.2.8：按 N4140、N4659 的字面，`const int* const& r = p;`（`p` 是 `int*`）造一个临时指针；按 CWG 2352 直接绑定到 `p`，g++ 11.4 和 clang 14 在 8 种组合下都是后者。

### 15.4 问题 a：标量 prvalue 为什么并进 5.2.1，统一成 rvalue

**短答**：C++14 里类和数组的 prvalue 本身是临时对象，标量 prvalue 没有对象，所以 5.2.1.1 的清单只列前者，后者在 5.2.2.2 现造临时对象。P0135 把 prvalue 改成“只负责初始化”，临时对象由用到它的上下文创建，“绑引用”就是这样的上下文之一，而且这条规则标准里早就有，原来只服务于非类、非数组的 prvalue；改后对所有类型都用它，清单里就不必再区分，合并成 “rvalue”。

**1. C++14 为什么要分成两套办法。** 5.2.1.1 的清单是“xvalue（非位域）、class prvalue、array prvalue、function lvalue”。xvalue 指向已有的对象，function lvalue 是函数；class prvalue 和 array prvalue 在 C++14 的模型里**本身就是临时对象**，所以能直接绑。标量 prvalue 不在清单里，它们没有对象，要靠 5.2.2.2 在绑定时造一个临时对象再拷贝初始化。条文里的依据有两处：

**原文**（N4140 [basic.lval]/1.4）：

> (1.4) An rvalue (so called, historically, because rvalues could appear on the right-hand side of an assignment expression) is an xvalue, a temporary object ([class.temporary]) or subobject thereof, or a value that is not associated with an object.

**译**：(1.4) rvalue（历史上因为它能出现在赋值表达式右边而得名）是 xvalue、临时对象（[class.temporary]）或其子对象，或者与任何对象无关的值。

**原文**（N4140 [expr.type.conv]/3）：

> Similarly, a simple-type-specifier or typename-specifier followed by a braced-init-list creates a temporary object of the specified type direct-list-initialized ([dcl.init.list]) with the specified braced-init-list, and its value is that temporary object as a prvalue.

**译**：同样，简单类型说明符或 typename 说明符后面跟一个花括号初始化列表，创建一个指定类型的临时对象，用这个花括号初始化列表对它做直接列表初始化（[dcl.init.list]），它的值就是作为 prvalue 的那个临时对象。

条文没有明说“class prvalue 是临时对象、标量 prvalue 是与对象无关的值”，这是我把上面两处和 5.2.1.1 的清单对起来的读法；P0135R0 有一句话佐证（见第 3 点的最后一条引文）。

**2. P0135 把模型换了。** P0135R0 提出的定义：

**原文**（P0135R0）：

> A glvalue is an expression whose evaluation computes the location of an object, bit-field, or function. A prvalue is an expression whose evaluation initializes an object, bit-field, or operand of an operator, as specified by the context in which it appears. That is: prvalues perform initialization, glvalues produce locations.

**译**：glvalue 是这样一种表达式：对它求值，算出一个对象、位域或函数的位置。prvalue 是这样一种表达式：对它求值，初始化一个对象、位域或运算符的操作数，具体由它所在的上下文规定。也就是说：prvalue 负责初始化，glvalue 负责给出位置。

进了 N4659：

**原文**（N4659 [basic.lval]/1.2）：

> (1.2) A prvalue is an expression whose evaluation initializes an object or a bit-field, or computes the value of the operand of an operator, as specified by the context in which it appears.

**译**：(1.2) prvalue 是这样一种表达式：对它求值，要么初始化一个对象或位域，要么计算一个运算符的操作数的值，具体由它所在的上下文规定。

prvalue 不再是临时对象，需要位置的时候由 [conv.rval] 的实质化给它一个：

**原文**（N4659 [conv.rval]/1）：

> A prvalue of type T can be converted to an xvalue of type T. This conversion initializes a temporary object of type T from the prvalue by evaluating the prvalue with the temporary object as its result object, and produces an xvalue denoting the temporary object. T shall be a complete type. [ Note: If T is a class type (or array thereof), it must have an accessible and non-deleted destructor; see [class.dtor]. — end note ]

**译**：类型 T 的 prvalue 可以转换成类型 T 的 xvalue。这个转换用这个 prvalue 初始化一个类型 T 的临时对象，对该 prvalue 求值时以这个临时对象作为它的结果对象，并产生一个指代该临时对象的 xvalue。T 必须是完全类型。[注：如果 T 是类类型（或其数组），它必须有可访问且未被删除的析构函数；见 [class.dtor]。]

**3. “统一”是 P0135R0 自己的话。**

**原文**（P0135R0）：

> We conclude that a prvalue expression of class or array type should not create a temporary object. Instead, the temporary object is created by the context where the expression appears, if it is necessary.

**译**：我们的结论是：类类型或数组类型的 prvalue 表达式不应该创建临时对象。如果有必要，临时对象由该表达式出现的上下文创建。

提案接着列了需要创建（“实质化”）临时对象的上下文，第一条是 “when a prvalue is bound to a reference”，然后说：

**原文**（P0135R0）：

> Note that the first rule here already exists in the standard, to support prvalues of non-class, non-array type. The difference is that, with the proposed change, the language rules are now uniform for class and non-class types.

**译**：注意，这里的第一条规则（prvalue 绑定到引用时）在标准里已经有了，是为了支持非类、非数组类型的 prvalue。区别在于，按这次提议的修改，对类类型和非类类型，语言规则现在是统一的了。

这就是旧 5.2.2.2 里“标量 prvalue 绑定时造临时对象”这个做法在新模型里的位置：做法没有消失，成了所有 prvalue 共用的办法（[conv.rval]）。提案在“替代方案”一节里还说了旧模型的毛病：

**原文**（P0135R0）：

> However, that model is partially an illusion: it only explains the behavior when Type is a class type.

**译**：然而这个模型有一半是幻觉：它只在 Type 是类类型时才解释得了行为。

这里的“那个模型”是“`Type(...)` 创建一个临时对象”。

P0135R1 把它写进 [dcl.init.ref]，并留了一条 Drafting note：

**原文**（P0135R1，[dcl.init.ref] 5.2.1 处的 Drafting note）：

> Drafting note: this means that some cases now bind directly that did not before:

**译**：附注（Drafting note）：这意味着有些情形现在直接绑定了，以前不是：

提案里的两行例子是 `X &&a = X(); // binds directly` 和 `int &&b = int(); // used to not bind directly, now does`（后一行的意思是：以前不算直接绑定，现在算）。接着说：

**原文**（P0135R1，同一条 Drafting note 的末句）：

> This does not appear to affect any of the places where we use the term "bind directly".

**译**：这看来不影响我们用到“bind directly”一词的任何地方。

**4. 条文怎么跟着变。**

| | C++14（N4140） | C++17（N4659） |
|---|---|---|
| 5.2.1.1 的清单 | xvalue（非位域）、class prvalue、array prvalue、function lvalue | rvalue（非位域）、function lvalue |
| 谁造临时对象 | class、array prvalue：自己就是；标量 prvalue：5.2.2.2 现造 | 一律实质化：5.2.1 的 converted initializer，或 5.2.2.2 转成 prvalue 以后 |
| 5.2.2.2 管什么 | 目标类型是非类：造临时对象并拷贝初始化 | 其余情形：把初始化器隐式转换成“cv1 T1”的 prvalue 再实质化（例如 `double&& r = i;`） |

N4659 5.2.1 的条文在 15.3.3 的 ⑨：先有 converted initializer，它如果是 prvalue 就实质化，引用绑到所得的 glvalue。xvalue 本来就是 glvalue，不需要实质化。

**5. 效果：接受还是拒绝没变，变的是归哪一条。** 每一行都在 8 种组合下编译；带 ★ 的是 C++14 和 C++17 归的条款不同：

| 初始化表达式 | 例 | C++14（N4140） | C++17（N4659） | 8 种组合 |
|---|---|---|---|---|
| xvalue（类） | `A&& r = std::move(a);` | 5.2.1.1 | 5.2.1.1 | 合法 |
| class prvalue | `A&& r = A{};` | 5.2.1.1 | 5.2.1.1 | 合法 |
| 数组 prvalue | `A3&& r = A3{1, 2, 3};` | 5.2.1.1 | 5.2.1.1 | 合法 |
| 函数 lvalue | `void (&&r)() = fn;` | 5.2.1.1 | 5.2.1.1 | 合法 |
| 标量 prvalue（字面量） | `int&& r = 42;` | 5.2.2.2 | ★ 5.2.1.1 | 合法 |
| 标量 prvalue（运算结果） | `const int& r = i + 1;` | 5.2.2.2 | ★ 5.2.1.1 | 合法 |
| 要转换的初始化器（int lvalue → double） | `double&& r = i;` | 5.2.2.2 | 5.2.2.2 | 合法 |

标量 prvalue 绑到一个新造的、可以修改的临时对象，C++14 和 C++17 都是这样：

```cpp
#include <cstdio>

int main() {
  int&& r = 42;      // C++14：5.2.2.2；C++17：5.2.1.1；都是造一个 int 临时对象，生存期延长到 r
  r += 1;
  std::printf("%d\n", r);
}
```

```text
43
```

8 种组合输出相同。

**6. 设计思路：哪些有出处，哪些是我的推断。**

有出处的：

- prvalue 只负责初始化，glvalue 才有位置（P0135R0 的定义，N4659 [basic.lval]/1.2）。
- 需要位置的上下文才创建临时对象，“绑到引用”是其中之一；这条规则原来就有，只服务于非类、非数组的 prvalue，改后类和非类“统一”（P0135R0 原话）。
- 提案作者判断这个统一不影响用到 “bind directly” 的地方（P0135R1 的 Drafting note）。所以“标量 prvalue 变成直接绑定”只是归类变了，它不是改动的目的。

我的推断：

- 5.2.1.1 里“xvalue、class prvalue、array prvalue”合并成 “rvalue”，是这个统一的直接后果。新模型里没有哪种 prvalue 本身是临时对象，条文就没必要再按类型把 prvalue 分成两类。
- 对引用来说，统一以后的意思很简单：引用要绑的是 glvalue；rvalue 一侧的表达式里，xvalue 已经是 glvalue，prvalue 先实质化成 xvalue，再绑。

### 15.5 问题 b：5.2.2.1 为什么改成“T1 或 T2 是类”

**短答**：转换有两个来源：T1 的转换构造函数（T1 是类），T2 的转换函数（T2 是类）。N4140 的 5.2.2.1 只管前一种来源；T1 是非类、T2 是类的情形落到 5.2.2.2，临时对象直接拷贝初始化，转换函数的结果的 cv 限定和 lvalue 属性没人检查，产生反常（CWG 1571）。改成“T1 或 T2 是类，且二者不 reference-related”之后，两个来源都走 5.2.2.1：先选转换，再把调用的结果拿回去重新走一遍 /5，同一套检查就作用到结果上。

**1. 谁走 5.2.2.1，改前改后。** （第一列是被引用的类型 T1 是不是类，第二列是初始化器的类型 T2 是不是类；第三行是这次新进 5.2.2.1 的。按条文推。）

| T1 | T2 | N4140 | N4659 |
|---|---|---|---|
| 类 | 类，与 T1 不 reference-related；或 T2 不是类 | 5.2.2.1 | 5.2.2.1 |
| 类 | 类，与 T1 reference-related | 5.2.2.1（之后被 5.2.2.3、5.2.2.4 卡住或放行） | 5.2.2.2（同样受 5.2.2.3、5.2.2.4 管） |
| **非类** | **类** | 5.2.2.2 | **5.2.2.1** |
| 非类 | 非类 | 5.2.2.2 | 5.2.2.2 |

**2. 旧写法的问题。** 15.3.3 ⑦ 的例子就是这一行：`const int& ir2 = v;`（`v` 的转换函数返回 `volatile int&`）。

- N4140：T1 是 `int`（非类），走 5.2.2.2：造一个 `const int` 临时对象，用 `v` 拷贝初始化。调用转换函数，读 `volatile int` lvalue 得到值。转换函数的结果的 cv 限定没有机会和引用比较，合法。而把同一个转换直接写成 `const int& ir1 = v.operator volatile int&();`，初始化器就是 `volatile int` 的 lvalue，5.1.1 过不去（cv 不够），走到 5.2.2.2 以后被 5.2.2.3 拦下。
- N4659：T2 是类，T1 与 T2 不 reference-related，走 5.2.2.1：选中转换函数，调用的结果是 `volatile int` 的 lvalue，直接初始化 `const int&`，再走一遍 /5，5.1.1 不满足（`const` 不含 `volatile`），落到 5.2.2.2，被 5.2.2.3 拦下：病态。和 `ir1` 的结论一致。

CWG 1572 是同一个洞的另一个例子：`int&& rri2 = X();`（`operator int&()`），N4140 字面走最后一条，造 int 临时对象，合法（CWG 1572 页面的分析）；改后，结果是 `int` 的 lvalue，被 5.2.2.4 拦下。

**3. 改后还带出三处连带修改。**

1. **末句改成“不再考虑用户定义转换”。** N4140 的末句要求第二次走 /5 必须“直接绑定”。T1 非类以后，这个要求不成立了：`Y` 有 `operator int() const`，`double&& d1 = y;` 的调用结果是 `int` 的 prvalue，第二次走 /5 落在 5.2.2.2，要造 `double` 临时对象，是间接绑定。所以末句改成只禁止再来一次用户定义转换（避免一个初始化里出现两次用户定义转换）。（这一点是按条文推的，编译器看不出。）
2. **“T1 与 T2 不 reference-related”。** 和 5.1.2、5.2.1.2 的条件一致：相关的类型（同一类型、派生类到基类）不靠转换找路，靠直接绑定，或者被 5.2.2.3、5.2.2.4 拦下。
3. **5.2.2.2 改成 “Otherwise”。** 5.2.2.1 把“有类参与且不 reference-related”都收走了，剩下的是“两边都非类”和“类但 reference-related”，写 “Otherwise” 比写“T1 是非类”准确。

```cpp
struct Y { operator int() const; };
Y y;

double&& d1 = y;      // 5.2.2.1（N4140：5.2.2.2）：调用的结果是 int prvalue，第二次走 /5 落在 5.2.2.2，造 double 临时对象；合法
```

**4. 设计思路：哪些有出处，哪些是我的推断。**

有出处的：

- 问题陈述：CWG 1571 页面写明，间接绑定只在 reference-related 时才比较 cv 限定，导致 `ir1a` 和 `ir2a` 结果不一致，工作组认为 `ir2a` 也应当是错误（15.3.3 ⑦ 的引文）。
- 改法：N4659 5.2.2.1 的条文本身（条件扩到 T2，末句改成不再考虑用户定义转换），以及标准原例注释的变化：`int&& rri2 = X();` 的注释改成 “error: result of conversion function is lvalue of related type”。
- 草案提交说明：“Also fixes CWG1572”。

我的推断：

- 把条件从“T1 是类”扩到“T1 或 T2 是类”，是为了让转换的两个来源（转换构造函数、转换函数）经过同一套检查：转换的结果拿回去再走一遍 /5，cv 限定（5.2.2.3）和“右值引用不能绑 lvalue”（5.2.2.4）就一视同仁。
- 页面没有写“为什么选这个方案、而不是单独给 `ir2a` 打补丁”，这是我从决议的形状读出来的。

### 15.6 问题 c：5.2.1.2 和 5.2.2.1 的转换为什么要分，直接和间接为什么分

**短答**：两处用到的转换**不是同一批**，回答的是两个不同的问题。5.2.1.2（连同 5.1.2）问：初始化器的类有没有转换函数，直接交出一个引用能绑的东西？只看转换函数，引用绑到转换函数返回的那个东西本身，不创建新的 T1 对象，这是直接绑定。5.2.2.1 问：能不能按“拷贝初始化一个 cv1 T1 对象”的规则造出一个 T1？候选里有 T1 的转换构造函数，造出的是新对象，这是间接绑定。顺序是先试直接，再试间接。

**1. 两处的候选函数不同。** 5.2.1.2 的转换用 [over.match.ref]，5.2.2.1 的转换用 [over.match.copy]（T1 是类）或 [over.match.conv]（T1 非类）。三个小节的标题，三个版本相同（取自 .tex 源）：

- [over.match.ref]：Initialization by conversion function for direct reference binding
- [over.match.copy]：Copy-initialization of class by user-defined conversion
- [over.match.conv]：Initialization by conversion function

**原文**（N4659 [over.match.ref]/1 第一句）：

> Under the conditions specified in [dcl.init.ref], a reference can be bound directly to a glvalue or class prvalue that is the result of applying a conversion function to an initializer expression.

**译**：在 [dcl.init.ref] 规定的条件下，引用可以直接绑定到对初始化表达式应用转换函数所得的 glvalue 或 class prvalue。

**原文**（N4659 [over.match.ref]/1.1）：

> (1.1) The conversion functions of S and its base classes are considered. Those non-explicit conversion functions that are not hidden within S and yield type “lvalue reference to cv2 T2” (when initializing an lvalue reference or an rvalue reference to function) or “cv2 T2” or “rvalue reference to cv2 T2” (when initializing an rvalue reference or an lvalue reference to function), where “cv1 T” is reference-compatible with “cv2 T2”, are candidate functions. For direct-initialization, those explicit conversion functions that are not hidden within S and yield type “lvalue reference to cv2 T2” or “cv2 T2” or “rvalue reference to cv2 T2”, respectively, where T2 is the same type as T or can be converted to type T with a qualification conversion, are also candidate functions.

**译**：(1.1) 考虑 S 及其基类的转换函数。那些非 explicit、没有被 S 里的名字隐藏、并且返回类型是“cv2 T2 的 lvalue 引用”（当初始化的是 lvalue 引用，或函数的 rvalue 引用时），或“cv2 T2”或“cv2 T2 的 rvalue 引用”（当初始化的是 rvalue 引用，或函数的 lvalue 引用时），并且“cv1 T”与“cv2 T2”reference-compatible 的转换函数，是候选函数。对直接初始化，那些没有被 S 里的名字隐藏、返回类型相应地是“cv2 T2 的 lvalue 引用”“cv2 T2”或“cv2 T2 的 rvalue 引用”，并且 T2 与 T 是同一类型、或能经限定转换变成类型 T 的 explicit 转换函数，也是候选函数。

**原文**（N4659 [over.match.copy]/1.1）：

> (1.1) The converting constructors of T are candidate functions.

**译**：(1.1) T 的转换构造函数是候选函数。

**原文**（N4659 [over.match.copy]/1.2）：

> (1.2) When the type of the initializer expression is a class type “cv S”, the non-explicit conversion functions of S and its base classes are considered. When initializing a temporary to be bound to the first parameter of a constructor where the parameter is of type “reference to possibly cv-qualified T” and the constructor is called with a single argument in the context of direct-initialization of an object of type “cv2 T”, explicit conversion functions are also considered. Those that are not hidden within S and yield a type whose cv-unqualified version is the same type as T or is a derived class thereof are candidate functions. Conversion functions that return “reference to X” return lvalues or xvalues, depending on the type of reference, of type X and are therefore considered to yield X for this process of selecting candidate functions.

**译**：(1.2) 当初始化表达式的类型是类类型“cv S”时，考虑 S 及其基类的非 explicit 转换函数。如果是在对类型为“cv2 T”的对象做直接初始化的上下文里，为了初始化一个临时对象，让它绑到某个构造函数的第一个形参（该形参的类型是“可能带 cv 的 T 的引用”，构造函数以单个实参调用），则 explicit 转换函数也一并考虑。那些没有被 S 里的名字隐藏、返回类型的 cv 非限定版本与 T 是同一类型或是 T 的派生类的，是候选函数。返回“X 的引用”的转换函数返回 lvalue 或 xvalue（取决于引用的种类），类型是 X，所以在选候选函数的这一步里视为返回 X。

**原文**（N4659 [over.match.conv]/1.1）：

> (1.1) The conversion functions of S and its base classes are considered. Those non-explicit conversion functions that are not hidden within S and yield type T or a type that can be converted to type T via a standard conversion sequence are candidate functions. For direct-initialization, those explicit conversion functions that are not hidden within S and yield type T or a type that can be converted to type T with a qualification conversion are also candidate functions. Conversion functions that return a cv-qualified type are considered to yield the cv-unqualified version of that type for this process of selecting candidate functions. Conversion functions that return “reference to cv2 X” return lvalues or xvalues, depending on the type of reference, of type “cv2 X” and are therefore considered to yield X for this process of selecting candidate functions.

**译**：(1.1) 考虑 S 及其基类的转换函数。那些非 explicit、没有被 S 里的名字隐藏、并且返回类型是 T 或能经标准转换序列变成 T 的转换函数，是候选函数。对直接初始化，那些没有被 S 里的名字隐藏、返回类型是 T 或能经限定转换变成 T 的 explicit 转换函数，也是候选函数。返回带 cv 类型的转换函数，在选候选函数的这一步里视为返回该类型的 cv 非限定版本。返回“cv2 X 的引用”的转换函数返回 lvalue 或 xvalue（取决于引用的种类），类型是“cv2 X”，所以在这一步里视为返回 X。

**2. 对比。**

| | 5.1.2、5.2.1.2（直接绑定） | 5.2.2.1（间接绑定） |
|---|---|---|
| 问的问题 | 初始化器的类有没有转换函数，直接交出引用能绑的东西 | 能不能按拷贝初始化的规则造出一个 cv1 T1 |
| 候选函数 | [over.match.ref]：只有转换函数；返回类型要与 cv1 T reference-compatible；返回 lvalue 引用还是 rvalue 看正在初始化哪种引用；explicit 转换函数只在直接初始化时算 | T1 是类：[over.match.copy]，T1 的转换构造函数加 S 的非 explicit 转换函数（返回 T1 或其派生类）；T1 非类：[over.match.conv]，S 的转换函数（返回 T1 或能标准转换成 T1） |
| 转换构造函数参与吗 | 不参与 | 参与 |
| 引用绑到什么 | 转换函数返回的那个东西本身：lvalue、xvalue 或 prvalue；返回派生类时绑到基类子对象 | 新造的 cv1 T1 临时对象，或把转换结果拿回去重新走一遍 /5 |
| 能是现成对象的别名吗 | 能（5.1.2：绑到返回的 lvalue） | 不能（合法时绑到新造的临时对象） |
| 哪些引用能走 | 5.1.2：lvalue 引用；5.2.1.2：const lvalue 引用、rvalue 引用 | 只有 const lvalue 引用和 rvalue 引用（5.2 先卡一道） |
| 重载决议里的隐式转换序列（[over.ics.ref]） | 直接绑定到转换函数的结果：用户定义转换序列，第二个标准转换是恒等（或派生类到基类） | 没有直接绑定：按“把实参转换成被引用类型”来算，相当于拷贝初始化一个临时对象 |

两张候选表有交集：同一个转换函数可能同时是两边的候选，不同的是过滤条件和选中以后的处理。标准的 Banana 例子（`bad` 那一行）和它的对照（`ok`）就是这样：

```cpp
struct Banana {};
struct Enigma { operator const Banana(); };

const Banana&& ok = Enigma();     // 5.2.1.2：转换函数的结果 const Banana 与 const Banana reference-compatible，直接绑定
Banana&& bad = Enigma();          // error: 5.2.1.2 的过滤不过（cv1 少于 cv2）；5.2.2.1 的过滤过（返回类型去掉 cv 是 Banana），调用的结果 const Banana 再走一遍 /5，cv 不够，病态
```

**原文**（N4659 [over.ics.ref]/1 第一句）：

> When a parameter of reference type binds directly to an argument expression, the implicit conversion sequence is the identity conversion, unless the argument expression has a type that is a derived class of the parameter type, in which case the implicit conversion sequence is a derived-to-base Conversion ([over.best.ics]).

**译**：（/1）参数是引用类型并且直接绑定到实参表达式时，隐式转换序列是恒等转换；如果实参的类型是形参类型的派生类，则是派生类到基类的转换（[over.best.ics]）。

**原文**（N4659 [over.ics.ref]/2 头两句）：

> When a parameter of reference type is not bound directly to an argument expression, the conversion sequence is the one required to convert the argument expression to the referenced type according to [over.best.ics]. Conceptually, this conversion sequence corresponds to copy-initializing a temporary of the referenced type with the argument expression.

**译**：（/2）参数是引用类型但没有直接绑定到实参表达式时，转换序列就是按 [over.best.ics] 把实参表达式转换成被引用类型所需要的那个序列；概念上，这个序列相当于用实参表达式拷贝初始化一个被引用类型的临时对象。

/1 的第二句还说，直接绑定到转换函数的结果时，序列是用户定义转换序列，第二个标准转换是恒等（或派生类到基类）。

**3. 例子。** 同一个形状的三种来源，8 种组合都过，编译器分不出走哪条，分条只能靠条文：

```cpp
struct A {};
struct X { operator A(); };      // 转换函数给出 class prvalue A：5.2.1.2
struct Y {};
struct B { B(const Y&); };       // 转换构造函数：5.2.2.1
struct C { C(int); };            // 源是非类类型：5.2.2.1

X x;
Y y;
const A& r1 = x;                 // 5.2.1.2：绑到 operator A() 返回的 prvalue
const B& r2 = y;                 // 5.2.2.1：B(const Y&) 造一个新的 B，绑到它
const C& r3 = 42;                // 5.2.2.1
```

直接绑定是别名，间接绑定是新对象，这是能观察到的。`W` 的转换函数返回它自己成员的 lvalue，`B` 的转换构造函数要造新对象：

```cpp
#include <cstdio>

struct A { int v = 0; };
struct W { A a; operator A&() { return a; } };          // 5.1.2：转换函数返回已有对象的 lvalue
struct Y {};
struct B { B(const Y&) { std::puts("B(const Y&)"); } }; // 5.2.2.1：要造新对象

int main() {
  W w;
  Y y;
  A& r1 = w;                    // 直接绑定：绑到 w.a 本身
  const B& r2 = y;              // 间接绑定：用 B(const Y&) 造一个新的 B，绑到它
  std::printf("%d\n", &r1 == &w.a);
  (void)r2;
}
```

```text
B(const Y&)
1
```

8 种组合输出相同：`r1` 是 `w.a` 的别名，`r2` 绑到新造的 `B`。

间接绑定在重载决议里是用户定义转换序列，所以会输给标准转换：

```cpp
#include <cstdio>

struct X { X(int) {} };
void f(const X&) { std::puts("f(const X&)"); }
void f(long)     { std::puts("f(long)"); }

int main() { f(0); }
```

```text
f(long)
```

`f(const X&)` 要经转换构造函数 `X(int)` 才能绑上 `0`，没有直接绑定，按 [over.ics.ref]/2 是“拷贝初始化一个 `X` 临时对象”，是用户定义转换序列；`f(long)` 是标准转换（int 到 long），更好。如果它算直接绑定，/1 会给它恒等转换，它就赢了。8 种组合输出相同。

**4. 为什么分成两条路：哪些有出处，哪些是我的推断。**

有出处的：

**标准自己的用词。** [over.match.ref] 的标题是 “...for direct reference binding”（N3337、N4140、N4659 相同）；[over.match.copy]/1 有一条 Note 说 “The conversion performed for indirect binding to a reference to a possibly cv-qualified class type is determined in terms of a corresponding non-reference copy-initialization”（CWG 1604 加的，15.3.2 ⑥）；[over.ics.ref] 的 /1、/2 把直接绑定和间接绑定的隐式转换序列分开规定。
**工作组当时的取舍。** CWG 1287 页面 2013-04 的会议记录：

> Because of concerns about slicing and performance in the February, 2012 proposed resolution, CWG decided to return to the August, 2011 proposed resolution and split off the discussion about class prvalues into issue 1650.

**译**：由于对 2012 年 2 月的决议草案在切片（slicing）和性能上的顾虑，CWG 决定回到 2011 年 8 月的决议草案，把关于 class prvalue 的讨论分出去，放到 issue 1650 里。

这个被放弃的 2012 年 2 月草案，是把转换函数给出的 class prvalue 从直接绑定里拿掉、改成间接绑定（页面上它给的例子，注释写 “r refers to a temporary”）。分出去的 CWG 1650（状态 NAD）把这件事记在案上，页面写 “The revised resolution raised its own set of concerns with regard to slicing and performance”。最后保留的是直接绑定：标准原例 `const A& r = x;`（`operator B()`，B 派生自 A）的注释是 “bound to the A subobject of the result of the conversion”。

**直接优先于间接。** CWG 1827 页面（状态 drafting，没有采纳）：

> CWG agreed that an ambiguity like this should make the initialization ill-formed instead of falling through to do indirect binding.

**译**：CWG 同意，这样的歧义应该让初始化病态，而不是落到间接绑定。

它的例子里，转换函数有歧义，直接绑定用不了，于是落到间接绑定，用 `operator long()` 造临时对象，页面说 “There is implementation variation”。这说明“先直接、再间接”的顺序是预期的，工作组不希望直接绑定的歧义被间接绑定悄悄绕过。因为状态是 drafting，这是工作组的倾向，不是现行规则。

我的推断：

- **直接绑定到转换函数的结果，省掉一次拷贝，也不会切片。** 上面两处页面只说有“切片和性能”的顾虑，没有展开；返回派生类时直接绑定是绑到它里面的基类子对象，间接绑定则要造一个新的基类类型的临时对象，我读成这就是顾虑所在。
- **引用是别名，所以先找现成的东西。** 直接一侧找的是初始化器本身（5.1.1、5.2.1.1）或转换函数交出来的东西（5.1.2、5.2.1.2），都不创建新的 T1 对象；找不到，才造临时对象（5.2.2），而且只许 const lvalue 引用和 rvalue 引用去接（5.2）。为什么限制，标准没有给理由（见第六节）。
- **转换函数能“交出”现成的东西，转换构造函数只能造新的，所以转换构造函数只出现在间接一侧。** 这就是 5.2.1.2 只收转换函数、5.2.2.1 才有转换构造函数的原因。
- **两条路的重载决议排名不同**，所以不能并成一条（[over.ics.ref] 已经分开规定）。

### 15.7 变迁一览表

“出处”一栏的括号里是草案提交的短哈希和提交日期（GitHub 显示的日期）；“字面结果变了吗”说的是按条文字面，结果有没有变，括号里补编译器的情况（g++ 11.4、clang 14，各跑 c++11/14/17/20）。

| # | 改动 | 位置 | 出处 | 原因（一句话） | 字面结果变了吗 |
|---|---|---|---|---|---|
| 0 | class prvalue 直接绑定，不再允许拷贝 | 5.2.1.1 | CWG 391（CD1，2005-10 投票进草案） | 拷贝由实现自选，不可拷贝的类绑不了；改成必须直接绑定 | 变：C++03 到 C++11，拷贝构造函数不再需要（15.3.1） |
| 1 | 位域 xvalue 不直接绑定 | 5.2.1.1 | CWG 1295（`9206eec93`，2012-02） | 引用不能绑到位域，旧句子字面说不通 | 没变（8 种组合都是副本，15.3.2 ①） |
| 2 | 删掉 “reference-compatible with added qualification” | /4、[over.ics.ref]/5 | CWG 1401（`19899488a`，2012-11） | 这个术语没人用 | 没变 |
| 3 | explicit 转换函数只在直接初始化时才算候选，且限定转换的条件收紧 | [over.match.ref]/1.1 | CWG 1392（`fd7c98bd5`，2012-11） | 与 [over.match.conv] 不一致 | 变（explicit + 派生类到基类的 `A& r(s)` 不收；两家 8 种组合一致拒绝，15.3.2 ③） |
| 4 | 候选条件按“正在初始化哪种引用”来写 | [over.match.ref]/1.1 | CWG 1328（`0eb790db7`，2013-05） | “requires an lvalue result” 说得不清楚，尤其是函数的 lvalue、rvalue | 没变（澄清） |
| 5 | 去掉 “implicitly”，加 “(see [over.match.ref])” | 5.1.2、5.2.1.2 | CWG 1287（`8aeadddf5`，2013-10） | 会被读成排除 explicit 转换函数 | 没变（澄清） |
| 6 | 花括号初始化引用：copy-list 或 direct-list，随引用的初始化种类 | [dcl.init.list]/3.6 | CWG 1494（`cb61c9b43`，2013-05） | 没说临时对象做的是哪一种列表初始化 | 变（explicit 构造函数；`const E& u{1}` 按标准合法，g++ 11.4 不照办，15.3.2 ⑤） |
| 7 | 拆 5.2.2；转换的结果直接初始化引用 | 5.2.2.1 到 5.2.2.4、[over.match.copy] Note | CWG 1604（`5e4389db4`，2014-02；`4d392eef0` 修正） | 双临时对象，拷贝构造函数被删则病态 | 字面变；编译器本来就不诊断（c++11 下也没有第二个对象，15.3.2 ⑥） |
| 8 | “T1 或 T2 是类，且 T1 与 T2 不 reference-related”；末句改成不再考虑用户定义转换；5.2.2.2 改成 “Otherwise”；删 5.2.1 末句 | 5.2.2.1、5.2.2.2、5.2.1 | CWG 1571，连带 CWG 1572（`831ce3a24`，2014-11） | 转换函数的结果的 cv 限定、lvalue 属性没人检查 | 字面变（追溯适用）：`ir2`、`i3` 从合法变病态，编译器 c++11 起就拒绝（15.3.3 ⑦） |
| 9 | /1 简化成 “shall be initialized”；reference-compatible 加一项：noexcept 函数 | /1、/4 | P0012R1（`6e75f2d58`，2015-11） | noexcept 进入类型系统，旧代码要继续合法，/1 的字面与它自己的例子冲突 | 没变（15.3.3 ⑧） |
| 10 | 5.2.1 用 rvalue；绑 prvalue 一律实质化；5.2.2.2 改写；/5 末句改写；[dcl.init.list] 3.9 | 5.2.1.1、5.2.1.2、5.2.2.2、/5 末句、[dcl.init.list] | P0135R1（`611f4c675`，2016-06） | prvalue 只负责初始化，位置由用到它的上下文给 | 没变，只是归类变：标量 prvalue 由 5.2.2.2 挪到 5.2.1.1（15.3.3 ⑨，15.4） |
| 11 | converted initializer；T4 调整为 “cv1 T4” | 5.2.1 | GB-19（`e8e467290`，2016-11） | 实质化时漏了 cv 限定 | 没有可观察的例子（15.3.3 ⑩） |
| 12 | 编辑性：/2 的 Note；补回 5.2.1.2 的 function lvalue；“underlying type” 改成 “referenced type” 等 | /2、5.2.1.2、[over.match.ref]、[over.ics.ref] | `bcef6cb3c`（2015-11）、`a10b517ae`（2016-07）、`752303398`（2016-11） | 写法 | 没变 |
| 13 | 相似类型也 reference-related | /4 | CWG 2352（2019-02 成为 DR，N4659 之后） | `const int* const&` 绑到临时指针而不是原对象 | 字面变（追溯适用；12.2.8），编译器 c++11 起就按它办 |

**归纳：**

- **行为上真正变了的**：C++03 到 C++11 的 CWG 391（class prvalue 不再需要拷贝构造函数）。
- **按字面变了、编译器统一追溯照办的**：CWG 1604、CWG 1571（连带 1572）、CWG 2352；CWG 1392 也属这一类，只是例子少见。
- **按字面变了、两家编译器不一致的**：CWG 1494 的 explicit 构造函数那一处（g++ 11.4 不照办）。
- **只是澄清或措辞重构**：CWG 1295、1401、1328、1287，P0012R1，P0135R1，GB-19，以及编辑性改动。P0135R1 是其中改得最大的一处，但它改的是 prvalue 的模型，对引用初始化只改了“归哪一条”。

### 15.8 没验证的、没写的

**没验证的：**

- C++03 的原文我没有直接读，旧规则的文字来自 CWG 391 页面里被标成删除的那一段。clang 14 在 C++98/03 模式下的报错是旁证。
- “为什么”：能引到缺陷报告页面或提案原稿原话的，我写了原话。标了“我的推断”“我的读法”的几处，是我从条文和页面读出来的，没有出处。其中 15.4 第 6 点、15.5 第 4 点、15.6 第 4 点的“我的推断”和 ⑩ 里关于 cv 的读法，都不要当成标准的说法。
- GB-19 的国家机构意见原文我没有找到，只有草案提交说明和 diff。
- **条款号是我按条文推的**，编译器看不出一个例子走了哪条。15.5 第 1 点那张表的第 2 行（T1、T2 都是类且 reference-related）是按条文推的，没有找到对应的例子。
- “N4140 字面”一栏（`ir2`、`i3`）依据缺陷报告页面的说法，没有编译器按 N4140 字面处理。
- CWG 1827 的状态是 drafting，CWG 1650 是 NAD，我只引了它们的评语，它们不是现行规则。
- 提交日期是 GitHub 上显示的日期；缺陷报告通过的会议日期取自 CWG 页面。

**没写的：**

- [class.temporary] 里临时对象生存期规则的变迁（CWG 1696 在 14.8.5 讲过，其余没有展开）。
- [dcl.init]/17 里“对象”一侧的变迁（prvalue 直接初始化目标对象，第十节 10.1 讲过），本节只在 15.3.2 ⑥ 里数了一次调用。
- N4659 以后到 C++20、C++23 的改动，只写了 CWG 2352。
- 重载决议里给引用绑定评级的规则（[over.ics.rank]）的变迁，只用到了 [over.ics.ref]；CWG 1374（[over.ics.rank] 里几条规则的先后顺序）没有写。
- 只测了 g++ 11.4 和 clang 14；别的编译器和版本我没有测。

## 十六、5.2.2.1 是直接绑定还是间接绑定：GPT 再次断言“直接”，CWG 1604 和 2704 怎么说

12-08 他贴来 GPT 回答的开头一段（原文在 16.6）。这段话说“你对 c 的前提需要修正”，称 [dcl.init.ref]/5 里 5.2.2.1 也是直接绑定，只有 5.2.2.2 是间接绑定。他问：“gpt说5.2.2.1 是直接绑定，你说是间接绑定，你两谁对？”

本节只补前面各节还没有的。下面的“/5”指 [dcl.init.ref]/5，“末句”指 /5 的最后一句 “In all cases except the last …, the reference is said to bind directly to the initializer expression.”。末句的 N3337、N4140 原文、[over.match.copy] 的 Note、[over.ics.ref] 的 /1、/2 和 `f(0)` 的重载实验，见 12.2.7 和 15.6，这里不重复。

核对的做法：条文取草案仓库 n3337、n4140、n4659、n4861 和 main 的源文件；P0135R1 取 open-std 页面；CWG 页面取原页（2026-11-21 的快照）。CWG 2704 例子的代码块用 g++ 11.4、clang 14 各编译 `-std=c++11/14/17/20`（下称八种组合）。

### 16.1 先放结论

1. **5.2.2.1 是间接绑定，GPT 错在这一行。** 它表里另外五行（5.1.1、5.1.2、5.2.1.1、5.2.1.2 直接，5.2.2.2 间接）都对。他 12-07 问“为什么不是间接绑定”，GPT 这里说他的前提要修正，意思是要把“间接”改成“直接”；不需要改。
2. **标准现行的正文里没有一句明写“5.2.2.1 是间接绑定”，GPT 引的末句字面上也能读成它那样。** 只有 [over.match.copy]/1 的一条 Note 顺带把这条路径叫 indirect binding（12.2.7）。末句的括号描述的是“最后一条”的内容，CWG 1604 把这一条拆成 5.2.2.1 和 5.2.2.2 时没改它，所以“最后一种”指整条还是只指最后一个子条款，句子本身没说。
3. **委员会自己的话支持“整条”：** CWG 1604 的决议把“最后一条”拆成子条款，CWG 2704（open）写明末句 “is intended to refer to both sub-bullets of the last bullet”（16.3）。12.2.7 的第 1 条依据（“末句没改，所以两个子条款还在最后一条里”）原来只是推断，有了这两处原话才算有出处。

### 16.2 GPT 这一段逐条核对

他只贴了开头一段，下面只核这一段；后面的不在本节范围。

| GPT 的说法 | 核对 | 说明 |
|---|---|---|
| “你对 c 的前提需要修正” | 不需要修正 | 他的前提是 5.2.2.1 走用户定义转换、是间接绑定，这是对的（16.1） |
| “5.2.2.1 也是直接绑定”“只有 5.2.2.2 是间接绑定” | 5.2.2.1 错，5.2.2.2 和它说的 5.2.1.2 对 | 5.2.1.2 是转换函数的路径，直接；5.2.2.2 间接；5.2.2.1 的依据见 16.3 |
| “虽然 5.2.2.1 位于 Otherwise 下面，但 Otherwise 只表示前面的 5.2.1 不成立，并不意味着 5.2.2 下面的所有情况都是间接绑定。” | 逻辑对，但不构成论证 | 嵌套关系推不出分类，我的结论也不是从 Otherwise 推出来的；它没有给“5.2.2.1 是直接”任何正面依据 |
| “In all cases except the last ... the reference is said to bind directly to the initializer expression.” | 引得对 | 用 “...” 省去了括号；问题正出在括号和“last”（16.3） |
| “N4140 的「最后一种」是创建临时对象并从初始化表达式初始化” | 对 | 括号逐字如此 |
| “N4659 对应的是将初始化表达式隐式转换成引用的底层类型的 prvalue。” | 转述走样 | N4659 的括号是 “implicitly converting the initializer expression to the underlying type of the reference”，没有 prvalue 一词；prvalue 在 5.2.2.2 的正文里。这一加，括号读起来就只像 5.2.2.2 |
| 表里 5.2.2.1 一行 “直接绑定” | 错 | 同第二行 |
| “这是理解后面所有问题的前提。” | 前提不成立 | 后面的内容他没贴 |

### 16.3 末句为什么能读成两种，委员会怎么说

末句的括号，N3337、N4140 写的是 “creating and initializing a temporary from the initializer expression”，N4659 起写的是 “implicitly converting the initializer expression to the underlying type of the reference”（N4861 和 main 是 “… to the referenced type”）。两种读法：

- **读法 A（GPT）**：“最后一种”是最后一个子条款，即 5.2.2.2。N4140 的括号 “creating and initializing a temporary” 对着 5.2.2.2 的正文 “If T1 is a non-class type, a temporary …”，N4659 的括号 “implicitly converting the initializer expression” 对着 5.2.2.2 的 “the initializer expression is implicitly converted to a prvalue”。5.2.2.1 不在其中，就算直接绑定。
- **读法 B（我）**：“最后一种”是 /5 里最后那一条，即 5.2.2 整条，两个子条款都在里面，都是间接绑定。

单看末句，两种读法都读得通。对 A 最有利的一条事实：P0135R1 改括号时，把正文最后一个子条款同时改写了，括号跟着换了措辞。P0135R1 删去括号里的 “creating and initializing a temporary from the initializer expression”，换成 “implicitly converting the initializer expression to the underlying type of the reference”；同一处修改把最后一个子条款的 “a temporary of type "cv1 T1" is created and copy-initialized (8.5) from the initializer expression” 换成 “the initializer expression is implicitly converted to a prvalue of type "cv T1"”（草案提交 `611f4c6`）。

对 B 有利的有四条，前两条是委员会自己的话。

**1. CWG 1604 自己的用词。** 拆条的就是 CWG 1604（2014-02 成为 DR，进入 N4140）。它的决议写的是把“最后一条”拆成子条款：

**原文**（CWG 1604，Proposed resolution (September, 2013)）：

> Change the last bullet of 9.5.4 [dcl.init.ref] paragraph 5, breaking it into sub-bullets, and the subsequent example as follows:

**译**：把 [dcl.init.ref] 第 5 段的最后一条拆成若干子条款，并把后面的例子一起改成下面这样：

“最后一条（the last bullet）”是被拆开的那条，两个子条款在它里面；末句的 “the last” 沿用的是拆之前的这一条，拆的时候没有改（这是我把两处用词对照起来的读法，1604 没有明说）。

**2. CWG 2704 的原话。** 标题 “Clarify meaning of "bind directly"”，状态 open，提交人 Brian Bi，日期 2022-11-11。它引了末句，然后说：

**原文**（CWG 2704）：

> This is intended to refer to both sub-bullets of the last bullet (see issue 1604), but the presentation is unclear.

**译**：这（指末句）本意是指最后一条的两个子条款（见 CWG 1604），但表述不清。

它建议的修改，是在 bullet 5.4（现行草案里就是这条 “Otherwise”）开头加 “Otherwise, the reference is said to bind indirectly to the initializer expression:”，把两个子条款都放在它下面；末句改成 “The reference is said to bind directly to the initializer expression if it does not bind indirectly.”；再加一个例子。例子里的 `T&& r2 = int();` 用的是转换构造函数 `T(int)`，也就是 5.2.2.1 的路径，标的是 binds indirectly：

CWG 2704 的例子（原例，我整理了换行和缩进）：

```cpp
struct S {
    operator int();
};
struct T {
    T(int);
};
int&& r1 = S();      // binds directly
T&& r2 = int();      // binds indirectly
int&& r3 = double(); // binds indirectly
```

CWG 2704 还是 open，现行草案（main）的末句没有改。这里引它，是引“措辞缺陷已有人提出，提出者读的本意是 B”，不是引一条已通过的决议。

**3. 现行草案的 [over.ics.ref]/1 把“直接绑定”的转换序列写成穷举，转换构造函数不在里面。** 列表里是派生到基类的转换、恒等转换、函数指针转换、限定转换四种标准转换，之后只有一句管转换函数：

**原文**（main [over.ics.ref]/1，列表的最后一项，以及列表后的一句）：

> Otherwise, the implicit conversion sequence is a qualification conversion.
>
> If the parameter binds directly to the result of applying a conversion function to the argument expression, the implicit conversion sequence is a user-defined conversion sequence ([over.ics.user]) whose second standard conversion sequence is determined by the above rules.

**译**：（列表最后一项）否则，隐式转换序列是限定转换。（列表后一句）如果形参直接绑定到对实参表达式应用转换函数的结果，则隐式转换序列是用户定义转换序列（[over.ics.user]），它的第二个标准转换序列按上面的规则确定。

用转换构造函数从 `int` 造出一个 `T` 再绑定，不属于这五种中的任何一种，只能走 /2（没有直接绑定，相当于拷贝初始化一个临时对象）。所以 5.2.2.1 经转换构造函数的这种情形要是算“直接绑定”，[over.ics.ref] 对它就没有条文可依。N4140、N4659 的 /1 没有写成列表，但第二句同样只提转换函数，推理相同。15.6 的 `f(0)` 实验是这个推理在编译器上的观测，它只印证 [over.ics.ref] 的读法，看不出一个例子按哪条条款归类。

**4. 括号用的是现成词（我的推断）。** “underlying type of the reference” 这个词组，在 P0135R1 之前和当时，[over.ics.ref]/2 里就有：

**原文**（N4140 [over.ics.ref]/2，前两句）：

> When a parameter of reference type is not bound directly to an argument expression, the conversion sequence is the one required to convert the argument expression to the underlying type of the reference according to [over.best.ics]. Conceptually, this conversion sequence corresponds to copy-initializing a temporary of the underlying type with the argument expression.

**译**：参数是引用类型但没有直接绑定到实参表达式时，转换序列就是按 [over.best.ics] 把实参表达式转换成引用的 underlying type 所需要的那个序列；概念上，这个序列相当于用实参表达式拷贝初始化一个 underlying type 的临时对象。

P0135R1 在 overloading.tex 里只有三处改动，都是和“临时对象”有关的措辞，不涉及这个词组。括号很可能是照着这句写的，而这句管的是所有“没有直接绑定”的情形，含用户定义转换序列。这是我的推断，标准没有这样说。

### 16.4 GPT 为什么会读成“直接”，它说对的那一半

5.2.2.1 里确实有一个“直接绑定”，GPT 抓住的是它。`const X& r = 0;`（`X` 有 `X(int)`）要走两遍 /5：第一遍落在 5.2.2.1，选中 `X(int)`，调用它得到 X 的 prvalue；第二遍，这个 prvalue 被拿去初始化引用，落在 5.2.1.1，实质化之后引用绑到结果上。第二遍这一步是直接绑定，绑的是那个 X prvalue，不是初始化器 `0`。N4140 5.2.2.1 的最后一句 “The program is ill-formed if the direct-initialization does not result in a direct binding or if it involves a user-defined conversion.” 说的就是这一步（12.2.7）。

GPT 把第二遍的“直接”抬成了整条路径的归类，还把 “direct-initialize”（初始化的形式）和 “bind directly”（绑定的分类）当成了一回事。整条路径的初始化器是 `0`，引用最后绑的是新造出来的 X，不是 `0`，按末句的本意（B）是间接绑定。CWG 1571 之后，5.2.2.1 的这一句换成了 “For this direct-initialization, user-defined conversions are not considered.”，不再要求第二遍必须直接绑定；这是我对两个版本的读法。

### 16.5 局限

- CWG 2704 还是 open。“intended” 是提交人 Brian Bi 的说法，页面上没有 CWG 会议记录说采纳了；现行标准文字没有改。我把它当本意的证据，不当决议。
- “标准正文里没有一句明写 5.2.2.1 是间接绑定”：我对整份 N4659（45 个 .tex）和 main（55 个）搜了 “indirect binding”“binds indirectly”“bind indirectly”“bound indirectly”“indirectly bound”，只在 [over.match.copy]/1 的那条 Note 命中一次；没搜别的同义说法。
- “括号照着 [over.ics.ref]/2 写”和“末句的 the last 沿用 CWG 1604 的 the last bullet”都是我对用词的对照，不是标准或 CWG 明说的。
- 重载实验看不出条款归属：如果按读法 A 把 5.2.2.1 算直接绑定，由 [over.ics.ref]/1 推出 `f(const X&)` 应该胜过 `f(long)`，编译器没有这样做，实现的行为和读法 B 一致。
- GPT 回答的其余部分他没贴，本节没看。

### 16.6 附：提问和 GPT 回答开头一段的原文

12-08 贴来的，原样放在这里，没有改动（包括最后一行 `timsong-cpp.github.io+1`）。核对在 16.2。

**提问**：

````text
gpt说5.2.2.1 是直接绑定，你说是间接绑定，你两谁对？
````

**GPT 回答的开头一段**：

````text
先说一个重要结论：你对 c 的前提需要修正。

在 N4140 和 N4659 的 [dcl.init.ref]/5 中：
- 5.2.1.2 是直接绑定；
- 5.2.2.1 也是直接绑定；
- 只有 5.2.2.2 是间接绑定。
虽然 5.2.2.1 位于 Otherwise 下面，但 Otherwise 只表示前面的 5.2.1 不成立，并不意味着 5.2.2 下面的所有情况都是间接绑定。

标准在整个第 5 段末尾明确规定：
In all cases except the last ... the reference is said to bind directly to the initializer expression.

翻译：

除了最后一种情况之外，其他所有情况都称为引用直接绑定到初始化表达式。

N4140 的「最后一种」是创建临时对象并从初始化表达式初始化；N4659 对应的是将初始化表达式隐式转换成引用的底层类型的 prvalue。

因此：
规则    绑定分类
5.1.1    直接绑定
5.1.2    直接绑定
5.2.1.1    直接绑定
5.2.1.2    直接绑定
5.2.2.1    直接绑定
5.2.2.2    间接绑定

这是理解后面所有问题的前提。
timsong-cpp.github.io+1
````

## 十七、GPT 对“引用初始化四问”的回答：原文与核对

12-08 他贴来四个问题和 GPT 的回答。四问是：（a）C++17 为什么把标量 prvalue 纳入 5.2.1.1、统一成 rvalue；（b）C++17 为什么把 5.2.2.1 统一成 “T1 or T2”；（c）5.2.1.2 和 5.2.2.1 都要考虑类的用户定义转换，为什么要分开，而且一个是直接绑定、一个是间接绑定；（d）从 C++11 到 C++17 的规则变迁史，每个变化的原因，引标准原文并带翻译。他要求先放内容、再把审阅贴在后面，所以本节先原样附上问题和回答（17.1），再写核对（17.2）。

### 17.1 附：他的提问和 GPT 的回答原文

12-08 贴来的问题和 GPT 的回答，原样放在这里，没有改动（包括它的图片占位 `[image](…favicons…)`、链接里的 `\&sz=32` 和链接末尾的 `utm_source` 参数）。核对在 17.2。

**问题**：

````text
我有几个问题，你要梳理一下然后回答我
  a.C++ 17 5.2.1把标量pravlue纳入的设计哲学是什么？为什么要这么设计，统一成了ravlue
  b.C++17 把5.2.2.1统一成T1或者T2的原因是什么？为什么要这么做？
  c.C++14/17 5.2.1,都有一个如果源是类类型，那么考虑类的用户定义转换，那么这个转换和5.2.2的一些转换不是一样的吗？这个为什么要分区，而且一个是直接绑定，一个是间接绑定？设计哲学又是什么？
  d.我记得你说过有一个关于从C++11到C++17的完整规则变迁史，那么结合上面的问题，你从这个历史变迁的角度讲一讲，并且每个变化引用的原因也说一下，要引用标准原文，配备翻译，必要时结合例子。
````

**回答**：

````text
# **C++ 引用初始化：四个问题与 C++11—C++17 的规则变迁史**

这次我想先纠正一个会影响整个理解的地方，然后分别回答 a、b、c，最后把它们放进 C++11 到 C++17 的历史演进中。

**先说一个重要结论：你对 c 的前提需要修正。**

在 N4140 和 N4659 的 `[dcl.init.ref]/5` 中：

- 5.2.1.2 是直接绑定；
- 5.2.2.1 也是直接绑定；
- 只有 5.2.2.2 是间接绑定。

虽然 5.2.2.1 位于 `Otherwise` 下面，但 `Otherwise` 只表示前面的 5.2.1 不成立，并不意味着 5.2.2 下面的所有情况都是间接绑定。

标准在整个第 5 段末尾明确规定：

> In all cases except the last ... the reference is said to bind directly to the initializer expression.

翻译：

除了最后一种情况之外，其他所有情况都称为引用直接绑定到初始化表达式。

N4140 的「最后一种」是创建临时对象并从初始化表达式初始化；N4659 对应的是将初始化表达式隐式转换成引用的底层类型的 prvalue。

因此：

| 规则      | 绑定分类 |
| ------- | ---- |
| 5.1.1   | 直接绑定 |
| 5.1.2   | 直接绑定 |
| 5.2.1.1 | 直接绑定 |
| 5.2.1.2 | 直接绑定 |
| 5.2.2.1 | 直接绑定 |
| 5.2.2.2 | 间接绑定 |

这是理解后面所有问题的前提。

[image](https://www.google.com/s2/favicons?domain=https://timsong-cpp.github.io\&sz=32)

timsong-cpp.github.io+1



# **A. C++17 为什么把标量 prvalue 纳入 5.2.1.1？为什么统一使用 rvalue？**

这里要分别理解两个问题：

1. C++14 为什么没有纳入标量 prvalue？
2. C++17 为什么不再区分类 prvalue、数组 prvalue 和标量 prvalue？

## **A1. C++14 为什么区分 class prvalue 和 scalar prvalue？**

先看 N4140 `[dcl.init.ref]/5.2.1.1`：

> is an xvalue (but not a bit-field), class prvalue, array prvalue or function lvalue

翻译：

初始化表达式是非 bit-field 的 xvalue、类纯右值、数组纯右值或函数左值。

这里没有普通标量 prvalue，例如 `42`。

这不是随意遗漏，而与 C++14 原来的 prvalue 模型有关。

N4140 `[basic.lval]/1` 中，rvalue 的定义包含：

> an xvalue, a temporary object or subobject thereof, or a value that is not associated with an object

翻译：

rvalue 包括 xvalue、临时对象或其子对象，以及不与对象关联的值。

旧模型中有这样一种区别：

**C++14 的旧模型**

**与对象相关联的 rvalue**

- xvalue：指代已有对象
- class prvalue：在相应语境中产生类临时对象
- array prvalue：在相应语境中产生数组临时对象

**不与对象关联的值**

- 普通标量 prvalue，例如 `42`
- 表达式计算出一个值，但没有指代一个现存对象

这里需要注意，我不是说表达式本身就是对象。

更准确地说：

- xvalue 表达式指代对象；
- class/array prvalue 在旧模型的相关语境中与临时对象的形成联系在一起；
- scalar prvalue 可以只是一个计算结果，不对应一个已经存在的对象。

因此，C++14 的引用绑定规则也分成了两种处理。

**第一种：已经有直接绑定目标的情况。**

```
struct A {};

A f();

A&& r = f();
```

`f()` 是 class prvalue，符合 5.2.1.1。

旧模型下，引用绑定到它所产生的临时 A 对象。

**第二种：普通标量 prvalue。**

```
int&& r = 42;
```

`42` 是普通标量 prvalue，不在 5.2.1.1 的列表中。

因此进入 5.2.2.2：

1. 创建临时 int 对象；
2. 用 `42` 的值初始化临时对象；
3. 引用绑定到临时对象。

这就是 C++14 为什么把 class prvalue、array prvalue 放在直接绑定规则中，却没有列出普通标量 prvalue。

这个区分实际上来自旧模型中「临时对象」和「不与对象关联的值」之间的差别。

[image](https://www.google.com/s2/favicons?domain=https://www.open-std.org\&sz=32)

Open Standards+1



## **A2. C++17 为什么取消这个区分？**

这里要看 P0135R0，这是这次修改最重要的设计提案。

P0135R0 对旧模型提出了一个问题：

原来的值类别定义有些难以理解。例如：

> an expression that creates a temporary object designates an object, so why is it not an lvalue?

翻译：

一个会创建临时对象的表达式既然指代一个对象，为什么它不是左值？

提案认为，原来的定义把表达式的类别、对象身份以及临时对象产生混在了一起。

因此提出一个新的抽象：

> A prvalue is an expression whose evaluation initializes an object, bit-field, or operand of an operator, as specified by the context in which it appears.

翻译：

prvalue 是一种表达式，其求值按照所在语境的规定，用于初始化对象、bit-field 或运算符的操作数。

然后给出一句非常关键的话：

> prvalues perform initialization, glvalues produce locations.

翻译：

**prvalue 执行初始化，glvalue 提供对象的位置。**

这是 P0135 的核心设计思想。

[image](https://www.google.com/s2/favicons?domain=https://www.open-std.org\&sz=32)

Open Standards+1



具体是什么意思？

C++17 不再要求：

```
A{}
```

这个表达式本身先建立一个独立的临时 A 对象。

而是：

```
A obj = A{};
```

`A{}` 可以直接初始化最终对象 `obj`。

`obj` 就是这个 prvalue 的 result object。

所以，新模型中，prvalue 更像是：

**对一个对象进行初始化的语义描述，而不是一个必须先独立生成临时对象的东西。**

这就导致一个重要结果：

类 prvalue 和标量 prvalue 不再需要用「是否已经关联临时对象」来区分引用绑定路径。

C++17 `[basic.lval]/1`：

> An rvalue is a prvalue or an xvalue.

翻译：

rvalue 是 prvalue 或 xvalue。

于是 5.2.1.1 可以统一改成：

> is an rvalue (but not a bit-field) or function lvalue

翻译：

初始化表达式是非 bit-field 的 rvalue，或者 function lvalue。

现在包括：

- xvalue；
- class prvalue；
- array prvalue；
- scalar prvalue。

但 void prvalue 是一个特殊情况，不具有可以绑定引用的对象结果，因此不能用这个规则成功绑定。

### **这里有一个你问到的小问题：prvalue 是否就是标量、类、数组三种？**

还要加上 `void`。

从表达式类型的分类来看，可以按以下方式理解：

| 类型类别          | 示例                         | 是否具有 result object |
| ------------- | -------------------------- | ------------------ |
| 标量类型          | `42`、`2.0`、指针、枚举、`nullptr` | 视上下文而定             |
| 类类型（包括 union） | `A{}`、返回 A 的函数调用           | 通常有                |
| 数组类型          | 数组 prvalue                 | 通常有                |
| void          | `f()`，其中 f 返回 void         | 没有                 |

N4659 `[basic.lval]/2` 明确规定：

> The result object of a prvalue is the object initialized by the prvalue.

翻译：

prvalue 的结果对象，是由该 prvalue 初始化的对象。

同时规定：

> a prvalue that ... has type cv void has no result object.

翻译：

具有 cv void 类型的 prvalue 没有结果对象。

还要注意：用来计算另一个运算符操作数的 prvalue，也可能没有独立 result object；类和数组 prvalue 通常有 result object，`decltype` 语境是例外。

[image](https://www.google.com/s2/favicons?domain=https://timsong-cpp.github.io\&sz=32)

timsong-cpp.github.io



## **A3. 为什么标量 prvalue 进入直接绑定？**

现在结合例子。

```
int&& r1 = 42;
double&& r2 = 42;
```

**第一个：**

```
int&& r1 = 42;
```

- 42 是 int prvalue；
- 引用目标是 int；
- int 与 int reference-compatible；
- 所以满足 5.2.1.1。

接下来，因为它是 prvalue，需要应用临时量实质化。

```
int prvalue
    |
    v
5.2.1.1：rvalue + reference-compatible
    |
    v
临时量实质化
    |
    v
临时 int 对象
    |
    v
r1 绑定
```

**第二个：**

```
double&& r2 = 42;
```

- 42 是 int prvalue；
- 引用目标是 double；
- int 和 double 不 reference-compatible；
- 所以不能进入 5.2.1.1。

进入 5.2.2.2：

```
int prvalue
    |
    v
转换为 double prvalue
    |
    v
临时量实质化
    |
    v
临时 double 对象
    |
    v
r2 绑定
```

所以，C++17 5.2.1.1 新增标量 prvalue，**不是因为它们需要产生对象，而是因为 prvalue 的语义已经统一了。**

所有需要绑定引用的 prvalue，都可以在对应绑定规则中通过临时量实质化形成对象。

如果类型已经 reference-compatible，就不需要再先转换为另一种目标类型的 prvalue。

如果类型不兼容，仍然需要走间接绑定路径。

这就是规则统一的理论依据。

另外，P0135R0 有一个特别关键的说明：

> The first rule here already exists in the standard, to support prvalues of non-class, non-array type. The difference is that, with the proposed change, the language rules are now uniform for class and non-class types.

翻译：

针对非类、非数组类型 prvalue 的临时量实质化规则原本就已经存在。新的变化是，使类类型和非类类型的规则统一。

这句话直接回答了你为什么会觉得「行为好像没什么变化」：因为标量 prvalue 绑定引用所需的临时对象机制，本来就存在；C++17 主要统一了所有 prvalue 的对象形成机制。

[image](https://www.google.com/s2/favicons?domain=https://www.open-std.org\&sz=32)

Open Standards



# **B. C++17 为什么将 5.2.2.1 的条件改成 T1 或 T2 是类类型？**

这里需要把历史原因和设计意图分开。

首先对照条文：

**C++14 N4140：**

> If T1 is a class type

翻译：

如果引用目标类型 T1 是类类型。

**C++17 N4659：**

> If T1 or T2 is a class type and T1 is not reference-related to T2

翻译：

如果 T1 或 T2 至少有一个是类类型，而且 T1 与 T2 不属于 reference-related。

这不是 P0135 引起的。

它是更早的缺陷报告 **CWG 1571** 的修正，主要用于修复间接绑定通过源类转换函数时，cv 限定可能丢失的问题。

[image](https://www.google.com/s2/favicons?domain=https://timsong-cpp.github.io\&sz=32)

timsong-cpp.github.io+2



## **B1. 先看 CWG 1604：为什么要把 5.2.2 拆成两条？**

这件事发生在 2013 年，针对 C++11 原来的一条通用间接绑定规则。

N3337 `[dcl.init.ref]/5.2.2` 的核心描述是：

> a temporary of type “cv1 T1” is created and initialized from the initializer expression using the rules for a non-reference copy-initialization.

翻译：

创建一个 `cv1 T1` 类型的临时对象，并按照非引用拷贝初始化规则用初始化表达式初始化它。

然后引用绑定到这个临时对象。

这条规则存在一个问题。

看例子：

```
struct X {
    X(int) {}
    X(const X&) = delete;
};

const X& r = 0;
```

按照早期规则的字面含义，可能出现：

```
0
 |
 v
调用 X(int)
 |
 v
构造临时 X①
 |
 v
再用 X① 初始化目标临时 X②
 |
 v
需要复制构造 X
 |
 v
引用绑定到 X②
```

因为复制构造函数被删除，所以程序不合法。

但是这里明显不需要两个 X 对象。

我们只需要：

1. 用 `X(int)` 创建一个 X 对象；
2. 让引用绑定到它。

CWG 1604 正是针对这个问题。

它提出把原来的通用规则拆成：

- T1 是类类型：按照目标类对象的拷贝初始化规则考虑用户定义转换，转换结果直接用于初始化引用。
- T1 是非类类型：创建临时目标对象，并从初始化器进行拷贝初始化。

这个问题在 2014 年 2 月被移为 DR。

[image](https://www.google.com/s2/favicons?domain=https://cplusplus.github.io\&sz=32)

cplusplus.github.io+1



这就是 C++14 N4140 中出现 5.2.2.1 和 5.2.2.2 的历史背景。

## **B2. CWG 1571：为什么还要把 T2 纳入判断？**

CWG 1604 最初的修改主要针对目标类型 T1 是类类型的情况。

但后来发现：

**如果目标类型 T1 是非类类型，而源类型 T2 是类类型，那么通过源类转换函数进行间接绑定时，也可能发生 cv 限定检查不一致的问题。**

CWG 1571 的例子：

```
struct A {
    operator volatile int&();
};

A a;

const int& r1 = a.operator volatile int&(); // 非法
const int& r2 = a;                          // 旧规则可能允许
```

两个初始化的实际转换结果都是 `volatile int&`。

但旧规则可能因为 `r2` 经过了引用初始化的间接绑定过程，而没有正确地保留 volatile 限定。

委员会认为：这不应该允许。

问题报告给出的意见是：

> CWG felt that the declaration of ir2a should also be an error.

翻译：

CWG 认为，`ir2a` 这个声明也应该是错误的。

[image](https://www.google.com/s2/favicons?domain=https://cplusplus.github.io\&sz=32)

cplusplus.github.io



所以修正规则，将条件扩展为：

> If T1 or T2 is a class type ...

这样，如果源类型是类类型，也进入用户定义转换的专门处理分支，保留转换函数结果的类型和 cv 限定，然后对引用绑定进行检查。

最终：

```
struct A {
    operator volatile int&();
};

A a;

const int& r = a;  // 非法
```

不会通过先读取 volatile int 的值，再把它转换成 const int 临时对象的方式，绕过 cv 检查。

这个修正于 2014 年 11 月作为 DR 通过。

[image](https://www.google.com/s2/favicons?domain=https://cplusplus.github.io\&sz=32)

cplusplus.github.io+1



## **B3. 所以 5.2.2.1 的设计目的是什么？**

把两个缺陷报告结合起来，可以看到 5.2.2.1 的历史角色：

- 当目标类型是类类型时，避免产生不必要的第二个类临时对象。
- 当源类型是类类型时，保留用户定义转换结果的类型、值类别和 cv 限定，避免不合法的绑定被隐式值转换掩盖。

因此，C++17 的 T1 或 T2 条件，不是为了 P0135 而设计的。

它来自 C++14 时期对间接引用绑定规则的修复。

**P0135 后来是在这个已经存在的结构上，修改了临时对象的形成机制。**

# **C. 5.2.1.2 和 5.2.2.1 都涉及类的用户定义转换，为什么要分开？**

这是你四个问题中最有价值的一个。

因为表面上看，它们都是：

```
源表达式
   |
   v
调用用户定义转换
   |
   v
得到一个结果
   |
   v
引用绑定
```

似乎没必要分开。

但是，它们所使用的**转换选择规则、要求转换结果满足的条件，以及希望保留的语义**都不一样。

我们先明确两个规则。

## **C1. 5.2.1.2：从源类类型出发，寻找能直接作为引用绑定目标的转换结果**

C++14 原文：

> has a class type (i.e., T2 is a class type), where T1 is not reference-related to T2, and can be converted to an xvalue, class prvalue, or function lvalue of type “cv3 T3”, where “cv1 T1” is reference-compatible with “cv3 T3”

翻译：

初始化表达式具有类类型，T1 与 T2 不属于 reference-related，并且初始化表达式可以转换为符合条件的 xvalue、class prvalue 或 function lvalue；转换结果的类型必须与引用目标类型 reference-compatible。

C++17 则把转换结果的类别改成：

> can be converted to an rvalue or function lvalue

翻译：

可以转换成 rvalue 或 function lvalue。

这里有几个关键点：

1. 原始初始化表达式必须是类类型，即 T2 是类类型。
2. 转换是通过源类的转换函数完成的。
3. 转换结果必须与引用目标类型 reference-compatible。
4. 直接使用转换结果作为引用的绑定目标。

它实际上是一条专门面向引用绑定的转换路径，相关转换函数通过 `[over.match.ref]` 参与选择。

例如：

```
struct A {};
struct B : A {};

struct Source {
    operator B() {
        return B{};
    }
};

Source s;
const A& r = s;
```

这里：

- T1 = A；
- T2 = Source；
- A 与 Source 不 reference-related；
- Source 有转换函数 `operator B()`；
- B 与 A reference-compatible，因为 B 派生自 A。

所以满足 5.2.1.2。

过程：

```
Source 类型表达式
       |
       v
通过 [over.match.ref] 选择转换函数
       |
       v
operator B()
       |
       v
B 类型 prvalue
       |
       v
临时量实质化（C++17）
       |
       v
形成 B 临时对象
       |
       v
const A& 绑定到 B 的 A 子对象
```

这里需要注意：

引用目标类型是 A，但不需要把 B 转换成一个独立的 A 对象。

它直接绑定到转换结果 B 对象中的 A 基类子对象。

**5.2.1.2 的重点是：转换函数已经能产生一个适合引用绑定的表达式。**

## **C2. 5.2.2.1：按照目标类型的拷贝初始化规则选择用户定义转换**

现在看另一个例子：

```
struct X {
    X(int) {}
    X(const X&) = delete;
};

const X& r = 0;
```

这里：

- T1 = X；
- T2 = int；
- X 和 int 不 reference-related；
- 初始化表达式本身不符合前面的直接绑定条件；
- 原始初始化表达式也不是类类型，因此不适用 5.2.1.2。

进入 5.2.2.1。

标准原文：

> user-defined conversions are considered using the rules for copy-initialization of an object of type “cv1 T1” by user-defined conversion

翻译：

按照使用用户定义转换对 `cv1 T1` 类型对象进行拷贝初始化的规则，考虑用户定义转换。

这里相当于：

```
const X temp = 0;
```

按照这个类对象的拷贝初始化规则进行重载决议。

选中：

```
X(int);
```

然后标准规定：

> The result of the call to the conversion function ... is then used to direct-initialize the reference.

翻译：

所选转换函数调用的结果，随后用于直接初始化引用。

对于转换构造函数而言，构造函数调用产生 X 类型 prvalue。

之后：

```
0
 |
 v
按 X 对象的拷贝初始化规则进行重载决议
 |
 v
选中 X(int)
 |
 v
产生 X 类型 prvalue
 |
 v
临时量实质化
 |
 v
形成 X 临时对象
 |
 v
const X& 绑定
```

注意：没有第二个 X 对象需要复制或移动。

[image](https://www.google.com/s2/favicons?domain=https://timsong-cpp.github.io\&sz=32)

timsong-cpp.github.io+2

## **C3. 两者到底差在哪里？**

现在把两条路径放在一起。

| 比较项目   | 5.2.1.2                           | 5.2.2.1                                 |
| ------ | --------------------------------- | --------------------------------------- |
| 前提     | 初始化器是类类型，且前面规则失败                  | 前面直接绑定规则失败                              |
| 转换的出发点 | 源类的转换函数                           | 对引用目标类型进行拷贝初始化                          |
| 选择规则   | `[over.match.ref]`                | `[over.match.copy]`、`[over.match.conv]` |
| 转换结果要求 | 必须是符合条件的 rvalue 或 function lvalue | 转换结果按照目标类型拷贝初始化规则确定                     |
| 目标     | 获得能直接绑定的表达式                       | 利用用户定义转换获得目标类型的初始化结果                    |
| 最终绑定   | 直接绑定                              | 直接初始化引用，最终仍属于直接绑定                       |

最重要的是：

**5.2.1.2 是「从源类出发，寻找一个可以直接绑定的转换结果」。**

**5.2.2.1 是「从目标类型出发，按照拷贝初始化规则选择一个用户定义转换，再用其结果直接初始化引用」。**

这两个方向不同。

为了把这个区别说得更清楚，再看一个边界例子。

```
struct Source {
    operator volatile int&();
};

Source s;

const int& r = s;
```

这里：

- 源类型是类 Source；
- 转换函数返回 `volatile int&`，即一个 lvalue；
- 5.2.1.2 不适用，因为这条规则要求转换结果是 rvalue 或 function lvalue，不包括普通对象 lvalue；
- 5.1.2 也无法成功，因为 `const int` 与 `volatile int` 不 reference-compatible；
- 因此前面直接绑定路径失败；
- 进入 5.2.2.1。

按照目标类型 `const int` 的拷贝初始化规则，考虑源类的转换函数。

最终取得的转换结果仍然是 `volatile int` lvalue。

然后这个结果用于直接初始化 `const int&`。

但不能丢掉 volatile 限定，因此程序非法。

这个例子说明：

**5.2.2.1 不能简单理解成「调用用户定义转换，生成目标类型 prvalue」。它必须保留转换结果本身的性质，包括值类别和 cv 限定。**

这正是 CWG 1571 修正的重要意义。

[image](https://www.google.com/s2/favicons?domain=https://cplusplus.github.io\&sz=32)

cplusplus.github.io+1



# **D. 从 C++11 到 C++17：完整的规则演变史**

现在把这些规则放入历史中。

这里需要特别注意：不是所有变化都是 P0135 导致的。引用初始化规则本身就有一段较长的历史，P0135 只是其中一次重要的对象模型重构。

我按照时间顺序整理。

## **D1. C++98/03 时期：直接绑定的概念已经存在，但实现还曾有复制自由度**

在讨论 C++11 之前，有两个很重要的 Core Working Group 问题。

### **2002—2005：CWG 391**

问题名称：

*Require direct binding of short-lived references to rvalues*

当时，标准对于类类型 rvalue 的引用绑定，曾允许实现有一定的自由度：在绑定引用之前，可能额外复制 rvalue 对象。

这样做有一定历史背景：

在某些 ABI 和硬件架构上，函数返回值可能通过寄存器传递，而不一定直接存放在可寻址的内存对象中。

但这种自由度在某些代码场景下会出问题。

CWG 391 给出的例子：

```
class nc {
    nc(const nc&); // private, not defined

public:
    nc() {}

    nc const& by_ref() const {
        return *this;
    }
};

void g(nc const&);

void f() {
    g(nc());          // 旧规则下可能不合法
    g(nc().by_ref()); // 需要直接绑定到原来的临时对象
}
```

第二个例子中：

- `nc()` 产生临时对象；
- `.by_ref()` 返回这个临时对象自身的引用；
- 后续必须保证引用仍然指向这个对象。

如果中间额外复制了一份对象，返回的引用就不再指向原本的对象了。

CWG 391 因此推动了对短生命周期引用的直接绑定要求，之后在 2005 年进入工作草案。

[image](https://www.google.com/s2/favicons?domain=https://cplusplus.github.io\&sz=32)

cplusplus.github.io+1



这个问题说明：

**直接绑定最早就不只是一个性能描述，它还涉及引用最终是否绑定到正确的对象身份。**

### **2006—2009：CWG 589**

问题名称：

*Direct binding of class and array rvalues in reference initialization*

这项问题强调了另一个方面：

直接绑定的术语会影响函数参数引用的隐式转换序列。

CWG 589 指出，如果一个引用参数直接绑定到实参，转换序列和没有直接绑定的情况不同。

并且，条件运算符也专门要求某些引用转换必须直接绑定到 lvalue。

因此，委员会不能仅仅修改引用是否复制对象，还必须明确哪些情况属于直接绑定。这个问题在 2009 年进入工作草案。

[image](https://www.google.com/s2/favicons?domain=https://cplusplus.github.io\&sz=32)

cplusplus.github.io+1



这一段历史非常重要：

**直接绑定与间接绑定本来就是标准层面用于区分引用初始化路径的概念，并且被其他语言规则使用。**

它不是 C++17 为了临时量实质化才创造出来的术语。

## **D2. C++11：N3337 中的基本结构**

N3337 `[dcl.init.ref]/5` 已经包含了我们熟悉的结构：

- 5.1：左值引用直接绑定；
- 5.2：引用类型资格检查；
- 5.2.1：直接绑定到指定的表达式类别或转换结果；
- 5.2.2：其他情况创建临时对象，并从初始化表达式拷贝初始化。

其中：

5.2.1.1：

> is an xvalue (but not a bit-field), class prvalue, array prvalue or function lvalue

5.2.1.2：

> has a class type ... and can be implicitly converted to an xvalue, class prvalue, or function lvalue

5.2.2：

> Otherwise, a temporary of type “cv1 T1” is created and initialized from the initializer expression using the rules for a non-reference copy-initialization.

这一时期没有把间接绑定细分为 5.2.2.1 和 5.2.2.2。

换句话说：

**C++11 的 5.2.2 还是一个通用的临时对象初始化规则。**

这也是后来 CWG 1604 要修正的对象。

[image](https://www.google.com/s2/favicons?domain=https://timsong-cpp.github.io\&sz=32)

timsong-cpp.github.io+1



## **D3. 2013—2014：CWG 1604，解决双临时对象问题**

这是第一处与你现在研究的 5.2.2.1、5.2.2.2 直接相关的变化。

CWG 1604 指出，旧的通用间接绑定规则，可能导致：

```
struct X {
    X(int) {}
    X(const X&) = delete;
};

const X& r = 0;
```

需要先通过转换构造函数构造一个 X 临时对象，然后又创建一个目标类型 X 临时对象，再进行复制。

这显然不合理。

修正方案：

- 如果 T1 是类类型：按照目标类对象拷贝初始化的规则选择用户定义转换，然后将转换结果直接用于初始化引用。
- 如果 T1 是非类类型：才创建目标类型临时对象并进行拷贝初始化。

2014 年 2 月，这个问题成为 DR。

于是，N4140 中已经可以看到：

- 5.2.2.1；
- 5.2.2.2。

这就是它们最初被拆开的原因。

[image](https://www.google.com/s2/favicons?domain=https://cplusplus.github.io\&sz=32)

cplusplus.github.io+1



## **D4. 2014 年：CWG 1571，源类型也纳入类类型判断**

接下来解决的是：

```
struct A {
    operator volatile int&();
};

A a;
const int& r = a;
```

旧规则可能允许通过间接绑定丢失 volatile 限定。

CWG 认为这也应该非法。

所以将 5.2.2.1 的条件从：

> If T1 is a class type

修改为：

> If T1 or T2 is a class type and T1 is not reference-related to T2

同时调整了相关转换规则，避免类型限定在转换过程中被不正确地丢弃。

该修改于 2014 年 11 月被移为 DR。

所以，N4659 中 5.2.2.1 的 `T1 or T2` 条件，是一个早于 P0135 的修正，并非 C++17 prvalue 模型直接导致的。

[image](https://www.google.com/s2/favicons?domain=https://cplusplus.github.io\&sz=32)

cplusplus.github.io+1



## **D5. 2015—2016：P0135R0/R1，真正改变 prvalue 的语义模型**

这才是 C++17 引用初始化规则发生变化的主要原因。

P0135R0 的标题：

*Guaranteed copy elision through simplified value categories*

它指出，旧模型存在的问题：

- 即使复制或移动肯定会被编译器消除，语言仍然要求相关构造函数必须可访问；
- 不可移动类型难以通过工厂函数按值返回；
- 实现是否执行可选复制消除会影响程序能否编译，也不利于可移植性。

提案提出：

> prvalues perform initialization, glvalues produce locations.

即 prvalue 负责初始化，glvalue 提供对象身份或位置。

它希望做到：

**不是让编译器省略本来就存在的复制，而是让这些不必要的中间对象及复制操作在语言语义中不再存在。**

P0135R1 在 2016 年给出了标准措辞。

[image](https://www.google.com/s2/favicons?domain=https://www.open-std.org\&sz=32)

Open Standards+1



它对引用初始化规则的主要修改有三项。

**第一项：5.2.1.1 统一表达式类别。**

C++14：

> xvalue, class prvalue, array prvalue

C++17：

> rvalue

把原来的多个类别统一到 rvalue 下，从而纳入普通标量 prvalue。

**第二项：5.2.1 增加 converted initializer 和实质化。**

C++17 增加：

> If the converted initializer is a prvalue, its type T4 is adjusted to type “cv1 T4” and the temporary materialization conversion is applied.

翻译：

如果转换后的初始化表达式是 prvalue，就将其类型调整为 `cv1 T4`，再应用临时量实质化转换。

**第三项：5.2.2.2 改写。**

C++14：

> a temporary of type “cv1 T1” is created and copy-initialized from the initializer expression.

C++17：

> the initializer expression is implicitly converted to a prvalue of type “cv1 T1”. The temporary materialization conversion is applied ...

也就是统一使用：

**转换为目标类型 prvalue → 临时量实质化 → 引用绑定。**

此外，P0135R1 留下了一个非常重要的 drafting note：

> This means that some cases now bind directly that did not before.

翻译：

有些以前不属于直接绑定的情况，现在变成了直接绑定。

然后指出：

> This does not appear to affect any of the places where we use the term "bind directly".

翻译：

这看起来不会影响标准中其他使用「直接绑定」这一术语的地方。

它举的例子正是：

```
struct X {};

X&& a = X();      // 一直是直接绑定
int&& b = int();  // 以前不是直接绑定，现在是
```

这段 note 是理解你第 a 个问题和第 c 个问题之间关系的关键证据。

委员会知道直接绑定的分类发生了变化，但认为这并不会改变标准其他地方对直接绑定的使用效果。

[image](https://www.google.com/s2/favicons?domain=https://open-std.org\&sz=32)

Open Standards+1



## **D6. 2016 年：P0490R0，补充 cv 限定调整**

C++17 草案阶段还发现了一个问题：

如果 prvalue 在实质化之前没有正确调整 cv 限定，可能导致最终临时对象的类型限定不符合引用目标类型。

P0490R0 的 GB 19 就是针对这个问题。

它明确加入：

> its type T4 is adjusted to type “cv1 T4”

即实质化前，先按照引用目标的 cv 限定调整 converted initializer 的类型。

例如：

```
const int&& r = 42;
```

需要最终形成的临时对象具有 const int 类型，而不是普通 int 类型。

这个修正是在 P0135 提出的新机制上补充细节。

[image](https://www.google.com/s2/favicons?domain=https://www.open-std.org\&sz=32)

Open Standards



# **最后：直接绑定与间接绑定为什么值得保留？它不是历史遗留吗？**

这里还需要补上两个历史问题：CWG 391 和 CWG 589。

它们解释了为什么标准一直保留 `bind directly` 这个概念。

## **1. 直接绑定会影响重载决议**

N4659 `[over.ics.ref]/1`：

> When a parameter of reference type binds directly to an argument expression, the implicit conversion sequence is the identity conversion, unless the argument expression has a type that is a derived class of the parameter type, in which case the implicit conversion sequence is a derived-to-base Conversion.

翻译：

当引用类型的参数直接绑定到实参表达式时，隐式转换序列是 identity conversion；如果实参类型是参数类型的派生类，则是 derived-to-base conversion。

看标准的例子：

```
struct A {};
struct B : A {} b;

int f(A&);
int f(B&);

int i = f(b);
```

两个引用都能直接绑定：

- `A&`：需要派生类到基类转换；
- `B&`：identity conversion。

所以选择 `f(B&)`。

如果不是直接绑定，则标准 `[over.ics.ref]/2` 规定，转换序列按照把实参转换成引用目标类型的规则确定，概念上相当于拷贝初始化一个目标类型的临时对象。

因此：

**直接绑定与间接绑定会影响隐式转换序列，进而影响重载决议。**

这是它非常实际的作用。

[image](https://www.google.com/s2/favicons?domain=https://timsong-cpp.github.io\&sz=32)

timsong-cpp.github.io



## **2. 条件运算符也使用直接绑定概念**

N4659 `[expr.cond]/4.1`：

> the reference must bind directly to an lvalue.

翻译：

引用必须直接绑定到一个 lvalue。

例如：

```
int i = 0;
const int ci = 1;
bool cond = true;

const int& r = cond ? i : ci;
```

这里允许 `i` 转换成 `const int&`，但要求直接绑定到 `i`，不能通过创建一个新的临时 int 来替代它。

这样条件运算符在相应情况下才能保留原对象的左值身份。

这也说明，直接绑定不仅涉及对象创建，还涉及表达式的值类别和身份语义。

[image](https://www.google.com/s2/favicons?domain=https://timsong-cpp.github.io\&sz=32)

timsong-cpp.github.io+1



## **3. P0135 为什么认为标量 prvalue 的重新分类不会产生问题？**

现在回到 P0135R1 的 drafting note。

原来：

```
int&& r = 42;
```

属于间接绑定。

C++17：

```
int&& r = 42;
```

变成直接绑定。

这会改变 `[dcl.init.ref]` 中的分类，但不会改变最终的对象、生命周期以及引用指向。

而且，对于标准其他使用直接绑定术语的场景，P0135R1 的作者专门检查后认为，这个变化不应该影响它们。

所以这里的直接/间接分类并不是毫无意义的装饰，但也不能把所有引用绑定的对象语义都从这个标签推导出来。

**我的判断是：直接绑定仍然是一个有实际语言意义的概念；只是 prvalue 被重新定义以后，原来依靠「是否已经关联临时对象」形成的那部分分类依据不再适用。**

# **最后，把四个问题放进一个统一模型**

我建议你不要把这四个问题分别记成四条标准修改，而是分成三个层次。

## **引用初始化的三个层次**

**第一层：如何得到符合要求的绑定目标？**

**5.1 / 5.2.1**

原表达式本身满足条件，或者源类能够通过专门的引用转换机制得到兼容表达式。

**5.2.2.1**

按照引用目标类型的拷贝初始化规则选择用户定义转换。

**5.2.2.2**

转换成引用目标类型的 prvalue。

这里解决的是转换路径和引用绑定目标的来源。

**第二层：prvalue 怎样变成引用可以指向的对象？**

**prvalue**

**临时量实质化**

**临时对象 + 指代它的 xvalue**

这是 C++17 统一引入的对象形成机制。

**第三层：最终属于哪种绑定？**

**直接绑定**

除最后一种情况之外，包括经过转换后直接绑定到转换结果。

**间接绑定**

5.2.2.2：先将初始化表达式转换为引用目标类型的 prvalue，再形成对象并绑定。

这是标准定义的绑定分类，同时会影响其他语言规则。

## **你现在应该形成的历史认识**

| 历史阶段                 | 主要解决的问题             | 对应规则变化               |
| -------------------- | ------------------- | -------------------- |
| C++98/03：CWG 391、589 | 类右值直接绑定、引用身份和重载转换序列 | 直接绑定概念逐渐明确           |
| C++11：N3337          | 建立引用初始化的主要框架        | 5.1、5.2.1、通用 5.2.2   |
| 2014：CWG 1604        | 类目标类型的双临时对象问题       | 拆成 5.2.2.1、5.2.2.2   |
| 2014：CWG 1571        | 源类转换函数导致 cv 限定丢失    | 5.2.2.1 改为检查 T1 或 T2 |
| C++17：P0135          | prvalue 与对象形成机制重构   | rvalue 统一、临时量实质化     |
| C++17：P0490          | 实质化时 cv 限定调整        | 增加 `cv1 T4`          |

## **我认为最值得你记住的四个结论**

**1. 关于 a：**

C++17 把标量 prvalue 纳入直接绑定，是因为 prvalue 的语义已经从「可能代表临时对象或一个孤立的值」统一为「根据语境提供初始化语义」。引用需要对象时，通过临时量实质化取得对象身份。

**2. 关于 b：**

5.2.2.1 的 T1 或 T2 条件来自 CWG 1604、CWG 1571 这段历史，而不是 P0135。一个解决双临时对象，另一个解决源类转换函数的 cv 限定丢失。

**3. 关于 c：**

5.2.1.2 和 5.2.2.1 都属于直接绑定。前者通过引用绑定专用的转换机制，寻找适合直接绑定的转换结果；后者按照目标类型拷贝初始化规则选择用户定义转换。只有 5.2.2.2 是间接绑定。

**4. 关于 d：**

C++17 并不是为了让引用绑定行为发生大幅变化才修改这些规则，而是因为 prvalue 的对象形成机制改变了，旧规则中关于类 prvalue 与标量 prvalue 的区分不再适合作为统一的对象模型，因此需要调整引用初始化规则。

最后，我建议你用这句话概括整段历史：

> **C++11 到 C++17 的引用初始化规则演变，不是一次单独的规则重写，而是三条历史线索逐渐汇合：直接绑定规则的发展、用户定义转换与间接绑定规则的缺陷修复，以及 P0135 对 prvalue 和临时对象形成机制的重构。**

这三条线索分开看，再看它们如何在 N4659 中组合起来，整个规则就不再显得像一堆互相重复的特殊情况。

最值得精读的原始资料是：

- [CWG 391：短生命周期引用与类右值直接绑定](https://cplusplus.github.io/CWG/issues/391.html?utm_source=chatgpt.com)
- [CWG 589：直接绑定对重载转换序列的影响](https://cplusplus.github.io/CWG/issues/589.html?utm_source=chatgpt.com)
- [CWG 1604：引用初始化中的双临时对象](https://cplusplus.github.io/CWG/issues/1604.html?utm_source=chatgpt.com)
- [CWG 1571：转换函数间接绑定中的 cv 限定问题](https://cplusplus.github.io/CWG/issues/1571.html?utm_source=chatgpt.com)
- [P0135R0：prvalue 模型为什么要改变](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2015/p0135r0.html?utm_source=chatgpt.com)
- [P0135R1：最终标准措辞如何修改](https://open-std.org/jtc1/sc22/wg21/docs/papers/2016/p0135r1.html?utm_source=chatgpt.com)

其中，我认为 **CWG 1604 → CWG 1571 → P0135R0/R1** 是你目前最应该按顺序读懂的三段历史。它们分别回答了：为什么需要两条用户定义转换路径、为什么要检查源类类型，以及为什么后来还要引入统一的 prvalue 实质化机制。
````

### 17.2 核对

核对的做法：N3337、N4140、N4659 的 [dcl.init.ref] 和相关小节取 timsong-cpp 网页版，引文逐字取自网页，交叉引用保留；CWG 391、589、1604、1571、2704 的页面、P0135R0、P0135R1、P0490R0 的原稿和 cppreference 的 Reference initialization 页逐句对过；草案仓库里相关提交的文件列表和补丁用 `gh api` 看过；它的 11 个例子和我加的小程序，用 g++ 11.4、clang 14 各编译 `-std=c++11/14/17/20`，共 8 种组合。它所有的块引用我逐条对了原文。译文是我译的，术语沿用前几节。第十二、十五、十六节已经引过的出处，这里只指过去，不再重引。

**结论**：它讲的历史基本可信。CWG 391、589、1604、1571、P0135R0/R1、P0490R0 的时间和主要内容都和原页面对得上（CWG 391 的例子和解释除外，见第 4 条），对 b 的回答（“T1 or T2” 来自 CWG 1571，不是 P0135）也对。**但开头那个“重要结论”是错的**：它说“你对 c 的前提需要修正”，其实他的前提是对的——5.2.1.2 是直接绑定，5.2.2 整条（包括 5.2.2.1）是间接绑定（CWG 2704 也说末句原意是指最后一条的两个子条款，只是表述不清）。这个错误还带进了它的对照表、“三个层次”和第 3 条结论。另有三处不准：把 converted initializer 和 “cv1 T4” 记到了 P0135R1 名下（实为 GB-19），漏了 P0135R1 改 /5 末句括号这一项，CWG 391 的例子和解释走样；还有几处小的（第 5–7 条）。

按四个问题看 GPT 答得怎样（四问本身的完整回答在第十五节）：

- **a**：基本对。设计思路它引的是 P0135R0 的原话，条文对得上；几处出处和措辞要注意（第 2、5、6 条）。
- **b**：对。“T1 or T2” 来自 CWG 1571，不是 C++17 或 P0135。
- **c**：前提被它改错了（第 1 条）；它对两条规则各自怎么运作的分析（“从源类出发”和“从目标类型出发”）是好的。
- **d**：历史线索对，CWG 391、589、1604、1571、P0135R1、P0490R0 的时间和主要内容都对得上；错在第 2、3、4 条的归属和细节。

**它对的**：

- **引文**：N4140、N4659 的 5.2.1.1、5.2.1.2、5.2.2.1、5.2.2.2 和 /5 末句，N3337 的 5.2.1.2、5.2.2（5.2.1.1 例外，见第 7 条），N4659 的 [over.ics.ref]/1、[expr.cond]/4.1、[basic.lval]/1–2，N4140 [basic.lval]/1 的 rvalue 定义，引的片段都在原文里（除第 7 条外都对得上，个别只是截句处的标点不同）；/5 末句的译文也对。
- **提案和决议**：P0135R0 里逐字有 “an expression that creates a temporary object designates an object, so why is it not an lvalue?”、“prvalues perform initialization, glvalues produce locations” 和 “the first rule here already exists in the standard, to support prvalues of non-class, non-array type”。R1 的 Drafting note 和它的两个例子（`X &&a = X(); int &&b = int();`）对得上。P0490R0 的 GB 19 确实加了 “cv1 T4”。
- **CWG 页面**：391（2002-11 提出、2005-10 入工作草案）、589（2006-07 提出、2009-10 入）、1604（2013-01 提出、2014-02 成为 DR）、1571（2012-02 提出、2014-11 成为 DR）的日期、主题都对得上，例子除 391 外也对得上（391 见第 4 条）；1604 的 `X(int)` 加 `X(const X&) = delete` 的例子、1571 的 “CWG felt that the declaration of ir2a should also be an error.” 逐字。
- **b**：“T1 or T2” 是 CWG 1571 的。P0135R1 对 5.2.2 的改动里，这一条是没有 INS/DEL 标记的上下文，说明它在 R1 之前就在了。
- **c 里的分析**：5.2.1.2 要求初始化器是类类型、经 [over.match.ref] 选转换函数、结果要是 rvalue 或 function lvalue；5.2.2.1 按目标类型的拷贝初始化选转换，再用结果去初始化引用。`const int& r = s`（`operator volatile int&`）不能走 5.2.1.2，也过不了 5.1.2，进 5.2.2.1 后因丢掉 volatile 非法。这个例子正好说明 5.2.2.1 为什么要把结果送回去重走 /5：回去以后才会有 cv 检查。
- **直接绑定的用处**：它影响 [over.ics.ref] 的转换序列和 [expr.cond]/4.1 的 “must bind directly to an lvalue”。两处引文、例子和结果都对。
- **例子**：它写的 11 个小例子，8 种组合的结果都和它说的一样；`const X& r = 0;` 在 `-fno-elide-constructors` 下也只有一次 `X(int)`、一次 `~X`，没有第二个 X。

**要纠正的**：

**1. 开头的“5.2.2.1 是直接绑定”是错的，错误还带进了后面。** 开头那一段他单独贴过，核对和依据在第十六节（末句为什么能读成两种，CWG 1604 和 2704 怎么说），12.2.7 和 15.6 也讲过：他的前提是对的，5.2.1.2 直接绑定，5.2.2 整条（包括 5.2.2.1）间接绑定。这里只补两条别处没有的依据，再列这个错误在它后文里的表现。

**依据一：N4140 里末句的括号，字面上就盖住 5.2.2.1 的构造函数路径。** 5.2.2.1 要求按拷贝初始化选转换。选中构造函数时，N4140 的 [dcl.init] 对这一支的描述是：

**原文**（N4140 [dcl.init]/17.6.2 的后半）：

> The function selected is called with the initializer expression as its argument; if the function is a constructor, the call initializes a temporary of the cv-unqualified version of the destination type. The temporary is a prvalue. The result of the call (which is the temporary for the constructor case) is then used to direct-initialize, according to the rules above, the object that is the destination of the copy-initialization.

**译**：被选中的函数以初始化表达式为实参被调用；如果该函数是构造函数，这次调用就初始化一个目标类型的无 cv 限定版本的临时对象。这个临时对象是 prvalue。调用的结果（构造函数情形下就是那个临时对象）随后按上述规则用来直接初始化作为拷贝初始化目标的那个对象。

所以 N4140 里的 `const X& r = 0;`（`X(int)`）就是“用初始化表达式 `0` 创建并初始化一个临时对象”，正是末句括号说的 “the last”。它自己对 N4140“最后一种”的解释（“创建临时对象并从初始化表达式初始化”）恰好描述了这条路径。N4659 把这句改成了 “the call is a prvalue … whose result object is initialized by the constructor”，末句括号也换了措辞（见第 3 条）。

**依据二：cppreference 把 5.2.2.1 和 5.2.2.2 都放在 “Indirect binding” 下面。**

**原文**（cppreference，Reference initialization，Indirect binding）：

> If direct binding is not available, indirect binding is considered. In this case, T cannot be reference-related to U.
>
> If T or U is a class type, user-defined conversions are considered using the rules for copy-initialization of an object of type T by user-defined conversion.

**译**：如果直接绑定不可用，就考虑间接绑定。此时 T 不能与 U 引用相关（reference-related）。

如果 T 或 U 是类类型，则按“用用户定义转换拷贝初始化 T 类型对象”的规则考虑用户定义转换。

**这个错误在它后文里的表现**：C3 的对照表写“最终绑定：直接初始化引用，最终仍属于直接绑定”；结尾的“三个层次”把间接绑定只留给 5.2.2.2；“四个结论”第 3 条说“5.2.1.2 和 5.2.2.1 都属于直接绑定，只有 5.2.2.2 是间接绑定”。另外，它在 B1 里把拆开之前的 N3337 5.2.2 叫“通用间接绑定规则”，而 CWG 1604 拆开它时没有改末句（16.3）。接受它的读法，就得说这一拆让其中一半变成了直接绑定，CWG 1604 没有这样说。

**2. converted initializer 和 “cv1 T4” 不是 P0135R1 加的。** 它在 D5 把“5.2.1 增加 converted initializer 和实质化”记在 P0135R1 名下，在 D6 又说 “cv1 T4” 是 P0490R0 的 GB 19 补的，前后不一。R1 原稿对 5.2.1 只在末尾插了一小句 “after applying the temporary materialization conversion ([conv.rval])”（在施行临时量实质化转换之后）。“converted initializer” 这个名字和 “T4 调整为 cv1 T4” 都是 GB-19 加的：P0490R0（2016-11-11）里的标题是 “GB 19: missing cv-qualification when materializing a temporary object”（实质化临时对象时缺少 cv 限定），草案里是单独的提交 `e8e467290`。N4659 里这一句的原文和来历见 12.3 和 15.3.3 ⑩。

**3. 它列的 P0135R1 改动漏了 /5 末句括号这一项，而这一项和第 1 条有关。** 它说主要有三项（5.2.1.1 改 rvalue、5.2.1 加实质化、5.2.2.2 改写）。R1 对 [dcl.init.ref] 还改了 /5 末句的括号，由 “creating and initializing a temporary from the initializer expression” 换成现在的 “implicitly converting the initializer expression to the underlying type of the reference”；5.2.1.2 的 “xvalue, class prvalue” 换成 “rvalue”，它在 C1 里讲了。R1 没有动 5.2.2.1，也没有改它在 /5 里的位置。括号的新措辞是配合新的 5.2.2.2 写的，这是末句能读成两种的原因（16.3），不是 5.2.2.1 改成直接绑定的证据。

**4. CWG 391 的例子和解释走样。** 它给的例子和页面上的不一样（页面上 `nc()` 只声明、不定义，两行的注释是 “Ill-formed” 和 “Ok - binds directly to rvalue”），这点无伤大雅（这两个调用在 `-std=c++11` 起两家编译器都接受；`-std=c++98/03 -pedantic-errors` 下 clang 14 对 `g(nc())` 报 “C++98 requires an accessible copy constructor for class 'nc' when binding a reference to a temporary; was private”，g++ 11.4 不报）。要紧的是它对 `g(nc().by_ref())` 的解释：“如果中间额外复制了一份对象，返回的引用就不再指向原本的对象了”。页面讲的不是这个：

**原文**（CWG 391，Rationale）：

> The standard allows code to call a member function on an rvalue of class type (…). This means that the implementation can be forced to bind the reference directly, with no freedom to create any temporary copies.

**译**：标准允许对类类型的 rvalue 调用成员函数（……）。这意味着实现可能被迫直接绑定引用，没有创建任何临时副本的自由。

也就是说，这个例子是用来说明“实现可以多拷一次”的自由本来就站不住：成员函数调用会逼着实现把 rvalue 放在一个可寻址的位置、直接绑定，既然实现本来就得做到，不如明文要求直接绑定。另外“短生命周期”只是原始提案和页面标题的说法，最后的决议要求所有情形都直接绑定（15.3.1 引了 2004 年 3 月的会议记录）。它说“直接绑定最早就不只是一个性能描述，它还涉及引用最终是否绑定到正确的对象身份”，也是它自己的概括：页面上讲的是能不能多拷一次、拷贝构造函数要不要可访问。

**5. “void prvalue 是特殊情况”不准。** 5.2.1.1 对 void 没有特殊规定，void 根本绑不了引用：没有 “void 的引用” 这种类型，规则轮不到它。

```cpp
void f();
void&& r = f();   // error: 没有 void 的引用
```

**6. 引 P0135R0 时有两处要分清出处。** 一是 “The first rule here already exists in the standard…”：这里的 “first rule” 是 R0 清单里的第一条 “when a prvalue is bound to a reference”，不是整个“临时量实质化”。R0 当时只列了六种要建临时对象（“materialized”）的场合，“temporary materialization conversion” 这个名字是 R1 起草 [conv.rval] 时才有的，所以它把这句译成“针对非类、非数组类型 prvalue 的临时量实质化规则原本就已经存在”说宽了。二是 prvalue 的定义：它引的 “initializes an object, bit-field, or operand of an operator” 是 R0 的措辞，N4659 [basic.lval]/1.2 的最终措辞是 “initializes an object or a bit-field, or computes the value of the operand of an operator, as specified by the context in which it appears”。它标明了是 R0，不算错，但读的人容易当成标准原文。

**7. D2 里标成 N3337 的 5.2.1.1 引文，其实是 N4140 的措辞。** 它在 D2 把 “is an xvalue (but not a bit-field), class prvalue, array prvalue or function lvalue” 当成 N3337 的 5.2.1.1。N3337 的原文是 “is an xvalue, class prvalue, array prvalue or function lvalue and “cv1 T1” is reference-compatible with “cv2 T2”, or”（15.3.2 引过），没有 “(but not a bit-field)”；带这个括号的是 N4140（它在 A1 里引的那条）。不影响它的论证，但标了 N3337 的引文要对版本。

**没有出处的推断**：

- **a 里“为什么 C++14 不列标量 prvalue”**：它的解释（旧模型里类、数组 prvalue 与临时对象相联系，标量 prvalue 是不关联对象的值）是读 [basic.lval]/1 得出的，方向对，但 N3337、N4140、CWG 页面和 P0135 都没有写这个理由；最接近的原话是 R0 的 “the first rule here already exists in the standard, to support prvalues of non-class, non-array type”，即标量 prvalue 绑引用本来就要造临时对象。
- **c 里“为什么分成两条”**：标准没写理由。CWG 页面写明的动机只有两个：CWG 1604 去掉双临时对象，CWG 1571 堵 cv 漏洞。它的“从源类出发 / 从目标类型出发”是对两条规则形状的概括，概括得贴切，但不是出处里的话。
- **d 里 CWG 391 的“对象身份”**：见第 4 条。

**逐条对照**：

| 位置 | 它的论断 | 结果 | 依据 |
|---|---|---|---|
| 序言 | 5.1.1、5.1.2、5.2.1.1、5.2.1.2 是直接绑定 | ✓ | /5 末句；[over.match.ref]/1 |
| 序言 | **5.2.2.1 也是直接绑定，只有 5.2.2.2 是间接绑定；他的前提需要修正** | ✗ | 第 1 条；第十六节 |
| 序言 | /5 末句的原文和译文；N4140 的“最后一种”是造临时对象，N4659 的是隐式转换为底层类型 | ✓ | 逐字 |
| A1 | N4140 5.2.1.1 没有标量 prvalue；N4140 [basic.lval]/1 的 rvalue 定义 | ✓ | 逐字 |
| A1 | 旧模型里类、数组 prvalue 与临时对象相联系、标量 prvalue 不关联对象，所以 5.2.1.1 没列标量 | △ | 方向对，理由没有出处 |
| A2 | P0135R0 的三句引文 | ✓ | R0 逐字 |
| A2 | 把 R0 的 prvalue 措辞当 prvalue 的定义 | △ | 第 6 条 |
| A2 | N4659 [basic.lval]/1 “An rvalue is a prvalue or an xvalue.”，/2 的 result object 两句 | ✓ | 逐字 |
| A2 | void prvalue 是 5.2.1.1 的特殊情况 | △ | 第 5 条 |
| A3 | `int&& r1 = 42;` 走 5.2.1.1 加实质化，`double&& r2 = 42;` 走 5.2.2.2 | ✓ | N4659；两例 8 种组合都过 |
| A3 | R0 的 “first rule” 译成“……临时量实质化规则原本就已经存在” | △ | 第 6 条 |
| B | N4140 “If T1 is a class type”、N4659 “If T1 or T2 is a class type and T1 is not reference-related to T2” | ✓ | 逐字 |
| B | “T1 or T2” 来自 CWG 1571，不是 P0135 | ✓ | CWG 1571 页；R1 无标记 |
| B1 | CWG 1604：2013 提出、2014-02 DR、`X(int)` 例子、双临时对象 | ✓ | CWG 1604 页；例子 8 种组合都过 |
| B2 | CWG 1571：2014-11 DR、`operator volatile int&` 例子、“CWG felt …” | ✓ | CWG 1571 页；例子 8 种组合全拒 |
| C1 | 5.2.1.2 的引文（N4140、N4659）和 `operator B()` 的例子 | ✓ | 逐字；例子 8 种组合都过 |
| C2 | 5.2.2.1 的引文；`const X& r = 0;` 一路走下来，没有第二个 X 对象 | ✓ | 逐字；8 种组合都过；`-fno-elide-constructors` 下只有一次 `X(int)`、一次 `~X` |
| C3 | 5.2.1.2 从源类出发，5.2.2.1 从目标类型出发 | ✓ | 对两条规则形状的概括，无出处 |
| C3 | 对照表“最终绑定：直接初始化引用，最终仍属于直接绑定” | ✗ | 第 1 条 |
| D1 | CWG 391 的例子和解释 | △ | 第 4 条 |
| D1 | CWG 589：直接绑定影响 [over.ics.ref] 和 [expr.cond] | ✓ | CWG 589 页 |
| D2 | N3337 的结构和三处引文 | △ | 5.2.1.2、5.2.2 逐字（N3337 的 5.2.1.2 写 “can be implicitly converted to”）；5.2.1.1 的引文是 N4140 的措辞（第 7 条） |
| D3、D4 | CWG 1604、1571 的经过 | ✓ | 同 B1、B2 |
| D5 | P0135R1 对 [dcl.init.ref] 的三项修改 | △ | 第 2、3 条 |
| D5 | Drafting note 的引文和例子 | ✓ | R1 对得上 |
| D6 | P0490R0 的 GB 19 加 “cv1 T4” | ✓ | P0490R0 |
| 末 | [over.ics.ref]/1 的引文与例子；[expr.cond]/4.1 的引文与例子 | ✓ | 逐字；例子 8 种组合都过 |
| 末 | “三个层次”“四个结论”第 3 条把 5.2.2.1 归直接绑定 | ✗ | 第 1 条 |

**没验证的**：

1. “5.2.2.1 是间接绑定”就标准正文而言是读条文加旁证：没有哪一句逐字这样写，最接近的是 [over.match.copy]/1 的 Note；CWG 2704 说了原意，但它是 open，没有进标准。
2. 我没去试它回答里各链接（包括带 `utm_source=chatgpt.com` 的）现在能不能打开，只核了它引的内容。
3. CWG 391 只看了页面上的决议文字，没有去取 C++03 原文逐句对。
4. 两条规则为什么分开，除了 CWG 1604、1571 页面上写明的动机，我没有找到更多出处。
5. 指向第十二、十五、十六节的“见 12.3”“见 15.3.3 ⑩”等，是我对着当前笔记找的位置；那几节日后重排，指针要跟着改。

## 十八、`const int& r2 = a;` 的两轮追问：提问和回答原文

12-09 围绕 CWG 1571 的例子 `struct A { operator volatile int&(); } a; const int& r2 = a;`（N4140 字面合法，CWG 1571 之后病态；规则链见 12.2.8、12.4.1 的表和 15.3.3 ⑦）连问了四轮，这里放最后两轮的提问和回答。前两轮（r2 在 N4140 下怎么走、第 ⑤ 步 volatile 读为什么要列）没放进来，回答里说的“上一条”指它们。

提问和回答都原样放在这里，没有改动。回答里的块引用逐条对过 N4140、N4659 原文；实测的小例子在 g++ 11.4、clang 14 各 `-std=c++11/14/17/20`，共 8 种组合下重跑过，结果和回答里说的一致。两个回答末尾的“我没改笔记”“记忆里补了一条”是当时聊天里的话。

### 18.1 第 3 轮：“一次初始化”、转换序列的顺序、“视为产出 X”、直接绑定不“读”

**提问**：

````text
1.它是一次初始化：临时对象一出生就带着值，没有“先造出来再赋值”的中间状态。
为什么要强调这个？
2.用户定义转换序列由一个初始标准转换序列、一个用户定义转换、再一个第二标准转换序列依次组成。这个顺序和组合是必须严格按照定义走吗？必须1,2,3,
3.返回 cv2 X 引用的转换函数，其调用结果是相应的 lvalue 或 xvalue，类型为 cv2 X；但在这次候选函数选择过程中，将其视为产生 X。  这个可否视作是表达式的引用那条规则，如果是引用，则调整为T的类型？

：通常的左值到右值、数组到指针、函数到指针这几种标准转换，在做这类到 lvalue 的直接绑定时不需要，因此被抑制。

   所以直接绑定时初始化不读，之后每次通过引用访问才读。造临时对象的路径相反：初始化时读一次，之后引用只是普通 const int 的别名。也不太懂
````

**回答**：

````text
先给四条短答，细节在后面。

1. “一次初始化”是我多加的防误读，不是推演必需的。
2. 顺序固定；第 1、3 项可以为空，第 2 项必须有且只有一个。
3. 你的理解前半句对，后半句“视为产出 X”（去掉 cv）不是 [expr]/5 给的。
4. 第 4 条我重讲：直接绑定是“起别名”，不取值；间接绑定是“造新对象”，要取一次值。

## 1. 为什么强调“是一次初始化”

你原话“先创建一个 const int 对象，然后用 a 初始化”没错。我担心的是“int& 的值复制给 const int 对象”里的“复制”被理解成赋值。三个理由：

- **`const` 对象没法赋值。** 临时 `const int` 的值只能在“出生”时由初始化放进去，“先造出来、再赋值”的模型在这里不成立。实测（g++ 11.4 / clang 14 × `-std=c++11/14/17/20`，共 8 种组合，结果一致）：
  - `const int c1 = 5;` 通过。
  - `const int c2;`（不初始化）被拒。
  - `const int c3 = 0;` 之后在函数里写 `c3 = 1;` 被拒。
- **找规则要去对地方。** 初始化的规则在 [dcl.init]（17.7 等），赋值的规则在 [expr.ass]。[dcl.init.ref]/5.2.2.2 的原话也是 “created and copy-initialized”。
- **类类型上两者走不同的函数**（构造函数 vs 赋值运算符），标准对类和非类统一用“初始化”的措辞。`int` 上看不出差别，规则路径一样。

我上一条写的“没有中间状态”说得过满。标准只写了 “created and copy-initialized” 这一个动作，没有描述“有了对象、还没有值”的状态，也没有任何赋值表达式去写它，我想说的是这个。

## 2. 用户定义转换序列：顺序和组合

**顺序固定、不能颠倒；组合里第 1、3 项可以为空，第 2 项必须有且只有一个。**

| 项 | 内容 | 能为空吗 | r2 里是什么 |
|---|---|---|---|
| 1 初始标准转换序列 | 把源表达式转成转换函数的隐含对象形参（构造函数则是转成构造函数的实参） | 可以（恒等） | 恒等：`a` 是 `A` 的 lvalue，直接绑给隐含对象形参 |
| 2 用户定义转换 | 一个转换函数或一个构造函数 | 不能为空，也不能有两个 | `A::operator volatile int&()` |
| 3 第二标准转换序列 | 把转换的结果转成目标类型 | 可以（恒等） | 左值到右值转换（`volatile int` lvalue → `int` prvalue） |

- **顺序为什么不能换：** 每一步吃上一步的输出，③ 的输入是 ② 的结果，② 的输入是 ① 的结果。[over.ics.user]/1 对 ① 写得很具体：

  > If the user-defined conversion is specified by a conversion function ([class.conv.fct]), the initial standard conversion sequence converts the source type to the implicit object parameter of the conversion function.

  译：如果用户定义转换由转换函数指定，初始标准转换序列把源类型转换成该转换函数的隐含对象形参。

- **① 和 ③ 各举一例**（8 种组合都编译通过）：
  - `struct S { operator short() const; }; long l = S();`：① 恒等，② `operator short()`，③ short→long（整型转换）。
  - `struct C { C(long); }; C c = 5;`：① int→long（整型转换），② 构造函数 `C(long)`，③ 恒等。
  - 对转换函数，① 基本就是恒等，因为 [over.match.funcs]/4 规定：

    > For conversion functions, the function is considered to be a member of the class of the implied object argument for the purpose of defining the type of the implicit object parameter.

    译：对转换函数，在确定隐含对象形参的类型时，把该函数视为隐含对象实参所属类的成员。

- **② 最多一个：** [class.conv]/4：

  > At most one user-defined conversion (constructor or conversion function) is implicitly applied to a single value.

  译：对同一个值，隐式地最多应用一个用户定义转换（构造函数或转换函数）。

  标准自己的例子：`struct X { operator int(); }; struct Y { operator X(); }; Y a; int b = a;` 是 error（要走 `Y→X→int` 两次），`int c = X(a);` 才行。我实测（8 种组合）：`A→B→int` 一步写被拒，拆成 `B b = a; int i = b;` 两个初始化就都过。“最多一个”是对一次转换说的，不是对整个程序。
- **这个定义主要用来比较转换的好坏。** [over.ics.rank]/3.2 规定，两条用户定义转换序列只有用了同一个转换函数/构造函数时才比较，比较的就是第二个标准转换序列：

  > User-defined conversion sequence U1 is a better conversion sequence than another user-defined conversion sequence U2 if they contain the same user-defined conversion function or constructor or they initialize the same class in an aggregate initialization and in either case the second standard conversion sequence of U1 is better than the second standard conversion sequence of U2.

  译：用户定义转换序列 U1 比另一条 U2 更好，当且仅当它们包含同一个用户定义转换函数或构造函数（或在聚合初始化中初始化同一个类），并且在这两种情形下 U1 的第二标准转换序列比 U2 的更好。

  标准例子：`struct A { operator short(); } a; int f(int); int f(float); int i = f(a);` 调 `f(int)`，因为 short→int 比 short→float 好。这就是上一条里 [over.match.best]/1.4 “从返回类型到目标类型的标准转换序列”的来由。
- **“严格按定义走”在语义上成立，在实现上不要求。** [intro.execution]/5 的 as-if 规则只要求可观察行为和抽象机器一致：

  > A conforming implementation executing a well-formed program shall produce the same observable behavior as one of the possible executions of the corresponding instance of the abstract machine with the same program and the same input.

  译：符合标准的实现执行良构程序时，必须产生与对应抽象机器的某一种可能执行相同的可观察行为（输入相同、程序相同）。

  所以恒等不生成代码，内联后各步可以合并，但转换函数只调一次、volatile 只读一次这类行为不能变。

## 3. “视为产出 X”是不是 [expr]/5

**前半句可以，后半句不行。**

| 层 | 对 `operator volatile int&()` 得到 | 依据 |
|---|---|---|
| 声明的返回类型 | `volatile int&` | 转换函数的声明 |
| 调用表达式的类型和值类别 | `volatile int`，lvalue | [expr]/5 + [expr.call]/10 |
| 挑选候选函数时“视为产出” | `int` | [over.match.conv]/1 自己的规定 |

- 第二层确实是 [expr]/5 的“引用调整成被引用类型”，所以 “return lvalues or xvalues … of type cv2 X” 这半句你的理解对。但它调整出来的是 `volatile int`，**cv 还在**，[expr]/5 不去 cv。
- 第三层去掉 cv2，是 [over.match.conv]/1 为选候选函数自己规定的。同一段上一句有同类规定：

  > Conversion functions that return a cv-qualified type are considered to yield the cv-unqualified version of that type for this process of selecting candidate functions.

  译：返回带 cv 限定类型的转换函数，在这次挑选候选函数的过程中，被视为产出该类型去掉 cv 的版本。

  下一句用 “therefore” 连起来，标准没有把“去 cv”的依据明写，我是按上一句这样读的。
- [over.match.ref]（直接绑定用）不做这个归一化，它直接看声明的返回类型 “lvalue reference to cv2 T2”，cv2 要参与 reference-compatible 判断。同一个转换函数在两处待遇不同，所以 r2 在直接绑定那条路上被排除、造临时对象那条路上被接受。
- 实测（8 种组合都过）：`operator const volatile int&()` 和 `operator int&&()` 都能用于 `int c = x;`，说明 cv 和引用种类在 [over.match.conv] 里确实被忽略。

## 4. 直接绑定“不读”、间接绑定“读一次”

**“读”是什么。** lvalue 指一个具体的对象（内存里的一个位置）。大多数表达式要的是位置里的**值**，编译器就对 lvalue 做“左值到右值转换”，到那个位置把值取出来。我说的“读”就是这个动作，比如 `int x = a;` 里 `a` 被读。

**引用要的是位置，不是值。** `const int& r1 = a;` 是让 `r1` 成为 `a` 这个对象的另一个名字，只需要知道“是哪个对象”，不需要里面的值。所以标准说，那三种转换在直接绑定到 lvalue 时不需要，被抑制（意思是不做）。这三种其实是同一类：把 lvalue 变成别的东西，分别是取值、数组变指向首元素的指针、函数变函数指针。

标准原例（[dcl.init.ref]/1）：

```cpp
int (&ra)[3] = a;       // ra refers to the array a
int (&rg)(int) = g;     // rg refers to the function g
```

`ra` 是数组本身，不是指针（数组到指针被抑制）。实测（8 种组合一致）：`sizeof(ra) == 12`，`sizeof(int*) == 8`。

**直接绑定与间接绑定对比：**

```cpp
int a = 1;
const int&  r1 = a;     // 直接绑定
const long& r2 = a;     // 间接绑定
a = 2;                  // 之后 r1 == 2，r2 == 1
```

```
直接绑定：r1 ──► a                              r1 就是 a 的另一个名字
间接绑定：a ──初始化时读一次值──► 临时 const long ◄── r2     r2 是临时对象的名字
```

- **直接绑定：** 初始化这一刻不取 `a` 的值。之后每次你把 `r1` 当值用（比如传给 `printf`），才去 `a` 里取当时的值。
- **间接绑定：** `long` 和 `int` 不是同一个类型，没法直接绑，标准造一个新的 `const long` 临时对象，它的值来自 `a`。要装值，就必须在初始化的这一刻取 `a` 的值一次（先左值到右值，再 int→long）。之后 `r2` 是这个临时对象的名字，`a` 以后怎么变它都不知道。
- **“别名”：** 就是同一个对象的另一个名字。我说“之后引用只是普通 `const int` 的别名”，指的是 `r2` 以后只是那个临时对象的名字，用 `r2` 就是用那个临时对象，和源对象没有关系。

实测（8 种组合一致）：`r1=2 r2=1`，`&r1 == &a` 为真，`&r2 == &a` 为假。

**回到 volatile 的例子。** 道理一样，只是源对象是 volatile，“读”本身成了可观察的副作用，“读几次、什么时候读”就有意义了：

- `const volatile int& rd = f;` 是直接绑定，初始化时读 0 次，以后每次用 `rd` 都读 `f.v`。
- `const int& rt = s;` 的转换函数返回 `volatile short&`，经临时对象：初始化时读 1 次，以后读的是临时对象，不再碰 `s.v`。
- 把 `f.v`、`s.v` 都改成 7 后，`rd` 读到 7，`rt` 还是 42（上一条的实测）。

我没改笔记。记忆里补了一条做法：补充句动笔前先问“删掉它，主结论受不受影响”。
````

### 18.2 第 4 轮：“直接初始化引用”是不是再走一遍引用初始化规则

**提问**：

````text
对于 `const int& r2 = a`：

- T1 是 int；
- T2 是 A；
- T2 是类类型；
- 二者不 reference-related。

因此进入修正后的 5.2.2.1。



然后，转换函数调用的结果用于直接初始化引用。

直接初始化引用 这个是再重新走一边引用初始化规则把
````

**回答**：

````text
对，是再走一遍引用初始化规则。“direct-initialize the reference”的意思是：把转换函数调用的结果当作新的初始化表达式，对同一个引用 `const int&` 再初始化一次，也就是再走一遍 [dcl.init]/17.2，进入 [dcl.init.ref]/5。依据：

> If the destination type is a reference type, see [dcl.init.ref].

译：如果目标类型是引用类型，见 [dcl.init.ref]。

对引用做任何初始化都要走 /5，所以“直接初始化引用”就是再走一遍 /5，只是这一遍的初始化表达式换成了调用的结果。你贴的那段还差一个前提：能进 5.2.2.1，是因为前面所有“直接绑定”的路（5.1.1、5.1.2、5.2.1.1、5.2.1.2）在第一遍都失败了。

## 两遍对照（r2，N4659）

| | 第一遍：初始化器 `a` | 第二遍：初始化器 = 调用的结果 |
|---|---|---|
| 初始化器是什么 | `a`：`A` 的 lvalue | `a.operator volatile int&()` 的结果：`volatile int` 的 lvalue |
| T2 | `A`（类） | `volatile int`（非类） |
| 5.1.1（lvalue 且 reference-compatible） | ✗ `int` 与 `A` 无关 | ✗ 相关，但 `const` 不含 `volatile` |
| 5.1.2（类，经转换函数得 lvalue） | ✗ 没有候选 | ✗ T2 不是类 |
| 5.2.1.1 / 5.2.1.2 | ✗ | ✗ 是 lvalue，不是 rvalue |
| 5.2.2.1（T1 或 T2 是类，且不 reference-related） | ✓ 进入：选转换函数、调用、拿结果 | ✗ T1、T2 都不是类，不进 |
| 5.2.2.2 与 5.2.2.3 | — | 进 5.2.2.2；T1 与 T2 reference-related，5.2.2.3 要求 cv1 不少于 cv2，✗，病态 |

CWG 1571 的点就在这张表里：

- **N4140：** 只有第一遍。cv 检查拿 `int` 和 `A` 比，没东西可比，r2 就合法了。
- **N4659：** 多了第二遍。被比的变成 `int` 和 `volatile int`，检查终于有了对象。N4659 的标准例子就是这个情形：

  ```cpp
  struct A { operator volatile int&(); } a;
  const int& r3 = a;              // error: cv-qualifier dropped
                                  // from result of conversion function
  ```

注释写的是 “from result of conversion function”，说明进第二遍的是调用的原始结果（`volatile int` 的 lvalue），不是读出值之后的 prvalue。

## 两个 “direct” 不是一回事

- “direct-initialize the reference”的 direct 说的是**初始化的形式**。[dcl.init]/16：

  > The initialization that occurs in the forms T x(a); T x{a}; as well as in new expressions, static_cast expressions, functional notation type conversions, mem-initializers, and the braced-init-list form of a condition is called direct-initialization.

  译：`T x(a);`、`T x{a};` 这两种形式，以及 new 表达式、static_cast 表达式、函数式类型转换、mem-initializer 和条件里的花括号形式，所发生的初始化叫直接初始化。

  所以第二遍相当于写 `const int& r(<结果>)`。
- “直接绑定”说的是**绑定方式**：引用绑在初始化器本身那个对象上，而不是新造的副本。5.2.2.1 整条属于间接绑定（/5 末句）。

对引用来说，`=` 形式和 `()` 形式走的规则一样，所以第二遍用 direct 形式不改变结论。实测（g++ 11.4 / clang 14 × `-std=c++11/14/17/20`，共 8 种组合，每行结果一致）：

| 写法 | 结果 |
|---|---|
| `const int& r2 = a;` | 被拒 |
| `const int& r5(a);` | 被拒 |
| `const int& r6(a.operator volatile int&());`（手写第二遍，等于 r1 的另一种写法） | 被拒 |
| 转换函数返回 `int` prvalue：`const int& r7 = s;` 和手写的 `const int& r8(s.operator int());` | 都通过 |

最后一行说明第二遍不总是失败：结果是 prvalue 时没有 cv 问题，引用绑到由它实质化出的临时对象上。

## 第二遍不再考虑用户定义转换

第一遍已经用掉了一次用户定义转换，[class.conv]/4 规定最多一个。所以 5.2.2.1 末句写明：

> For this direct-initialization, user-defined conversions are not considered.

译：对这次直接初始化，不再考虑用户定义转换。

笔记里 15.3.2 ⑥（CWG 1604，有手写 `const C1& r(C1(42))` 的对照和计数实验）和 15.3.3 ⑦（CWG 1571 这个例子）已经讲过这个结构。这里补的是 r2 的两遍对照表。

我没改笔记，只在记忆里补了一条。
````

## 十九、直接绑定和间接绑定到底怎么分：连问五轮后的整理，附 GPT 的回答和核对

12-10 他先问“5.2.2.1 到底是直接还是间接绑定，请更严谨地论证，包括标准、cppreference 和一些大佬著作里的描述”，接着连问四轮：

1. 15.6 里“直接一侧不创建新的 T1 对象”和 `const int&& i = 10;`（5.2.1，已经实质化）对不上；prvalue 这块“感觉都是临时量实质化，为什么有的直接有的间接”。
2. 转换函数把 `X` 变成 `int`，为什么不算“不同类型的转换”，它和 5.2.2.2 里 `double` 变 `int` 有什么不同。
3. 区别到底是什么，是不是标准规定、没有为什么，有没有设计哲学或历史遗留。
4. 5.2.2.1 也可以调用源的转换函数，也是间接绑定，我上一句概括（“直接是含它的转换函数交出的值”）会误导人；他说“越来越误导我”。

我每轮换一个说法（“有没有转换”“现成的和新造的”“类型对得上”“找和造”），每个都被他用现成的例子问倒。第五轮他贴来 GPT 的回答让我参考，并要我把整理后的回答和 GPT 的回答追加到笔记。本节分三部分：整理后的回答（19.1 到 19.7），对 GPT 回答的核对（19.8，没验证的在 19.9），他的提问和 GPT 回答的原文（19.10）。

本节只补前面各节没有的。末句的原文和两种读法见 16.3；[over.match.copy]/1 的 Note 和 [dcl.init]/17.6.2 见 17.2；[over.match.ref] 与 [over.match.conv] 的原文、5.2.1.2 与 5.2.2.1 的对比表、CWG 1827 和 CWG 1650 见 15.6；P0135R1 的 Drafting note 见 15.4。**15.1 第 3 点、15.6 的短答和第 4 点里有几句不成立，更正在 19.2，以本节为准。**

核对的做法：条文取草案仓库 n3337、n4140、n4659 和 main 的源文件；CWG 议题取 cplusplus.github.io 的三页汇总（active、closed、defects，页头日期 2026-11-19，共 3244 个议题）；草案仓库的议题用 `gh api` 读原文；GCC 取 11.4.0 的 `gcc/cp/call.c`，Clang 取 14.0.0 的 `clang/lib/Sema/`，都从 GitHub 对应的 tag 下载；书取 archive.org 上的扫描 OCR 文本；cppreference 取 12-08 抓取的页面。代码块用 g++ 11.4、clang 14 各编译 `-std=c++11/14/17/20`（下称八种组合），带 `main` 和运行时断言的也运行过。

### 19.1 先放结论

1. **直接/间接是标准列举出来的分类，不是从“有没有类型转换”推出来的。** [dcl.init.ref]/5 的末句规定：除最后一条以外的情形，都说引用 bind directly（“最后一条”指整条 5.2.2，见 16.3）。所以“间接”就是落进最后一条：对初始化器按 T1 做一次通用的隐式转换（拷贝初始化），再绑结果。转换函数那一支（`X`→`int`）有转换，却是直接；派生到基类也是转换（[over.ics.ref] 叫 derived-to-base Conversion），也是直接。“有没有转换”画不出这条线。
2. **判法就是按条文顺序走。** 先看直接的几条：初始化器自己，或被 [over.match.ref] 选中的转换函数的返回值，类型 reference-compatible、值类别合适？成立就是直接；都不成立，才落进最后一条，间接。5.2.2.1 也调用源的转换函数，也是间接（19.4）。
3. **同一个转换函数，换个目标，标签就变。** `operator int&()` 对 `int&` 是直接（引用是 `s.i` 的别名），对 `const long&` 是间接（调的是同一个函数，之后还要 int 转 long，绑到新的临时对象）（19.4 的代码）。
4. **能观察到“别名还是副本”的，只有已经存在的对象。** 左值、xvalue、转换函数返回的引用：直接是别名，间接是绑到装着转换后的值的新对象。prvalue 没有现成的对象可别名，直接和间接都以一次临时量实质化收尾，区别只在实质化之前有没有再转到 T1，能观察到的只有重载决议里转换序列的排名；C++14 到 C++17 标量 prvalue 改了归类，行为没变（19.5）。
5. **再往下没有更深的判据。** 为什么转换函数那一支在直接侧、标量 prvalue 什么时候并进直接，是历史和约定（19.6）。我之前给过的几句口诀都有反例，别用（19.2）。
6. **5.2.2.1 是间接绑定。** 16.3 和 17.2 的依据之外，又找到几处出处（19.7）：Richard Smith 2018 年说末句指整个最后一条，CWG 全库检索里没有一处把最后一条的子条款叫直接，GCC 的注释写了 “Only the cases above are "direct bindings"”，两家编译器的实验结果都与“间接”一致。

### 19.2 他的五轮提问，我每轮说了什么、错在哪

| 轮 | 他的问题 | 我当时的说法 | 他用来问倒的例子或条文 |
|---|---|---|---|
| 1 | 5.2.2.1 到底直接还是间接，要更严谨的论证 | 间接（依据见 19.7） | 无 |
| 2 | 直接一侧“不创建新对象”与 `const int&& i = 10;` 对不上；prvalue 为什么有的直接有的间接 | 15.6 第 4 点的推断：直接找现成的，间接造新的 | `const int&& i = 10;` 在 C++17 是 5.2.1.1，要实质化；标准例子 `B&& rrb = x;` 叫 bound directly to the result of operator B |
| 3 | 转换函数把 `X` 变成 `int` 为什么不算转换，和 5.2.2.2 里 `double` 变 `int` 有什么不同 | “对得上就直接，对不上就间接”，“直接是没有转换” | 转换函数是用户定义转换（[class.conv]/1；[over.ics.ref]/1 叫 user-defined conversion sequence）；C++14 里这两个例子走同一条（5.2.2.2；C++11 是不分子条款的 5.2.2） |
| 4 | 区别到底是什么，是不是标准规定，有没有设计或历史 | “转换函数的候选只收返回类型已对得上的”，“找”和“造” | 这只是在复述规则，没回答“为什么叫直接”；他说“这个也不能回答我的问题” |
| 5 | 5.2.2.1 也可以调用源的转换函数，不也是间接吗 | “直接是含转换函数交出的、类型已对得上的值” | 5.2.2.1 确实也调源的转换函数；[over.match.conv] 的候选包括返回类型正好是 T 的，它们没变成间接，只因为 5.2.1.2 排在前面（19.4） |

笔记里下面几句要更正（里面对的部分见更正的最后一条）：

**原文**（笔记 15.1 第 3 点）：

> 直接是“别名一个现成的东西”，间接是“造一个新的临时对象”。

**原文**（笔记 15.6 短答）：

> 只看转换函数，引用绑到转换函数返回的那个东西本身，不创建新的 T1 对象，这是直接绑定。

**原文**（笔记 15.6 第 4 点第二小点）：

> 直接一侧找的是初始化器本身（5.1.1、5.2.1.1）或转换函数交出来的东西（5.1.2、5.2.1.2），都不创建新的 T1 对象；找不到，才造临时对象（5.2.2）

**原文**（笔记 15.6 第 4 点第三小点）：

> 转换函数能“交出”现成的东西，转换构造函数只能造新的

更正（以本节为准）：

- **直接一侧也会创建临时对象。** C++17 起，5.2.1.1、5.2.1.2 碰到 prvalue 都要做临时量实质化；标准自己的例子 `B&& rrb = x;`（`operator B()` 返回 prvalue）写的是 “bound directly to the result of operator B”。能成立的说法是：直接是绑到初始化器（或转换函数）自己给出的值，间接是先把值转成 T1 再绑；只有已经存在的对象（左值、xvalue、转换函数返回的引用）才有“别名”和“副本”的区别（19.4、19.5）。
- **“转换函数能交出现成的东西”只对返回 lvalue 或 xvalue 成立。** 转换函数返回 prvalue 时，对象是函数造出来的，仍然是直接绑定（5.2.1.2）。同一句的后半“转换构造函数只能造新的，所以只出现在间接一侧”是对的。
- **仍然成立的：** 先试直接、再试间接（CWG 1827，15.6）；5.2.1.2 只收转换函数，转换构造函数只在 5.2.2.1；15.6 对比表里“能是现成对象的别名吗”一行（它讲的是 5.1.2 的 lvalue 情形）；15.6 第 4 点第一小点（直接绑定到转换函数的结果，省掉一次拷贝，也不会切片）。

### 19.3 标准里的分类和判定顺序

末句的原文和两种读法见 16.3，这里只列分支。下表按 N4659 的编号，括号里是现行草案（main）的编号；N4140 里 5.2.2.1 的条件是“T1 是类类型”、5.2.2.2 是“T1 是非类类型”，CWG 1571 之后才成了 N4659 的样子（15.3.3）。表里的条件是我对条文的简写。

| N4659（main） | 条件 | 分类 | 引用绑到 |
|---|---|---|---|
| 5.1.1（5.1.1） | 左值引用；初始化器是左值（非位域），T1 与 T2 reference-compatible | 直接 | 那个左值，或它的基类子对象 |
| 5.1.2（5.1.2） | 左值引用；T2 是类类型且与 T1 不相关；有转换函数（经 [over.match.ref] 选出）给出 reference-compatible 的左值 | 直接 | 转换函数返回的左值 |
| 5.2（5.2） | 其余情形：引用必须是 const 且非 volatile 的左值引用，或右值引用，否则非法 | 无 | 无 |
| 5.2.1.1（5.3.1） | 初始化器是 rvalue（非位域）或函数左值，reference-compatible | 直接 | 该值（prvalue 先实质化），或它的基类子对象 |
| 5.2.1.2（5.3.2） | T2 是类类型且与 T1 不相关；有转换函数（经 [over.match.ref] 选出）给出 reference-compatible 的 rvalue 或函数左值 | 直接 | converted initializer，即转换函数的结果（prvalue 先实质化） |
| 5.2.2.1（5.4.1） | T1 或 T2 是类类型（现行草案在 5.4 开头另要求 T1 与 T2 不相关） | 间接 | 按 T1 做拷贝初始化（[over.match.copy] 或 [over.match.conv]），调用结果再“直接初始化”引用 |
| 5.2.2.2（5.4.2） | 其余 | 间接 | 先隐式转换成 T1 的 prvalue，再实质化 |

- **“converted initializer” 是标准给直接绑定里被绑的那个值起的名字：** 5.2.1.1 里是初始化器本身，5.2.1.2 里是转换函数的结果（15.3.3 引过 N4659 的原文）。名字里就带 converted，标准没有否认转换函数是转换。
- **转换函数是用户定义转换。** [class.conv]/1 把构造函数和转换函数都叫 user-defined conversions；[over.ics.ref]/1 说直接绑定到转换函数的结果时，隐式转换序列是用户定义转换序列；它的第二标准转换，N4659 里只能是恒等或派生到基类，现行草案写成“按上面的规则确定”，多了函数指针转换和限定转换（15.6）。所以“直接”不等于“没有转换”。
- **末句的括号 “implicitly converting the initializer expression to the referenced type” 描述的是最后一条做的事。** 直接的几条没有这一步，它们靠 reference-compatible（[dcl.init.ref]/4：同类型或基类，cv 只能加不能减）把引用绑到已有的类型上。

### 19.4 同一个转换函数，两边都能出现

5.2.1.2（含 5.1.2）和 5.2.2.1 **都**会调用初始化器的类的转换函数，文字上两处的候选还有重叠：[over.match.conv]（5.2.2.1 在 T1 是非类类型时用）接受“返回类型是 T，或能经标准转换序列变成 T”的转换函数，T 本身在内；[over.match.ref]（5.2.1.2 用）收的是其中返回类型已经与 T reference-compatible、值类别合适的那些（两处原文见 15.6 第 1 点）。重叠的那部分函数，被排在前面的 5.1.2 或 5.2.1.2 先收走，所以是直接；落到 5.2.2.1 的，合法程序里转换函数的返回类型一般还要再转一步，或者值类别、cv 不合适而程序非法（标准例子 `Banana&& banana2 = Enigma();` 就是后一种）。**顺序和入选条件决定标签。**

下面这段代码里，两个初始化调用的是同一个 `operator int&()`：

```cpp
#include <cassert>

struct S {
    int i = 7;
    operator int&() { return i; }    // 返回 s.i 的左值引用
};

int main() {
    S s;
    int&        a = s;   // 5.1.2：直接。绑到转换函数返回的那个左值，也就是 s.i
    const long& b = s;   // 5.2.2.1：间接。调的是同一个转换函数，之后还要 int 转 long，绑到新的临时 long
    assert(&a == &s.i);
    s.i = 8;
    assert(a == 8);      // a 是 s.i 的别名，跟着变
    assert(b == 7);      // b 绑的是转换时得到的值，不跟着变
}
```

八种组合都编译并运行通过；把三个断言分别改反，各八种组合都在运行时 abort。`a` 的转换函数结果已经是引用要的左值，直接绑，是 `s.i` 的别名；`b` 的结果还要转成 `long`，落进最后一条，绑到一个装着 7 的新临时对象。**直接/间接是（初始化器，引用类型）这一对的属性，不是转换函数的属性，也不是“有没有调用转换函数”的属性。**

### 19.5 prvalue：实质化两边都有，区别在实质化之前

他的感觉是对的：C++17 起，prvalue 这条路上，直接和间接都以一次临时量实质化收尾。区别在被实质化的是哪个 prvalue：直接是初始化器（或转换函数）自己给出的那个，间接是初始化器转换成 T1 之后的新 prvalue。

```text
直接  const int&  r = 10;   10（int 的 prvalue） ──实质化──> 临时 int ──> r
间接  const long& r = 10;   10（int 的 prvalue） ──int 转 long──> long 的 prvalue ──实质化──> 临时 long ──> r
```

九个初始化的归类（N4659 与 N4140）：

| 例子 | N4659 | N4140 | 被实质化的 prvalue |
|---|---|---|---|
| `const int& r1 = i;`（`i` 是 int 左值） | 5.1.1 直接 | 5.1.1 直接 | 不实质化，绑 `i` 本身 |
| `const int&& r2 = 10;` | 5.2.1.1 直接 | 5.2.2.2 间接 | N4659：初始化器 `10` 本身；N4140：`10` 拷贝初始化出的临时 int |
| `const long& r3 = 10;` | 5.2.2.2 间接 | 5.2.2.2 间接 | `10` 转成 long 之后的新 prvalue |
| `const X& r4 = X(1);` | 5.2.1.1 直接 | 5.2.1.1 直接 | 初始化器 `X(1)` 本身 |
| `const X& r5 = 1;`（`X(int)`） | 5.2.2.1 间接 | 5.2.2.1 间接 | `1` 经 `X(int)` 得到的新 prvalue |
| `const int&& r6 = xi;`（`operator int()`） | 5.2.1.2 直接 | 5.2.2.2 间接 | 转换函数返回的 prvalue |
| `const int&& r7 = xd;`（`operator double()`） | 5.2.2.1 间接 | 5.2.2.2 间接 | double 转 int 之后的新 prvalue |
| `const long&& r8 = xi;`（`operator int()`） | 5.2.2.1 间接 | 5.2.2.2 间接 | int 转 long 之后的新 prvalue |
| `const int&& r9 = j;`（`double j`） | 5.2.2.2 间接 | 5.2.2.2 间接 | double 转 int 之后的新 prvalue |

```cpp
struct X  { X(int); };
struct XI { operator int(); };
struct XD { operator double(); };
double j = 5.5; int i = 1; XI xi; XD xd;

const int&   r1 = i;
const int&&  r2 = 10;
const long&  r3 = 10;
const X&     r4 = X(1);
const X&     r5 = 1;
const int&&  r6 = xi;
const int&&  r7 = xd;
const long&& r8 = xi;
const int&&  r9 = j;

int main() {}
```

八种组合都能编译。C++14 到 C++17 只有第 2、6 行改了归类（标量 prvalue 并入 5.2.1，P0135R1，见 15.4）；这两行的转换序列在两个版本里是同一个（第 6 行都是“用户定义转换加恒等”），所以行为没变，这也是 P0135R1 的 Drafting note 说这 “does not appear to affect any of the places where we use the term "bind directly"” 的意思（15.4）。他问的第 2 行 `const int&& r2 = 10;`，在 C++17 是直接、有实质化，在 C++14 是间接，两个版本里都造了一个临时 int。

在 prvalue 上，直接和间接的差别能观察到的只有转换序列的排名（[over.ics.ref]：直接绑定给恒等或派生到基类，经转换函数的直接绑定给用户定义转换序列，间接绑定给“转换成被引用类型”的完整序列）：

```cpp
struct S { operator int(); };
S s;

char      h(const int&);   long long h(const long&);
char      k(const int&);   long long k(const long&);
long long r(const S&);     char      r(const int&);

static_assert(sizeof(h(10)) == sizeof(char), "");       // 10 本身就是 int，没有转换
static_assert(sizeof(k(s)) == sizeof(char), "");        // 转换函数之后不再转换，胜过之后还要 int 转 long
static_assert(sizeof(r(s)) == sizeof(long long), "");   // 直接绑 s 本身（恒等）胜过经转换函数的绑定

int main() {}
```

八种组合都通过，三个断言改反后各八种组合都失败。`h(10)`：同样是对 prvalue 实质化，没有转换的胜过要转换的。`k(s)`：两个都经同一个转换函数，是用户定义转换序列，比较第二标准转换，恒等胜过 int 转 long。`r(s)`：经转换函数的“直接绑定”仍是用户定义转换序列，输给直接绑 `s` 本身的恒等绑定；如果“直接”等于“没有转换”，这两个会打平，调用就二义了。

### 19.6 为什么这样分：设计和历史

我没有在标准正文和议题里找到专门解释这条分类的理由。下面先列有出处的，再列我的推断。

**有出处的（议题页面核过）：**

**1. “bind directly” 这个词的用处是重载决议和条件运算符等几处。** 在 N4659 的 45 个 .tex 和现行草案 main 的 55 个 .tex 里逐个搜 bind(s)/bound directly 一类的写法，用到它的地方是：[over.match]、[over.match.ref]、[over.ics.ref]（重载决议），[expr.cond]，[expr.const]（converted constant expression），[dcl.ref] 里一条关于位域的 Note；现行草案还有 [class.temporary]（生命期延长）。CWG 589 的议题正文把重载决议和条件运算符这两处讲得最清楚：

**原文**（CWG 589）：

> However, this phrasing is important in determining the implicit conversion sequence for an argument passed to a parameter with reference type … Conceptually, this conversion sequence corresponds to copy-initializing a temporary of the underlying type with the argument expression.

**译**：然而，这个措辞对确定“传给引用类型形参的实参”的隐式转换序列很重要……从概念上说，这个转换序列相当于用实参表达式拷贝初始化一个底层类型的临时对象。

**2. C++03 里，class rvalue 绑引用，实现可以选直接绑，也可以拷贝进临时对象。** CWG 291 引的 C++03 原文：

**原文**（CWG 291，引 C++03 的 [dcl.init.ref]/5）：

> the implementation shall proceed in one of the following ways (except when initializing the implicit object parameter of a copy constructor) … The reference is bound to the object represented by the rvalue … or to a sub-object within that object. A temporary of type "cv1 T2" [sic] is created, and a constructor is called to copy the entire rvalue object into the temporary...

**译**：实现应按下面两种办法之一处理（初始化拷贝构造函数的隐含对象形参时除外）……引用绑到那个 rvalue 所表示的对象……或它里面的子对象。或者：创建一个类型为 “cv1 T2” 的临时对象（原文如此，页面标了 [sic]），调用构造函数把整个 rvalue 对象复制进这个临时对象……

**3. CWG 391（2002 提出，2005 入草案）要求不许拷贝，必须直接绑。** 页面写的动机：

**原文**（CWG 391）：

> The intention of the current wording is to provide the implementation freedom to construct an rvalue of class type at an arbitrary location and copy it zero or more times before binding any reference to it.

**译**：现行措辞的本意，是让实现有自由在任意位置构造一个类类型的 rvalue，并在把任何引用绑到它之前复制它零次或多次。

议题开头的话是 “… to allow reference binding to non-copyable rvalues in some cases”；这一条的下文见 17.2 第 4 条。

**4. CWG 656（2007 提出，2009 入草案）：转换函数返回 class rvalue 时，也直接绑到它里面的子对象。** 提出时的问题：

**原文**（CWG 656）：

> which seems to require that we create an A temporary copied from the return value of X::operator B() rather than bind directly to the A subobject.

**译**：这似乎要求我们造一个 A 的临时对象，由 X::operator B() 的返回值拷贝而来，而不是直接绑到那个 A 子对象上。

**5. CWG 589（2009 入草案）补上了末句。** “bind directly” 这个词原先只在 lvalue 那一条里出现（页面：“as it does for the cases that fall under the first bullet”），class 和 array rvalue 的直接绑定是 CWG 391、450 加的，条文里只写 “bound to”，没写 “bind directly”，于是重载决议里转换序列的判定和初始化实际做的事对不上，CWG 589 才补上这一句。

**6. CWG 1604（2014）把最后一条拆成两个子条款，末句没改**（16.3）；**P0135R1（C++17）把标量 prvalue 并进直接**（15.4）。

**我的推断（标准和议题都没写这个理由）：**

- **转换函数在直接侧，最初是因为 `operator T&()`。** 非 const 左值引用不能绑临时对象（5.2），从类对象初始化一个 `T&`，唯一的办法是绑转换函数返回的那个左值，所以它必须是直接的（5.1.2）。xvalue、class prvalue 的情形是后来仿照加进来的（上面 CWG 656），标量 prvalue 最晚（P0135R1）。转换构造函数不可能返回一个已有的对象，所以只在间接一侧。
- **“先试直接，再试间接”是有意的优先级。** CWG 1827 的会议记录说直接绑定的歧义不应该悄悄落到间接绑定（15.6）。

### 19.7 5.2.2.1 是间接绑定：补 16.3、17.2 里没有的出处

**1. 起草者自己的话。** Richard Smith 是 P0135R1 的作者，也是改末句括号的人。2018-03-18，在草案仓库的议题 #1750 里（GitHub 账号 zygoloid；#5805 里 Brian Bi 明说这是 Richard Smith 的话）：

**原文**（cplusplus/draft 议题 #1750，zygoloid，2018-03-18）：

> But we don't want to convert 5.4.1 and 5.4.2 to higher-level bullets, because we think that the "In all cases except the last, [...]" wording below intends to refer to all of 5.4, and converting those bullets to being 5.4 and 5.5 would further obscure the meaning of that sentence.

**译**：但我们不想把 5.4.1 和 5.4.2 提升成上一级的条款，因为我们认为下面那句 “In all cases except the last, […]” 想指的是整个 5.4，把它们改成 5.4 和 5.5 会让那句话的意思更模糊。

当时草案里最后一条是 5.4（Otherwise），它的两个子条款是 5.4.1 和 5.4.2。我取草案仓库 2018-02-12 的提交 e2075061 的 `declarators.tex` 核过结构：最后一条是 `Otherwise:`，下分 “If T1 or T2 is a class type …” 和 “Otherwise, the initializer expression is implicitly converted …”，末句括号还是 “to the underlying type of the reference”。这回答了 16.3 里我认为对 GPT 最有利的一点（P0135R1 改括号的同时改了最后一个子条款）：改括号的人说，指整条。Brian Bi 2022-08 在 #5805 里转述并同意，之后成了 CWG 2704（GitHub 上是 cplusplus/CWG 的 #171）：

**原文**（cplusplus/draft 议题 #5805，Brian Bi，2022-08-30）：

> In the discussion of issue #1750, Richard Smith says that he thinks that this refers to both sub-bullets of the last bullet. Based on the history of [dcl.init.ref] starting from CWG issue 1604, I agree.

**译**：在议题 #1750 的讨论里，Richard Smith 说，这指的是最后一条的两个子条款。根据 [dcl.init.ref] 从 CWG 1604 起的历史，我同意。

要如实带上的另一半：同一个账号 2018-05 在 #2047 里说过：

**原文**（cplusplus/draft 议题 #2047，zygoloid，2018-05-07）：

> [dcl.init.ref]/5.3 can use a conversion function to convert to a prvalue of any type, and appears to be a "binds directly" case (although the "binds directly" wording is unclear about which cases it applies to).

**译**：[dcl.init.ref]/5.3 可以用转换函数转换成任意类型的 prvalue，看起来是一个 “binds directly” 的情形（尽管 “binds directly” 的措辞没有说清它适用于哪些情形）。

所以措辞不清和意图指整条，是同时成立的。

**2. CWG 全库检索。** cwg_active、cwg_closed、cwg_defects 三页共 3244 个议题（编号到 3245）。用正则找 bind(s)/bound directly、direct binding 一类的写法，46 个议题命中；找 indirect binding、bind indirectly、indirect reference 一类的写法，6 个命中：1373、1571、1604、1650、1827、2704。这 6 个都把“落到最后一条”叫 indirect，没有一个把最后一条的子条款整体叫 direct（CWG 1604 的决议文字里，“direct binding” 出现在 5.2.2.1 的最后一句，指的是内层“用调用结果直接初始化引用”那一步，16.4 讲过）。其中：

- CWG 1571 的标题现在是 “cv-qualification for indirect reference binding via conversion function”，它改的正是 5.2.2.1 的转换函数路径。
- CWG 1650（2013-09 会议记录）：“The resolution for issue 1604 results in indirect binding to a subobject and will no longer cause slicing”；页面没写具体场景，方向一致。
- CWG 1827（2014-02 会议记录）：直接绑定因转换函数有歧义而失败后改用 `operator long()` 造临时对象，被称为 “falling through to do indirect binding”（15.6）。
- CWG 2985（2025-06 成为 DR）的说明里，把 “bind directly” 与 “there should never be an attempt to copy-initialize an X from Z to satisfy the reference binding” 对立起来说。

**3. 实现者怎么读。**

**原文**（GCC 11.4.0 `gcc/cp/call.c` 的 `reference_binding`，第 1901–1903 行）：

> From this point on, we conceptually need temporaries, even if we elide them.  Only the cases above are "direct bindings".

**译**：从这里往下，我们在概念上需要临时对象，即使会把它们优化掉。只有上面那些情形是“直接绑定”。

注释下面紧跟的是对 [over.ics.rank]（旧编号，今天的 [over.ics.ref]）的引文；构造函数路径在这一行之后，被标成 `need_temporary_p = true`（源码注释：“This reference binding, unlike those above, requires the creation of a temporary”）。`git blame` 显示注释这几行自 1999-07-26 起没改过（提交作者 Mark Mitchell）。

**原文**（Clang 14.0.0 `clang/lib/Sema/SemaOverload.cpp` 的 `TryReferenceInit`，第 4942–4950 行的注释）：

> When a parameter of reference type is not bound directly to an argument expression, the conversion sequence is the one required to convert the argument expression to the underlying type of the reference according to 13.3.3.1. Conceptually, this conversion sequence corresponds to copy-initializing a temporary of the underlying type with the argument expression.

**译**：当引用类型的形参不是直接绑到实参表达式时，转换序列就是把实参表达式按 13.3.3.1 转换成引用的底层类型所需要的那个序列。从概念上说，这个转换序列相当于用实参表达式拷贝初始化一个底层类型的临时对象。

注释之后调用的是 `TryImplicitConversion(S, Init, T1, …)`；`isDirectReferenceBinding()`（`SemaInit.cpp` 第 3502 行）是 Douglas Gregor 2010 年为条件运算符的 “must bind directly” 写的。两家的注释里都引了 [over.ics.ref]/2 的原文，它们读这条规则的方式和本节一致。

**4. 实验。** 标准里 [over.ics.ref] 和 [expr.cond] 的 “bind directly” 最容易写成可观察的程序。下面的代码，八种组合都编译通过：

```cpp
#include <string>
#include <type_traits>

struct X { X(int); };
struct S { operator int(); };
struct B {};
struct D : B {};
struct SB { operator B&&(); };
X x(1); long l = 0; B b; D d; bool c = true;

static_assert(std::is_same<decltype(c ? static_cast<X&&>(x) : 0), X>::value, "");
static_assert(std::is_same<decltype(c ? static_cast<long&&>(l) : S()), long>::value, "");
static_assert(std::is_same<decltype(c ? static_cast<B&&>(b) : static_cast<D&&>(d)), B&&>::value, "");
static_assert(std::is_same<decltype(c ? static_cast<B&&>(b) : SB()), B&&>::value, "");

struct Y { Y(int); };
char f(long);        long long f(const Y&);
char g(const char*); long long g(const std::string&);
static_assert(sizeof(f(0)) == sizeof(char), "");
static_assert(sizeof(g("abc")) == sizeof(char), "");

int main() {}
```

| 表达式 | 若 5.2.2.1 算直接 | 若算间接 | 实测（八种组合） |
|---|---|---|---|
| `c ? static_cast<X&&>(x) : 0` | `X&&` | `X` | `X` |
| `c ? static_cast<long&&>(l) : S()` | `long&&` | `long` | `long` |
| `c ? static_cast<B&&>(b) : static_cast<D&&>(d)`（对照） | `B&&` | `B&&` | `B&&` |
| `c ? static_cast<B&&>(b) : SB()`（对照，转换函数直接给出 `B&&`） | `B&&` | `B&&` | `B&&` |
| `f(0)`（`f(long)` 与 `f(const Y&)`） | 选 `f(const Y&)` | 选 `f(long)` | `f(long)` |
| `g("abc")`（`g(const char*)` 与 `g(const std::string&)`） | 二义 | 选 `g(const char*)` | `g(const char*)` |

“若算直接”一列是按 [expr.cond]/4 和 [over.ics.ref]/1 推出的预测。六个断言八种组合共 48 次编译，全部与“间接”一列一致；把六个断言的期望分别改反，48 次编译全部失败。这只能说明两家实现者怎么划分，不能代替标准。

**5. cppreference。**

**原文**（cppreference，Reference initialization，Initialization rules）：

> For non-list reference initialization, given the type of target as U, the reference either binds directly to target or binds to a value of type T converted from target. Direct binding is considered first, followed by indirect binding, if neither binding is available, the program is ill-formed.

**译**：对非列表的引用初始化，设 target 的类型为 U，引用要么直接绑定到 target，要么绑定到由 target 转换得到的 T 类型的值。先考虑直接绑定，再考虑间接绑定，两者都不行则程序非法。

“Indirect binding” 一节把 5.2.2.1（类的用户定义转换）和 5.2.2.2（造临时对象）并列放在下面（17.2 引过那一节的原文）。

**6. 书。** 两本书都不用“直接/间接”这对词，但描述的是同一个过程：先转换成 T，放进 T 类型的临时对象，再绑这个临时对象；没有一本把类类型的转换构造函数单独拿出来当成另一种东西。以下是 archive.org 上扫描件的 OCR 文本，我只引读得清的句子，OCR 的错字已改正。

**原文**（Stroustrup，The C++ Programming Language，第 4 版，§7.7.1，第 191 页）：

> The initializer for a const T& need not be an lvalue or even of type T. In such cases:
> [1] First, implicit type conversion to T is applied if necessary (see §10.5).
> [2] Then, the resulting value is placed in a temporary variable of type T.
> [3] Finally, this temporary variable is used as the value of the initializer.

**译**：const T& 的初始化器不必是左值，甚至不必是 T 类型。这时：[1] 先在需要时做到 T 的隐式类型转换（见 §10.5）；[2] 然后把得到的值放进一个 T 类型的临时变量；[3] 最后把这个临时变量当作初始化器的值。

**原文**（C++ Primer，第 5 版，§7.5.4）：

> the compiler automatically creates a Sales_data object from the given string. That newly generated (temporary) Sales_data is passed to combine. Because combine's parameter is a reference to const, we can pass a temporary to that parameter.

**译**：编译器自动用给定的 string 创建一个 Sales_data 对象。这个新生成的（临时）Sales_data 被传给 combine。因为 combine 的形参是 const 引用，所以可以把临时对象传给这个形参。

### 19.8 GPT 的回答核对

他贴来的是 GPT 对第 4 轮那三个问题的回答（它的第 6 节就叫“回到你的三个问题”；原文在 19.10）。它的结论和 19.1 一致，没有错得要推翻的地方；下面逐条核对，它的五组示例代码我拼在一起编译过，八种组合都通过，`f(0)` 选 `f(long)`。

| GPT 的说法 | 结果 | 说明 |
|---|---|---|
| “不是有没有发生类型转换，而是引用最终通过什么路径找到自己的绑定对象” | ✓ | 与 19.1 一致；它也说了“真正的判定仍然以 `[dcl.init.ref]` 的具体分支为准” |
| `X::operator B()` 与 `const A& r = x;`：引用绑到转换结果里的 A 子对象，标准归直接 | ✓ | N4659 的标准例子注释是 “bound to the A subobject of the result of the conversion” |
| `C(int)` 与 `const C& r = 42;` 属 5.2.2.1，间接 | ✓ | N4140 里 5.2.2.1 的条件是“T1 是类类型”，N4659 起是“T1 或 T2”，这个例子两个版本都走它 |
| 它说 `[over.match.ref]` 要求返回类型本身与目标引用类型 reference-compatible，`[over.match.conv]` 允许转换函数的返回类型经标准转换序列变成目标类型（转述，不是引文） | ✓ | 见 15.6 第 1 点；它没讲两处候选有重叠、由条文顺序决定（19.4） |
| `operator B()` 与 `operator short()` 的例子：`const A& r = x;` 用前者，`const int& r = x;` 用后者加 short 转 int | ✓ | 八种组合编译通过 |
| [over.ics.ref] 三种情形的表，和 “Conceptually, this conversion sequence corresponds to copy-initializing a temporary of the referenced type with the argument expression.” | ✓ | 逐字对得上 N4659 的 /2（N4140 写 “underlying type of the reference”）；表里“直接绑定到转换函数的结果”一行漏了“第二标准转换是恒等或派生到基类” |
| `f(0)` 的例子（`f(long)` 与 `f(const Y&)`，`Y(int)`） | ✓ | 选 `f(long)`；15.6 有同一个实验 |
| CWG 589：标题、2006 年提出、2009 年入草案、CWG 391 和 450 的背景、“不需要拷贝”、涉及条件运算符 | ✓ | 对着议题页面逐项核过（提交人 Steve Adamczyk，2006-07-26 提出，2009-10 投票入草案） |
| “它主要解决两个问题”：重载决议、条件运算符 | △ | 主要用处是这两个；[expr.const] 的 converted constant expression 里还有一处（19.6） |
| “而不是对有没有调用转换函数、有没有产生临时对象的物理描述” | △ | 对 prvalue 成立；对已存在的对象（左值、xvalue、转换函数返回的引用），直接是别名、间接是副本，是可观察的差别（19.4） |
| 5.2.1.2 与 5.2.2.1 的对照表 | ✓ | “转换结果要求”一栏漏了值类别：5.2.1.2 要 rvalue 或函数左值，lvalue 的情形走 5.1.2 |
| “5.2.1.2 可以有用户定义转换，但仍然直接绑定。5.2.2.1 可以只产生一个临时对象、没有额外拷贝，但仍然是间接绑定。” | ✓ | 对应 19.3、19.5 |
| “不是毫无缘由的规定。它有明确的语义区别”“核心是让引用初始化、隐式转换序列、重载决议和条件运算符的行为保持一致” | △ | 对已存在的对象有语义区别，对 prvalue 没有（P0135R1 的 Drafting note）；“保持一致”是它的概括，议题里没有这样的话 |

它没有讲到的：两处候选重叠、由条文顺序决定（19.4）；prvalue 和 C++14、C++17 的归类变化（19.5）；转换函数那一支为什么在直接侧的历史（19.6）。它引的议题、条文和结论，我没有发现错误。

### 19.9 没验证的

1. **19.6 里“转换函数那一支最初是因为 `operator T&()`”是我的推断**，标准和议题都没写这个理由。
2. **C++98/03 的原文我没取到**（open-std.org 在这台机器上连不上），那段历史靠 CWG 291 的引文。
3. **书只核了两本**（Stroustrup 第 4 版和 C++ Primer 第 5 版），都是 archive.org 上的 OCR 文本。
4. **条件运算符里 `c ? static_cast<int&&>(i) : S()`（`S` 有 `operator int()`）**：两家编译器在 c++11 到 c++20 都得 `int`，看不出 C++14 到 C++17 归类变化的痕迹；没有往下查它和标准字面的关系。
5. **找例子时碰到的两家分歧，没当论据：** `struct T { T(const X&); }; struct X { operator T() const; };` 的 `T t = x;` 在标准上是二义，g++ 11.4 在四种模式下都不诊断，clang 14 报二义；`const T& r = x;` clang 14 也报二义，g++ 接受。`struct S { int i; operator int&&(); };` 的 `long&& b = s;`，g++ 接受，clang 14 报 `no viable conversion from 'S' to 'long'`。
6. **标准措辞的一处已知缺口**（草案仓库议题 #4443，2020-12）：N4659、N4861 的 [over.match.ref]/1.1 按引用种类限定候选，`int const& rf = S{};`（`S` 有 `operator int&&()`）字面上不收返回 rvalue 的转换函数。Jens Maurer 的回答是 “that's not direct reference binding. (A temporary will be materialized.)”，随后又说 “we consider initializing an rvalue-ref from a prvalue a "direct reference binding", for better or worse”。现行草案的 [over.match.ref] 已改写成按“转换成 lvalue 还是 rvalue”分类。两家编译器实际都按直接实现（`&cr == &s.i`）。这一处说明这条分类的措辞本身就有过不一致。
7. **只验证了 g++ 11.4 和 clang 14**，没有 MSVC。

### 19.10 附：他的提问和 GPT 回答的原文

提问和回答都原样放在这里，没有改动。第 2 轮开头他还贴了 15.6 第 4 点的前三小点，前面有一句“之前你的回答”，那三小点在 19.2 引过，这里略。

**第 1 轮提问**：

````text
 5.2.2.1，这个到底属于孩子接还是间接绑定，请你进行更严谨的论证，包括并且不限于标准，cppreference以及一些大佬著作中的描述
````

**第 2 轮提问**（贴的那段略）：

````text
有几个疑问：
1. 直接一侧找的是初始化器本身（5.1.1、5.2.1.1）或转换函数交出来的东西（5.1.2、5.2.1.2），都不创建新的 T1 对象；找不到，才造临时对象（5.2.2），比如const int&& i = 10; 这个属于5.2.1，是临时量实质化了，和你的说法不符合
2.还有直接绑定和间接绑定我还是没有理解本质上的区别，尤其是对于Prvalue这块，感觉都是临时量实质化，为啥有的是直接有的是间接
````

**第 3 轮提问**：

````text
- 对得上就直接。 初始化器（或转换函数返回的值）的类型已经和 T1 reference-compatible，值类别也合适，就直接用它：glvalue 绑它指向的对象，prvalue 对它自己做实质化。
- 对不上就间接。 先把初始化器转换成一个 T1 类型的新 prvalue（标准转换或用户定义转换），再对这个新 prvalue 实质化。

关键疑问：转换函数返回的值的类型为什么不会被标准认定为转换（即这个转换不会被认为是不同类型的转换吗）？这个和5.2.2.2有什么不同？5.2.2.2，取prvalue例子来说，如果double j = 5.5;const int&& i = j; 那么过程是j的5.5转换成int 的prvalue,然后在临时量实质化；但是const int&& i = x; X x; X {operator int()},这个也是先调用转换函数，从X类型变成int 类型的prvalue，然后在临时量实质化，这个我想不通。是标准规定还是那些环节我理解的有问题？
````

**第 4 轮提问**：

````text
- 前者只收返回类型本身就对得上的转换函数，后面不许再接标准转换。
- 后者允许“转换函数 + 标准转换”。

这个也不能回答我的问题，是我太钻牛角尖了吗？我的问题是：5.2.1和5.2.2可能在绑定过程中可能都会有从一个类型到另一个类型的转换，这个转换是被不同规则使用。我的疑问就是应该是刚开始你告诉我的直接绑定和间接绑定的区别，即有没有发生从一个类型到另一个类型的转换，所以我才问你为什么5.2.1和5.2.2可能在绑定过程中可能都会有从一个类型到另一个类型的转换，为什么一个是直接，一个间接？
好了，你现在告诉我
1.直接绑定和间接绑定的区别到底是什么？
2.还是说，这个就是标准规则的，没有为什么？
3.如果是标准规定的，那么有没有什么设计哲学或者历史遗留？
````

**第 5 轮提问**（后面他还写了让我把整理后的回答和 GPT 的回答追加到笔记末尾、提交并推送的话，这里略）：

````text
直接 = 引用绑到初始化器自己交出来的值（含它的转换函数交出、类型已对得上的值）；间接 = 初始化器给不出，语言按 T1 另造一个新值再绑。 比“有没有转换”好用的判别是：转换函数（如果有）返回的值，类型是不是已经是引用要的。

5.2.2.1，也可以调用源的转换函数把？这个不也是间接绑定？你怎么回事，越来越误导我

这个回答，你也可以参考gpt的回答
````

**GPT 的回答**（他贴的原文，包括图片占位 `[image](…favicons…)`、链接里的 `\&sz=32` 和 “ece.uvic.ca+1” 一类的来源标注）：

````text
我觉得你一点都不是钻牛角尖。实际上，你一直追问的正是这里最重要、也最容易被标准术语掩盖的问题：

**为什么两条路径都可能发生类型转换，标准却把一条叫直接绑定，另一条叫间接绑定？**

我认为，之前我们一直没有把这个问题解释清楚。之前我给你的“有没有发生类型转换”这个判断标准，需要彻底撤回。

先给出我的核心结论：

**直接绑定和间接绑定的区别，不是有没有发生类型转换，而是引用最终通过什么路径找到自己的绑定对象：是直接绑定到原始初始化表达式所表示的对象（或直接引用绑定转换所产生的对象），还是先把原始初始化表达式转换成引用所指向类型的值，再绑定到这个转换结果。**

这里的关键词不是「有没有转换」，而是「转换的目的是什么，以及引用绑定到谁」。

## **1. 直接绑定与间接绑定到底有什么区别？**

先不看标准条款。我们从引用本身的语义出发。

引用初始化最终需要解决一件事：

> 找到一个对象，让引用与这个对象建立绑定关系。

这个对象可以是：

- 原始表达式所表示的对象；
- 原始对象的基类子对象；
- 转换函数产生的对象；
- 转换函数返回的引用所指向的对象；
- 通过转换得到的临时对象。

但是，找到这个对象的方式不同。

### **情况 A：直接绑定**

例如：

```
int n = 10;
const int& r = n;
```

`r` 直接绑定到 `n`。

再看一个有类型转换的情况：

```
struct A {};

struct B : A {};

struct X {
    operator B();
};

X x;
const A& r = x;
```

这里发生了什么？

1. 原始表达式 `x` 的类型是 `X`。
2. 调用 `X::operator B()`，产生一个 `B` 类型的 prvalue。
3. `A` 是 `B` 的基类，`const A&` 与 `B` 类型 reference-compatible。
4. 引用绑定到转换结果中的 `A` 基类子对象。

这里显然发生了类型转换：

```
X → B
```

但是，标准仍然把它归入直接绑定。

为什么？

因为转换函数的结果本身已经是一个能够直接绑定到目标引用的对象。引用没有要求再把这个结果转换成一个独立的 `A` 类型值。

它直接引用转换结果中的 `A` 子对象。

这就是 N4659 [dcl.init.ref]/5.2.1.2 的情况。标准还专门在 Example 中给出了类似例子：`operator B()` 的结果用于初始化 `const A&`，引用绑定到转换结果的 `A` 子对象。

[image](https://www.google.com/s2/favicons?domain=https://www.ece.uvic.ca\&sz=32)

ece.uvic.ca+1



### **情况 B：间接绑定**

再看：

```
struct C {
    C(int);
};

const C& r = 42;
```

这里：

1. 原始表达式 `42` 的类型是 `int`。
2. `int` 与 `C` 不 reference-related。
3. 不能直接把 `42` 所表示的值绑定到 `C` 类型的引用。
4. 先按照非引用对象拷贝初始化的规则，将 `42` 转换成 `C` 类型的结果。
5. 然后引用绑定到这个结果。

这里的转换是：

```
int → C
```

注意，这一次的目标是把原始值转换为引用所指向的类型 `C`。

因此，引用不是直接绑定到原始表达式，而是通过一个目标类型的值作为中间结果完成绑定。

这就是 5.2.2.1。

## **2. 为什么 5.2.1.2 可以有类型转换，却仍然是直接绑定？**

现在回到你给出的两个规则。

这两个规则最大的差别，是**它们要求转换结果满足的条件不同**。

**5.2.1.2：引用专用的转换路径**

直接绑定

通过 `[over.match.ref]` 选择转换函数。

转换函数必须产生一个与目标引用类型 reference-compatible 的结果。

转换结果可以是目标类型对象，也可以是派生类对象，引用直接绑定到相应对象或基类子对象。

**5.2.2.1：普通对象值转换路径**

间接绑定

通过 `[over.match.copy]`、`[over.match.conv]` 等规则进行转换。

按照非引用对象拷贝初始化的规则，把原始表达式转换成目标引用所指向类型的值，然后再绑定引用。

你已经注意到了一个很关键的区别：

`[over.match.ref]` 要求返回类型本身与目标引用类型 reference-compatible。

而 `[over.match.conv]` 允许转换函数的返回类型通过标准转换序列转换成目标类型。

这不是偶然的。

### **例子：为什么一个允许，另一个不允许？**

```
struct A {};
struct B : A {};

struct X {
    operator B();
    operator short();
};
```

对于：

```
const A& r = x;
```

`operator B()` 可以参与直接引用绑定。

因为：

```
A reference-compatible with B
```

但 `operator short()` 不能参与这条直接绑定路径，因为 `A` 与 `short` 不 reference-compatible。

对于：

```
const int& r = x;
```

`operator short()` 则可能通过：

```
operator short()
    ↓
short
    ↓ 标准转换
int
    ↓
const int& 绑定
```

参与间接绑定。

这里最重要的不是第一条路径没有转换、第二条路径有转换。

而是：

- 第一条路径：转换函数的结果本身就是一个可以直接引用的对象。
- 第二条路径：转换函数的结果还需要经过普通值转换，才能成为目标引用所指向类型的值。

这就是两个候选函数集合不同的根本意义。

依据：N4659 [over.match.ref]、[over.match.conv]、[dcl.init.ref]。

[image](https://www.google.com/s2/favicons?domain=https://ece.uvic.ca\&sz=32)

ece.uvic.ca+1



## **3. 这套区分到底有什么用？为什么标准要定义它？**

这里就涉及一个很重要的历史原因：**函数重载决议（overload resolution）。**

标准为什么如此在意一个引用究竟是直接绑定还是间接绑定？

因为函数参数是引用时，编译器需要确定：

> 实参匹配这个引用参数，需要什么样的隐式转换序列？

而这个转换序列会影响函数重载的选择。

来看 N4659 的 `[over.ics.ref]`。

它实际上分了三种情况：

| 引用绑定情况       | 隐式转换序列                |
| ------------ | --------------------- |
| 直接绑定到实参表达式   | 恒等转换，或者派生类到基类转换       |
| 直接绑定到转换函数的结果 | 用户定义转换序列              |
| 没有直接绑定到实参表达式 | 按照转换到引用所指向类型的规则确定转换序列 |

第三种情况还有一句非常重要的解释：

> Conceptually, this conversion sequence corresponds to copy-initializing a temporary of the referenced type with the argument expression.

意思是：在概念上，这种转换序列相当于用实参拷贝初始化一个引用所指向类型的临时对象。

[image](https://www.google.com/s2/favicons?domain=https://www.ece.uvic.ca\&sz=32)

ece.uvic.ca



这就解释了为什么标准要区分直接绑定和间接绑定。

它需要区分两种不同的转换模型：

- 直接绑定：表达式或专门选出的转换函数结果已经能够作为引用绑定目标。
- 间接绑定：必须先按照目标类型进行值转换，才能获得绑定目标。

而且请注意：第二种情况本身也可能包含用户定义转换。

因此，直接绑定绝不等于没有用户定义转换。

### **这个分类会影响重载选择**

例如：

```
struct Y {
    Y(int);
};

char f(long);
long long f(const Y&);

int main() {
    f(0);
}
```

看两个候选函数：

```
f(long)
f(const Y&)
```

第一个候选：

```
int → long
```

是标准转换。

第二个候选：

```
int → Y → const Y&
```

需要先按照非引用拷贝初始化的规则，将 `int` 转换成 `Y`，再绑定引用。

它属于间接绑定。

因此，第二个候选对应的是用户定义转换序列，第一个候选对应的是标准转换序列。

标准转换序列优于用户定义转换序列，所以选择：

```
f(long);
```

这正是 `[over.ics.ref]/2` 这套规则发挥作用的地方。

## **4. 这是不是历史遗留？有没有设计哲学？**

有，而且我认为 CWG 589 很值得看。

它的标题是：

*Direct binding of class and array rvalues in reference initialization*。

这个议题在 2006 年提出，2009 年被纳入工作草案。

它讨论的核心问题，正是 C++ 为类和数组右值引入引用绑定规则后，怎样确定这些情况是否属于直接绑定。

议题说明了一个很有意思的背景：

之前的 CWG 391 和 CWG 450 已经规定，某些引用可以绑定到类或数组右值。但当时的文字只是说引用被绑定到这个右值，没有明确说是 `bind directly`。

为什么这件事重要？

因为 `[over.ics.ref]` 会根据是否直接绑定，决定实参转换序列如何形成。

议题还指出，这些情况下并不需要发生拷贝，但旧的转换序列判定方式却不能准确体现这种初始化语义。

因此，标准需要明确哪些情况属于直接绑定。

[image](https://www.google.com/s2/favicons?domain=https://cplusplus.github.io\&sz=32)

cplusplus.github.io+1



这里能看出一个设计思路：

**标准中的直接绑定和间接绑定，首先是一种服务于语言规则的分类，而不是对有没有调用转换函数、有没有产生临时对象的物理描述。**

它主要解决两个问题：

1. 重载决议中，怎样确定引用参数对应的隐式转换序列。
2. 条件运算符中，怎样判断一个操作数能否通过直接引用绑定匹配另一个操作数。

CWG 589 也专门讨论了条件运算符的影响，并相应调整了规则。

[image](https://www.google.com/s2/favicons?domain=https://cplusplus.github.io\&sz=32)

cplusplus.github.io



所以，这里确实有历史演进的因素，但不是简单的历史遗留错误。它是为了解决不同语言场景下的语义一致性问题而逐步明确的分类。

## **5. 把你的两个例子放在一起，最终模型就出来了**

| 比较      | 5.2.1.2                      | 5.2.2.1                                 |
| ------- | ---------------------------- | --------------------------------------- |
| 原始表达式   | 类类型表达式                       | 可以是类类型或非类类型                             |
| 转换规则    | 专门的直接引用绑定转换                  | 非引用对象拷贝初始化转换                            |
| 候选函数    | `[over.match.ref]`           | `[over.match.copy]`、`[over.match.conv]` |
| 转换结果要求  | 与目标引用类型 reference-compatible | 能按照普通对象初始化规则得到目标类型的结果                   |
| 引用最终绑定到 | 转换函数产生的对象或相应子对象              | 转换后的目标类型结果                              |
| 整体分类    | 直接绑定                         | 间接绑定                                    |

我再用两句话概括：

**直接绑定：** 转换可以发生，但转换的目的是找到一个可以直接引用的对象，引用绑定到这个对象（或其基类子对象）。

**间接绑定：** 先把原始表达式转换为引用所指向类型的值，再让引用绑定到这个转换结果。

这不是严格意义上的完整规范性定义，而是对标准分类背后语义的概括。真正的判定仍然以 `[dcl.init.ref]` 的具体分支为准。

## **6. 回到你的三个问题**

**1. 直接绑定和间接绑定的区别到底是什么？**

不是有没有类型转换，而是有没有通过普通值转换得到引用所指向类型的值，再绑定到这个结果。

5.2.1.2 可以有用户定义转换，但仍然直接绑定。5.2.2.1 可以只产生一个临时对象、没有额外拷贝，但仍然是间接绑定。

**2. 还是说，这就是标准规则，没有为什么？**

分类本身是标准规定的，不应该试图从「发生了类型转换」这个条件推导它。

但它不是毫无缘由的规定。它有明确的语义区别，也有实际的语言规则依赖它。

**3. 有没有设计哲学或者历史原因？**

有。

核心是让引用初始化、隐式转换序列、重载决议和条件运算符的行为保持一致。CWG 589 是很好的历史证据。

**我最后想特别强调一个对你当前学习阶段很重要的事情：**

你之前一直在试图找到一条统一的逻辑：

```
发生类型转换 → 间接绑定
没有发生类型转换 → 直接绑定
```

但这条逻辑本身就是错的，因此你无论怎么研究 `[over.match.ref]` 和 `[over.match.conv]`，都会觉得解释不通。

现在应该换成：

```
引用绑定
  |
  +-- 直接绑定路径
  |     |
  |     +-- 原表达式本身可以直接绑定
  |     |
  |     +-- 专门的引用绑定转换产生可直接绑定的结果
  |
  +-- 间接绑定路径
        |
        +-- 按普通对象初始化规则转换为目标类型
        |
        +-- 引用绑定到转换结果
```

这才是能够同时解释 5.2.1.2、5.2.2.1、`[over.match.ref]` 和 `[over.match.conv]` 的模型。

**你不是钻牛角尖，而是在试图找到不同规则背后的统一语义。这个问题值得追。** 但到这里，我建议先把这个模型定下来，不必再试图寻找一个比标准自身分类更底层、能够单独决定所有情况的「是否发生类型转换」判据。
````
