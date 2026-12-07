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

## 十一、GPT 三则回答与核对：C++14 到 C++17 的差别、直接/间接绑定、5.2.2.1

12-03 他贴来三则 GPT 回答，都讲 [dcl.init.ref]：甲是长稿（C++14 的完整规则、C++17 的变化、变化的理由和理解角度），乙讲直接绑定和间接绑定的区别，丙讲 5.2.2.1 这一条规则。每则先写核对，再把原文原样附在后面；乙、丙的提问他没有贴。

核对的做法：取草案仓库 n3337、n4140、n4659 的 [dcl.init.ref] 源文件逐词比对，再逐处查这些改动是哪个草案提交、提案或缺陷报告引入的（CWG 页面、P0135R0/R1 原稿都取了）；它的例子和本节新写的例子，用 g++ 11.4、clang 14 各编译 `-std=c++11/14/17/20`（下称“八种组合”）。条文小号用 timsong-cpp 网页的编号，和 9.x 一致。

### 11.1 甲：C++14 的完整规则和 C++17 的变化——核对

**结论**：条文骨架和引文可信。要纠正的有三处：把 N4140 到 N4659 的文字差整体说成“C++17 的改动”，出处不对；5.2.2.1 的一个例子放错了条；没有做到他要的“附原文并带翻译”。

**它对的**：

- 引文：/4、5.1.1、5.1.2、5.2、5.2.1.1、5.2.2.1、5.2.2.2 和 bind directly 的末句，引的片段都在 N4140、N4659 原文里；5.2.2.3、5.2.2.4 的编号，以及它们管整个 5.2.2，也对（9.6 讲过）。
- `const int& r = 42`：N4140 走 5.2.2.2，N4659 走 5.2.1.1 加实质化（9.10 的表有）。
- 第三部分的出处是真的。P0135R0 里逐字有 “prvalues perform initialization, glvalues produce locations”；它说的三条动机（不可移动类型写不了工厂函数、可移植代码不能指望消除、于是只好用动态分配或出参）在 R0 的 “Why should copy elision be mandatory?” 一节里都有；六种需要实质化的场景是 R0 的提案清单，逐项对得上。CWG 1697 的页面写着 “[Adopted as paper P0135R1 at the June, 2016 meeting.]”。Sy Brand（Microsoft）2018-12-11 的博文里有 “Not guaranteed copy elision. Deferred temporary materialization.”。它说的 result object 定义在 N4659 [basic.lval]。
- 例子的结果：不可移动类型按值返回只在 C++17 起能编译；返回具名局部变量的版本（NRVO）八种组合都报错；`int&& r = X()`（`operator int&`）和 `double&& r = d` 八种都报错。

只在 C++17 起能编译：

```cpp
struct NonMoveable {
    NonMoveable() = default;
    NonMoveable(const NonMoveable&) = delete;
    NonMoveable(NonMoveable&&) = delete;
};

NonMoveable make() { return NonMoveable{}; }

int main() { NonMoveable obj = make(); (void)obj; }
```

**1. “C++17 改了”的出处不对。** 它在第二部分开头说：“C++17 保留了 C++14 的判断框架，但修改了 prvalue 的含义和对象形成方式，因此 5.2.1、5.2.2 的具体规则也随之改变。”这句只对一部分。N4140（2014-10-07 的稿）到 N4659（2017-03 的稿）之间，[dcl.init.ref] 的文字改动来自四个源头：

| 改动 | 出处 | C++17 才有？ |
|---|---|---|
| 5.2.2.1 由 “If T1 is a class type” 改成 “If T1 or T2 is a class type and T1 is not reference-related to T2”，加引 [over.match.conv]；末句由“直接初始化没得到直接绑定或涉及用户定义转换则非良构”改成 “For this direct-initialization, user-defined conversions are not considered.”；5.2.2.2 的开头由 “If T1 is a non-class type” 改成 “Otherwise”；删掉 5.2.1 末尾的一句话（下面引）；新增几个例子 | CWG 1571，2014-11 的会议才改为缺陷报告（DR），草案提交 `831ce3a24`，由 `a0c45aa53` 并入；N4140 比它早，所以没有 | 否。DR 对旧版本追溯适用：本节后面的例子 `const int& e4 = s` 在 c++11 下也被拒 |
| /1 的措辞、/4 的 reference-compatible 加 noexcept 函数一项、例子 `g(int) noexcept` | P0012R1（noexcept 进类型系统），草案提交 `6e75f2d58`，2015-10-29 | 是；是保兼容，见第 3 条 |
| 5.2.1.1、5.2.1.2 由 “xvalue (but not a bit-field), class prvalue, array prvalue or function lvalue” 改成 “rvalue (but not a bit-field) or function lvalue”；5.2.2.2 改成转成 prvalue 再实质化；bind directly 末句的括号 | P0135R1，草案提交 `611f4c675`，2016-06-28 | 是；措辞重构，见第 4 条 |
| “converted initializer”，以及 `its type T4 is adjusted to type “cv1 T4”` | C++17 CD 的国家意见 GB-19，草案提交 `e8e467290`，2016-11-21，标题 “Missing cv-qualification when materializing a temporary object” | 是；P0135R1 原稿 5.2.1 只写 “after applying the temporary materialization conversion”，读 R1 找不到这两处 |

另有编辑性改动，如 /2 的说明改成正式的 Note（草案提交 `bcef6cb3c`）。9.10 的表列的是各版本的条文文字，没有标来源；其中 5.2.2 一行 C++17 栏的变化出自 CWG 1571。

被删的那句，N3337、N4140 都有：

**原文**（N4140 [dcl.init.ref]/5.2.1，N3337 同；N4659 已删）：

> In the second case, if the reference is an rvalue reference and the second standard conversion sequence of the user-defined conversion sequence includes an lvalue-to-rvalue conversion, the program is ill-formed.

**译**：在第二种情形（经转换函数）里，如果引用是右值引用，并且用户定义转换序列的第二个标准转换序列包含 lvalue-to-rvalue 转换，则程序非良构。

GPT 在这一条上有三处不准：

- 它把这条叫“C++14 特有的限制”。N3337 就有，C++17 之前已被 CWG 1571 删掉。
- 它的 14→17 对照表没有“这句被删”这一行。删掉以后，`int&& r = X()` 改由 5.2.2.4 拦，N4659 的例子注释也改成了 “result of conversion function is lvalue of related type”。
- 5.2.2.1 的 “T1 or T2 is a class type” 是 CWG 1571 的，converted initializer 是 GB-19 的，都不是“prvalue 新模型”带来的。

**2. 它的 5.2.2.1 例子其实走 5.2.1.2。** 它举的是 `struct X { operator A(); }; X x; const A& r = x;`，说“前面的直接绑定路径不成立，因此需要考虑用户定义转换”。看 5.2.1.2 的原文：

**原文**（N4140 [dcl.init.ref]/5.2.1.2）：

> has a class type (i.e., T2 is a class type), where T1 is not reference-related to T2, and can be converted to an xvalue, class prvalue, or function lvalue of type “cv3 T3”, where “cv1 T1” is reference-compatible with “cv3 T3”

**译**：具有类类型（即 T2 是类类型），T1 与 T2 不 reference-related，并且能转换成类型为 “cv3 T3” 的 xvalue、class prvalue 或 function lvalue，且 “cv1 T1” 与 “cv3 T3” reference-compatible

`X` 是类类型，`A` 与 `X` 不 related，`operator A()` 给出 class prvalue `A`，`const A` 与 `A` reference-compatible，条件全满足，走 5.2.1.2。它自己的 5.2.1.2 例子（`operator B()`，B 派生自 A）形状一样，却归在另一条，前后矛盾。真正走 5.2.2.1 的是转换构造函数，或者源是非类类型。编译器分不出这两条（下面的写法八种组合都能过），分条只能靠条文（编号按 N4140、N4659）：

```cpp
struct A {};
struct X { operator A(); };      // 转换函数给出 class prvalue A：5.2.1.2
struct Y {};
struct B { B(const Y&); };       // 转换构造函数：5.2.2.1
struct C { C(int); };            // 源是非类类型：5.2.2.1

X x;
Y y;
const A& r1 = x;                 // 5.2.1.2
const B& r2 = y;                 // 5.2.2.1
const C& r3 = 42;                // 5.2.2.1
```

**3. noexcept 的例子，注释“C++17 合法”会误导。** `void f() noexcept; void (&r)() = f;` 八种组合都通过。C++14 里 noexcept 不是类型的一部分，这是同一个类型，本来就合法；P0012R1 让 noexcept 进了类型，/4 才加这一项，是让这类旧代码不被打破，不是新能力：

**原文**（N4659 [dcl.init.ref]/4）：

> “cv1 T1” is reference-compatible with “cv2 T2” if
>
> - T1 is reference-related to T2, or
> - T2 is “noexcept function” and T1 is “function”, where the function types are otherwise the same,
>
> and cv1 is the same cv-qualification as, or greater cv-qualification than, cv2.

**译**：“cv1 T1” 与 “cv2 T2” reference-compatible，如果

- T1 与 T2 reference-related，或者
- T2 是 “noexcept 函数”而 T1 是 “函数”，两个函数类型除此之外相同，

并且 cv1 的 cv 限定与 cv2 相同或更多。

```cpp
void f() noexcept;

void (&r)() = f;
```

反方向 `void g(); void (&r)() noexcept = g;` 也不是 C++17 才非法，C++14 就由另一条规定拦着：

**原文**（N4140 [except.spec]/5）：

> A similar restriction applies to assignment to and initialization of pointers to functions, pointers to member functions, and references to functions: the target entity shall allow at least the exceptions allowed by the source value in the assignment or initialization.

**译**：类似的限制也适用于对函数指针、成员函数指针和函数引用的赋值与初始化：目标实体必须至少允许源值所允许的那些异常。

两家编译器在 c++11/14 下的表现不同（八种组合编译这一行的结果）：

| 编译器 | c++11 | c++14 | c++17 | c++20 |
|---|---|---|---|---|
| g++ 11.4 | 通过 | 通过 | 报错 | 报错 |
| clang 14 | 报错 | 报错 | 报错 | 报错 |

g++ 在 c++11/14 下一条诊断也没有（加 `-Wall -Wextra` 也没有），按 [except.spec]/5 它该报错。clang 在 c++11/14 报 `target exception specification is not superset of source`，在 c++17/20 报 `non-const lvalue reference to type 'void () noexcept' cannot bind to a value of unrelated type 'void ()'`；g++ 在 c++17/20 报 `binding reference of type 'void (&)() noexcept' to 'void()' discards qualifiers`。

**4. “这是 C++17 对引用初始化最明显的改变”，与 P0135R1 自己的说法相反。** 它指的是 `int&& r = 42` 由间接绑定变成直接绑定。R1 在 5.2.1 处写了一条 Drafting note：

**原文**（P0135R1，[dcl.init.ref] 5.2.1 处的 Drafting note）：

> Drafting note: this means that some cases now bind directly that did not before:
>
> `int &&b = int(); // used to not bind directly, now does`
>
> This does not appear to affect any of the places where we use the term "bind directly".

**译**：这意味着有些情形现在改成直接绑定了，以前不是：

`int &&b = int(); // 以前不算直接绑定，现在算`

这看来不影响我们用到 “bind directly” 一词的任何地方。

所以“间接变直接”只是条文怎么归类；作者自己的判断是它不影响用到 bind directly 的地方。实测印证：下面每一行在八种组合下结果都相同（能过的八种都过，`// error` 的八种都不过），其中有 N4140 到 N4659 之间改了条款的（`r1`、`r2`），也有 CWG 1571、CWG 1604 改的（`e4`、`r7`）：

```cpp
struct A {};
struct B : A {};
B f();
void func();
struct X { operator B(); operator int&(); };   // N4140、N4659 的标准例子
struct S { operator volatile int&(); };        // CWG 1571 的例子
struct C { C(int) {} C(const C&) = delete; };  // CWG 1604 的例子

int i = 2;
double d = 1.0;
X x;
S s;

const int& r1 = 42;               // N4140：5.2.2.2；N4659：5.2.1.1 加实质化
int&& r2 = 42;                    // 同上
double&& r3 = i;                  // 5.2.2.2，两版都是
const A& r4 = f();                // 5.2.1.1
const A& r5 = x;                  // 5.2.1.2：经 operator B()
B&& r6 = x;                       // 5.2.1.2
const C& r7 = 0;                  // 5.2.2.1
void (&&r8)() = func;             // 5.2.1.1：function lvalue
// int& e1 = 10;                  // error: 5.2：非 const 左值引用没有资格
// double&& e2 = d;               // error: 5.2.2.4：related 类型的 lvalue 不能绑 T&&
// int&& e3 = X();                // error: operator int&() 给出的是 lvalue
// const int& e4 = s;             // error: cv 限定在转换函数的结果上丢了
```

它列的“后果”里真正可观察的，是不可移动类型能按值返回（上面“对的”里的例子，c++11/14 报错、c++17/20 通过）；那是 [dcl.init] 的改动（prvalue 直接初始化目标对象，见 10.1），不是 [dcl.init.ref]。

**5. 其余几处**：

- prvalue 的译文漏了后半句。原句是 “A prvalue is an expression whose evaluation initializes an object or a bit-field, or computes the value of the operand of an operator, as specified by the context in which it appears.”（N4659 [basic.lval]/1），它只译了前半，运算符的操作数这种“算值”的 prvalue（例如 `1 + 2` 里的 `1`）没有被说到。
- “`X{}.n` 是 xvalue”它归到 P0135 的思路。xvalue 这一半不是：CWG 616（页面写 “[Moved to DR at the April, 2013 meeting.]”）改了 [expr.ref]/4，N4140 写 “otherwise E1.E2 is an xvalue”，N3337 写 “otherwise, it is a prvalue”；P0135 新增的是这里要实质化临时对象。
- 它说的六种实质化场景是 R0 提案时的清单。N4659 [class.temporary]/2 的 Note 最后列的是：绑定引用、对 class prvalue 做成员访问、对数组 prvalue 做数组到指针转换或取下标、用花括号列表初始化 `std::initializer_list`、某些不求值操作数（`typeid`、`sizeof`）、弃值表达式；R0 里的“派生类到基类转换”一项没有单列。
- 第六部分问题一的答案（C++14 里 class prvalue 就是临时对象，所以能直接绑定，标量 prvalue 没有对象、要另造）是它的推断，没有出处。R0 只有一句间接的话支持：

**原文**（P0135R0）：

> However, that model is partially an illusion: it only explains the behavior when Type is a class type.

**译**：然而这个模型有一半是幻觉：它只在 Type 是类类型时才解释得了行为。

CWG 1697 它写“引用成员指向临时对象的子对象”，不准。页面上的例子是 `struct T { S &&s; X x; }; T t = T{ {}, {} };`：引用成员 `s` 绑到的是一个临时 `S`；`T{…}` 的拷贝消不消除，决定这个 `S` 活到 `t.s` 的生存期结束，还是在全表达式末尾就销毁（EDG 和 g++ 还有第三种做法）。页面写明想要的结果：

**原文**（CWG 1697 页面）：

> it seems preferable that lifetime extension does not depend on whether copy elision is done.

**译**：看来更可取的是，生存期延长不取决于是否做了拷贝消除。

最后是没做到“附原文并带翻译”。它开头声明“只保留关键短句”，下面这些都只有中文转述、没有英文原文：5.2.1 末尾的 “then the reference is bound to …”、被删的 lvalue-to-rvalue 那句、5.2.2.3 和 5.2.2.4、C++17 的 converted initializer 整句。

### 11.2 附：甲的问题和原文

12-03 贴来的问题和 GPT 的回答，原样放在这里，没有改动（包括它的图片占位 `[image](…favicons…)`、`&#x20;`、`\\[ … \\]` 公式写法和链接末尾的 `utm_source` 参数）。核对在 11.1。

**问题**：

````text
不，我要理解。
请你把C++14的引用初始化详细情况列出，附原文并且带翻译；
介绍完C++14以后，开始介绍C++17，重点是相比于14的变化，这个也要附原文并带翻译；
最后，你搜索一下网上文章关于这些变化的理由以及语义变化和造成的后果，还有我该从哪个角度去理解这些变化。
````

**回答**：

````text
# **C++ 引用初始化：C++14 完整规则与 C++17 的语义变化**

这次我按照你的要求，从标准条文出发，不再只给规则摘要，而是分成三个阶段：

