# Functions

## Why

1. 易读性，复杂的计算如果一路写在一起，代码会又长又绕。
2. 代码里的错误数，TCPL 说它与代码量、复杂度强相关。
3. 控制结构，`goto`、`continue` 这类容易出错。

方案：用函数将复杂的计算分解为有意义的块并命名它们，使代码易于理解，也缓解代码量和复杂度的问题；此外，函数调用和返回使我们免于使用容易出错的控制结构（TCPL §12.1.1）。

## What

<!-- 【你的材料】P06-01 2, 3 (form, parameters, the call); P06-03 2.c (how a value is returned). 【外部补充】[dcl.fct]/5, [expr.call]/4, [basic.stc.auto]/1, [stmt.return]/2 in N3337; TCPL §12.1, §12.2 -->

1. **函数**（function）是有名字的代码块：由返回类型、名字、形参表、函数体构成。
2. **函数类型**（function type）由返回类型和形参类型表（parameter-type-list）组成，C++17 起还带 `noexcept`；形参名不属于类型。

## How

### i. Key concepts（关键概念）

<!-- 【你的材料】P06-01 2 (parameters). 【外部补充】[dcl.fct]/5 -->

   | 术语对 | 区别 | 例子 |
   |---|---|---|
   | parameter vs argument | 形参是函数声明里的变量，实参是调用时给出的表达式 | `void f(int p);` 里 `p` 是形参，`f(1 + 2)` 里 `1 + 2` 是实参 |
   | declaration vs definition | 声明给出名字、返回类型和形参类型；定义还有函数体（链接与重复定义归 N4） | `void f(int);` 是声明，`void f(int p) {}` 是定义 |

### ii. Definition && Declaration

#### 1. Definition

   函数只能在 namespace scope 或 class scope 里定义，没有局部函数，局部的行为用 lambda（[dcl.fct.def.general]/2）。

#### 2. Declaration

   对于同一个函数，其所有声明在返回类型和形参类型表（parameter-type-list）方面必须完全一致（[dcl.fct]/5）。函数的类型由以下规则确定：

   a. “array of T”或“function returning T”类型的形参，调整成“pointer to T”或“pointer to function returning T”；

   b. 形参类型上的顶层 cv-qualifier 删掉；

   c. 形参名不参与。

   Note: 调整只作用在函数类型上，不改变形参本身：`const int p` 在函数体里仍是 `const int`（[dcl.fct]/5 的 Note）。TCPL 为什么这样设计，见 Note i。

   ```cpp
   #include <type_traits>

   void f(int);
   void f(const int);                 // the same function: top-level const is not part of the type
   void g(int a[10]);                 // the parameter is an int*; the 10 is ignored
   void h(int fn(int));               // the parameter is an int (*)(int)

   static_assert(std::is_same<decltype(f), void(int)>::value, "top-level const is dropped");
   static_assert(std::is_same<decltype(g), void(int*)>::value, "an array parameter is a pointer");
   static_assert(std::is_same<decltype(h), void(int (*)(int))>::value, "a function parameter is a pointer");
   ```

#### 3. Overloaded

   同一作用域里，同名而形参表（上面调整之后的 parameter-type-list）不同的非成员函数互为重载（[over]/1；成员函数还能靠 `const`、引用限定符区分，本篇不讲）。下面四种差别都不构成重载：

   | 只差 | 结果 | 依据 |
   |---|---|---|
   | 返回类型 | 错误：只差返回类型的声明不能重载 | [over.load]/2 |
   | 形参的顶层 `const` | 同一个函数 | 上面的 b；[over.load]/3 的 Note |
   | 形参名，或有没有名字 | 同一个函数 | 上面的 c |
   | 形参类型的写法：类型别名与它代表的类型 | 同一个函数 | typedef 只是同义词，不是新类型（[over.load]/3 的 Note） |

### iii. call expression

   这个表达式在标准里叫 function call（[expr.call]/1），也叫 function call expression（/3）；Primer 6.1 叫 call expression。标准和 TCPL 都是分开讲的（[expr.call]、[dcl.init]/14、[stmt.return]、TCPL §12.1.4、§12.2），下面按发生的先后排成三步，这是笔记的归纳：

   ```text
   f(a1, a2)
     ① p1 ← a1, p2 ← a2     用实参初始化形参（copy-initialization；引用形参是绑定）
     ② { 函数体 }            形参和非 static 的局部对象有 automatic storage duration
     ③ return e              e 转换成返回类型，初始化调用的结果；局部对象随函数退出销毁（形参的时点见 Note iv），调用结束
   ```

   1. **用实参初始化形参。** “each parameter … shall be initialized … with its corresponding argument”（[expr.call]/4）；实参传递和 `return` 一样是 copy-initialization（[dcl.init]/14）。TCPL §12.2：“Unless a formal argument (parameter) is a reference, a copy of the actual argument is passed to the function.” 类型在这一步检查，必要时转换（TCPL §12.2）：声明了 `void f(double);` 之后，`f(2)` 把 `int` 转成 `double`（TCPL §12.1 的 `sqrt(2)` 同理）。引用形参只做绑定，不拷贝（[pointer-reference.md](pointer-reference.md)）。所有实参的值计算和副作用都在函数体开始之前完成（[intro.execution]/15）。实参之间的求值顺序见 [expression-and-conversion.md](expression-and-conversion.md) How iii：C++11 是 unsequenced；C++17 起 “The initialization of a parameter, including every associated value computation and side effect, is indeterminately sequenced with respect to that of any other parameter”（N4659 [expr.call]/5）。
   2. **执行函数体。** 形参和非 `static` 的局部对象有 automatic storage duration：“A variable declared without a storage-class-specifier at block scope or declared as a function parameter has automatic storage duration by default”（[dcl.stc]/2）。每次调用各有自己的一份，TCPL §12.1.4：“Each time a function is called, a new copy of its arguments and local (automatic) variables is created.”
   3. **`return` 初始化结果**（How v）；局部对象在离开作用域时按构造的逆序销毁（[stmt.jump]/2），形参的销毁时点见 Note iv 的第 4 条；调用结束。离开函数的方式不止 `return`，见下表。

   TCPL §12.1.4：“A return-statement is one of five ways of exiting a function”。局部对象在这五种方式里的下场不同：

   | 离开函数的方式（TCPL §12.1.4 的原话） | 局部对象 | 依据 |
   |---|---|---|
   | “Executing a return-statement” | 销毁 | [stmt.jump]/2 |
   | “‘Falling off the end’ of a function” | 销毁，同 `return`（How v.2） | [stmt.return]/2；`main` 见 [basic.start.main]/5 |
   | “Throwing an exception that isn’t caught locally” | 异常传到 handler 的途中销毁；没有 handler 时是否展开栈由实现定义 | [except.ctor]/1；[except.terminate]/2 |
   | “Terminating because an exception was thrown and not caught locally in a noexcept function” | 调用 `std::terminate()`；栈展开、部分展开还是不展开由实现定义 | [except.spec]/9；[except.terminate]/2 |
   | “Directly or indirectly invoking a system function that doesn’t return (e.g., exit(); …)” | 不销毁自动对象 | [stmt.jump]/2 最后一句；[support.start.term] |

   TCPL 还写了：“A function that does not return normally (i.e., through a return or ‘falling off the end’) can be marked `[[noreturn]]`”（How v.6）。

   递归调用是允许的，`main` 除外（[expr.call]/9）；每层调用各有自己的 `n`：

   ```cpp
   int fac(int n) {                        // every call has its own n
       return n > 1 ? n * fac(n - 1) : 1;
   }
   ```