1. **C++14：** 按照 N4140 `[dcl.init.ref]` 的顺序，逐条说明原文、中文含义、适用条件和例子。
2. **C++17：** 对照 N4659，说明每一处改变，尤其是 prvalue、直接绑定和临时量实质化。
3. **设计动机与理解角度：** 结合 WG21 提案 P0135、核心语言问题 CWG 1697 和相关技术文章，解释为什么修改、解决了什么问题，以及应该怎样建立新的对象模型。

先确定讨论范围：以下讲的是普通引用初始化，例如 `T& r = expr`、`T&& r = expr`，不包括花括号形式的列表初始化。

**标准文本说明：** 我会保留各条款最关键的英文原文短句，并按完整规则逐项翻译、解释，而不是把整份标准长段落原样搬过来。标准编号以 N4140 和 N4659 为准。

# **第一部分：C++14 引用初始化**

参考标准：N4140，8.5.3 References `[dcl.init.ref]`。

## **一、先看规则使用的两个类型关系**

在 `[dcl.init.ref]/4` 中，标准定义了两个概念。

### **1. reference-related**

标准原文关键部分：

> T1 is the same type as T2, or T1 is a base class of T2.

翻译：

对于 `cv1 T1` 和 `cv2 T2`：

- 如果 T1 与 T2 是相同类型；
- 或者 T1 是 T2 的基类；

那么这两个类型属于 reference-related（引用相关）。

例如：

```
int& r = some_int;   // int 与 int：reference-related

struct A {};
struct B : A {};

B b;
A& r2 = b;           // A 与 B：reference-related
```

注意方向：T1 是 T2 的基类。

### **2. reference-compatible**

标准原文关键部分：

> cv1 is the same cv-qualification as, or greater cv-qualification than, cv2.

翻译：

两个类型首先需要 reference-related，并且引用目标类型的 cv 限定不能少于初始化表达式类型的 cv 限定。

例如：

| 引用目标类型 T1   | 初始化器类型 T2     | Reference-related | Reference-compatible |
| ----------- | ------------- | ----------------- | -------------------- |
| `int`       | `int`         | 是                 | 是                    |
| `const int` | `int`         | 是                 | 是                    |
| `int`       | `const int`   | 是                 | 否                    |
| `A`         | `B`，且 B 派生自 A | 是                 | 是                    |
| `B`         | `A`           | 否                 | 否                    |

这里的核心意义是：

**reference-related 确定两个类型是否属于允许建立直接引用关系的类型范围；reference-compatible 再检查 cv 限定是否允许这种绑定。**

另外，标准还规定：如果依靠基类关系建立绑定，那么基类必须可访问且不存在歧义，否则程序不合法。

参考：N4140 `[dcl.init.ref]/4`。

[image](https://www.google.com/s2/favicons?domain=https://timsong-cpp.github.io\&sz=32)

timsong-cpp.github.io



## **二、引用初始化的总规则**

N4140 `[dcl.init.ref]/5` 首句：

> A reference to type “cv1 T1” is initialized by an expression of type “cv2 T2” as follows:

翻译：

一个引用类型为 `cv1 T1` 的引用，由一个类型为 `cv2 T2` 的表达式初始化时，按照下面的规则处理。

这里：

- `cv1 T1`：引用目标类型。
- `cv2 T2`：初始化表达式类型。

例如：

```
int n = 10;
const int& r = n;
```

`cv1 T1` 是 `const int`，`cv2 T2` 是 `int`。

标准接下来分为 5.1 和 5.2。它们不是两个可以任意选择的规则，而是按顺序判断。

**C++14&#x20;**`[dcl.init.ref]/5`

**5.1 左值引用直接绑定**

5.1.1：兼容的 lvalue

5.1.2：通过转换函数得到兼容的 lvalue

否则（Otherwise）

**5.2 引用类型资格检查**

非 volatile const 左值引用，或者右值引用

满足资格条件后继续

**5.2.1 直接绑定**

5.2.1.1：初始化器自身符合条件

5.2.1.2：通过转换函数得到符合条件的表达式

否则（Otherwise）

**5.2.2 间接绑定**

5.2.2.1：目标是类类型

5.2.2.2：目标是非类类型

最后检查 5.2.2.3 和 5.2.2.4 的限制

## **三、5.1：左值引用的直接绑定**

### **5.1.1：初始化表达式本身是 lvalue**

标准原文关键条件：

> is an lvalue (but is not a bit-field)

并且要求引用目标类型与初始化表达式类型 reference-compatible。

完整规则的意思是：

如果：

1. 引用是左值引用；
2. 初始化表达式是非 bit-field 的 lvalue；
3. 引用目标类型与初始化表达式类型 reference-compatible；

那么引用直接绑定到初始化表达式所指代的对象，或者对应的基类子对象。

**例一：相同类型**

```
int n = 10;
int& r = n;
```

- 引用是左值引用；
- `n` 是 int 类型 lvalue；
- int 与 int reference-compatible。

因此直接绑定到 `n`。

**例二：增加 const**

```
int n = 10;
const int& r = n;
```

- 引用是左值引用；
- `n` 是 lvalue；
- `const int` 与 `int` reference-compatible。

因此仍然直接绑定到 `n`。

这就是你之前问的 `const int& r2 = n`，它属于 5.1.1，不是 5.2。

**例三：派生类对象中的基类子对象**

```
struct A {};
struct B : A {};

B b;
A& r = b;
```

这里 A 与 B reference-compatible。

`r` 直接绑定到 `b` 内部的 A 基类子对象，不会另外创建一个 A 对象。

### **5.1.2：通过转换函数得到 lvalue**

标准的核心条件：

> can be converted to an lvalue of type “cv3 T3”

翻译：

如果初始化表达式本身是类类型，并且满足其他类型关系条件，那么它可以通过转换函数转换为符合类型要求的 lvalue。

具体要求：

1. 引用是左值引用。
2. 初始化表达式类型 T2 是类类型。
3. T1 与 T2 不属于 reference-related。
4. 可以通过转换函数得到 `cv3 T3` 类型的 lvalue。
5. `cv1 T1` 与 `cv3 T3` reference-compatible。

然后引用绑定到转换结果所指代的对象，或者对应的基类子对象。

例如：

```
struct X {
    int value = 10;

    operator int&() {
        return value;
    }
};

X x;
int& r = x;
```

过程：

```
x（X 类型 lvalue）
       |
       v
调用 operator int&()
       |
       v
返回 int&，指代 x.value
       |
       v
产生 int 类型 lvalue 表达式
       |
       v
r 直接绑定到 x.value
```

这里不是绑定到 `x`，也不是创建一个新的 int 对象。

`r` 指向的是转换函数所返回引用指代的对象。

**5.1 的一个重要补充：**

标准指出，执行这种 lvalue 直接绑定时，通常的：

- lvalue-to-rvalue conversion；
- array-to-pointer conversion；
- function-to-pointer conversion；

不需要执行，因此会被抑制。

这是为了保留原始 lvalue 所指代对象的身份，而不是先读取它的值或将它转换为指针。

以上对应 N4140 `[dcl.init.ref]/5.1.1、5.1.2`。

[image](https://www.google.com/s2/favicons?domain=https://timsong-cpp.github.io\&sz=32)

timsong-cpp.github.io+1



## **四、5.2：引用类型资格检查**

标准原文：

> Otherwise, the reference shall be an lvalue reference to a non-volatile const type ... or the reference shall be an rvalue reference.

翻译：

如果 5.1 不成立，那么引用必须满足以下任意一项：

1. 是指向非 volatile const 类型的左值引用；
2. 是右值引用。

也就是：

| 引用类型                | 5.1 失败后是否允许继续 |
| ------------------- | ------------- |
| `T&`                | 不允许           |
| `const T&`          | 允许            |
| `T&&`               | 允许            |
| `const T&&`         | 允许            |
| `volatile T&`       | 不允许           |
| `const volatile T&` | 不允许           |

这里再次强调：

**5.2 是资格条件，不是绑定方式。**

例如：

```
int n = 10;

int& r1 = 10;        // 5.1 失败，5.2 不允许继续
const int& r2 = 10;  // 5.1 失败，5.2 允许继续
int&& r3 = n;        // 5.1 失败，5.2 允许继续
```

`r2`、`r3` 只是通过资格检查，后面仍然需要继续判断。

为什么标准这样设计？

因为普通非 const 左值引用不允许通过临时对象间接绑定来绕过原本的限制。

例如：

```
int& r = 10;  // 非法
```

不能先创建一个临时 int，再把它绑定给 `int&`。

这就是 5.2 的作用。

## **五、5.2.1：直接绑定到符合条件的表达式**

这部分是右值一侧直接绑定的主要规则。

### **5.2.1.1：初始化表达式本身符合条件**

N4140 原文列出：

> is an xvalue (but not a bit-field), class prvalue, array prvalue or function lvalue

翻译：

初始化表达式必须是以下类别之一：

- 非 bit-field 的 xvalue；
- class prvalue；
- array prvalue；
- function lvalue。

同时，引用目标类型与初始化表达式类型必须 reference-compatible。

这里注意：C++14 并没有把普通标量 prvalue 列进来。

**例一：xvalue**

```
int n = 10;
int&& r = std::move(n);
```

- `std::move(n)` 是 xvalue；
- 表达式类型是 int；
- `int` 与 `int` reference-compatible。

因此直接绑定到原来的 `n`，不创建新对象。

**例二：class prvalue**

```
struct A {};
struct B : A {};

B f();

const A& r1 = f();
A&& r2 = f();
```

`f()` 是 B 类型 class prvalue。

因为 A 是 B 的基类，引用可以直接绑定到 B 结果对象中的 A 基类子对象。

这里需要区分：

- 完整对象是 B；
- 引用指向其中的 A 子对象；
- 不是创建独立的 A 临时对象。

C++14 的临时对象规则还规定，在引用绑定到类 prvalue 的场景中形成临时对象；如果符合生命周期延长条件，延长的是完整 B 对象的生命周期。

**例三：function lvalue**

```
void func();

void (&&r)() = func;
```

这也是合法的。

注意：函数左值是 5.2.1.1 明确列出的特殊情况，因此不能简单地概括成右值引用只能绑定右值。

### **5.2.1.2：通过转换函数得到符合条件的表达式**

这一条与 5.1.2 类似，但转换结果要求变成：

- xvalue；
- class prvalue；
- function lvalue。

还要求：

- 初始化表达式是类类型；
- T1 与 T2 不属于 reference-related；
- 转换结果与引用目标类型 reference-compatible。

例如：

```
struct A {};
struct B : A {};

struct X {
    operator B() {
        return B{};
    }
};

X x;
const A& r = x;
```

过程：

1. `x` 是 X 类型 lvalue。
2. X 提供转换函数，返回 B 类型 class prvalue。
3. A 是 B 的基类。
4. 转换结果满足类型兼容要求。
5. `r` 直接绑定到转换结果 B 对象中的 A 子对象。

还有一个 C++14 特有的限制：

如果引用是右值引用，并且用户定义转换序列中的第二个标准转换序列包含 lvalue-to-rvalue conversion，则程序非法。

标准示例：

```
struct X {
    operator int&();
};

int&& r = X();  // 非法
```

因为转换函数返回的是 `int&`，所得表达式是 int 类型 lvalue；而右值引用不能通过这条直接绑定规则绑定到它。

以上对应 N4140 `[dcl.init.ref]/5.2.1.1、5.2.1.2`。

[image](https://www.google.com/s2/favicons?domain=https://timsong-cpp.github.io\&sz=32)

timsong-cpp.github.io+1



## **六、5.2.2：间接绑定**

如果前面的直接绑定条件都没有成立，就进入 5.2.2。

### **5.2.2.1：引用目标类型 T1 是类类型**

标准原文的核心意思：

> If T1 is a class type, user-defined conversions are considered using the rules for copy-initialization ...

翻译：

如果引用目标类型 T1 是类类型，那么按照对 `cv1 T1` 对象进行拷贝初始化的规则，考虑用户定义转换。

标准还规定：

- 如果对应的非引用拷贝初始化不合法，那么引用初始化也不合法；
- 转换函数的调用结果随后用于对引用进行直接初始化；
- 如果最终不是直接绑定，或者又涉及用户定义转换，则程序非法。

举例：

```
struct X {
    operator A();
};

X x;
const A& r = x;
```

这里引用目标类型是类 A。

由于初始化器是 X 类型的 lvalue，前面的直接绑定路径不成立，因此需要考虑用户定义转换。

### **5.2.2.2：引用目标类型 T1 是非类类型**

标准原文核心：

> a temporary of type “cv1 T1” is created and copy-initialized

翻译：

创建一个 `cv1 T1` 类型的临时对象，用初始化表达式对它进行拷贝初始化，然后引用绑定到这个临时对象。

例如：

```
int i = 2;
double&& r = i;
```

过程：

1. `i` 是 int 类型 lvalue。
2. 引用类型是 `double&&`，通过 5.2 的资格检查。
3. 5.2.1 不成立。
4. T1 是非类类型 double，进入 5.2.2.2。
5. 创建临时 double 对象。
6. 使用 `i` 对这个临时对象进行拷贝初始化。
7. `r` 绑定到临时 double 对象。

所以：

**这是右值引用由左值表达式初始化，但不是右值引用绑定到原来的左值。**

`r` 最终指向的是新创建的临时 double 对象。

### **5.2.2.3 和 5.2.2.4：附加限制**

如果 T1 与 T2 reference-related，还需要满足两个条件：

**5.2.2.3：cv 限定不能丢失。**

引用目标类型的 cv 限定必须与初始化器类型相同，或者更多。

**5.2.2.4：右值引用的初始化表达式不能是 lvalue。**

例如：

```
double d = 1.0;
int i = 2;

double&& r1 = d;  // 非法
double&& r2 = i;  // 合法
```

`r1`：

- T1 和 T2 都是 double；
- 二者 reference-related；
- 初始化表达式 `d` 是 lvalue；
- 违反 5.2.2.4。

`r2`：

- T1 是 double，T2 是 int；
- 不属于 reference-related；
- 可以创建临时 double，再绑定引用；
- 因此合法。

这两个限制针对整个 5.2.2 间接绑定路径，而不仅仅是 5.2.2.2；但只有 T1 与 T2 reference-related 时才需要应用。

最后，N4140 还明确指出：

除最后一种创建临时对象并初始化的情况外，前面的情况都称为直接绑定。

因此要注意：

**直接绑定不等于没有临时对象。**

例如：

```
const A& r = f(); // f 返回 B，B 继承 A
```

属于直接绑定，但仍然有 B 临时对象。

以上对应 N4140 `[dcl.init.ref]/5.2.2.1—5.2.2.4`。

[image](https://www.google.com/s2/favicons?domain=https://timsong-cpp.github.io\&sz=32)

timsong-cpp.github.io



# **第二部分：C++17 引用初始化规则及与 C++14 的差异**

参考标准：N4659，11.6.3 References `[dcl.init.ref]`。

先说一个整体认识：

**C++17 保留了 C++14 的判断框架，但修改了 prvalue 的含义和对象形成方式，因此 5.2.1、5.2.2 的具体规则也随之改变。**

下面仍然按照标准的条款顺序比较。

## **一、**`[dcl.init.ref]/4`**：reference-compatible 的定义发生变化**

C++14 中，reference-compatible 只建立在 reference-related 的基础上，再检查 cv 限定。

C++17 增加了一种特殊兼容关系：

- 如果 T2 是 noexcept 函数类型；
- T1 是对应的普通函数类型；
- 两者除了 noexcept 以外相同；
- cv 限定满足要求；

那么也可以是 reference-compatible。

例如：

```
void f() noexcept;

void (&r)() = f;  // C++17 合法
```

在 C++17 之前，`noexcept` 还不是函数类型的一部分，因此这种类型关系不能按照 C++17 的新定义处理。

反方向不成立：

```
void g();

void (&r)() noexcept = g; // 非法
```

普通函数不能保证不抛异常，因此不能绑定到要求 noexcept 的函数引用。

这项变化来自 P0012R1，与 prvalue 模型调整是两项不同的语言变化。

[image](https://www.google.com/s2/favicons?domain=https://timsong-cpp.github.io\&sz=32)

timsong-cpp.github.io+1



## **二、**`[dcl.init.ref]/5.1`**：左值引用直接绑定，没有实质变化**

C++17 保留了 C++14 的两种情况：

**5.1.1：** 左值引用绑定到类型兼容的非 bit-field lvalue。

```
int n = 10;

int& r1 = n;
const int& r2 = n;
```

**5.1.2：** 初始化器是类类型，可以通过转换函数转换成兼容的 lvalue。

```
struct X {
    int value = 10;

    operator int&() {
        return value;
    }
};

X x;
int& r = x;
```

仍然绑定到转换结果所指代的对象。

所以，之前理解的这些规则，在 C++17 中不需要重新学习。

参考 N4659 `[dcl.init.ref]/5.1`。

[image](https://www.google.com/s2/favicons?domain=https://timsong-cpp.github.io\&sz=32)

timsong-cpp.github.io



## **三、**`[dcl.init.ref]/5.2`**：引用类型资格检查，没有变化**

C++17 仍然规定：

如果 5.1 不成立，那么引用必须是：

- 非 volatile const 左值引用；
- 或者右值引用。

例如：

```
int n = 10;

int& r1 = 10;        // 非法
const int& r2 = 10;  // 可以继续判断
int&& r3 = 10;       // 可以继续判断
int&& r4 = n;        // 可以继续判断
```

这里没有变化。

因此，C++17 并没有改变「普通左值引用不能通过间接绑定来绕过限制」这一基本原则。

## **四、**`[dcl.init.ref]/5.2.1`**：这是最重要的变化**

### **1. 5.2.1.1：从列举表达式类别改为 rvalue**

C++14：

```
xvalue、class prvalue、array prvalue、function lvalue
```

C++17 原文关键部分：

> is an rvalue ... or function lvalue

翻译：

初始化表达式是一个 rvalue（但不是 bit-field），或者是 function lvalue。

这里最重要的是 C++17 的值类别定义：

\\[ \text{rvalue} = \text{prvalue} + \text{xvalue} \\]

所以，C++17 不再只把 class prvalue 和 array prvalue 列出来，而是将普通标量 prvalue 也包括进来。

看一个直接的对比：

```
int&& r = 42;
```

| 判断       | C++14      | C++17                |
| -------- | ---------- | -------------------- |
| `42` 的类别 | 标量 prvalue | 标量 prvalue，属于 rvalue |
| 5.2.1.1  | 不成立        | 成立                   |
| 实际绑定分类   | 间接绑定       | 直接绑定                 |

这是 C++17 对引用初始化最明显的改变。

但是仅仅把表达式类别改成 rvalue，还不足以解释全部变化。标准接下来增加了 converted initializer 和临时量实质化的处理。

### **2. 5.2.1.2：转换函数的结果也改成 rvalue**

C++14 的转换结果需要是：

- xvalue；
- class prvalue；
- function lvalue。

C++17 改为：

- rvalue；
- function lvalue。

例如：

```
struct A {};
struct B : A {};

struct X {
    operator B();
};

X x;
const A& r = x;
```

两个版本都可以通过转换函数得到 B 类型 prvalue，然后绑定到其中的 A 子对象。

区别是：

- C++14：将 class prvalue 列为符合条件的转换结果。
- C++17：将它归入 rvalue。

### **3. C++17 增加 converted initializer 和临时量实质化**

这是 5.2.1 最重要的新增内容。

标准把符合条件的初始化表达式（或者转换结果）称为：

> converted initializer

翻译：转换后的初始化表达式。

接下来，标准规定：

如果 converted initializer 是 prvalue：

1. 将其类型 T4 按引用目标类型的 cv 限定调整为 `cv1 T4`；
2. 应用 temporary materialization conversion；
3. 引用绑定到转换后得到的 glvalue，或者相应的基类子对象。

这里可以直接结合你之前研究的例子：

```
struct A {};
struct B : A {};

B f();

const A& r1 = f();
A&& r2 = f();
```

以 `r1` 为例：

**第一步：确定 converted initializer。**

`f()` 是 B 类型 class prvalue。

符合 5.2.1.1，所以 converted initializer 就是 `f()` 的结果。

**第二步：调整 cv 限定。**

引用目标类型是 `const A`。

因此，将 converted initializer 的 B 类型调整为 const B。

**第三步：临时量实质化。**

const B 类型 prvalue 通过临时量实质化转换，形成 const B 临时对象，并产生指代它的 xvalue。

**第四步：绑定引用。**

`r1` 绑定到这个 B 对象中的 A 基类子对象。

整个过程：

```
f()：B 类型 prvalue
       |
       v
converted initializer
       |
       v
调整 cv 限定：const B
       |
       v
临时量实质化
       |
       v
const B 临时对象
       |
       v
产生指代该对象的 xvalue
       |
       v
r1 绑定到其中的 const A 子对象
```

对于 `r2`，过程类似，只不过不需要增加 const 限定，最终绑定到 B 对象中的 A 子对象。

这里要记住：

**临时量实质化转换的结果是 xvalue，不是另一个 prvalue。**

它所指代的是已经形成的临时对象。

C++17 的这个修改，不只是改变了术语，还把「prvalue 如何形成对象、如何获得对象身份」明确规定为语言语义。

参考 N4659 `[basic.lval]`、`[conv.rval]` 和 `[dcl.init.ref]/5.2.1`。

[image](https://www.google.com/s2/favicons?domain=https://timsong-cpp.github.io\&sz=32)

timsong-cpp.github.io+2



## **五、**`[dcl.init.ref]/5.2.2`**：间接绑定的方式也改变了**

这里分成两种情况。

### **1. 5.2.2.1：用户定义转换的适用条件改变**

C++14 的条件是：

> If T1 is a class type ...

也就是：只有目标引用类型 T1 是类类型时，进入这一分支。

C++17 改成：

如果 T1 或 T2 是类类型，并且 T1 与 T2 不属于 reference-related，则考虑用户定义转换。

这扩大了这个分支的适用条件。

看例子：

```
struct X {
    operator double() const {
        return 2.0;
    }
};

X x;
double&& r = x;
```

这里：

- T1 是 double；
- T2 是 X；
- T1 不是类类型；
- T2 是类类型；
- 两者不属于 reference-related。

**C++14：**

因为 T1 是非类类型，不进入 5.2.2.1，进入 5.2.2.2。

创建临时 double，并用 x 对它进行拷贝初始化。在这个过程中考虑 `operator double()`。

**C++17：**

因为 T2 是类类型，直接进入 5.2.2.1。

按照 double 对象的拷贝初始化规则，考虑用户定义转换；选中的转换函数调用结果随后用于引用初始化。

最终结果相同，但转换适用规则在标准中的归属发生了调整。

这一修改的一个重要作用，是将源表达式为类类型时涉及的用户定义转换明确纳入同一套处理规则。

[image](https://www.google.com/s2/favicons?domain=https://timsong-cpp.github.io\&sz=32)

timsong-cpp.github.io+1



### **2. 5.2.2.2：创建临时对象的描述方式改变**

这是第二个最重要的变化。

**C++14：**

创建一个目标类型 `cv1 T1` 的临时对象，用初始化表达式对其进行拷贝初始化，然后引用绑定到临时对象。

**C++17 原文关键部分：**

> implicitly converted to a prvalue

以及：

> temporary materialization conversion

翻译：

将初始化表达式隐式转换为目标类型的 prvalue，然后应用临时量实质化转换，引用绑定到转换结果。

例如：

```
int i = 2;
double&& r = i;
```

C++14：

```
i（int lvalue）
      |
      v
创建临时 double
      |
      v
用 i 拷贝初始化临时 double
      |
      v
r 绑定到临时 double
```

C++17：

```
i（int lvalue）
      |
      v
隐式转换为 double prvalue
      |
      v
临时量实质化
      |
      v
产生指代临时 double 的 xvalue
      |
      v
r 绑定到临时 double
```

两种版本的最终对象关系相同：

- `i` 还是原来的 int 对象；
- 新产生一个临时 double 对象；
- `r` 绑定到临时 double；
- `r` 的修改不会改变 `i`。

但是对象形成的标准描述方式不同。

### **3. 5.2.2.3 和 5.2.2.4：没有变化**

当 T1 与 T2 reference-related 时：

- cv 限定不能丢失；
- 如果引用是右值引用，初始化表达式不能是 lvalue。

例如：

```
double d = 1.0;
int i = 2;

double&& r1 = d; // 非法
double&& r2 = i; // 合法
```

这两条在 C++17 中仍然保留。

因此，C++17 的 prvalue 新模型并没有让右值引用可以绕过原来的 lvalue 绑定限制。

以上对应 N4659 `[dcl.init.ref]/5.2.2.1—5.2.2.4`。

[image](https://www.google.com/s2/favicons?domain=https://timsong-cpp.github.io\&sz=32)

timsong-cpp.github.io+1



## **六、C++14 与 C++17 的完整对照**

| 条款                      | C++14                                              | C++17                                |
| ----------------------- | -------------------------------------------------- | ------------------------------------ |
| /4 reference-related    | 相同类型或基类关系                                          | 不变                                   |
| /4 reference-compatible | reference-related + cv 兼容                          | 增加 noexcept 函数类型兼容                   |
| /5.1                    | 左值引用直接绑定                                           | 不变                                   |
| /5.2                    | 非 volatile const 左值引用或右值引用才能继续                     | 不变                                   |
| /5.2.1.1                | xvalue、class prvalue、array prvalue、function lvalue | rvalue、function lvalue               |
| /5.2.1.2                | 转换为 xvalue、class prvalue 或 function lvalue         | 转换为 rvalue 或 function lvalue         |
| /5.2.1                  | 直接绑定到表达式或转换结果                                      | 增加 converted initializer、cv 调整和实质化   |
| /5.2.2.1                | T1 为类类型时考虑用户定义转换                                   | T1 或 T2 是类类型且不 reference-related 时考虑 |
| /5.2.2.2                | 创建临时目标对象，拷贝初始化                                     | 转换为目标类型 prvalue，再实质化                 |
| /5.2.2.3                | cv 限定检查                                            | 不变                                   |
| /5.2.2.4                | 右值引用不能通过间接绑定绑定相关类型 lvalue                          | 不变                                   |

这里有个特别重要的结论：

**C++17 扩大了直接绑定的适用范围，但并没有简单地把所有间接绑定改成直接绑定。**

只有符合新 5.2.1 条件的表达式才走直接绑定；其他情况仍然要走 5.2.2。

# **第三部分：为什么 C++17 要这样修改？**

前面是标准规定了什么，现在看为什么要改。

我查了 WG21 的提案、核心语言问题以及微软 C++ 团队的技术文章。这里最重要的资料是：

1. **P0135R0：Guaranteed copy elision through simplified value categories**，Richard Smith，2015 年。
2. **P0135R1：Wording for guaranteed copy elision through simplified value categories**，2016 年，正式提出标准措辞。
3. **CWG 1697：Lifetime extension and copy elision**，关于临时对象生命周期延长和复制消除之间的问题。
4. Sy Brand 在 Microsoft C++ Team Blog 发表的 **Guaranteed Copy Elision Does Not Elide Copies**。

其中 P0135R0 是理解设计动机最重要的资料。它不只是提供标准措辞，还解释了原有对象模型的问题和修改思路。

## **一、最根本的原因：原来的 prvalue 模型存在不必要的临时对象**

先看一个简单例子：

```
struct T {
    T() = default;
    T(const T&) = default;
    T(T&&) = default;
};

T f() {
    return T{};
}

int main() {
    T obj = f();
}
```

我们先看 C++14。

### **1. C++14 的对象模型**

按照 C++14 的规则，可以从抽象语义上理解为：

```
return T{}
    |
    v
构造临时 T 对象
    |
    v
初始化函数调用的返回结果
    |
    v
初始化 obj
```

其中涉及临时对象以及可能的复制或移动构造。

但是，C++14 允许编译器在符合条件时执行 copy elision（复制消除）。

因此实际编译时，编译器很可能直接构造 `obj`，省略中间对象和复制、移动操作。

问题在于：

**即使编译器最终省略了复制或移动，标准仍然要求相关构造函数必须可访问且不能被删除。**

例如：

```
struct T {
    T() = default;
    T(const T&) = delete;
    T(T&&) = delete;
};

T f() {
    return T{};
}

int main() {
    T obj = f();  // C++14：不合法
}
```

虽然编译器完全有能力直接构造 `obj`，不发生任何复制和移动，但 C++14 的规则仍然要求相关构造操作合法。

所以程序不成立。

### **2. 这带来了哪些问题？**

P0135R0 指出了几个实际问题：

**第一，无法方便地返回不可复制、不可移动的对象。**

例如工厂函数：

```
NonMoveable make() {
    return NonMoveable{};
}
```

如果对象既不能复制，也不能移动，C++14 无法在所有这种场景下依赖编译器的优化来保证程序成立。

**第二，无法可靠地依赖复制消除。**

编译器实际上经常会消除这些复制或移动，但从语言语义来说，它们原本仍然存在。

**第三，影响按值返回的接口设计。**

开发者可能为了避开复制和移动，转而使用动态分配、输出参数等方式。

P0135R0 认为，这些问题不只是性能问题，也涉及语言本身的语义和可移植性。

[image](https://www.google.com/s2/favicons?domain=https://www.open-std.org\&sz=32)

open-std.org+1



## **二、P0135 的核心思路：不是消除复制，而是让复制从一开始就不存在**

这是理解 C++17 的关键。

P0135R0 提出了一种新的理解方式：

> prvalues perform initialization, glvalues produce locations

翻译：

**prvalue 执行对象初始化，glvalue 提供对象的位置（身份）。**

这句话非常值得记住。

### **1. C++14：prvalue 与临时对象联系紧密**

在 C++14 的对象模型中，class prvalue 经常可以理解为一个临时对象。

例如：

```
T{};
```

它通常涉及一个临时 T 对象。

当这个临时对象用于初始化另一个对象时，就可能发生复制或移动。

所以原来的模型可以概括为：

```
表达式产生临时对象
       |
       v
临时对象用于初始化目标对象
       |
       v
可能发生复制或移动
       |
       v
编译器可以消除某些复制或移动
```

### **2. C++17：prvalue 负责初始化对象，不主动产生一个独立临时对象**

C++17 对 prvalue 的定义进行了调整。

N4659 `[basic.lval]/1` 的关键原文：

> A prvalue is an expression whose evaluation initializes an object or a bit-field

翻译：

prvalue 是一种表达式，它的求值会根据所在上下文初始化一个对象或 bit-field。

这里的重点是：

**prvalue 描述的是初始化行为，不再简单地代表一个已经产生的临时对象。**

例如：

```
T obj = T{};
```

C++17 的模型：

```
T{}（prvalue）
    |
    v
直接初始化 obj
```

不需要先创建一个独立的临时 T，再移动到 `obj`。

再看：

```
T f() {
    return T{};
}

T obj = f();
```

可以理解为：

```
return T{}
    |
    v
初始化函数调用的结果对象
    |
    v
该结果对象就是 obj
```

这个过程中不需要额外的中间临时对象。

这就是所谓的保证复制消除，但更准确地说：

**不是编译器优化掉了一个本来存在的复制操作，而是 C++17 的语义本来就没有要求进行这次复制。**

微软 C++ 团队的文章特别强调了这一点，因此它将这个特性称作 deferred temporary materialization（延迟临时量实质化），认为比单纯称作 guaranteed copy elision 更能说明实际语义。

[image](https://www.google.com/s2/favicons?domain=https://www.open-std.org\&sz=32)

open-std.org+1



## **三、为什么还需要临时量实质化？**

现在有了新的 prvalue 模型，还存在一个问题：

**如果 prvalue 本身不代表一个已经具有身份的对象，那么什么时候需要真正创建对象？**

答案是：当程序需要对象身份时。

例如：

```
T{};
```

如果它直接初始化一个目标对象：

```
T obj = T{};
```

那么 `obj` 本身就是结果对象，不需要创建额外临时对象。

但如果：

```
T&& r = T{};
```

这里引用需要绑定到一个具体对象。

所以必须产生一个具有身份的临时对象，才能让引用指向它。

这就是临时量实质化转换的作用。

N4659 `[conv.rval]` 的核心规则：

- T 类型 prvalue 可以转换为 T 类型 xvalue；
- 求值该 prvalue，以临时对象作为 result object；
- 产生指代该临时对象的 xvalue。

过程：

```
T 类型 prvalue
      |
      v
临时量实质化转换
      |
      v
创建并初始化临时 T 对象
      |
      v
生成指代该对象的 xvalue
```

P0135R0 还列出了其他需要实质化的场景：

- prvalue 绑定到引用；
- 对 class prvalue 进行成员访问；
- 对 array prvalue 进行下标访问；
- array prvalue 转换为指针；
- class prvalue 进行派生类到基类转换；
- prvalue 被作为 discarded-value expression 使用。

也就是说，**临时对象不再由 prvalue 无条件提前创建，而是在上下文确实需要对象身份时才实质化。**&#x20;

[image](https://www.google.com/s2/favicons?domain=https://www.open-std.org\&sz=32)

open-std.org+2



# **第四部分：这些语义变化对引用初始化造成什么影响？**

现在把设计动机与我们之前研究的引用初始化规则真正联系起来。

我认为这是最值得花时间理解的地方。

## **一、C++14 和 C++17 的直接绑定与间接绑定为什么发生变化？**

先看：

```
const int& r = 42;
```

这是一个特别好的例子。

### **C++14**

`42` 是 int 类型标量 prvalue。

但是 C++14 的 5.2.1.1 没有列出普通标量 prvalue。

因此：

```
5.1       不成立
5.2       资格检查通过
5.2.1     不成立
5.2.2.2   创建临时 const int
           并拷贝初始化
```

属于间接绑定。

### **C++17**

`42` 是 prvalue，而 prvalue 属于 rvalue。

因此符合新的 5.2.1.1。

之后：

```
42（int prvalue）
       |
       v
converted initializer
       |
       v
调整为 const int prvalue
       |
       v
临时量实质化
       |
       v
const int 临时对象
       |
       v
r 绑定到该对象
```

因此属于直接绑定。

**这里发生了两个变化：**

1. 标量 prvalue 从不符合直接绑定条件变成符合直接绑定条件。
2. 临时对象的形成方式从旧的临时对象初始化规则变成临时量实质化转换。

但最终结果没有改变：

- 仍然形成临时 int 对象；
- 仍然可以延长临时对象生命周期；
- `r` 仍然引用这个临时对象。

因此，不能把 C++17 的直接绑定理解成不需要临时对象。

## **二、为什么 class prvalue 的引用绑定也需要重新描述？**

看你已经研究过的例子：

```
struct A {};
struct B : A {};

B f();

const A& r = f();
```

C++14：

```
B class prvalue
       |
       v
5.2.1.1 直接绑定
       |
       v
创建 B 临时对象
       |
       v
r 绑定到 B 中的 A 子对象
       |
       v
延长完整 B 临时对象的生命周期
```

C++17：

```
B class prvalue
       |
       v
5.2.1.1 直接绑定
       |
       v
形成 converted initializer
       |
       v
cv 调整
       |
       v
临时量实质化
       |
       v
得到 B 临时对象及其 xvalue
       |
       v
r 绑定到 B 中的 A 子对象
```

两者的最终对象结构是一致的。

但是 C++17 把「临时对象什么时候形成」以及「引用如何获得对象身份」明确区分开来。

## **三、为什么 C++17 的间接绑定也要修改？**

看你之前一直在使用的例子：

```
int i = 2;
double&& r = i;
```

这个初始化器是 lvalue，不可能直接绑定到 `double&&`。

两个版本都需要先将 int 转换为 double。

区别是：

C++14：

```
int lvalue
    |
    v
创建临时 double
    |
    v
拷贝初始化临时 double
    |
    v
绑定引用
```

C++17：

```
int lvalue
    |
    v
隐式转换为 double prvalue
    |
    v
临时量实质化
    |
    v
绑定引用
```

这里也可以看到，C++17 并没有让所有临时对象都消失。

只要需要独立对象身份，例如这里的引用绑定，临时对象仍然需要形成。

# **第五部分：除了复制消除，还有哪些后果？**

P0135 并不是只修改了返回值初始化，它涉及整个 C++ 对象模型。

我把与你目前学习最相关的后果列出来。

## **1. 不可复制、不可移动类型可以按值返回**

```
struct NonMoveable {
    NonMoveable() = default;
    NonMoveable(const NonMoveable&) = delete;
    NonMoveable(NonMoveable&&) = delete;
};

NonMoveable make() {
    return NonMoveable{};
}

NonMoveable obj = make();
```

- C++14：不合法，因为相关的复制或移动构造要求仍需满足。
- C++17：合法，prvalue 直接初始化最终结果对象，不需要复制或移动构造。

这使工厂函数和按值返回更自然。

但要注意：

```
NonMoveable make() {
    NonMoveable local;
    return local;
}
```

这是 NRVO（Named Return Value Optimization）。

NRVO 在 C++17 中仍然不是保证发生的。因此不能把它和 `return NonMoveable{}` 混为一谈。

P0135R0 明确将重点放在临时对象作为源对象的情况，并没有将 NRVO 一并强制化。

[image](https://www.google.com/s2/favicons?domain=https://www.open-std.org\&sz=32)

open-std.org+1



## **2. 对象身份与临时对象的产生时机更加清晰**

C++17 引入的 result object 概念非常重要。

N4659 `[basic.lval]` 规定：

prvalue 的 result object 是由该 prvalue 初始化的对象。

例如：

```
struct T {};

T f();

T obj = f();
```

这里 `obj` 可以直接成为 `f()` 的 result object。

而：

```
T&& r = f();
```

这里引用需要一个可以指向的对象，因此形成临时对象，再绑定引用。

同一个 prvalue 表达式可以根据使用上下文，采用不同的对象形成方式。

这意味着：

**不能脱离上下文，单独假设一个 class prvalue 必然对应一个已经存在的独立临时对象。**

这是 C++17 与 C++14 对象模型最重要的区别之一。

[image](https://www.google.com/s2/favicons?domain=https://open-std.org\&sz=32)

open-std.org+1



## **3. 临时对象生命周期与复制消除的关系更加明确**

这里还有一个比较容易忽略的标准问题：CWG 1697。

它研究的是：

**临时对象生命周期延长是否应该依赖于编译器有没有执行复制消除。**

问题中的情形涉及：

- 一个对象包含引用成员；
- 引用成员指向临时对象的子对象；
- 初始化过程中可能发生复制消除；
- 如果发生复制消除和不发生复制消除，旧规则可能引出不同的临时对象生命周期解释。

P0135R1 将这个问题列为解决的问题之一。

这说明 C++17 的修改不仅为了性能，也为了让对象身份、结果对象与临时对象生命周期之间的关系更加一致。

[image](https://www.google.com/s2/favicons?domain=https://cplusplus.github.io\&sz=32)

cplusplus.github.io+1

## **4. 成员访问、数组访问等语法也受到了影响**

例如：

```
struct X {
    int n;
};

X{}.n;
```

C++17 中，`X{}` 是 prvalue。

但 `.n` 需要指代一个成员对象，所以必须形成相应的对象身份。

因此会发生临时量实质化，成员访问表达式是 xvalue。

这正好体现了 P0135 的思路：

- prvalue 负责初始化；
- 要访问对象的成员，需要对象身份；
- 所以必要时才物化临时对象。

相同思想也用于数组下标访问、派生类到基类转换等场景。

[image](https://www.google.com/s2/favicons?domain=https://www.open-std.org\&sz=32)

open-std.org+1



# **第六部分：我建议你从什么角度理解整个变化？**

最后这一部分是我认为最重要的。

不要从「C++17 修改了几条引用绑定规则」这个角度开始理解。

因为真正的变化不是引用规则本身，而是：

**C++17 重新定义了 prvalue 与对象之间的关系，引用初始化只是受这个变化影响的一个重要场景。**

我建议建立三个层次的认识。

## **第一层：区分表达式与对象**

这是最基础的。

| 概念     | 关注的是什么          |
| ------ | --------------- |
| 表达式类型  | 表达式的类型是什么       |
| 值类别    | 表达式具有什么类别       |
| 对象身份   | 表达式是否指代一个具体对象   |
| 对象生命周期 | 对象什么时候产生，什么时候结束 |

尤其是：

**prvalue 是表达式的类别，不是一个对象，也不能直接等同于临时对象。**

C++17 对这点进行了更彻底的语义表达。

## **第二层：把 prvalue 理解成初始化操作**

这是 C++17 最核心的思想。

你可以这样理解：

```
T{}
```

不是简单地说：

> 创建一个临时 T 对象。

而是说：

> 这里有一个 T 类型的 prvalue，它提供了初始化一个 T 对象所需的初始化语义。

至于具体初始化哪个对象，取决于上下文。

例如：

```
T obj = T{};
```

目标对象就是 `obj`。

```
T&& r = T{};
```

引用不能直接作为 T 对象的结果对象，因此需要物化一个临时 T。

这就是为什么同样是 `T{}`，在不同上下文中，对象形成方式可能不同。

## **第三层：把临时量实质化理解成获得对象身份的机制**

这是前两个层次的连接点。

| 场景                    | 是否需要临时对象实质化 |
| --------------------- | ----------- |
| `T obj = T{}`         | 不需要额外临时对象   |
| `T&& r = T{}`         | 需要          |
| `const T& r = T{}`    | 需要          |
| `T{}.member`          | 需要          |
| 直接初始化目标对象的同类型 prvalue | 不需要额外临时对象   |

这里的核心逻辑是：

- 只需要初始化目标对象：prvalue 可以直接初始化最终对象。
- 需要取得对象身份：通过临时量实质化获得可被引用或访问的对象。

# **第七部分：最后给你一张总图**

## **C++14 → C++17：理解对象模型的变化**

C++14

**prvalue 与临时对象的联系比较紧密**

prvalue 表达式

产生临时对象

用于初始化目标对象

符合条件时，允许复制消除

**P0135：重新定义 prvalue 和对象形成方式**

C++17

**prvalue 负责初始化，临时对象按需实质化**

prvalue：提供初始化语义

目标对象初始化

**直接初始化最终对象**

不需要中间临时对象

需要对象身份

**临时量实质化**

产生对象和 xvalue

## **推荐阅读顺序**

我找到的资料中，建议你按以下顺序阅读，不用额外搜一堆文章：

1. [**P0135R0 — Guaranteed copy elision through simplified value categories**](https://www.open-std.org/JTC1/SC22/WG21/docs/papers/2015/p0135r0.html?utm_source=chatgpt.com)：最重要。重点看 *Why should copy elision be mandatory?*、*Value categories* 和 *Implications of refined value categories* 三部分。
2. [**P0135R1 — Wording for guaranteed copy elision**](https://open-std.org/jtc1/sc22/wg21/docs/papers/2016/p0135r1.html?utm_source=chatgpt.com)：看标准实际如何修改，重点看 `[basic.lval]`、`[conv.rval]`、`[dcl.init.ref]`。
3. [**Microsoft C++ Team Blog — Guaranteed Copy Elision Does Not Elide Copies**](https://devblogs.microsoft.com/cppblog/guaranteed-copy-elision-does-not-elide-copies/?utm_source=chatgpt.com)：用例子理解新旧对象模型的区别。
4. [**cppreference — Value categories**](https://en.cppreference.com/w/cpp/language/value_category?utm_source=chatgpt.com)：作为新模型的概念参考。

## **我的最终建议**

结合你目前研究引用初始化的过程，我建议暂时不要再扩展其他语言特性。

先把下面三个问题真正想明白：

**问题一：C++14 为什么把 class prvalue 放进直接绑定，却没有把普通标量 prvalue 放进去？**

答案在旧的 prvalue 与临时对象模型，以及当时 `[dcl.init.ref]/5.2.1` 的具体规则中。

**问题二：C++17 为什么将它们统一纳入 rvalue？**

答案在于 prvalue 被重新定义为用于初始化对象的表达式，不再必须先产生独立的临时对象。

**问题三：为什么 C++17 直接绑定 prvalue 时，还要进行临时量实质化？**

因为引用需要一个具有身份的对象作为绑定目标，而 prvalue 本身不提供这样的对象身份。临时量实质化完成从初始化语义到对象身份的转换。

我认为这三个问题才是你理解这次变化的主线。

**最值得记住的区别：C++14 的思路更接近「先有临时对象，再使用它」；C++17 的思路是「先有初始化语义，只有上下文需要对象身份时才形成临时对象」。**

这不是单纯调整了几条引用绑定规则，而是 C++ 对象模型的一次重要重构。
````

### 11.3 乙：直接绑定和间接绑定——核对

**结论**：它的判据对：分直接还是间接，看引用绑到的是初始化器（或转换结果）所表示的对象，还是为完成初始化而额外造出的目标类型临时对象，不看有没有临时对象；这和标准对 bind directly 的定义一致。要纠正的是：一句说反的话、一行不该抄的代码、一个不完整的判断模型，以及一句没有出处的“为什么”。

**它对的**：判据对得上标准：

**原文**（N4140 [dcl.init.ref]/5，末句）：

> In all cases except the last (i.e., creating and initializing a temporary from the initializer expression), the reference is said to bind directly to the initializer expression.

**译**：除最后一种情形（即用初始化器造出一个临时对象并初始化它）以外，所有情形下，都称该引用直接绑定到初始化器。

N4659 把括号改成 “(i.e., implicitly converting the initializer expression to the underlying type of the reference)”。

三个例子都对：`int& r = n;`；`A&& r = make();`（`make()` 是 class prvalue，直接绑定到它产生的对象，没有第二个 `A`）；`double&& r = n;`（5.2.2.2，造一个 `double` 临时对象）。`int&& r1 = std::move(n)` 的 `&r1 == &n` 为真，也对（八种组合实测，程序见下面第 2 条）。

最后一段说 cppreference 把整个 5.2.2 归在 Indirect binding 下，而 N4140 末句另有说法，是“两个层次的术语”，这一点不对：两边是同一个口径。[dcl.init.ref]/5 末句的“最后一种”是整条 5.2.2（含 5.2.2.1），和 cppreference 的 Indirect binding 小节范围一样，含用户定义转换那一条（依据见 12.2.7 和 13.4）：

**原文**（cppreference，Reference initialization，Indirect binding）：

> If direct binding is not available, indirect binding is considered. In this case, T cannot be reference-related to U.
>
> If T or U is a class type, user-defined conversions are considered using the rules for copy-initialization of an object of type T by user-defined conversion.

**译**：如果不能直接绑定，就考虑间接绑定。此时 T 不能与 U reference-related。

如果 T 或 U 是类类型，按“用用户定义转换对 T 类型对象做拷贝初始化”的规则考虑用户定义转换。

标准里 “indirect binding” 只在 [over.match.copy]/1 的一条 Note 里出现一次（各版本的全部源文件里搜过：N4140、N4659、N4861、N4950、现行草案都有，N3337 没有），[dcl.init.ref] 里没有这个词。这条 Note 随 CWG 1604 的决议加入（草案提交 `4d392eef0`，标题 “Fix to CWG1604.”）：

**原文**（N4140 [over.match.copy]/1，N4659 同）：

> The conversion performed for indirect binding to a reference to a possibly cv-qualified class type is determined in terms of a corresponding non-reference copy-initialization.

**译**：为绑定到（可能带 cv 限定的）类类型的引用所做的间接绑定而进行的转换，按对应的非引用拷贝初始化来确定。

也就是说，5.2.2.1 这条路径，cppreference 叫 Indirect binding，[over.match.copy]/1 的这条 Note 叫 indirect binding，[dcl.init.ref]/5 末句的“最后一种”也包括它，三处是同一个口径。要分清的是另一对词：bind directly（引用怎么绑的分类）和 direct-initialization（初始化的形式），见 13.4。

**要纠正的**：

**1. 一句话说反了。** 它写：“直接绑定不等于绑定已有对象，间接绑定也不等于绑定临时对象。”前半对；后半不对：5.2.2.2 的原文就是造临时对象、引用绑到它。该说的是反过来——绑到临时对象不等于间接绑定（class prvalue 直接绑定，绑的也是临时对象）。

**原文**（N4140 [dcl.init.ref]/5.2.2.2）：

> If T1 is a non-class type, a temporary of type “cv1 T1” is created and copy-initialized from the initializer expression. The reference is then bound to the temporary.

**译**：如果 T1 不是类类型，创建一个 “cv1 T1” 类型的临时对象，用初始化器对它拷贝初始化。然后引用绑定到这个临时对象。

**2. 比较地址的那行不要抄。** 它写 `&r2 != reinterpret_cast<double*>(&n)`，又自己说“不应这样比较”。要证明 `r2` 不是 `n`，改 `r2`，看 `n` 变不变：

```cpp
#include <cstdio>
#include <utility>

int main() {
    int n = 10;
    int&& r1 = std::move(n);   // 直接绑定到 n
    double&& r2 = n;           // 间接绑定：绑到新造的 double 临时对象
    r2 = 5.0;
    std::printf("%d %d %.1f\n", &r1 == &n, n, r2);
}
```

```text
1 10 5.0
```

**3. 判断模型（第五部分）不完整。** 第 2 步写“如果不能直接绑定，并且引用目标类型是类类型，就按 5.2.2.1 选择转换，并要求最终仍然直接绑定”：前一个“直接”是整条初始化的归类（5.1、5.2.1 都不成立才走到这里），后一个是 N4140 5.2.2.1 末句说的、转换结果去初始化引用那一步（第二次走 /5）的 direct binding，两层不矛盾，只是它没有分开讲（见 13.2）。模型漏了两道门：5.2 的资格，以及 5.2.2.3、5.2.2.4 的限制。按它的三步，下面两行都会走到“造临时对象”而被放行，实际都非法：

```cpp
int main() {
    double d = 1.0;
    // int& r1 = 10;       // error: 5.2，非 const 左值引用没有资格
    // double&& r2 = d;    // error: 5.2.2.4，related 类型的 lvalue 不能绑 T&&
    (void)d;
}
```

**4. 引的那句 N4140 5.2.2.1 末句已被换掉。** 第四部分引的 “The program is ill-formed if the direct-initialization does not result in a direct binding or if it involves a user-defined conversion.” 在 2014-11 被 CWG 1571 改了，见 11.1 第 1 条。

**5. “这也解释了为什么标准要分别规定 5.2.2.1 和 5.2.2.2”没有出处。** 拆成两条是 CWG 1604 的结果，原因见 11.5。

### 11.4 附：乙的原文

12-03 贴来的 GPT 回答（提问他没有贴），原样放在这里，没有改动（包括它的图片占位 `[image](…favicons…)`）。核对在 11.3。

**回答**：

````text
你发现了一个关键问题：**直接绑定和间接绑定都可能涉及临时对象。**

所以，不能简单地用「有没有创建临时对象」来区分它们。真正的区别是：**引用绑定到的对象，是原始表达式（或转换结果）所表示的对象，还是为了完成引用初始化而额外创建的目标类型临时对象。**

我们用 C++14 的规则来理解。

## **一、先看三个例子**

### **例 1：直接绑定到已有对象**

```
int n = 10;
int& r = n;
```

过程非常简单：

- `n` 是左值，表示已有的 `int` 对象。
- `int&` 可以直接绑定到这个对象。
- 不需要创建临时对象。

`r` 和 `n` 引用的是同一个对象。

### **例 2：直接绑定到临时对象**

```
struct A {};

A make();

A&& r = make();
```

这里：

- `make()` 是 `A` 类型纯右值（C++14）。
- `A&&` 可以绑定到这个类类型纯右值。
- 产生的临时 `A` 对象直接成为引用的绑定目标。

这里明明涉及临时对象，但仍然属于直接绑定。

注意：`r` 引用的是 `make()` 产生的对象，并没有为了让引用能够绑定而额外创建第二个 `A` 对象。

### **例 3：间接绑定到临时对象**

```
int n = 10;
double&& r = n;
```

这里就不一样了。

- `n` 是 `int` 类型左值。
- 目标引用类型是 `double&&`。
- `int` 和 `double` 不满足引用兼容关系，不能直接绑定。

于是，C++14 的 [dcl.init.ref]/5.2.2.2 规定：

创建一个 `double` 类型临时对象，并用初始化表达式 `n` 对它进行拷贝初始化，然后让引用绑定到这个临时对象。

过程：

**原始表达式：**`n`

int 类型左值，表示原来的 n 对象

转换为 double 类型

**新建 double 临时对象**

值为 10.0，与 n 是两个不同的对象

`double&& r`

绑定到新建的 double 临时对象

这里发生的是：

- 原来的 `n` 仍然存在，保存 `10`。
- 另外创建了一个 `double` 临时对象，保存 `10.0`。
- `r` 引用的是新建的 `double` 对象，而不是 `n`。

这就是间接绑定。

## **二、对比一下，区别就很明显了**

| 对比              | 直接绑定                     | 间接绑定           |
| --------------- | ------------------------ | -------------- |
| 绑定目标            | 初始化表达式所表示的对象，或转换结果所表示的对象 | 由转换创建的目标类型临时对象 |
| 是否一定创建临时对象      | 否                        | 是              |
| 是否可以绑定临时对象      | 可以                       | 可以             |
| 是否会额外创建目标类型临时对象 | 不需要通过这一步创建               | 会              |

尤其要注意：

**直接绑定不等于绑定已有对象，间接绑定也不等于绑定临时对象。**

直接绑定也可以绑定临时对象。

## **三、再看一个非常有用的对比例子**

```
int n = 10;

int&& r1 = std::move(n);
double&& r2 = n;
```

这两个引用都可以初始化成功，但绑定过程完全不同。

`r1`**：直接绑定**

```
int&& r1 = std::move(n);
```

`std::move(n)` 是 `int` 类型将亡值（xvalue），表示原来的 `n` 对象。

`int&&` 可以直接绑定这个将亡值。

所以：

```
&r1 == &n  // true
```

`r2`**：间接绑定**

```
double&& r2 = n;
```

因为 `int` 和 `double` 类型不满足引用兼容关系，所以需要创建一个新的 `double` 临时对象。

```
&r2 != reinterpret_cast<double*>(&n)  // 不应这样比较不同类型对象
```

这里不需要使用这种地址比较，理解它们是两个不同对象即可。

## **四、回到你之前问的 5.2.2.1：为什么它又要求直接绑定？**

这里还有一个容易混淆的术语细节。

C++14 N4140 的 [dcl.init.ref]/5.2.2 把情况分成两种：

**5.2.2.1：T1 是类类型**

标准先通过普通对象的拷贝初始化规则选择用户定义转换，然后用转换结果直接初始化引用。

并且要求：

> The program is ill-formed if the direct-initialization does not result in a direct binding or if it involves a user-defined conversion.

也就是说，虽然这里走了用户定义转换的选择过程，但最终仍然必须能够直接绑定到转换结果。

例如：

```
struct A {
    A(int) {}
};

A&& r = 10;
```

这里通过转换构造函数产生 `A` 类型结果，然后 `A&&` 直接绑定到这个结果。

**5.2.2.2：T1 是非类类型**

标准明确规定创建一个目标类型临时对象，然后引用绑定到它。

例如：

```
int n = 10;
double&& r = n;
```

这就是前面讲的间接绑定。

这里值得注意：cppreference 将 5.2.2 整个后备处理分支归在 Indirect binding 标题下；而 N4140 在段落最后又特别指出，除了最后一种「创建临时对象并初始化它」的情况，其他情况都称为直接绑定到初始化表达式。两个层次的术语不要机械地混为一谈。

[image](https://www.google.com/s2/favicons?domain=https://timsong-cpp.github.io\&sz=32)

timsong-cpp.github.io+1



## **五、最后建立一个简单的判断模型**

对于 C++14 的引用初始化，可以这样理解：

1. **能直接使用初始化表达式所表示的对象或结果绑定，就直接绑定。** 这个对象可以是已有对象，也可以是临时对象。
2. **如果不能直接绑定，并且引用目标类型是类类型，就按照 5.2.2.1 的规则选择转换，并要求最终仍然直接绑定。**
3. **如果不能直接绑定，并且引用目标类型是非类类型，就按照 5.2.2.2 创建目标类型临时对象，再绑定到它。**

你现在最值得记住的是：

**判断直接绑定还是间接绑定，不要看最终有没有临时对象，而要看引用绑定的是谁，以及这个绑定目标是怎么产生的。**

这也解释了为什么标准要分别规定 5.2.2.1 和 5.2.2.2：它们虽然都涉及转换，但转换结果如何用于引用初始化并不相同。
````

### 11.5 丙：5.2.2.1 逐句——核对

**结论**：三则里最好的一则。三句引文逐字对 N4140；借用 [over.match.copy] 选转换、`explicit` 构造函数被拒、`A& r = x` 对 `A&& r = x` 的对比、CWG 1604 的来龙去脉都对。要纠正的有两处：对 “corresponding non-reference copy-initialization” 的转述过宽，和它自己的例子矛盾；它倚重的那句原文已被 CWG 1571 换掉。

**它对的**：

- 三句引文（N4140 [dcl.init.ref]/5.2.2.1 的第一句、第二句、末句）逐字对得上。
- 借用普通对象的拷贝初始化选转换：[over.match.copy]/1 的候选是目标类的转换构造函数，以及源是类类型时源类的非 `explicit` 转换函数。`explicit A(int)` 时 `A&& r = 10;` 非法，八种组合都报错。
- CWG 1604 对得上：页面标题 “Double temporaries in reference initialization”，“[Moved to DR at the February, 2014 meeting.]”，状态 C++14；它的例子和丙讲的一样（`X(int)`、被删的 `X(X const &)`、`X const &x = 0;`）；拆出 5.2.2.1 和 5.2.2.2 的草案提交是 `5e4389db4`（2014-02-19），加 [over.match.copy] 那条 Note 的是随后的 `4d392eef0`（2014-02-26）。

**原文**（CWG 1604 页面）：

> the specification requires creation of a temporary X(0), … to another temporary (subject to copy elision), and binding the reference to that second temporary.

**译**：规定要求创建一个临时对象 X(0)，……拷贝到另一个临时对象（可以做拷贝消除），再把引用绑定到第二个临时对象。

**要纠正的**：

**1. “对应的非引用拷贝初始化不合法，引用初始化也不合法”读得过宽。** 它把 5.2.2.1 的第一句读成：对应的普通对象拷贝初始化 `A obj = 10;` 本身不合法，引用初始化就不合法；几段之后又用 `A(const A&) = delete;` 的例子说 `const A& r = 10;` 合法。两处不能同时成立：这个 `A obj = 10;` 在 c++11/14 里因拷贝构造被删本身就非法（c++17 起合法），而 `const A& r = 10;` 八种组合都接受。

```cpp
struct A {
    A(int) {}
    A(const A&) = delete;
};

const A& r1 = 10;
A&& r2 = 10;
```

| 语句 | c++11 | c++14 | c++17 | c++20 |
|---|---|---|---|---|
| `A obj = 10;`（g++ 11.4、clang 14 相同） | 报错 | 报错 | 通过 | 通过 |
| `const A& r1 = 10;`、`A&& r2 = 10;`（两家相同） | 通过 | 通过 | 通过 | 通过 |

[over.match.copy]/1 的 Note 的说法是：这个转换“按对应的非引用拷贝初始化来确定”（原文见 11.3）；CWG 1604 要消除的，正是选定转换之后的那次拷贝。

**2. 它倚重的那句原文已被换掉。** 丙把 `A&& r = x`（`operator A&()`）非法，归到 N4140 5.2.2.1 的末句 “The program is ill-formed if the direct-initialization does not result in a direct binding or if it involves a user-defined conversion.”；这句在 2014-11 被 CWG 1571 改成了 “For this direct-initialization, user-defined conversions are not considered.”（见 11.1 第 1 条）。结论没变，八种组合都拒；但 N4659 里拦下它的是 5.2.2.4：

**原文**（N4659 [dcl.init.ref]/5.2.2.4 和例子）：

> if the reference is an rvalue reference, the initializer expression shall not be an lvalue.
>
> `int&& rri2 = X(); // error: result of conversion function is lvalue of related type`

**译**：如果引用是右值引用，初始化器表达式不能是 lvalue。

`int&& rri2 = X(); // 错误：转换函数的结果是 related 类型的 lvalue`

```cpp
struct A {
    A() = default;
    A(const A&) = default;
};
struct X { operator A&(); };

X x;
A obj = x;                // OK：用转换函数返回的 lvalue 拷贝构造
A& r1 = x;                // OK：5.1.2，绑到转换函数返回的 lvalue
const A& r2 = x;          // OK
// A&& r3 = x;            // error: 转换函数的结果是同类型的 lvalue
```

**3. 小处。** 末句 “or if it involves a user-defined conversion” 这一半，丙没有给例子；六节的对比表里，5.2.2.2 一列有两格只是复述（“按其初始化规则判断”），没有对应的原文。

### 11.6 附：丙的原文

12-03 贴来的 GPT 回答（提问他没有贴），原样放在这里，没有改动（包括它的图片占位 `[image](…favicons…)`）。核对在 11.5。

**回答**：

````text
这一条确实比较绕，因为它把**类类型的隐式转换、拷贝初始化、转换函数调用、引用直接绑定**几个概念放在了一条规则里。

我建议不要逐字翻译，而是先理解标准为什么要这样设计，再按执行过程理解每句话。

## **一、先明确：这条规则解决什么问题？**

我们先看一个最简单的例子：

```
struct A {
    A(int);
};

int main() {
    A&& r = 10;
}
```

这里：

- 目标是 `A&&`，引用的目标类型 `T1` 是类类型 `A`。
- 初始化表达式 `10` 的类型是 `int`。
- `int` 和 `A` 不能直接绑定引用。

那么，能不能先把 `10` 转换成 `A`，再让 `A&&` 引用这个 `A` 对象？

当然可以。

这就是这条规则要处理的事情之一。

但是，转换过程还有很多复杂情况，例如：

- 目标类是否有合适的转换构造函数？
- 源类是否有合适的类型转换函数？
- 转换函数返回的是对象还是引用？
- 最终能否直接绑定到引用？
- 是否还需要额外的一次用户定义转换？

标准将这些情况统一组织起来，形成了 5.2.2.1 这条规则。

## **二、逐句理解标准原文**

C++14 N4140，§8.5.3 [dcl.init.ref]/5.2.2.1：

> If T1 is a class type, user-defined conversions are considered using the rules for copy-initialization of an object of type “cv1 T1” by user-defined conversion ([dcl.init], [over.match.copy]); the program is ill-formed if the corresponding non-reference copy-initialization would be ill-formed.

翻译：

如果 `T1` 是类类型，那么考虑用户定义转换时，采用通过用户定义转换对一个 `cv1 T1` 类型的对象进行拷贝初始化的规则。

如果相应的非引用拷贝初始化不合法，那么程序就是非良构的。

这段话分成两层理解。

### **1. 借用普通对象的拷贝初始化规则，寻找转换方式**

假设：

```
struct A {
    A(int);
};

A&& r = 10;
```

标准让我们先考虑一个对应的普通对象初始化：

```
A obj = 10;
```

注意，这里是为了理解规则而建立的对应关系，并不是说标准真的要求先声明一个 `obj`。

为什么要这样做？

因为初始化一个类类型对象时，拷贝初始化本身就有一套完整的用户定义转换规则。

对于类类型的拷贝初始化，主要考虑两类候选：

1. 目标类的转换构造函数（converting constructors）。
2. 当源表达式具有类类型时，源类的非 explicit 类型转换函数（conversion functions）。

具体候选由 [over.match.copy] 规定。

[image](https://www.google.com/s2/favicons?domain=https://timsong-cpp.github.io\&sz=32)

timsong-cpp.github.io+1



因此，对应的：

```
A obj = 10;
```

会考虑 `A(int)`，并选择它。

这样，标准就可以借助普通对象的拷贝初始化规则，确定应该采用哪一种用户定义转换。

### **2. 为什么还要判断非引用拷贝初始化是否合法？**

标准接着规定：

> the program is ill-formed if the corresponding non-reference copy-initialization would be ill-formed.

意思是：如果对应的普通对象拷贝初始化本身就不合法，那么引用初始化也不合法。

看一个例子：

```
struct A {
    explicit A(int);
};

A&& r = 10;  // 非法
```

为什么？

因为对应的普通对象初始化：

```
A obj = 10;
```

本身就是非法的。

原因是 `A(int)` 是 explicit 构造函数，而拷贝初始化不能采用 explicit 构造函数。

所以：

```
A&& r = 10;
```

也不能通过这条规则使用 `A(int)`。

这里可以得到一个结论：

**引用初始化不能绕过普通类对象拷贝初始化的限制。**

## **三、最关键的一句：转换结果随后用于引用的直接初始化**

继续看原文：

> The result of the call to the conversion function, as described for the non-reference copy-initialization, is then used to direct-initialize the reference.

翻译：

接下来，按照上述非引用拷贝初始化规则所描述的转换函数调用结果，用于对引用进行直接初始化。

这是整段最值得理解的地方。

还是看：

```
struct A {
    A(int) {}
    A(const A&) = delete;
};

const A& r = 10;
```

对应的普通对象拷贝初始化是：

```
A obj = 10;
```

选中了 `A(int)`。

调用：

```
A(10)
```

会得到一个 `A` 类型的临时对象。

然后，标准要求：**直接使用这个转换调用产生的结果来初始化引用。**

过程可以表示为：

**原始初始化表达式**

`10`（int 类型纯右值）

借用 A obj = 10 的拷贝初始化规则

**选择转换构造函数**

`A::A(int)`

调用构造函数，产生 A 类型临时对象

**转换结果**

`A` 类型纯右值

直接绑定引用

合法

`const A& r`

绑定到转换产生的临时对象

注意这里有个非常重要的细节：

```
A(const A&) = delete;
```

虽然拷贝构造函数被删除了，但上面的引用初始化仍然合法。

为什么？

因为引用直接绑定到转换构造函数产生的临时对象。

**这里不需要再通过拷贝构造函数创建第二个&#x20;**`A`**&#x20;临时对象。**

这正是这条规则非常重要的一个设计目的。

### **为什么标准要特别规定这一点？**

这实际上来自 CWG Issue 1604：Double temporaries in reference initialization。

原来较早的规则可能导致：

```
struct X {
    X(int) {}
    X(const X&) = delete;
};

const X& r = 0;
```

在概念上产生两次临时对象构造：

1. 调用 `X(int)`，产生第一个 `X` 临时对象。
2. 再将这个结果拷贝初始化到另一个临时对象。
3. 最后引用绑定到第二个临时对象。

这样就会因为拷贝构造函数被删除而导致程序不合法。

委员会通过 Issue 1604 调整规则，明确让引用直接使用用户定义转换所产生的结果，避免这种多余的第二次临时对象构造。

[image](https://www.google.com/s2/favicons?domain=https://www.open-std.org\&sz=32)

open-std.org



因此你可以这样理解这句话：

**不是先完整地完成一次普通对象的拷贝初始化，然后再让引用去引用那个对象；而是借用普通对象拷贝初始化的规则来选择转换，然后直接使用转换产生的结果进行引用绑定。**

## **四、为什么还要限制：必须直接绑定，不能再发生用户定义转换？**

原文：

> The program is ill-formed if the direct-initialization does not result in a direct binding or if it involves a user-defined conversion.

翻译：

如果上述直接初始化没有产生直接绑定，或者涉及用户定义转换，那么程序就是非良构的。

这里有两个限制。

### **1. 最后必须能够直接绑定**

看这个例子：

```
struct A {
    A() = default;
    A(const A&) = default;
};

struct X {
    operator A&();
};

X x;

A obj = x;       // 合法
A&& r = x;       // 非法
```

先看普通对象：

```
A obj = x;
```

这个初始化是合法的。

因为 `X` 有转换函数：

```
operator A&();
```

调用后返回一个 `A` 类型左值。

普通对象 `obj` 可以通过拷贝构造函数，从这个左值所表示的对象进行拷贝初始化。

但是：

```
A&& r = x;
```

不一样。

我们先看转换函数的返回结果：

```
x.operator A&()
```

这是一个 `A` 类型左值。

现在要用 `A&&` 引用它。

不行，因为右值引用不能直接绑定到左值。

你可能会想：

能不能再创建一个临时 `A` 对象，然后让 `A&&` 引用这个临时对象？

不可以。

这是因为 5.2.2.1 规定了，转换结果需要直接用于引用初始化，并且最终必须产生直接绑定。

不能把原本的左值再拷贝成另一个临时对象，以此绕过右值引用的绑定限制。

对比一下：

```
A& r1 = x;       // 合法
A&& r2 = x;      // 非法
```

第一种可以直接绑定转换函数返回的左值。

第二种不能。

这两个结果体现了直接绑定的限制。

### **2. 不能再涉及另一次用户定义转换**

这个限制可以理解为：

标准允许通过前面的拷贝初始化规则选择一次用户定义转换，但不允许在拿到转换结果以后，再额外调用另一条用户定义转换，试图让结果适合绑定引用。

整个过程可以画成：

**原始表达式 E**

允许一次用户定义转换

**转换结果 E'**

直接绑定

**引用绑定成功**

不能再进行第二次用户定义转换

**再次调用用户定义转换，产生 E''**

非法

所以，这个限制实际上是在控制隐式转换链：

- 第一次：使用普通对象拷贝初始化的规则选择转换。
- 第二次：只能直接绑定引用，不能再通过用户定义转换获得新的绑定目标。

## **五、把 5.2.2.1 的整个逻辑串起来**

现在重新看原文，可以把它拆成三个步骤：

| 步骤 | 标准要求             | 实际含义                     |
| -- | ---------------- | ------------------------ |
| 1  | 使用非引用类对象的拷贝初始化规则 | 找出可用的用户定义转换              |
| 2  | 对应的非引用拷贝初始化必须合法  | 不能绕过 explicit、歧义、不可访问等限制 |
| 3  | 用转换结果直接初始化引用     | 最终必须直接绑定，不能再发生用户定义转换     |

这里需要特别区分三个词：

- **Copy-initialization**：第一步借用的规则，用来确定如何进行用户定义转换。
- **Direct-initialize the reference**：第二步用转换结果初始化引用。
- **Direct binding**：最终引用与转换结果所表示的对象建立直接绑定，而不是再创建一个额外的临时对象来绑定。

它们描述的是不同层面的事情，不要混为一谈。

## **六、最后，和 5.2.2.2 非类类型进行对比**

你现在应该能看懂为什么标准要区分类类型和非类类型了。

| 比较              | 5.2.2.1：T1 是类类型 | 5.2.2.2：T1 是非类类型    |
| --------------- | --------------- | ------------------- |
| 转换选择            | 借用类对象拷贝初始化规则    | 创建目标类型临时对象，并进行拷贝初始化 |
| 是否检查对应的非引用拷贝初始化 | 是               | 按其初始化规则判断           |
| 转换结果如何使用        | 直接用于引用初始化       | 引用绑定到创建的临时对象        |
| 是否要求直接绑定        | 是               | 此处明确创建临时对象再绑定       |

**我认为你最应该记住的核心是：**

对于类类型引用，标准没有简单地规定先创建一个目标类型临时对象，再让引用绑定它。而是先借助普通类对象的拷贝初始化规则，确定用户定义转换，然后把转换结果直接用于引用绑定。

这样既保留了类对象拷贝初始化的转换选择规则，又避免了不必要的第二次临时对象构造，同时限制了额外的用户定义转换。

这就是 5.2.2.1 的整体设计逻辑。
````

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

## 十三、`const X& r = 0;`：5.2.2.1 的两步、为什么不走 5.2.1、和 5.2.2.2 的区别

12-07 他贴来两则 GPT 回答，都围绕同一个例子：

```cpp
struct X {
    X(int) {}
    X(const X&) = delete;
};

const X& r = 0;
```

他先问：“这个属于直接绑定，适用于5.2.2.1，临时对象绑定的值不是0, 是转换以后的值，为什么不是间接绑定？”他觉得第一则回答没解答疑问，又追问了两个问题，第二则回答针对追问。合起来是三个问题：

1. （追问 1）为什么不走 5.2.1？他记得有一条补充规则：int 与 X 不 reference-compatible，但经转换后得到的 T3 与 T1 兼容也行。
2. （追问 2 的前半）`X(int)` 得到 X 的 prvalue 以后，临时量实质化发生在哪一步？
3. （追问 2 的后半，也就是他的第一问）除了调用用户定义转换，5.2.2.1 看起来和 5.2.2.2 没有区别（都是转成 prvalue，再实质化），为什么要分？为什么一个是直接绑定？

本节先把三个问题答清，再逐则核对（13.6），原文附在最后（13.7）。下面的“/5”都指 [dcl.init.ref]/5，“走一遍 /5”是按它的条款从上到下判断一次引用初始化。

核对的做法：[dcl.init.ref]、[over.match.ref]、[dcl.init] 取草案仓库 n3337、n4140、n4659 的源文件逐句对，小号用 timsong-cpp 网页核过；CWG 页面取原页；例子用 g++ 11.4、clang 14 各编译 `-std=c++11/14/17/20`（下称“八种组合”）。条款号是按条文推的，编译器看不出一个例子走了哪条。

### 13.1 先放结论

1. **没有跳过 5.2.1，是它的两条都不满足。** 5.2.1.1 要求 X 与 int reference-compatible，不满足；5.2.1.2 要求初始化器是类类型，并且是靠**该类的转换函数**得到 T3，`0` 是 int，没有转换函数。他记得的“补充规则”就是 5.2.1.2，条件没记错，但这里的“转换”专指转换函数；`X(int)` 是 X 的转换构造函数，走的是 5.2.2.1（13.3）。
2. **实质化发生在第二次走 /5 的时候。** 5.2.2.1 先选中 `X(int)`，调用它得到 X 的 prvalue；这个 prvalue 再被用来初始化引用，第二次走 /5 落在 5.2.1.1，converted initializer 就是它，调整成 `const X` 之后施行临时量实质化，引用绑到结果（13.2）。C++14 以前没有“实质化”这个词：调用构造函数时就造出了临时对象。
3. **“一个是直接绑定”这个前提要改：5.2.2.1 和 5.2.2.2 都是间接绑定**（分类见 12.2.7）。GPT 说的“直接”，是第二次走 /5 时绑到那个 X prvalue 的那一步，不是整条初始化的归类（13.4）。至于为什么要分：对 `X(int)` 这个例子，他的观察对，C++17 里两条路径做的事、结果都一样；区别在 5.2.2.1 把调用的结果拿回去重新走一遍 /5，所以 cv 限定和“右值引用不能绑 lvalue”会作用到转换函数的结果上，5.2.2.2 没有这一层（13.5）。

### 13.2 `const X& r = 0;` 走一遍

/5 一共走两次：

| 步 | 对哪个表达式走 /5 | 走到哪条（N4659） | 发生什么 |
|---|---|---|---|
| ① | 初始化器 `0`（int prvalue） | 5.1 不满足（`0` 既不是 lvalue，也不是类类型）；5.2 通过（`const X&` 有资格）；5.2.1.1 不满足（X 与 int 不 reference-compatible）；5.2.1.2 不满足（T2 不是类，见 13.3）；落到 5.2.2.1（T1 是类，且与 T2 不 reference-related） | 按“拷贝初始化一个 `const X`”的规则选用户定义转换（[over.match.copy]），选中 `X(int)` |
| ② | — | [dcl.init]/17.6.3 | 调用 `X(int)`：这个调用是 X 的 prvalue，结果对象由 `X(int)` 初始化；此时没有拷贝，也没有第二个 X |
| ③ | ② 的 X prvalue（5.2.2.1：“is then used to direct-initialize the reference”） | 5.1 不满足（不是 lvalue）；5.2 通过；5.2.1.1 满足（rvalue，`const X` 与 `X` reference-compatible） | converted initializer 就是这个 prvalue；类型调整为 `const X`，施行临时量实质化，引用绑到得到的对象 |

**原文**（N4659 [dcl.init]/17.6.3，后两句）：

> The function selected is called with the initializer expression as its argument; if the function is a constructor, the call is a prvalue of the cv-unqualified version of the destination type whose result object is initialized by the constructor. The call is used to direct-initialize, according to the rules above, the object that is the destination of the copy-initialization.

**译**：被选中的函数以初始化表达式为实参被调用；如果该函数是构造函数，则这次调用是目标类型的 cv 非限定版本的 prvalue，其结果对象由该构造函数初始化。这次调用随后按上面的规则，用来直接初始化拷贝初始化的目标对象。

5.2.2.1 把末尾的“目标对象”换成了引用：“The result of the call to the conversion function, as described for the non-reference copy-initialization, is then used to direct-initialize the reference.”（全文在 12.3.7）。③ 里引用绑到的，就是 ② 里 `X(int)` 初始化的那个对象，不是复制出来的第二个。下面的程序里拷贝构造函数被 delete，`X(int)` 和 `~X()` 各一次，析构在 `r` 出了作用域才发生，说明这个对象的生存期被引用延长了：

```cpp
#include <cstdio>

struct X {
    X(int) { std::puts("X(int)"); }
    X(const X&) = delete;
    ~X() { std::puts("~X()"); }
};

int main() {
    {
        const X& r = 0;
        std::puts("初始化完");
        (void)r;
    }
    std::puts("出了作用域");
}
```

```text
X(int)
初始化完
~X()
出了作用域
```

八种组合输出相同。

**直接绑定只出现在 ③**：引用直接绑到 ② 的 X prvalue（5.2.1.1）。整条初始化的初始化器是 `0`，走的是 /5 的最后一条 5.2.2，是间接绑定（13.4）。N4140 里 5.2.2.1 的末句 “The program is ill-formed if the direct-initialization does not result in a direct binding or if it involves a user-defined conversion.” 要求的就是 ③ 这一步直接绑定。

**C++14 的说法**：没有“实质化”。N4140 [dcl.init]/17 的同一条写的是：

**原文**（N4140 [dcl.init]/17，用户定义转换那一条）：

> The function selected is called with the initializer expression as its argument; if the function is a constructor, the call initializes a temporary of the cv-unqualified version of the destination type. The temporary is a prvalue. The result of the call (which is the temporary for the constructor case) is then used to direct-initialize, according to the rules above, the object that is the destination of the copy-initialization.

**译**：被选中的函数以初始化表达式为实参被调用；如果该函数是构造函数，则这次调用初始化一个目标类型的 cv 非限定版本的临时对象。这个临时对象是 prvalue。调用的结果（构造函数的情形下就是这个临时对象）随后按上面的规则，用来直接初始化拷贝初始化的目标对象。

② 调用构造函数时临时对象就已经造出来了，③ 只是把引用绑上去（对应 5.2.1.1 的 “bound to the value of the initializer expression”）。C++17 把 ② 的调用说成一个 prvalue，它的结果对象由构造函数初始化，造出对象的时刻推迟到 ③ 的实质化，对象模型见 10.1。

### 13.3 为什么不走 5.2.1：5.2.1.2 只收转换函数

5.2.1 的两条对 `0 → X` 都不成立：

| 条 | 要求 | `const X& r = 0;` |
|---|---|---|
| 5.2.1.1 | 初始化器是 rvalue（N4140：xvalue、类 prvalue、数组 prvalue 或函数 lvalue），且 `cv1 T1` 与 `cv2 T2` reference-compatible | `0` 是 rvalue，但 X 与 int 不 reference-related，更谈不上 reference-compatible：不满足 |
| 5.2.1.2 | 初始化器是类类型（T2 是类），T1 与 T2 不 reference-related，并且能转换成与 T1 reference-compatible 的 rvalue（N4140：xvalue、类 prvalue 或函数 lvalue） | T2 是 int，不是类：不满足 |

他记得的“补充规则”是 5.2.1.2：初始化器本身不兼容，经转换得到的 T3 与 T1 兼容也行。N3337 的措辞是 “can be implicitly converted to an xvalue, class prvalue, or function lvalue”（后面接 of type “cv3 T3”），读起来像是任何隐式转换都行，`0 → X` 好像也算；N4140 起改成 “can be converted to … (see [over.match.ref])”，把这个“转换”指向 [over.match.ref]。限制在两处：开头的 “has a class type (i.e., T2 is a class type)”，和 [over.match.ref] 给出的候选函数：

**原文**（N4659 [over.match.ref]/1，第一句和候选函数的第一项）：

> Under the conditions specified in [dcl.init.ref], a reference can be bound directly to a glvalue or class prvalue that is the result of applying a conversion function to an initializer expression. … The conversion functions of S and its base classes are considered. Those non-explicit conversion functions that are not hidden within S and yield type “lvalue reference to cv2 T2” (when initializing an lvalue reference or an rvalue reference to function) or “cv2 T2” or “rvalue reference to cv2 T2” (when initializing an rvalue reference or an lvalue reference to function), where “cv1 T” is reference-compatible ([dcl.init.ref]) with “cv2 T2”, are candidate functions.

**译**：在 [dcl.init.ref] 规定的条件下，引用可以直接绑定到对初始化器应用转换函数所得到的 glvalue 或 class prvalue。……考虑 S 及其基类的转换函数。其中没有被 S 内的声明隐藏、非 explicit、返回“指向 cv2 T2 的 lvalue 引用”（初始化 lvalue 引用或函数的 rvalue 引用时）或“cv2 T2”或“指向 cv2 T2 的 rvalue 引用”（初始化 rvalue 引用或函数的 lvalue 引用时），并且“cv1 T”与“cv2 T2”reference-compatible 的，是候选函数。

这里的 S 是初始化器的类型。候选是**初始化器所属类的转换函数**；X 的转换构造函数 `X(int)` 属于目标类型，不在这里，它在 [over.match.copy]，是 5.2.2.1 走的路（[over.match.copy]/1 的 Note，原文见 11.3）。同一个 X，两条路：

```cpp
struct X { X(int) {} };
struct Y { operator X() const { return X(7); } };

const X& r1 = 0;      // 5.2.2.1：转换构造函数 X(int)，间接绑定
const X& r2 = Y();    // 5.2.1.2：Y 的转换函数 operator X()，直接绑定到调用的结果
```

`Y()` 是类类型，`operator X()` 是它的转换函数，返回与 `const X` reference-compatible 的 class prvalue，满足 5.2.1.2；`0` 不是类类型，只能靠 X 的构造函数，走 5.2.2.1。两行八种组合都能编过。

### 13.4 直接绑定和间接绑定：补两条依据，分清两个 “direct”

分类本身（5.1.1、5.1.2、5.2.1.1、5.2.1.2 是直接绑定，5.2.2 整条是间接绑定）和三条依据在 12.2.7，这里补两条。

**4. [over.match.ref] 的标题。** 各版本（N3337 到现行草案）都叫 Initialization by conversion function for direct reference binding；/1 第一句（13.3 引过）说的是：引用可以直接绑定到转换函数的结果。类类型这一侧，标准给“直接”列的就是这一种；转换构造函数那条路在 [over.match.copy]，那里的 Note 叫它 indirect binding。

**5. 缺陷报告自己的用词。** 三处都把“造临时对象”的路径叫 indirect binding，1827 还把“绑到转换函数返回的引用”叫 direct binding：

- CWG 1571 的标题：“cv-qualification for indirect reference binding via conversion function”。例子是 `const int& ir2a = a;`（`operator volatile int&`）。
- CWG 1650（NAD）：“The resolution for issue 1604 results in indirect binding to a subobject and will no longer cause slicing.” 1604 的决议就是拆出 5.2.2.1。
- CWG 1827（drafting）：“the conversion for direct binding cannot be used because of the ambiguity, so indirect binding is used, which allows the use of the conversion to long in creating the temporary.” 能“直接”的是返回 `int&&` 的转换函数，“间接”是用 `operator long()` 造临时对象。

**两个 “direct”要分开**：

- **bind directly（直接绑定）**：[dcl.init.ref] 对“引用怎么绑”的分类，看初始化器第一次走 /5 时落在哪条。
- **direct-initialization（直接初始化）**：[dcl.init] 里的一种初始化形式，与 copy-initialization 相对。5.2.2.1 说用调用的结果 direct-initialize the reference，是说 ③ 这一步按直接初始化的形式做，并且（N4659）“For this direct-initialization, user-defined conversions are not considered.”；它不是在给整条路径分类。

GPT 第一则先说“转换结果用于直接初始化引用；”，再说“最终属于直接绑定。”，把这两个词混了：③ 确实直接绑到了 X prvalue，但“最终”的主语是整条初始化，初始化器是 `0`。

**③ 不一定直接。** N4140 的 5.2.2.1 要求 ③ 必须直接绑定；CWG 1571 把 5.2.2.1 扩到“T1 或 T2 是类”以后，末句换成了“不再考虑用户定义转换”（改动见 11.1 的表），③ 不再要求直接。例如 `double&& r = y;`（`Y::operator int()`，12.3.7 的 E38）：第一次走 /5 落在 5.2.2.1，调用的结果是 int prvalue，第二次走 /5 按条文落在 5.2.2.2（T1 非类），也是间接。这一点是按条文推的。

### 13.5 5.2.2.1 和 5.2.2.2 为什么要分

对 `X(int)` 这样的例子，他的观察是对的：按 C++17 的条文，哪怕只有 5.2.2.2 的“把初始化器隐式转换成 `cv1 T1` 的 prvalue，施行实质化，引用绑到结果”，`const X& r = 0;` 也是造一个 X、不需要拷贝（这是我的推断，标准没这样说，编译器也看不出）。两条规则的区别不在这个例子里，在下面三处。

**1. 分界线。** 5.2.2.1：T1 或 T2 是类类型，且二者不 reference-related（N4140 只有“T1 是类类型”，CWG 1571 扩大了）；5.2.2.2：其余，即两边都不是类，或者是类但 reference-related。前者可能要选用户定义转换，后者用不上。这只是分界，不是两条规则做的事不同。

**2. 5.2.2.1 把调用的结果拿回去重新走一遍 /5。** 所以 cv 限定（5.2.2.3）和“右值引用不能绑 lvalue”（5.2.2.4）会作用到转换函数的结果上；5.2.2.2 是一次隐式转换，没有“调用的结果”可以回头检查。同一个转换函数（`V` 和 `Z` 各一个），换几种写法：

```cpp
struct V { operator volatile int&(); } v;
struct A { };
struct Z { operator A&(); } z;

const int  c1 = v;      // 合法：非引用的拷贝初始化，经转换函数读 volatile 对象
const int& c2 = v;      // error: 5.2.2.1，转换的结果是 volatile int 的 lvalue，第二次走 /5 撞 5.2.2.3
A          a1 = z;      // 合法：拷贝初始化，用转换函数返回的 lvalue
const A&   a2 = z;      // 合法：5.1.2，直接绑到转换函数返回的 lvalue
A&&        a3 = z;      // error: 5.2.2.1，转换的结果是 A 的 lvalue，第二次走 /5 撞 5.2.2.4
```

八种组合：合法的三行都过，`c2`、`a3` 单独打开都被两家编译器拒绝。`c2`、`a3` 是 N4659 标准原例 `const int& r3 = a;`（注释 “error: cv-qualifier dropped” 接下一行的 “from result of conversion function”）和 `int&& rri2 = X();`（注释 “error: result of conversion function is lvalue of related type”）的变形。如果 5.2.2.1 只是“隐式转换成 prvalue 再实质化”，`c2` 会像 `c1` 一样通过；CWG 1571 页面里这一行的注释就是 “allowed!”，工作组认为应当是错误（12.2.8）。

**3. 历史。** C++11 的 5.2.2 对类类型是“造一个 cv1 T1 的临时对象，按非引用拷贝初始化”，`X(int)` 先造出临时的 X(0)，再拷贝到第二个临时对象，拷贝构造函数被 delete 就不合法；CWG 1604（2014-02 成为 DR）拆出 5.2.2.1，让调用的结果直接用来初始化引用。对象的拷贝初始化要到 C++17 才不需要拷贝（11.5 的表：`A obj = 10;` 在 c++11/14 报错、c++17 起通过，而 `const A& r = 10;` 八种组合都过）。

下面这张表代替 GPT 第二则最后的总表：

| | 5.2.2.1 | 5.2.2.2 |
|---|---|---|
| 条件 | T1 或 T2 是类，且 T1 与 T2 不 reference-related | 其余：两边都不是类，或是类但 reference-related |
| 怎么得到 prvalue | 先按拷贝初始化选用户定义转换，调用它；调用的结果再用来初始化引用（第二次走 /5） | 把初始化器隐式转换成 `cv1 T1` 的 prvalue，施行实质化，引用绑到结果 |
| 调用的结果要不要再检查 | 要：回到 /5，5.2.2.3 的 cv 限定、5.2.2.4 的“右值引用不能绑 lvalue”都作用到这个结果上 | 没有这一层 |
| 合法时绑到什么 | 新造的临时对象（我没有找到合法的例外） | 新造的临时对象 |
| 直接还是间接 | 间接（整条 5.2.2） | 间接（整条 5.2.2） |

“我没有找到合法的例外”是说：标准里 5.2.2.1 涉及 glvalue 结果的原例（`const int& r3 = a;`、`int&& rri2 = X();`、`Banana&& banana3 = Alaska();`）全是病态的；我也没有构造出一个合法程序，是经 5.2.2.1 而让引用成为现成对象的别名。这是检索的结论，不是穷举证明。

### 13.6 GPT 两则回答的核对

#### 13.6.1 第一则：为什么不是间接绑定

**结论**：它讲对了走哪条、为什么有这条规则（5.2.2.1、CWG 1604 的双临时对象、C++17 保留的两句），但没有回答他的问题：把“转换结果直接初始化引用”说成“最终属于直接绑定”，是把第二次走 /5 的结果当成了整条初始化的归类。

**它对的**：

- 判断顺序：5.2 满足，5.2.1 不成立，5.2.2.1 成立（T1 是类）。它给 5.2.1 的理由只有“int 与 X 不 reference-compatible”，那是 5.2.1.1 的；5.2.1.2 为什么不成立，第二则才补（13.3）。
- 引文：N4140 5.2.2.1 的两个片段，以及 C++17 的 “For this direct-initialization, user-defined conversions are not considered.”，逐字对得上（它用 “...” 省略的地方不算）。
- “它不是普通的「创建目标类型临时对象，再拷贝初始化」路径”：N4140 起是这样（CWG 1604）。它画的图（“临时 X①”，再“用 X① 拷贝初始化 X②”），和 CWG 1604 页面的描述一致：“creation of a temporary X(0), … to another temporary”。
- CWG 1604 的年份和状态：页面 “Moved to DR at the February, 2014 meeting”，N4140 已含。
- C++17 的流程图末尾“临时量实质化（C++17）”“引用绑定到 X 临时对象”，与 13.2 的 ③ 一致。

**要纠正的**：

**1. “因此可以直接绑定。”“最终属于直接绑定”。** 它的论证是：转换完成以后得到 X 的 prvalue，它与 `const X` reference-compatible，“因此可以直接绑定。”这是第二次走 /5 的条件（5.2.1.1），不是 5.2.2.1 本身的归类；整条初始化的初始化器是 `0`，落在最后一条 5.2.2，是间接绑定（13.4，依据见 12.2.7）。结尾的“最终仍然属于直接绑定”同理。

**2. “发生类型转换，不代表最终一定是间接绑定。”** 对转换函数成立：`Y()` 经 `operator X()` 绑到 `const X&` 走 5.2.1.2，是直接绑定。对转换构造函数不成立：`0` 经 `X(int)` 走 5.2.2.1，是间接绑定（13.3 的 `r1`、`r2`）。它没有给这句话任何出处，而标准的 Note、[over.ics.ref]、CWG 都把这条路径叫间接。

**3. “这里最关键的是 direct-initialize the reference（直接初始化引用）。”** “直接初始化”是初始化的形式，不是绑定的分类，不能拿来证明直接绑定（13.4 分开的两个 direct）。

#### 13.6.2 第二则：两个追问

**结论**：第一个追问答得对（5.2.1.2 要求初始化器是类类型，转换构造函数和转换函数要分开）；实质化发生在哪一步也答得对（四步与 N4659 吻合）。“为什么还要区分 5.2.2.1 和 5.2.2.2”的理由里，5.2.2.1 的结果可以是 glvalue、直接绑定已有对象这一条站不住，另一条（5.2.2.1 要选用户定义转换）只是分界线、不是区别；它也没有纠正“一个是直接绑定”这个前提。

**它对的**：

- 5.2.1.2 的三个条件，关键是第一个“初始化表达式必须是类类型”，并且“5.2.1.2 要求原始初始化表达式是类类型，主要处理第二种情况”，第二种指转换函数。它引的 N4140 5.2.1.2 片段逐字对。
- 转换构造函数（目标类型的）和转换函数（源类型的）的区分，以及它举的 5.2.1.2 例子（`Y` 有 `operator B()`，`B` 派生自 `A`，`const A& r = y;`）：形状和 N4140 的标准例子 `const A& r = x;`（`operator B()`）一样，八种组合都过。
- 四步：选转换（它引的 [dcl.init]/17.6.3 片段逐字对，13.2）→ 调用得到 prvalue → 用它初始化引用（第二次走 /5）→ 在 5.2.1 施行实质化（引的 “If the converted initializer is a prvalue, …” 也逐字对）；“不是先产生一个 X 对象，再复制出第二个 X 对象”也对。
- CWG 1571 的例子：`struct A { operator volatile int&(); } a; const int& r3 = a;` 与 N4659 的标准原例一致，它说转换结果丢失 volatile 所以非法，也对。
- 历史一段（CWG 1604）与页面一致。

**要纠正的**：

**1. “5.2.2.1 的转换结果可以是 glvalue，而不一定是 prvalue。”** 它接着说三种情况：“有时转换结果是 lvalue，直接绑定已有对象；”“有时是 xvalue，直接绑定已有对象；”“有时是 prvalue，才需要通过临时量实质化形成对象。”前两种找不到合法的例子：它自己举的 CWG 1571 例子是病态的，不是“直接绑定已有对象”；标准里 5.2.2.1 涉及 glvalue 结果的原例全是病态（13.5）。glvalue 在这里的作用是被拿回 /5 检查，不是另一种绑定方式。“直接绑定已有对象”要在 5.1.2、5.2.1.2 里找（13.3 的 `r2`、13.5 的 `a2`）。

**2. 最后的总表。** “可能是 lvalue、xvalue、prvalue”（转换结果）和“否”（是否一定实质化）同上；“转换结果直接初始化引用”（最终绑定）是第二次走 /5 的那一步，不是整条的归类。13.5 的表可以代替它。

**3. “这里不需要选择转换构造函数或转换函数。”“这就是 5.2.2.2 的主要职责。”** 这是分界线（T1 或 T2 是类且不 reference-related 的归 5.2.2.1，其余归 5.2.2.2）的结果，不是两条规则做的事不同；区别在 5.2.2.1 把结果拿回去重走 /5（13.5）。

**4. “用户定义转换负责产生绑定结果，引用绑定规则负责让引用直接绑定到这个结果。”** 当作两步的描述可以用（② 产生结果，③ 绑定），但“直接绑定到这个结果”只指 ③，整条初始化的归类仍是间接。

**5. 它没有回答“为什么一个是直接绑定”。** 因为前提不成立，它既没回答，也没有纠正前提（13.4）。

**小处**：它说“借助非引用拷贝初始化规则进行转换函数的重载决议”，这里选的是转换构造函数，该说“用户定义转换”；它说 `const X temp = 0;` 不是真的先声明一个 `temp`，这一点写对了。

### 13.7 附：提问和两则 GPT 回答的原文

12-07 贴来的提问和 GPT 的回答，原样放在这里，没有改动（包括它的图片占位 `[image](…favicons…)`、`&#x20;` 和链接里的 `\&sz=32`）。核对在 13.6。

**第一问**：

````text
struct X {
    X(int) {}
    X(const X&) = delete;
};

const X& r = 0;
这个属于直接绑定，适用于5.2.2.1，临时对象绑定的值不是0, 是转换以后的值，为什么不是间接绑定？
````

**第一则回答**：

````text
你的理解中有一个地方需要区分：

**它确实经过了 5.2.2.1，而且最终属于直接绑定。虽然引用绑定的不是原始的&#x20;**`0`**，而是用户定义转换产生的 X 对象。**

这正是 5.2.2.1 比较特殊的地方。

## **1. 先看标准怎么规定**

代码：

```
struct X {
    X(int) {}
    X(const X&) = delete;
};

const X& r = 0;
```

按照 N4140（C++14）`[dcl.init.ref]/5.2.2.1`：

> If T1 is a class type, user-defined conversions are considered using the rules for copy-initialization of an object of type “cv1 T1” by user-defined conversion ...

翻译：

如果 T1 是类类型，那么按照对 `cv1 T1` 对象进行拷贝初始化的规则，考虑用户定义转换。

后面还有一句：

> The result of the call to the conversion function ... is then used to direct-initialize the reference.

翻译：

转换函数调用的结果，随后用于直接初始化这个引用。

这里最关键的是 **direct-initialize the reference（直接初始化引用）**。

标准并没有规定：先创建一个独立的 X 临时对象，再拷贝初始化另一个 X 临时对象。

[image](https://www.google.com/s2/favicons?domain=https://timsong-cpp.github.io\&sz=32)

timsong-cpp.github.io+1

## **2. 具体发生了什么？**

先分析转换过程。

```
const X& r = 0;
```

引用目标类型是 X，初始化表达式类型是 int。

- 5.1：不成立。
- 5.2：满足，`const X&` 可以继续。
- 5.2.1：不成立，int 与 X 不 reference-compatible。
- 5.2.2.1：成立，因为 T1 是类类型 X。

于是按照对 X 对象进行拷贝初始化的规则进行重载决议：

```
X temp = 0;
```

选中：

```
X(int);
```

这里的 `X(int)` 直接构造一个 X 对象，使用的初始化实参是 `0`。

随后，这个转换调用的结果用于直接初始化引用。

整个过程：

**原始初始化器**\
`0`（int prvalue）

按照 X 的拷贝初始化规则进行重载决议

**调用 X(int)**\
构造一个 X 对象

得到 X 类型的 prvalue / 转换结果

**直接初始化引用**\
`r` 绑定到转换结果所对应的 X 对象

直接绑定

注意：这里实际只有一个需要的 X 对象。

`X(const X&) = delete` 不影响这个初始化，因为根本不需要调用 X 的拷贝构造函数。

## **3. 为什么不是间接绑定？**

这里需要区分两个概念：

**第一：经过用户定义转换。**

这里确实发生了类型转换：

```
int 0 → X 对象
```

**第二：引用如何绑定到转换结果。**

转换完成以后，得到的是 X 类型的 prvalue。它与引用目标类型 `const X` reference-compatible。

因此可以直接绑定。

换句话说：

- 转换本身是用户定义转换；
- 转换结果用于直接初始化引用；
- 最终属于直接绑定。

**发生类型转换，不代表最终一定是间接绑定。**

这是你这次最需要建立的认识。

## **4. 为什么标准要专门规定 5.2.2.1？**

这个例子实际上就是 CWG 1604 要解决的问题。

早期 C++11 草案 N3337 的原始规则可能导致：

```
0
 |
 v
调用 X(int)，产生临时 X①
 |
 v
再创建另一个临时 X②
用 X① 拷贝初始化 X②
 |
 v
引用绑定到 X②
```

因为拷贝构造函数被删除，所以程序不合法。

但这显然不合理：我们只需要用 `0` 调用一次 `X(int)`，然后让引用绑定到构造结果就够了。

CWG 1604 因此将类类型目标的情况单独拿出来，规定转换结果直接用于初始化引用，避免额外的复制。

这个缺陷报告于 2014 年被接受为 DR，相关修正已经进入 N4140。

[image](https://www.google.com/s2/favicons?domain=https://cplusplus.github.io\&sz=32)

Cplusplus



## **5. 最后再看 C++17**

C++17 的 `[dcl.init.ref]/5.2.2.1` 保留了这个设计：

> The result of the call to the conversion function ... is then used to direct-initialize the reference.

而且明确规定：

> For this direct-initialization, user-defined conversions are not considered.

翻译：

对于这次直接初始化引用，不再考虑用户定义转换。

因此这个过程没有变成：

```
0 → X → 再次通过其他用户定义转换 → 引用
```

而是：

```
0
 |
 v
按照拷贝初始化规则选择 X(int)
 |
 v
得到 X prvalue
 |
 v
直接初始化引用
 |
 v
临时量实质化（C++17）
 |
 v
引用绑定到 X 临时对象
```

[image](https://www.google.com/s2/favicons?domain=https://timsong-cpp.github.io\&sz=32)

timsong-cpp.github.io

**我建议你记住这个例子所揭示的规则：**

5.2.2.1 虽然位于 5.2.2 的 Otherwise 分支下，但它不是普通的「创建目标类型临时对象，再拷贝初始化」路径。

它先按照拷贝初始化规则选择用户定义转换，再让转换结果直接初始化引用。

因此：

- 发生了用户定义转换；
- 可能产生临时对象；
- 不需要额外复制该临时对象；
- 最终仍然属于直接绑定。

这也解释了为什么不能简单地把「发生转换」「创建临时对象」和「间接绑定」画等号。
````

**第二问**（追问）：

````text
你的回答没有解决我的疑问：下面是其他问题：

1. 5.2.1：不成立，int 与 X 不 reference-compatible。这个我记得是有个补充条款，int 与 X 不 reference-compatible，但是如果经过转换，T3与T1 是兼容的，那么也可以。这个就是符合的，为什么跳过5.2.1?
2. 得到 X 类型的 prvalue / 转换结果,这个时是得到一个X的pravlue，然后临时量实质化发生在那个阶段？你都没有说。那么这个过程除了调用了一个用户定义转换，那么其实和5.2.2.2没有区别，都是先转换成prvalue,然后临时量实质化，为什么要区分？为什么一个是直接绑定？
````

**第二则回答**：

````text
你这次的两个问题问到了关键。我之前确实漏掉了两个重要步骤：

1. 没有区分 **5.2.1.2 的转换函数路径**和 **5.2.2.1 的用户定义转换路径**。
2. 没有说明 5.2.2.1 选中转换构造函数之后，产生的 prvalue 怎样继续完成引用绑定，以及临时量实质化具体发生在哪里。

我们就针对这个例子，把两个路径彻底区分开。

# **一、为什么不适用 5.2.1.2？**

代码：

```
struct X {
    X(int) {}
    X(const X&) = delete;
};

const X& r = 0;
```

你记得的规则没有错。C++14 的 `[dcl.init.ref]/5.2.1.2` 确实允许：

> has a class type (i.e., T2 is a class type), where T1 is not reference-related to T2, and can be converted to an xvalue, class prvalue, or function lvalue of type “cv3 T3”

翻译：

初始化表达式具有类类型（即 T2 是类类型），T1 与 T2 不属于 reference-related，并且初始化表达式能够转换为一个符合条件的 xvalue、class prvalue 或 function lvalue，其类型与引用目标类型 reference-compatible。

这里有三个条件：

1. 初始化表达式必须是类类型。
2. T1 和 T2 不属于 reference-related。
3. 能够通过转换得到与引用目标类型兼容的表达式。

你记住了后面两个条件，但第一个条件尤其重要。

### **1. 看你的例子**

```
const X& r = 0;
```

类型和值类别：

| 项目                         | 内容      |
| -------------------------- | ------- |
| 引用目标类型 T1                  | X       |
| 初始化表达式类型 T2                | int     |
| 初始化表达式值类别                  | prvalue |
| T1、T2 是否 reference-related | 否       |
| 初始化表达式是否为类类型               | **否**   |

因此，5.2.1.2 不成立。

虽然我们确实能够通过 `X(int)` 把 int 转换为 X，但这不是 5.2.1.2 所描述的那种转换。

这里要区分两种转换：

**第一种：转换构造函数（converting constructor）**

```
struct X {
    X(int);
};
```

转换方向：

`int`

`X(int)`

`X`

由目标类型 X 的构造函数完成转换。

**第二种：转换函数（conversion function）**

```
struct Y {
    operator X();
};
```

转换方向：

`Y`

`operator X()`

`X`

由源类型 Y 的成员转换函数完成转换。

5.2.1.2 要求原始初始化表达式是类类型，主要处理第二种情况。

而你的例子是第一种情况：原始表达式是 int，目标类型 X 提供了转换构造函数。

所以应该进入 5.2.2.1，而不是 5.2.1.2。

### **2. 对比一个真正符合 5.2.1.2 的例子**

```
struct A {};
struct B : A {};

struct Y {
    operator B() {
        return B{};
    }
};

Y y;
const A& r = y;
```

这里：

- 原始初始化表达式 `y` 是 Y 类型 lvalue；
- T2 是类类型；
- T1 是 A；
- A 和 Y 不 reference-related；
- Y 可以通过转换函数得到 B 类型 class prvalue；
- A 和 B reference-compatible。

所以符合 5.2.1.2。

引用直接绑定到转换结果 B 对象中的 A 基类子对象。

这里走的是**源类型的转换函数路径**。

而你的 `const X& r = 0` 是**目标类型的转换构造函数路径**。

这就是两条规则的分界。

[image](https://www.google.com/s2/favicons?domain=https://timsong-cpp.github.io\&sz=32)

timsong-cpp.github.io+1

# **二、5.2.2.1 中，转换构造函数产生 prvalue 后，临时量实质化发生在哪里？**

这是你第二个问题的核心。

先给出答案：

**在 C++17 中，**`X(int)`**&#x20;被选中并调用后，得到 X 类型的 prvalue。这个 prvalue 随后用于直接初始化&#x20;**`const X&`**。在这次引用绑定过程中，应用临时量实质化转换，形成最终被引用的 X 临时对象。**

我们把过程分成四步。

## **1. 第一步：通过拷贝初始化规则选择用户定义转换**

标准 N4659 `[dcl.init.ref]/5.2.2.1`：

> user-defined conversions are considered using the rules for copy-initialization of an object of type “cv1 T1” by user-defined conversion

翻译：

按照对 `cv1 T1` 对象进行拷贝初始化时的用户定义转换规则，考虑用户定义转换。

这里：

- T1 = X；
- cv1 T1 = const X；
- 原始初始化器 = 0。

相当于按照下面这个非引用拷贝初始化进行重载决议：

```
const X temp = 0;
```

注意，这里是**借助非引用拷贝初始化规则进行转换函数的重载决议**，不是说实际先执行这条声明，创建一个 `temp`，然后再创建另一个 X 对象。

`X(int)` 是符合条件的 converting constructor，所以选中它。

## **2. 第二步：调用构造函数，得到 X 类型 prvalue**

C++17 `[dcl.init]/17.6.3` 有一条非常关键的规定：

> if the function is a constructor, the call is a prvalue of the cv-unqualified version of the destination type whose result object is initialized by the constructor.

翻译：

如果选中的函数是构造函数，那么该调用是目标类型的 cv 非限定版本的 prvalue，其结果对象由该构造函数初始化。

因此：

```
X(0)
```

这里得到的是 X 类型 prvalue。

这个 prvalue 的求值会初始化一个 X 对象，其结果对象由 `X(int)` 构造函数初始化。

这里还没有调用 X 的拷贝构造函数。

[image](https://www.google.com/s2/favicons?domain=https://timsong-cpp.github.io\&sz=32)

timsong-cpp.github.io+1

## **3. 第三步：用这个 X prvalue 直接初始化引用**

回到 `[dcl.init.ref]/5.2.2.1`：

> The result of the call to the conversion function ... is then used to direct-initialize the reference.

翻译：

所选用户定义转换调用的结果，随后用于直接初始化引用。

现在，被用于初始化引用的表达式已经不是原始的 `0`，而是上一步得到的 X 类型 prvalue。

我们重新看这次引用绑定：

```
const X& r = /* X 类型 prvalue */;
```

这时：

- 引用目标类型：const X；
- 初始化表达式类型：X；
- 初始化表达式值类别：prvalue；
- 两者 reference-compatible。

因此这是对符合条件的 rvalue 进行直接绑定。

## **4. 第四步：在这里应用临时量实质化**

现在终于到你问的时机了。

C++17 `[dcl.init.ref]/5.2.1` 对符合条件的 converted initializer 规定：

> If the converted initializer is a prvalue, its type T4 is adjusted to type “cv1 T4” and the temporary materialization conversion is applied.

翻译：

如果转换后的初始化表达式是 prvalue，就将其类型调整为 `cv1 T4`，然后应用临时量实质化转换。

在这个例子里：

```
X 类型 prvalue
       |
       v
调整 cv 限定
       |
       v
const X 类型 prvalue
       |
       v
临时量实质化转换
       |
       v
形成 const X 临时对象
       |
       v
r 绑定到这个对象
```

所以，临时量实质化发生在：

**转换构造函数调用产生的 X prvalue，被用于直接初始化引用时。**

最终，`r` 引用的是由 `X(int)` 初始化的那个 X 临时对象。

不是先产生一个 X 对象，再复制出第二个 X 对象。

[image](https://www.google.com/s2/favicons?domain=https://timsong-cpp.github.io\&sz=32)

timsong-cpp.github.io+1

# **三、既然最后都是 prvalue，再实质化，为什么 5.2.2.1 和 5.2.2.2 还要区分？**

这是你真正想弄清楚的地方。

你的疑惑是：

- 5.2.2.1：调用用户定义转换，得到 prvalue，再实质化。
- 5.2.2.2：隐式转换为 prvalue，再实质化。

看起来两者最终没有区别。

**对于你这个&#x20;**`X(int)`**&#x20;的例子，两条路径的最后一段确实非常相似，但它们前面的转换机制不同。而且 5.2.2.1 的结果不一定是 prvalue。**

我用三个例子说明。

## **1. 5.2.2.1：需要考虑类的构造函数或转换函数**

你的例子：

```
struct X {
    X(int) {}
    X(const X&) = delete;
};

const X& r = 0;
```

它的关键工作是：

按照「拷贝初始化一个 X 对象」的规则进行重载决议，确定应该使用哪个用户定义转换。

在这里选中了 `X(int)`。

这个机制必须考虑：

- 哪些 converting constructor 是候选函数；
- 是否存在转换函数；
- 哪个转换序列最好；
- 是否存在二义性；
- 相应的构造函数或转换函数是否可访问、是否被删除。

这些都是类类型初始化特有的重载决议规则。

这不是普通的 int 到 double 标准转换能解决的事情。

## **2. 5.2.2.2：不需要上述类类型用户定义转换选择**

例如：

```
int i = 2;
double&& r = i;
```

这里不需要选择转换构造函数或转换函数。

只需要：

```
int lvalue
    |
    v
读取 int 值
    |
    v
标准转换 int → double
    |
    v
double prvalue
    |
    v
临时量实质化
```

这里的转换是标准转换，不涉及用户定义转换的重载决议。

这就是 5.2.2.2 的主要职责。

## **3. 更重要的一点：5.2.2.1 不一定产生 prvalue**

这是我认为最能说明为什么两条规则不能混为一谈的地方。

看 CWG 1571 的例子：

```
struct A {
    operator volatile int&();
};

A a;
const int& r = a;
```

这里：

- T1 = int；
- T2 = A；
- T2 是类类型；
- 不属于 reference-related。

所以 C++17 的 5.2.2.1 适用。

重载决议选择：

```
operator volatile int&();
```

转换结果是 `volatile int` 类型的 lvalue。

随后，这个结果用于直接初始化 `const int&`。

但这会丢失 volatile 限定，因此程序非法。

标准专门给出了这个例子：

```
struct A { operator volatile int&(); } a;
const int& r3 = a; // error: cv-qualifier dropped
```

[image](https://www.google.com/s2/favicons?domain=https://timsong-cpp.github.io\&sz=32)

timsong-cpp.github.io+1

这里非常关键：

**5.2.2.1 的转换结果可以是 glvalue，而不一定是 prvalue。**

因此：

- 有时转换结果是 lvalue，直接绑定已有对象；
- 有时是 xvalue，直接绑定已有对象；
- 有时是 prvalue，才需要通过临时量实质化形成对象。

而 5.2.2.2 不一样，它明确规定：

> the initializer expression is implicitly converted to a prvalue of type “cv1 T1”.

它的目标就是得到引用目标类型的 prvalue，然后实质化。

所以两条规则的共同点是可能最终得到引用绑定目标，但它们的工作并不一样。

# **四、最后把整个过程放在一起**

|         | 5.2.2.1                                    | 5.2.2.2              |
| ------- | ------------------------------------------ | -------------------- |
| 适用场景    | T1 或 T2 是类类型，且不 reference-related          | 前者不适用的其他情况           |
| 核心工作    | 按类对象拷贝初始化规则选择用户定义转换                        | 隐式转换为引用目标类型的 prvalue |
| 主要转换来源  | converting constructor、conversion function | 普通隐式转换               |
| 转换结果    | 可能是 lvalue、xvalue、prvalue                  | 必须是 prvalue          |
| 是否一定实质化 | 否                                          | 是                    |
| 最终绑定    | 转换结果直接初始化引用                                | 实质化结果绑定引用            |

由此可以回答你两个问题。

**问题 1：为什么不走 5.2.1.2？**

因为 5.2.1.2 要求原始初始化表达式是类类型。`0` 是 int 类型，不满足。这里使用的是目标类 X 的转换构造函数 `X(int)`，应该走 5.2.2.1。

**问题 2：临时量实质化发生在哪里？**

在 `X(int)` 的调用结果被用于直接初始化引用时。调用产生 X prvalue，引用绑定规则对这个 prvalue 应用临时量实质化，形成最终被引用的 X 临时对象。没有第二个 X 对象需要复制或移动。

**为什么还要区分 5.2.2.1 和 5.2.2.2？**

因为 5.2.2.1 首先负责的是类类型用户定义转换的选择和转换结果的保留，它可以得到 glvalue，也可以得到 prvalue。5.2.2.2 则负责普通隐式转换为目标类型 prvalue，再形成临时对象。

最后补充一个历史原因：你给出的代码正是 CWG 1604 要解决的典型问题。早期 C++11 规则可能要求先通过 `X(int)` 产生一个临时 X，再将它拷贝到另一个临时 X。由于拷贝构造函数被删除，程序可能被判为不合法。CWG 1604 将类类型目标单独处理，规定转换结果直接用于初始化引用，从而消除了这个多余的复制要求。

[image](https://www.google.com/s2/favicons?domain=https://cplusplus.github.io\&sz=32)

Cplusplus



**我建议你把这个例子记成一个特殊但非常重要的模型：用户定义转换负责产生绑定结果，引用绑定规则负责让引用直接绑定到这个结果。产生转换结果和最终引用绑定，是两个连续但不同的步骤。**
````