### iv. 参数传递（Parameters）

<!-- 【你的材料】P06-02 1 to 6; M08-01 (exercise 8.14); P06-01 3.c. 【外部补充】[expr.call]/4, /7; [dcl.fct]/4, /5; [basic.start.main]/2, /3; TCPL §12.1.3, §12.2.1 to §12.2.4; measured with g++ 11.4 and clang 14 -->

   调用的第一步是用实参初始化形参，这一节讲形参这一侧。

#### 1. 值、引用、指针

   1. **值**：形参是独立的对象，由实参做 copy-initialization；改形参不影响实参。类类型可能调用拷贝、移动或转换构造函数；同类型的 prvalue 实参，C++17 起直接初始化形参，不拷贝也不移动（Example 里的 `X`）。
   2. **引用**：形参只做绑定，不拷贝。`const T&` 能绑临时对象（包括转换出来的）和字面量，`T&` 不能，理由见 [pointer-reference.md](pointer-reference.md) Note ii。
   3. **指针**：指针本身按值传。“没有对象”是合法取值时用指针，并用 `nullptr` 表示（TCPL §12.2.1）。

#### 2. `const` 形参

   const 在初始化、传参、返回里的规则在 [pointer-reference.md](pointer-reference.md) 讲过，这里只补函数的两点：顶层 const 不进函数类型（How ii.2），所以 `void f(int)` 与 `void f(const int)` 是同一个函数；但在函数体里，形参仍是 const：

   ```cpp
   void f(int x)       { x = 1; }     // fine: x is a copy of the argument
   void g(const int x) { x = 1; }     // error: x is const inside the body
   ```

   对调用方没有影响，对函数体是“禁止修改这个形参”。传值时形参本来就是独立的对象，改它影响不到调用方（TCPL §12.1.3），保护意义不大，所以很少这样写（PPP 第 8 章习题 14）。

#### 3. 数组形参

   1. 数组不能拷贝，所以不能按值传；形参 `int a[10]` 被调整成 `int*`（How ii.2），传的是首元素的指针。这三个声明是同一个函数：`void print(const int*)`、`void print(const int[])`、`void print(const int[10])`。
   2. 函数不知道长度：`sizeof a` 是指针的大小，两个编译器还会警告（`-Wsizeof-array-argument`）。常见的三种办法：哨兵（C 风格字符串末尾的 `'\0'`）；标准库的约定，传 begin 和 end；再传一个长度。TCPL §12.2.2 建议传容器的引用。
   3. 数组的引用保留数组类型及其长度，只接受恰好 10 个 `int` 的数组；主要用在模板里推导长度（TCPL §12.2.2）。

   ```cpp
   #include <cstddef>

   std::size_t size_of_param(int a[10]) { return sizeof a; }     // sizeof(int*): the 10 is lost
   std::size_t size_by_ref(int (&a)[10]) { return sizeof a; }    // sizeof(int[10]): the array type keeps its length

   void use() {
       int a10[10];
       int a9[9];
       size_by_ref(a10);
       size_by_ref(a9);                                          // error: an int[9] is not an int[10]
   }
   ```

   多维数组形参退化成指向“一行”的指针，规则见 [array.md](array.md) Note i。

#### 4. `main` 的参数

   所有实现都必须接受两种形式：`int main()` 和 `int main(int argc, char* argv[])`（[basic.start.main]/2）。`argv[0]` 是程序名或空串，`argv[argc]` 是 0；`char* argv[]` 与 `char** argv` 是同一个类型（How ii.2）。`main` 不能在程序里被调用，也不能声明成 `inline`、`static`、`constexpr`（/3）。

#### 5. 个数不定的形参

   TCPL §12.2.4 列了三种办法，并说省略号“inferior to the others for most uses”：

   | 办法 | 实参 | 类型检查 | 去哪看 |
   |---|---|---|---|
   | 可变参数模板 | 个数和类型都可变 | 有 | T11 |
   | `initializer_list<T>` | 个数可变、类型相同 | 有 | How iv.6 |
   | 省略号 `...` | 个数和类型都不限 | 没有 | 下面 |

   省略号只能放在形参表的最后：`void f(int, ...)` 或 `void f(...)`（[dcl.fct]/4）。没有对应形参的实参先做 lvalue-to-rvalue、array-to-pointer、function-to-pointer 三种标准转换，再做 default argument promotions（`char`、`short` 变 `int`，`float` 变 `double`，[expr.call]/7），编译器检查不了类型，用错是运行期的错。它主要用来和 C 库接口（`printf`）。

#### 6. `initializer_list`

<!-- 【你的材料】PPP M18-02, M18-03, M18-04, M19-26; P06-02 6.b; the old function.md §1 to §3. 【外部补充】[support.initlist]/2; [dcl.init.list]/5, /6 in N3337, N4140 and N4659; [class.temporary]/5; CWG 1290, 1418, 1696; measured with g++ 11.4 and clang 14 -->

   形参里还有一种特殊的：花括号列表。它的悬空问题，正是“形参初始化”和“临时对象的寿命”两条规则叠加的结果。

##### a. 句柄与底层数组

   `std::initializer_list<E>` 是指向一个数组的轻量句柄，本身不拥有数据。用 `{1, 2, 3}` 初始化它时，编译器先造一个底层数组（backing array），再让句柄指向它。标准的例子（[dcl.init.list]/5）：

   ```cpp
   #include <initializer_list>

   struct X { X(std::initializer_list<double> v); };
   X x{1, 2, 3};
   // roughly equivalent to:
   //   const double __a[3] = {double{1}, double{2}, double{3}};
   //   X x(std::initializer_list<double>(__a, __a + 3));
   ```

   ```text
   initializer_list 对象          底层数组 __a
   ┌──────────────┐              ┌─────┬─────┬─────┐
   │ 指向首元素 ──┼─────────────►│  1  │  2  │  3  │
   │ 长度 = 3     │              └─────┴─────┴─────┘
   └──────────────┘
   ```

   1. 【标准保证】句柄提供对一个 `const E` 数组的访问（[support.initlist]/2）：元素只读，迭代器是 `const E*`，没有 `operator[]`。拷贝句柄不拷贝元素，原件和副本共享同一个数组。数组的元素类型，N3337 写成 `E`，N4140 起写成 `const E`（CWG 1418）。
   2. 【常见实现】句柄是“指针加长度”，带参构造函数是私有的，只有编译器能调用；libstdc++ 里是两个成员 `_M_array` 和 `_M_len`，x86-64 上 `sizeof` 是 16。标准只说这是“显然的表示”（[support.initlist]/2 的 Note）。
   3. 【常见实现】数组放哪，跟着绑定它的对象走：自动变量或形参的是 automatic storage duration（“在栈上”是常用的心智模型）；静态存储期的 `initializer_list` 对象，数组在静态区（g++、clang 实测）。元素都是常量时，数组可以放进只读内存（[dcl.init.list]/6 的 Note）。

##### b. 寿命规则

   底层数组的寿命由**第一个直接绑定它的对象**决定，一次钉死，拷贝不传递。标准（[dcl.init.list]/6，N4140 起）：数组的寿命同别的临时对象，只是用它初始化 `initializer_list` 对象时，像“把引用绑定到临时对象”那样延长。

   | 绑定它的对象 | 数组活到 | 结果 |
   |---|---|---|
   | 具名局部变量 `il = {1, 2, 3}` | 变量的作用域结束 | 作用域内安全 |
   | 函数参数 `f({1, 2, 3})` | 调用所在的完整表达式结束（[class.temporary]/5） | 当场用安全；存进成员或返回后悬空 |
   | 构造函数里的成员 `m{1, 2, 3}` | 构造函数返回 | 悬空；C++17 起 ill-formed（Note ii） |

##### c. 两个悬空反例和正解

   1. **从形参拷贝。** `kept(l)` 只拷贝句柄，从没有直接绑定过花括号：`{1, 2, 3}` 初始化的是形参 `l`，数组在 `Bad b{1, 2, 3};` 的完整表达式末尾就销毁了（Example 里用打印验证）。两个编译器都不报。
   2. **成员直接用花括号初始化。** 数组只活到构造函数返回。clang 14 报错；g++ 11.4 默认和 `-Wall` 都不诊断，`-Wextra` 才警告。返回 `initializer_list` 同样悬空：`return {1, 2, 3};` 两个编译器都会警告。
   3. **正解**：立刻把元素拷进容器。用法原则：当场遍历，或立即拷进 `vector`，绝不长期持有句柄。

   ```cpp
   #include <initializer_list>
   #include <vector>

   struct Bad {
       std::initializer_list<int> kept;                       // keeps only the handle
       Bad(std::initializer_list<int> l) : kept(l) {}         // copies the handle, not the array
   };
   void use() {
       Bad b{1, 2, 3};                 // the array dies at the end of this declaration; b.kept dangles
   }

   struct Good {
       std::vector<int> data;
       Good(std::initializer_list<int> l) : data(l) {}        // copies the elements
   };
   ```

   ```cpp nocheck
   struct A {
       std::initializer_list<int> m;
       A() : m{1, 2, 3} {}             // N3337: well-formed by its wording; N4140: dangling; N4659: ill-formed
   };                                  // clang 14 rejects it; g++ 11.4 only warns, and only with -Wextra
   ```

##### d. 与可变参数模板的对照

   | | `initializer_list<T>` | 可变参数模板 `Args...` |
   |---|---|---|
   | 元素类型 | 同质：都是 `T` | 异质：每个参数类型可以不同 |
   | 个数 | `size()` | 编译期的 `sizeof...(Args)` |
   | 本质 | 一个对象：句柄，指向只读数组 | 不是对象，是编译期的类型和值序列 |
   | 访问 | 运行期遍历 `begin()`、`end()` | 编译期展开 `...` 或递归 |
   | 转发 | 不行：元素是 `const` | 可以：`std::forward<Args>(args)...` |

   元素是只读的，所以拿不到非 const 引用，也无法移动：

   ```cpp nocheck
   std::vector<std::unique_ptr<int>> v{std::unique_ptr<int>(new int(1))};   // error: the elements are const, and unique_ptr cannot be copied
   ```

   这正是 `emplace_back(Args&&...)` 用可变参数模板而不是 `initializer_list` 的原因：它要转发、要移动（PPP 笔记 M19-26）。

#### 7. 默认实参（default arguments）

   调用缺少尾部实参时，用声明里写的默认实参补上（[dcl.fct.default]/1）：

   1. 只能给尾部的形参：一个形参有了默认实参，它右边的所有形参都要有（/4）。
   2. 同一作用域里，后面的声明可以加默认实参，但同一个形参不能再次指定，哪怕值相同；内层作用域的声明不继承外层的（/4）。
   3. 默认实参里的名字在声明处绑定，值在每次调用时才求值（/5、/9）；形参不能出现在默认实参里（/9），未求值的操作数如 `sizeof(x)` 除外（CWG 2082；N3337 的字面连它也禁，两家编译器在所有 `-std` 下都接受）。

   ```cpp
   void d(int x, int y);
   void d(int x, int y = 5);           // OK: a later declaration may add a default argument
   void d1(int x = 1, int y);          // error: a parameter after a default argument needs one too
   void d2(int x = 7);
   void d2(int = 7);                   // error: a default argument cannot be redefined, even to the same value
   void d3(int x, int y = x);          // error: a parameter cannot appear in a default argument

   int a = 1;
   int f(int);
   int g(int x = f(a));                // the name a is bound here: ::a
   void h() {
       a = 2;
       {
           int a = 3;
           g();                        // g(f(::a)), that is g(f(2)): ::a is read at the call
       }
   }
   ```

   默认实参的值如果会变，调用的意思就依赖上下文，TCPL §12.2.5 建议尽量避免。

### v. 返回（Returning）

<!-- 【你的材料】P06-03 1 to 3; C-24; P06-01 3.d. 【外部补充】[stmt.return]/2, /3 in N3337 and N4659; [expr.call]/10; [dcl.fct]/8; [basic.start.main]/5; [dcl.attr.noreturn]/1, /2; TCPL §12.1.4, §12.1.7, §12.2.1; measured with g++ 11.4 and clang 14 -->

   第三步是 `return` 初始化结果，这一节讲结果这一侧。

#### 1. return 怎样初始化结果

   `return` 的操作数转换成返回类型，用来初始化调用的结果。C++11 的 [stmt.return]/2 写的是：这个过程“can involve the construction and copy or move of a temporary object”，编译器造的临时对象就是调用的结果（Primer 6.3）。C++17 的 [stmt.return]/2 改成：

   > the return statement initializes the glvalue result or prvalue result object of the (explicit or implicit) function call by copy-initialization from the operand.

   即同类型的 prvalue 操作数直接初始化结果对象，没有那个临时对象。其他操作数按返回类型初始化：内置类型不涉及构造函数，类类型可能拷贝、移动或转换构造，具名局部对象在满足条件时还可以由 NRVO 省掉这一步（Note ii）。省略、隐式移动和 ABI 见 [value-category.md](../07-language-mechanics/value-category.md) Note iii 第 3、4 小节。引用返回不创建新对象，结果是引用所指对象的 glvalue（How v.3）。

#### 2. 花括号、void、流出末尾

   1. `return {p, x};` 是 copy-list-initialization（[stmt.return]/2），不能选 explicit 构造函数。
   2. void 函数末尾有隐式的 `return;`；`g` 返回 void 时，`return g(p);` 合法（/3），写模板时可以少一个特例（TCPL §12.1.4）。
   3. 非 void 函数的每个 `return` 都要带值；“流出”函数末尾而没有 `return` 是未定义行为（[stmt.return]/2），`main` 是例外（见 6）。

   ```cpp
   #include <string>
   #include <utility>

   std::pair<std::string, int> make(const char* p, int x) {
       return {p, x};                  // copy-list-initialization of the result
   }

   struct E { explicit E(int); };
   E bad() {
       return {1};                     // error: copy-list-initialization cannot use an explicit constructor
   }
   ```

#### 3. 返回引用是 lvalue，别返回局部

   调用的值类别由返回类型定（[expr.call]/10）：返回 lvalue 引用的调用是 lvalue，可以放在赋值号左边。返回指向自动局部对象的引用或指针，返回后会悬空（Note iv 的第 1 条）：代码通常能编译，之后通过它访问对象是未定义行为。返回非引用的调用能不能被赋值，见 [value-category.md](../07-language-mechanics/value-category.md) Relation i 第 2 题。

   ```cpp
   #include <string>

   char& get_val(std::string& s, std::string::size_type ix) { return s[ix]; }   // the call is an lvalue

   void use() {
       std::string s("a value");
       get_val(s, 0) = 'A';            // s is now "A value"
   }

   int& bad() {
       int local = 1;
       return local;                   // compiles, but the reference dangles; both compilers warn
   }
   ```

#### 4. 返回数组的指针

   函数不能返回数组或函数类型，可以返回指向它们的指针或引用（[dcl.fct]/8）。返回数组的指针有四种写法，类型相同：

   ```cpp
   int odd[] = {1, 3, 5, 7, 9};
   int even[] = {0, 2, 4, 6, 8};

   int (*f1(int i))[5] { return (i % 2) ? &odd : &even; }              // the original syntax
   using Arr = int[5];
   Arr* f2(int i) { return (i % 2) ? &odd : &even; }                   // a type alias
   auto f3(int i) -> int (*)[5] { return (i % 2) ? &odd : &even; }     // a trailing return type
   decltype(odd)* f4(int i) { return (i % 2) ? &odd : &even; }         // decltype
   int f5()[5];                                                        // error: a function cannot return an array
   ```

   尾置返回类型是 C++11 的写法，任何函数都可以用；它主要用在返回类型依赖形参的模板里（TCPL §12.1.4 称 essential use）。

#### 5. 返回多个值

   三种办法：指针或引用形参（out parameter）；返回 struct，成员有名字，语义清楚；返回 `pair` 或 `tuple`（T14）。TCPL §12.2.1 的建议是：结果用返回值给，不要通过实参去改对象。

   ```cpp
   struct DivResult { int quot; int rem; };
   DivResult divide(int a, int b) { return {a / b, a % b}; }                           // a struct: the fields have names
   void divide_out(int a, int b, int& quot, int& rem) { quot = a / b; rem = a % b; }   // out parameters
   ```

#### 6. `main` 的返回，`[[noreturn]]`

   `main` 里的 `return` 先销毁 `main` 的自动对象，再调用 `std::exit`；流出 `main` 的末尾等于 `return 0;`（[basic.start.main]/5；销毁顺序见 [03-static-storage-initialization.md](../02-class-object-oop/01-object-foundation/01-initialization/03-static-storage-initialization.md) §4.2）。

   `[[noreturn]]` 标记一个不会返回的函数，如 `exit`。它真的返回了，行为未定义（[dcl.attr.noreturn]/2；TCPL §12.1.7）。

### vi. `inline`、`constexpr`、`assert`

<!-- 【你的材料】P06-05 1 to 3. 【外部补充】[dcl.fct.default]/1, /4, /5, /9 and CWG 2082; [dcl.fct.spec]/2; [dcl.constexpr]/2, /3; [assertions]/2; [dcl.fct.def.general]/8; TCPL §12.1.5, §12.1.6, §12.2.5, §12.4; measured with g++ 11.4 and clang 14 -->

   这一节讲几样和函数有关的机制：`inline` 和 `constexpr` 是函数说明符，`assert` 在运行期检查条件。

#### 1. `inline`

   `inline` 建议实现把调用处换成函数体，实现可以不照办（[dcl.fct.spec]/2）。Primer 6.5：适合小的、直线型的、常被调用的函数。标准在同一条里还说，即使不内联，其他规则仍要遵守：允许多个翻译单元各有一份相同的定义，这一半归 N4。

#### 2. `constexpr` 函数

   `constexpr` 函数是“实参是常量表达式时，可以用在常量表达式里”的函数（TCPL §12.1.6）。C++11 的要求（[dcl.constexpr]/3）：返回类型和每个形参类型是 literal type；函数体只能有空语句、`static_assert`、typedef 与 using，以及恰好一条 `return`。它隐式是 `inline`（/2）。所以没有局部变量和循环，递归和条件表达式照用。

   它不要求每次调用都在编译期求值：实参是常量才可以，否则就是一次普通的运行期调用。

   ```cpp
   constexpr int fac(int n) { return n > 1 ? n * fac(n - 1) : 1; }   // C++11: the body is one return statement
   static_assert(fac(5) == 120, "evaluated at compile time");
   int arr[fac(3)];                    // an array bound must be a constant expression

   void use(int n) {
       int a = fac(5);                 // may be evaluated at compile time
       int b = fac(n);                 // run time: n is not a constant
       constexpr int c = fac(n);       // error: constexpr requires a constant expression
   }
   ```

   C++14 放宽了函数体的限制（Note ii）。

#### 3. `assert` 与 `NDEBUG`

   `assert(expr)` 是 `<cassert>` 里的宏：`expr` 为假（0）就输出信息并终止程序；定义了 `NDEBUG` 时什么也不做。它检查“不可能发生”的情况，例如函数的前置条件（precondition，TCPL §12.4）或程序里应当始终成立的条件；内容同 C 的 `<assert.h>`（[assertions]/2）。前置条件不满足时怎么办，TCPL §12.4 列了四种：让每个输入都有合法结果；假定调用方保证；检查并抛异常；检查并终止。

   ```cpp
   #include <cassert>

   int area(int len, int wid) {
       assert(len > 0 && wid > 0);     // a precondition; compiled out when NDEBUG is defined
       return len * wid;
   }
   ```

   函数体里有预定义的局部变量 `__func__`，值是当前函数名的字符串，像写了 `static const char __func__[] = "function-name";`（[dcl.fct.def.general]/8）；`__FILE__`、`__LINE__`、`__DATE__`、`__TIME__` 是预定义的宏。

## Relation

### i. Issues（六个坑）

<!-- 【你的材料】P06-02 3, 4; P06-03 2.b; P06-05 1, 2; PPP M18-03. 【外部补充】[dcl.fct]/5; [dcl.fct.default]/9; [dcl.constexpr]/3; measured with g++ 11.4 and clang 14 -->

1. **形参的顶层 `const`：类型里没有，函数体里有。** `void f(const int x)` 与 `void f(int)` 是同一个函数；函数体里不能改 `x`（How iv.2）。
2. **数组形参是指针。** `sizeof a` 得到指针的大小，编译器会警告；要保留长度就传数组的引用或容器（How iv.3）。
3. **返回局部的引用或指针。** 函数返回时局部对象销毁，引用和指针悬空，编译器通常警告（How v.3）。
4. **默认实参每次调用才求值。** 它的值如果会变，同一个调用在不同时刻意思不同（How iv.7）。
5. **拷贝 `initializer_list` 不延长底层数组的寿命。** 数组随最初绑定它的对象结束；保存句柄的对象比数组活得久，就悬空，编译器多半不报（How iv.6.c）。`std::vector<std::unique_ptr<int>>` 也不能用花括号列表初始化：元素是 const，不能移动（How iv.6.d）。
6. **`constexpr` 不等于一定在编译期求值。** 实参不是常量就是普通调用；`n` 是变量时，`constexpr int c = fac(n);` 是错误（How vi.2）。

### ii. Connection（做法与链接）

TCPL §12.2.1 的六条经验是“怎么选”的答案：

- 小对象用传值。
- 大对象且不改它，用 `const` 引用。
- 结果用返回值给，不要通过实参去改对象。
- 实现移动和转发，用右值引用（T04、T12）。
- “没有对象”是合法取值时传指针，用 `nullptr` 表示。
- 非必要不用非 const 引用：调用处看不出实参会被改。

**See also:**

- [pointer-reference.md](pointer-reference.md): 引用、const、指针形参；引用的常见实现；非 const 引用为什么不绑临时对象。
- [value-category.md](../07-language-mechanics/value-category.md): 调用的值类别；按值返回的 RVO、NRVO；结果的 ABI。
- [expression-and-conversion.md](expression-and-conversion.md): 实参的转换、窄化、求值顺序。
- [02-initialization-forms.md](../02-class-object-oop/01-object-foundation/01-initialization/02-initialization-forms.md)、[03-static-storage-initialization.md](../02-class-object-oop/01-object-foundation/01-initialization/03-static-storage-initialization.md): copy-initialization 与 list-initialization；对象放哪、段布局。
- [storage-duration.md](../02-class-object-oop/01-object-foundation/storage-duration.md)、[lifetime.md](../02-class-object-oop/01-object-foundation/lifetime.md)、[array.md](array.md): 自动存储期、生存期、数组形参。
- Overloading (planned, T03): 重载决议、作用域隐藏、`const_cast` 的重载写法；哪些差别不构成重载，本篇 How ii.3 只讲结果，T03 讲细。
- Copy and move (planned, T04), callable objects (planned, T10), templates and forwarding (planned, T11, T12), vocabulary types (planned, T14), scope and linkage (planned, N4), exception safety (planned, T07).

## Example

<!-- 【为连贯补充】the program; its parts repeat How ii.2, iv.1, iv.7, vi.2 and iv.6.b. The old function.md section B step 3 supplies `X` and the copy counts. -->

```cpp
#include <cstdio>
#include <initializer_list>
#include <type_traits>

struct X {
    int val;
    X(int v) : val(v) { std::printf("  X(int) %d\n", val); }
    X(const X& o) : val(o.val) { std::printf("  X(const X&) %d\n", val); }
    ~X() { std::printf("  ~X %d\n", val); }
};

X copy(X a) { return a; }                  // one copy in (the parameter), one copy out (the result)
X& ref_to(X& a) { return a; }              // by reference: no copy

int count(std::initializer_list<X> il) { return static_cast<int>(il.size()); }

struct Holder {
    std::initializer_list<X> kept;         // keeps only the handle
    Holder(std::initializer_list<X> l) : kept(l) {}
};

void f(int);
void f(const int);                         // the same function
void g(int a[10]);
static_assert(std::is_same<decltype(f), void(int)>::value, "top-level const is not part of the type");
static_assert(std::is_same<decltype(g), void(int*)>::value, "an array parameter is a pointer");

int counter = 0;
int next() { return ++counter; }
int with_default(int a, int b = next()) { return a * 100 + b; }   // b is computed at every call that omits it

constexpr int fac(int n) { return n > 1 ? n * fac(n - 1) : 1; }
static_assert(fac(5) == 120, "evaluated at compile time");

int main() {
    X src(1);
    std::puts("copy(src):");
    { X r = copy(src); (void)r; }
    std::puts("ref_to(src):");
    { X& r = ref_to(src); (void)r; }
    std::puts("a parameter: the array dies at the end of the full-expression");
    int n = count({2, 3});
    std::puts("a variable: the array lives as long as the variable");
    {
        std::initializer_list<X> il = {4, 5};
        std::puts("  il is in scope");
        (void)il;
    }
    std::puts("a member: copying the handle does not extend the array");
    Holder h{6, 7};
    std::puts("  after Holder h{6, 7};");

    int a = with_default(1);
    int b = with_default(1);
    int c = with_default(1, 9);
    int arr[fac(3)];
    std::printf("defaults: %d %d %d, next() called %d times, array length %zu, n = %d\n",
                a, b, c, counter, sizeof arr / sizeof arr[0], n);
    (void)h;
}
```

Output:

```text
  X(int) 1
copy(src):
  X(const X&) 1
  X(const X&) 1
  ~X 1
  ~X 1
ref_to(src):
a parameter: the array dies at the end of the full-expression
  X(int) 2
  X(int) 3
  ~X 3
  ~X 2
a variable: the array lives as long as the variable
  X(int) 4
  X(int) 5
  il is in scope
  ~X 5
  ~X 4
a member: copying the handle does not extend the array
  X(int) 6
  X(int) 7
  ~X 7
  ~X 6
  after Holder h{6, 7};
defaults: 101 102 109, next() called 2 times, array length 6, n = 2
  ~X 1
```

Verifies:

- `copy(src)` 里，形参和结果各调用一次拷贝构造函数（`X` 没有移动构造函数），再各析构一次；`ref_to(src)` 的形参和结果都是引用，只绑定，没有拷贝。
- 底层数组的三种寿命：形参的数组在 `count({2, 3})` 的完整表达式末尾销毁；具名变量 `il` 的数组活到块结束；拷进成员 `kept` 的句柄不延长数组，数组在 `Holder h{6, 7};` 的分号处就销毁了，所以程序没有再读 `h.kept`。
- 两条 `static_assert` 通过：顶层 const 不进函数类型，数组形参是指针。
- 默认实参每次调用才求值：前两次 `with_default(1)` 得 101、102，`next()` 被调用两次；第三次给了 9，得 109，没有再调用 `next()`。
- `fac` 既用在 `static_assert` 里，又当数组长度，所以在编译期求值。
- 8 个组合（g++ 11.4、clang 14 × `-std=c++11` 到 `c++20`）输出逐字一致，`-Wall -Wextra -pedantic` 零警告。

## Note

### i. TCPL 怎么看函数的设计（What Stroustrup says about the design）

<!-- 【外部补充】TCPL 4th ed. §12.1.1, §12.1.3, §12.1.4, §12.1.5, §12.1.6, §12.2, §12.2.2, §12.2.4. The quotes were checked against a scanned copy of the book. They are his views, not rules of the standard. -->

   TCPL 第 4 版讲的是 C++11。下面几句解释了这篇里的规则为什么是现在的样子。

| TCPL says | It explains |
|---|---|
| "to break up complicated computations into meaningful chunks and name them" (§12.1.1) | 函数是计算的基本词汇 |
| "The semantics of argument passing are identical to the semantics of initialization (copy initialization, to be precise)." and "the semantics of function value return are identical to the semantics of copy initialization" (§12.2, §12.1.4) | How iii 里的模型：调用是两次初始化夹着一块自动存储 |
| "to preserve C compatibility, a const is ignored at the highest level of an argument type" (§12.1.3); "arrays differ from other types in that an array is not passed by value. Instead, a pointer is passed (by value)." (§12.2.2) | 函数类型里没有顶层 const；数组形参是指针（How ii.2、iv.3） |
| the three ways to take an unspecified number of arguments; the ellipsis is "not inherently type-safe" (§12.2.4) | How iv.5 的三选一和顺序 |
| "An inline specifier does not affect the semantics of a function." (§12.1.5); "a constexpr function is a pure function" (§12.1.6) | `inline` 是提示，`constexpr` 函数是受限的纯函数（How vi） |

### ii. C++11 到 C++17 的变化（What changed between C++11 and C++17）

<!-- 【外部补充】N3337 [dcl.init.list]/5, /6, [expr.call]/4, [stmt.return]/2, [dcl.constexpr]/3; N4140 [dcl.init.list]/5, /6, [dcl.constexpr]/3; N4659 [dcl.init.list]/5, /6, [expr.call]/4, [stmt.return]/2, /3; CWG 1290, 1418, 1696, 1880; P0135R1, P0012R1; measured with g++ 11.4 and clang 14 -->

   缺陷报告（DR）对早期标准也生效，所以 CWG 1290、1418、1880 的结论，编译器在 `-std=c++11` 下也照办；真正随 `-std` 变的是 `constexpr` 函数体和 C++17 的几处。

| 变化 | C++11（N3337） | C++17（N4659） | 来源 |
|---|---|---|---|
| `initializer_list` 的底层数组 | “an array of N elements of type E”；寿命 “the same as that of the initializer_list object”（[dcl.init.list]/5、/6） | “a prvalue of type ‘array of N const E’”；寿命同别的临时对象，按绑定引用的规则延长 | CWG 1418、1290（2012 年的 DR）；P0135R1 |
| 成员直接用花括号初始化：`A() : m{1, 2, 3} {}` | 按字面合法：数组与 `m` 同寿命 | ill-formed（N4140 的例子写 “creates an A with a dangling reference”） | CWG 1290、1696 |
| 形参何时销毁 | 函数返回时（[expr.call]/4） | 返回时或完整表达式末尾，由实现定义 | CWG 1880（随 P0135R1） |
| `return` 怎样初始化结果 | 可能造临时对象，再拷贝或移动（[stmt.return]/2） | 直接由操作数初始化 glvalue 或 prvalue 的结果对象；这次初始化先于局部变量的销毁（/3） | P0135R1 |
| 函数类型 | 不含异常规格 | 含 `noexcept` | P0012R1 |
| `constexpr` 函数体 | 空语句、`static_assert`、typedef、using 加恰好一条 `return`（[dcl.constexpr]/3） | C++14 起放宽：只要没有 `asm`、`goto`、`try`、非字面类型或静态存储期的变量、没有初始化的变量（N4140 /3） | 随 `-std`：c++11 两家都拒，c++14 起过（实测） |

   实参求值顺序的变化（C++11 unsequenced，C++17 indeterminately sequenced）见 [expression-and-conversion.md](expression-and-conversion.md) Note ii。

### iii. 你的笔记与标准的出入（Where the source notes differ from the standard）

<!-- 【你的材料】the quotes in the second column. 【外部补充】the clauses in the third column; the table keeps your wording and puts the standard beside it -->

   笔记照原样保留，这张表只是把标准放在旁边。

| Source | What it says | What the standard says |
|---|---|---|
| Primer 6.1 | "The type of each argument must match the corresponding parameter." and "We must pass exactly the same number of arguments as the function has parameters." | 类型只要能隐式转换即可（`void f(double);` 之后 `f(2)`，[expr.call]/4）；有默认实参可以少给，有省略号可以多给（[dcl.fct.default]、[dcl.fct]/4）。 |
| Primer 6.2 | "As a result, top-level const on parameters are ignored." | 丢掉的是函数类型里的顶层 const（[dcl.fct]/5）；函数体里形参仍是 const。 |
| Primer 6.3 | "temporary generated by complier is initialized by value and the temporary is the result of the function call" | C++11 的说法（[stmt.return]/2）；C++17 起没有这个临时对象。 |
| Primer 6.5 | "The inline specification is only a request to the compiler." | 对内联替换是请求；同一条还说其他规则仍要遵守（[dcl.fct.spec]/2），归 N4。 |
| PPP 第 18 章 | “内部只存 `指针 + 长度`”；“带参构造函数是 private，只有编译器能调用”；“按值传递只拷贝句柄（16 字节）” | libstdc++ 的写法。标准只保证 `const E` 数组、拷贝不拷元素（[support.initlist]/2）。 |
| 旧稿 function.md | 寿命表第三行：成员 `m{1,2,3}`，“标准判 ill-formed” | C++17 的结论；N3337 字面上合法，N4140 起悬空（Note ii）。 |
| PPP 第 18 章 | “元素是运行期变量时，必然在栈上现场构造” | automatic 的成立；静态存储期的，两家都放静态区（How iv.6.a）。 |
| PPP 第 18 章 | “每跨一次函数边界就拷贝一次” | 按值传递和返回是 copy-initialization，可能拷贝、移动或转换构造；同类型 prvalue 在 C++17 起直接初始化（How iv.1、v.1）。 |

### iv. 常见实现：一次调用在栈上长什么样（What a call looks like on the stack）

<!-- 【你的材料】PPP M18-06 (stack frame), M17-03 (stack and heap). 【外部补充】[basic.stc.auto]/1; [expr.call]/4 in N3337 and N4659; CWG 1880; TCPL §12.1.4; measured with g++ 11.4 and clang 14 (the frame set-up, the red zone, when a parameter is destroyed, ulimit -s) -->

   标准只有 automatic storage duration（[basic.stc.auto]/1）；“栈帧”是实现它的常见做法，下面每条标出层次。

   1. 【标准保证】每次调用各有一份形参和非 `static` 的局部对象，所以递归时各层互不相干；返回后这些对象的生命期结束，指向它们的指针或引用随之悬空；存储可以被后续对象重用（TCPL §12.1.4）。函数里的 `static` 变量不在此列：只有一份，初始化见 [03-static-storage-initialization.md](../02-class-object-oop/01-object-foundation/01-initialization/03-static-storage-initialization.md) §2.4。
   2. 【常见实现】简单的实现在函数入口为整帧预留一块连续的栈空间，帧内对象用相对帧的固定偏移寻址，生命期不重叠的可以共用一个偏移，返回时整帧回收；后进先出只发生在帧的进出。优化会改变这些：内联后没有帧，x86-64 的叶子函数可以用 red zone，不调整栈指针（g++ 11.4、clang 14 实测）。
   3. 【常见实现】“栈向下增长”指帧与帧之间：被调函数的帧在调用者帧的更低地址。同一个函数里局部变量的地址先后是实现细节，后声明的变量地址更高也很常见，不说明栈在向上长。想看到向下：递归，每层打印同一个局部变量的地址。
   4. 【常见实现】形参何时销毁：g++ 11.4 和 clang 14 在 `-std=c++11` 到 `c++20` 下，类类型的形参都在完整表达式末尾才销毁（实测）。标准在 C++11 和 C++17 里写得不一样，见 Note ii。

   栈与堆并存：函数调用天然后进先出，栈让局部对象的创建和销毁近乎免费（早期 Fortran 全部静态分配，没法递归）；堆（动态存储期）用于需要显式控制寿命、或运行期才知道大小的对象，寿命可以超出当前函数，也可以在返回前结束。

| | automatic storage duration（常称栈） | dynamic storage duration（常称堆） |
|---|---|---|
| 谁管理 | 编译器，按作用域 | 程序员：`new` 与 `delete`，或 RAII |
| 分配开销 | 极低：改栈指针【常见实现】 | 较高：分配器找空闲块【常见实现】 |
| 大小 | 受限：Linux 主线程常见 8 MiB，可用 `ulimit -s` 查看【常见实现】 | 受限于可用内存 |
| 生存期 | 到块退出 | 到显式释放 |

## Reference

- cppreference: [Function declaration](https://en.cppreference.com/w/cpp/language/function), [Default arguments](https://en.cppreference.com/w/cpp/language/default_arguments), [inline specifier](https://en.cppreference.com/w/cpp/language/inline), [constexpr specifier](https://en.cppreference.com/w/cpp/language/constexpr), [return statement](https://en.cppreference.com/w/cpp/language/return), [main function](https://en.cppreference.com/w/cpp/language/main_function), [std::initializer_list](https://en.cppreference.com/w/cpp/utility/initializer_list), [assert](https://en.cppreference.com/w/cpp/error/assert)
- Bjarne Stroustrup, *The C++ Programming Language*, 4th edition (Addison-Wesley, 2013): §12.1 to §12.2, §12.4
- C++ standard (N3337, the C++11 draft), by claim:
  - [dcl.fct](https://timsong-cpp.github.io/cppwp/n3337/dcl.fct): /4 ellipsis and the number of arguments, /5 the function type and the adjustment of parameters, /8 return types
  - [dcl.fct.default](https://timsong-cpp.github.io/cppwp/n3337/dcl.fct.default): /1, /4, /5, /9 default arguments
  - [dcl.fct.def.general](https://timsong-cpp.github.io/cppwp/n3337/dcl.fct.def.general): /2 where a function is defined, /8 `__func__`
  - [expr.call](https://timsong-cpp.github.io/cppwp/n3337/expr.call): /1 function call, /3 the type of a function call expression, /4 parameter initialization and lifetime, /7 default argument promotions, /9 recursive calls, /10 the category of a call
  - [dcl.init](https://timsong-cpp.github.io/cppwp/n3337/dcl.init): /14 copy-initialization covers argument passing and function return
  - [intro.execution](https://timsong-cpp.github.io/cppwp/n3337/intro.execution): /15 the evaluation of the arguments is sequenced before the function body
  - [dcl.stc](https://timsong-cpp.github.io/cppwp/n3337/dcl.stc): /2 automatic storage duration by default
  - [stmt.jump](https://timsong-cpp.github.io/cppwp/n3337/stmt.jump): /2 destruction of automatic objects on exit from a scope, and `exit` and `abort`
  - [except.ctor](https://timsong-cpp.github.io/cppwp/n3337/except.ctor): /1 stack unwinding; [except.terminate](https://timsong-cpp.github.io/cppwp/n3337/except.terminate): /2 whether the stack is unwound; [except.spec](https://timsong-cpp.github.io/cppwp/n3337/except.spec): /9 a `noexcept` function that throws; [support.start.term](https://timsong-cpp.github.io/cppwp/n3337/support.start.term): `exit`, `abort`
  - [over](https://timsong-cpp.github.io/cppwp/n3337/over): /1 overloaded; [over.load](https://timsong-cpp.github.io/cppwp/n3337/over.load): /2 declarations that differ only in the return type, /3 equivalent parameter declarations
  - [stmt.return](https://timsong-cpp.github.io/cppwp/n3337/stmt.return), [basic.start.main](https://timsong-cpp.github.io/cppwp/n3337/basic.start.main), [dcl.attr.noreturn](https://timsong-cpp.github.io/cppwp/n3337/dcl.attr.noreturn): return, `main`, `[[noreturn]]`
  - [dcl.fct.spec](https://timsong-cpp.github.io/cppwp/n3337/dcl.fct.spec), [dcl.constexpr](https://timsong-cpp.github.io/cppwp/n3337/dcl.constexpr), [assertions](https://timsong-cpp.github.io/cppwp/n3337/assertions): `inline`, `constexpr`, `assert`
  - [basic.stc.auto](https://timsong-cpp.github.io/cppwp/n3337/basic.stc.auto), [class.temporary](https://timsong-cpp.github.io/cppwp/n3337/class.temporary): automatic storage duration, the lifetime of temporaries
  - [dcl.init.list](https://timsong-cpp.github.io/cppwp/n3337/dcl.init.list): /5, /6 the backing array; [support.initlist](https://timsong-cpp.github.io/cppwp/n3337/support.initlist): /2
- C++ standard, for the changes in Note ii: N4140 ([dcl.init.list](https://timsong-cpp.github.io/cppwp/n4140/dcl.init.list), [dcl.constexpr](https://timsong-cpp.github.io/cppwp/n4140/dcl.constexpr), [support.initlist](https://timsong-cpp.github.io/cppwp/n4140/support.initlist)), N4659 ([dcl.init.list](https://timsong-cpp.github.io/cppwp/n4659/dcl.init.list), [expr.call](https://timsong-cpp.github.io/cppwp/n4659/expr.call), [stmt.return](https://timsong-cpp.github.io/cppwp/n4659/stmt.return))
- Core issues: [CWG 1290](https://cplusplus.github.io/CWG/issues/1290.html) (the lifetime of the backing array), [CWG 1418](https://cplusplus.github.io/CWG/issues/1418.html) (its element type), [CWG 1696](https://cplusplus.github.io/CWG/issues/1696.html) (a temporary bound in a member initializer), [CWG 1880](https://cplusplus.github.io/CWG/issues/1880.html) (when a parameter is destroyed). Papers: [P0135R1](https://wg21.link/p0135r1), guaranteed copy elision; [P0012R1](https://wg21.link/p0012r1), `noexcept` in the type system
- 栈帧、调用约定、内存布局：《程序员的自我修养：链接、装载与库》第 10 章（10.1 程序的内存布局、10.2 栈与调用惯例）
