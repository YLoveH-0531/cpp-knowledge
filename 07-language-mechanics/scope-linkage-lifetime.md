# Scope, Linkage and Lifetime

> 范围：一个变量从写下到消失，沿途要回答的几个问题：声明与定义、作用域、命名空间、链接、ODR、头文件与构建、存储期、生命周期、`const`。查阅时先看 What 的地图和 Relation 的总表，再按小节号找。不展开：初始化（见[初始化三篇](../02-class-object-oop/01-object-foundation/01-initialization/README.md)）、名字查找与 ADL、类的静态数据成员（见 [static-data-members.md](../02-class-object-oop/02-class-and-oop/static-data-members.md)）、ODR-use 的形式化判定，lambda、默认实参、隐式特殊成员的一致性细则，显式特化，模块的细节。条文号以 C++20（N4861）为基线；取自 N3337 或现行草案的写明版本。

## Why

<!-- 【你的材料】odr.md Why (the translation unit model and the two needs); declaration-and-definition.md (the Stroustrup FAQ quote); lifetime.md; 02-class-object-oop/README.md (the question why storage can precede the object). 【外部补充】[lex.separate]/1 in N3337 and C++20, [basic.life]/1; cppreference Namespaces. 【为连贯补充】how the four problems are framed, and the closing paragraph -->

1. **程序由多个翻译单元分别编译。** 翻译单元（TU：一个 `.cpp` 加上它 `#include` 进来的全部内容）单独编译，最后由链接器拼在一起；标准明确允许这样做，程序不必一次翻译完（[lex.separate]/1 的注）。编译器一次只看一个 TU，用到别处定义的实体时只需要知道它的类型，所以有了可以重复出现的声明。这个模型同时有两个需要：多数实体只能有一份，两个 TU 里的同名函数如果是同一个实体，却各有一个定义，程序就不知道听谁的，C 的做法是全程序恰好一个定义，重复的由链接器发现（N0369 的描述）；少数实体必须在每个 TU 里都有一份，编译 `sizeof(X)` 和 `x.member` 要知道类的完整定义，内联一个函数要看到它的函数体，实例化一个模板要看到模板的定义，共享定义的办法是写进头文件，让 `#include` 把同一段文本复制进每个 TU。ODR 是这两头之间的约定（How v）。Stroustrup 的说法是 "to avoid complicated linker rules, C++ requires that every object has a unique definition"（[FAQ](https://www.stroustrup.com/bs_faq2.html#in-class)）。
2. **名字多了会冲突。** 局部变量不该影响别的函数，库里的名字不该撞上自己的名字：“Namespaces provide a method for preventing name conflicts in large projects”（[cppreference](https://en.cppreference.com/w/cpp/language/namespace)）。作用域限定名字在哪里可见，命名空间把名字分组（How ii、iii）。
3. **跨 TU 时，“同名是不是同一个实体”要有规则。** 编译器看不到别的 TU，只能由规则决定哪些名字会被链接器接到一起（linkage）。全部对外可见，头文件里随手写的一个辅助函数就会和别的文件冲突；全部不可见，就没法共享（How iv）。
4. **存储和对象是两件事。** 对象的生命周期从“取得合适的存储、且初始化完成”才开始（[basic.life]/1），所以存储可以先于对象存在、晚于对象结束；存储能存在多久（存储期）和对象何时存在（生命周期）要分开讲，两者都不是作用域的事（How vii、viii）。

方案：名字这一侧分四问（声明与定义、作用域、链接、ODR），对象这一侧分两问（存储期、生命周期），再加一个限定 `const`。代价：这几个属性相互独立，却共用 `static`、`extern`、`const` 几个关键字，同一个关键字在不同位置改变的是不同的属性，规则又散在各处。所以下面按“名字 → 对象”的顺序一节一问，Relation 里用一张总表把它们接在一起。

## What

<!-- 【你的材料】02-class-object-oop/README.md (the Q1 to Q3 map, and the question whether scope and lifetime are the same); odr.md What (the questions asked in order); storage-class-specifiers-and-linkage.md (the static example in relation 2). 【为连贯补充】the table and the three relations -->

一个变量从写下到消失，要回答下面几个相互独立的问题：

| 层 | 问题 | 概念 | 在哪里讲 |
|---|---|---|---|
| 名字（编译期） | 这个名字引入了什么，定义在哪里？ | declaration、definition | How i |
| | 这个名字在哪里看得见？ | scope、namespace | How ii、iii |
| 名字（链接期） | 别的翻译单元里的同名，是同一个实体吗？ | linkage | How iv |
| | 这个实体有几份定义？ | ODR、头文件 | How v、vi |
| 对象（运行期） | 存储属于哪一类，能存在多久？ | storage duration | How vii |
| | 对象何时存在？ | lifetime | How viii |
| 限定 | 能不能改？ | `const` | How ix |

三条关系（细节在 Relation）：

1. **作用域管名字，生命周期管对象。** 作用域结束时对象可以还活着（块里的 `static` 变量、`new` 出来的对象），名字不可见时对象也可以还在。
2. **链接管名字，存储期管存储。** 两个属性相互独立，却共用 `static`、`extern`：块作用域里的 `static` 变量没有链接、是静态存储期，命名空间作用域里的 `static` 变量是内部链接、也是静态存储期：同一个关键字，链接变了，存储期没变。
3. **先问是不是同一个实体（链接），再问它有几份定义（ODR）。** external linkage 的名字（C++20 起还有 module linkage），多个 TU 里的声明可以指同一个实体，定义数要在全程序里数；internal linkage 的名字，每个 TU 里是各自的实体，定义数各数各的。

## How

### i. 声明与定义（Declaration and definition）

<!-- 【你的材料】declaration-and-definition.md; the table is from the first draft of this note. 【外部补充】[basic.def]/2 in C++20 and N3337; measured with g++ 11.4 -->

   名字由声明引入，所以先分清几个词。

#### 1. 名字、实体、声明、定义（name, entity, declaration, definition）

   1. **name**：用于指代实体的名称。名字不等于实体：同一个实体可以有多个名字（引用、类型别名、命名空间别名），也可以没有名字（临时对象、`new` 出来的对象）。
   2. **entity**：C++ 程序中被识别和描述的事物。按 C++20 [basic.pre]/3，实体是 value、object、reference、structured binding、function、enumerator、type、class member、bit-field、template、template specialization、namespace、pack；其中引用是实体，但不是对象。现行草案 [basic.pre]/8 重写了这份清单：object、reference 不再单列，改列 variable（由引用或对象的声明引入）、non-static data member、type alias、namespace alias、template parameter、function parameter、init-capture 等。object 和 reference 见 [pointer-reference.md](../01-basic/pointer-reference.md)，那里按 C++11 的条文写。
   3. **declaration**：Declarations are how names and/or entities are introduced (or re-introduced) into the C++ program。对于引入名字的声明，它会规定该名字的解释及相关语义属性，使名字能够指代相应实体。声明可以是实体的首次声明，也可以是对已有实体的重新声明。按标准的规则，**声明默认就是定义，除非属于例外**（C++20 [basic.def]/2），例外见下表。
   4. **definition**：A definition is a declaration that fully defines the entity it introduces. 定义有几份、各份是否一致，由 ODR 规定（How v）。

   声明可以重复出现，定义提供实体本身（Why 1）。命名空间作用域里常见的写法：

   | 写法 | 是定义吗 | 说明 |
   |---|---|---|
   | `int a;` | 是 | 分配对象 |
   | `extern int a;` | 否 | 不带初始化器的 `extern` 变量声明，别处要有定义 |
   | `extern int a = 1;` | 是 | 带初始化器的 `extern` 就是定义（g++ 给警告） |
   | `void f();` | 否 | 没有函数体的函数声明 |
   | `void f() {}` | 是 | |
   | 类内的 `static int n;` | 否 | 类内的非 inline 静态数据成员声明，类外还要定义一次，见 [static-data-members.md](../02-class-object-oop/02-class-and-oop/static-data-members.md)；`inline` 的，以及 C++17 起隐含 inline 的 `constexpr` 静态数据成员，在类内就是定义 |
   | `typedef`、`using`、`static_assert` | 否 | 这类声明不引入对象或函数 |

   块作用域里的 `extern int i = 1;` 是错误（g++：`'i' has both 'extern' and initializer`）。

#### 2. 声明的语法（the syntax of a declaration）

   Note that the C++ standard distinguishes between declaration (a syntactic construct) and declaration (a C++ term). A declaration(C++ term) can be not only a declaration but also a class specifier(syntactic construct), an enum specifier, a function parameter, and so on. 对一个名字来说，引入它的声明和引入它所指实体的声明不一定是同一个：`template <class T> struct A {};` 里，引入名字 `A` 的是 class specifier，引入类模板 `A` 这个实体的是外层的 template declaration。

   语法上最常见的形式：

   ```text
   declaration → block-declaration → simple-declaration → decl-specifier-seq init-declarator-list ;
   init-declarator → declarator initializer(opt)
   ```

   1. 一条 simple declaration 可以声明多个实体，每个实体的类型 = decl-specifier-seq 的类型 + 各自声明符的修饰：`int a = 1, *p = &a, f(int);` 声明了一个 `int`、一个 `int*` 和一个函数。
   2. 声明点（locus）在声明符之后、初始化器之前，见 How ii.4。

### ii. 作用域（Scope）

<!-- 【你的材料】scope.md; 02-class-object-oop/README.md (the question whether scope and lifetime are the same). 【外部补充】[basic.scope.hiding]; measured with g++ 11.4 and clang 14 (in scope.md); [basic.scope.scope]/1 in the current draft and [basic.scope.declarative]/1 in N3337 and C++20 (scopes are in general discontiguous) -->

   名字引入之后，下一问是它在哪里看得见。

#### 1. 术语与四层

   本篇的术语（locus、inhabit、target scope、bound、belongs to，以及 parent scope、immediate scope、intervenes）来自 P1787R6，2020-12 并入标准草案，属于 C++23；C++20 用的是 declarative region、potential scope、point of declaration 这套词。

   初衷（P1787R6 引言）：旧的 [basic.scope] 把"scope"定义了两遍，对命名空间是一个还是多个 declarative region 前后不一，再加上模块让"只看本翻译单元里靠前的声明"这个默认假设不再成立，所以整体重写。

   四层各回答一个问题：

   | 层 | 要回答的问题 | 关键术语 |
   |---|---|---|
   | 结构（How ii.2） | 作用域怎么组织？ | global scope、contains、parent scope |
   | 定位（How ii.3） | 代码某一处，落在哪些作用域里？ | program point、enclosing scope、immediate scope、intervenes |
   | 归属（How ii.4） | 一条声明属于哪个作用域？ | locus、inhabit、target scope |
   | 绑定（How ii.5） | 名字和实体如何关联到作用域？ | bound、belongs to |

#### 2. 结构：作用域是一棵嵌套的树

   1. 整个程序有一个根：global scope。
   2. 其他作用域由声明、参数、语句、handler、lambda 表达式引入（现行草案还有 contract assertion）。
   3. 每个作用域都出现在另一个作用域中，后者包含前者。
   4. Parent scope 是包含该作用域的最小外层作用域（模板参数作用域是例外：它只做其他模板参数作用域的 parent，暂不展开）。

   ```text
   global
    └── S       parent(S) = global
         └── T  parent(T) = S
   ```

   这棵树说的是包含关系。每个作用域在源代码里一般不连成一片（[basic.scope.scope]/1：in general discontiguous，现行草案；C++11、C++20 在 [basic.scope.declarative]/1，写作 possibly discontiguous），例如同一个命名空间可以分几处写（How iii.1）。

   常见的作用域有块（block）、类（class）、命名空间（namespace，全局作用域是最外层的命名空间）。内层的名字会隐藏外层的同名（[basic.scope.hiding]），`::x` 指全局的 `x`。

#### 3. 定位：站在某个程序点上看

   1. Enclosing scope：包含该程序点的所有作用域。
   2. Immediate scope：包含该程序点的最小作用域，即最内层作用域。

   例如，程序点 Y 位于 T 中：

   ```text
   global
    └── S
         └── T
              Y
   ```

   那么：

   1. Enclosing scopes：`{T, S, global}`。
   2. Immediate scope：`T`。

   另一个辅助术语 intervenes（理解定义和图示即可）：作用域 K 介于程序点 P 和作用域 S（S 不含 P）之间，指 K 就是 S 或包含 S，但不包含 P（[basic.scope.scope]/1）。

   ```text
   global
    ├── P
    └── S
         └── T
   ```

   P 在 global 里：S 和 T 都介于 P 与 T 之间（都是或包含 T，都不含 P），global 不是（它含 P）。标准里用到它的地方之一是现行草案的 [basic.def.odr]/10：局部实体能不能在 lambda、函数参数这类作用域里被 odr-use，要逐个看介于它被引入的位置和该作用域之间的作用域。

#### 4. 归属：声明落到哪个作用域

   1. Locus：声明在程序中对应的标准规定位置。例如 `int x = 10;`，其 locus 在 `x` 之后、初始化器之前。
      - 所以 `int x = x;` 右边的 `x` 已经是新声明的那个 `x`（还没初始化）。枚举器不同，它的 locus 在整个定义之后：`enum { x = x + 1 };` 右边的 `x` 还是外层的（g++ 实测）。
   2. Inhabit：默认情况下，声明 inhabits 其 locus 所在程序点的 immediate scope。
   3. Target scope：默认情况下，声明的 target scope 就是它 inhabits 的作用域。

   例如：

   ```cpp
   void f() {              // block S
       {                   // block T
           int y;
       }
   }
   ```

   `int y;` 的 locus 位于 T 中，因此默认：

   ```text
   Immediate scope = T
   Inhabited scope = T
   Target scope = T
   ```

   注意：以上 target scope 与 inhabited scope 相等，是默认规则（标准里写的是 "Unless otherwise specified"），并非无例外。现行草案 [basic.scope.scope]/2 的注和 [dcl.meaning.general] 列了特例，常见的有：

   1. 带限定名的声明，即在类外（或命名空间外）定义成员：`int C::count = 0;`、`void C::f() {}` 写在命名空间作用域里，inhabit 的是那个命名空间，target scope 却是它所对应的声明所在的作用域（类 `C`），所以实体属于 `C`（[dcl.meaning.general]/3）。
   2. 块作用域里的 `extern` 声明和函数声明：target scope 是外层的命名空间作用域（实体属于该命名空间），名字却只绑定在所在的块里。例：`namespace X { void p() { extern int q; } }`，`q` 属于 `X`（目标文件里的符号是 `X::q`），但在 `p` 外面用 `q` 会报未声明（g++、clang 实测）。
   3. 友元声明：不绑定名字，实体属于最内层的外围命名空间。所以 `friend void ff();` 之后，类外直接写 `ff()` 找不到，只有参数相关查找（ADL）能找到（实测）。
   4. 无作用域枚举的枚举器：名字绑定在枚举和外层两处，`E::e1`（C++11 起）和 `e1` 都能用；`enum class` 的只在枚举里。
   5. 匿名联合的成员：名字绑定在联合的父作用域。

#### 5. 绑定：名字和实体

   1. Bound：声明引入的名称，默认在 target scope 中绑定到该声明。
   2. Belongs to：如果实体某条声明的 target scope 是 S，那么该实体属于 S。这里的「属于」是语言层面的作用域归属，与对象的内存位置、存储期和生命周期无关。

   | 概念 | 关联的两端 | 回答的问题 |
   |---|---|---|
   | Bound | 名字 → 声明 | 这个名字在这个作用域里是哪条声明？ |
   | Belongs to | 实体 → 作用域 | 这个实体属于哪个作用域？ |

   绑定的是名字和声明，不是名字和实体：名字查找把一次使用关联到一组声明（[basic.lookup.general]/1），再由声明确定所指的实体。

   绑定与归属是两件事：绑定决定名字能在哪里被找到，归属决定实体在语义上算哪个作用域的成员。默认情况下两者都由声明的 target scope 决定，所以一个声明在什么范围内"生效"，既定了能在哪里用这个名字，也定了被声明的实体归入哪个作用域；上面的特例（块作用域里的 `extern` 和函数声明、友元声明）正是两者分开的地方。

   一个实体可以属于多个作用域，因为归属看的是它的每一条声明。例：具有 C 语言链接的同名函数，在不同命名空间里的声明指的是同一个函数（[dcl.link]/7 的例子；C++20 就有这条规则，只是没有 target scope、belongs to 这套词）：

   ```cpp
   namespace A { extern "C" void f(); }
   namespace B { extern "C" void f(); }   // 与 A::f 是同一个函数
   void A::f() {}                         // 唯一的定义
   int main() { B::f(); }                 // 调用的就是上面这个定义
   ```

   `A::f` 和 `B::f` 是两个名字，各自绑定在自己命名空间里的那条声明上；两条声明声明的是同一个函数实体，按 Belongs to 的定义它既属于 A，也属于 B（这一步是按 [basic.scope.scope]/2 推出的，标准没有对这个例子明说）。实测（g++ 11.4、clang 14）：只在 A 里写了定义，调用 `B::f` 却能链接并运行，`nm` 看目标文件，除 `main` 外只有一个符号 `f`；去掉两处 `extern "C"`，`A::f()` 和 `B::f()` 是两个实体，链接失败，报 `B::f()` 未定义。

   **一句话：** 作用域是一棵嵌套的树；程序点定出 immediate scope，声明的 locus 定出它 inhabit 哪个作用域，默认 target scope 就是它；名字在 target scope 里绑定到声明，实体属于它各条声明的 target scope。

### iii. 命名空间（Namespaces）

<!-- 【你的材料】the first draft of this note (from the Primer 18.2 and Cherno 28 notes). 【外部补充】[namespace.def]/4, [namespace.unnamed], [namespace.udecl]/11, [namespace.udir]/1 in N3337; cppreference Namespaces; measured with g++ 11.4 and clang 14 -->

   命名空间是一种有名字的作用域，匿名命名空间也是把名字收进本翻译单元的办法之一。

#### 1. 定义

   任何能出现在全局作用域的声明都能放进命名空间；命名空间定义只能写在全局作用域或另一个命名空间里，不能在函数或类里（N3337 [namespace.def]/4）。命名空间可以不连续：`namespace n { }` 要么新建，要么往已有的里添加，所以成员声明可以放头文件、定义放源文件。也可以在命名空间外用限定名定义成员：`void n::f() {}`。

#### 2. 匿名命名空间（unnamed namespace）

   匿名命名空间等价于“一个有唯一名字的空命名空间，加上一条对它的 using-directive”（[namespace.unnamed]），所以成员直接用名字就行，写 `::x` 也找得到；它没有名字，只是写不出 `命名空间名::成员`。每个翻译单元各有一份，不跨翻译单元；里面的名字是 internal linkage（How iv.2，历史见 Note iv）。写在头文件里，每个包含它的翻译单元各得一份不同的实体。与 `static` 相比，它还能装类型。

#### 3. 内联命名空间（inline namespace，C++11）

   内联命名空间的成员可以当作外围命名空间的成员直接使用，`inline` 要写在第一次定义上，常用于版本演进。

   ```cpp
   namespace lib { inline namespace v2 { void h(); } }   // lib::h() means lib::v2::h()
   namespace { int counter; }                            // unnamed namespace: internal linkage, used by its plain name
   namespace alias = lib;                                // namespace alias
   void use() { lib::h(); alias::h(); counter = 1; }
   ```

#### 4. 使用其他命名空间的成员

   | 形式 | 效果 | 能写在哪 |
   |---|---|---|
   | `using n::f;`（using-declaration） | 一次引入一个名字；函数名会带进 using-declaration 处已声明的所有重载，之后才加进命名空间的不算（N3337 [namespace.udecl]/11） | 全局、块、命名空间、类 |
   | `using namespace n;`（using-directive） | 把 `n` 的成员提到“同时包含 `n` 和这条指令的最近作用域”里可用 | 全局、块、命名空间，类里不行（N3337 [namespace.udir]/1） |

   **头文件里不要写 using-declaration 和 using-directive**（函数体内和命名空间内除外）：它们会影响每个包含这个头文件的文件。

#### 5. 名字查找

   成员函数里的名字先在成员里找，再在类里找（包括基类），再找外围作用域；函数调用还会按实参类型所在的命名空间查找（ADL）。具体规则在名字查找与 ADL 一篇（planned, T03）。

### iv. 链接（Linkage）

<!-- 【你的材料】storage-class-specifiers-and-linkage.md (the Linkage part); the first draft of this note (language linkage, from the Primer 19.8 and Cherno 8 notes). 【外部补充】[dcl.link]/1, /3, /4, /6 in N3337; measured with g++ 11.4 and clang 14 -->

   名字在哪里看得见（作用域）之后，下一问是：别的作用域里，尤其是别的翻译单元里的同名，是不是同一个实体。

#### 1. linkage 是什么

   linkage 是名字的性质：名字能否指代另一个作用域里的名字所指代的同一个实体（[basic.link]/2）。

   下文的 `nm` 符号（`D`、`B`、`R`、`T`、`u` 等）是 ELF 目标文件和 GNU `nm`（g++ 11.4）下的实现观察，用来帮助理解，不属于 C++ 语言规则。

   **初衷**：它来自 C 的"分离编译 + 链接器"模型。外部链接的名字在目标文件里是全局符号，链接器把各个 `.o` 里指向同一个名字的引用合并到同一个定义上；内部链接的名字是文件私有的本地符号；无链接的名字，别的作用域里的名字指代不到它所指的实体（标准的说法是 "cannot be referred to by names from other scopes"，说的是在别的作用域里另行声明的名字；内层块里直接用外层局部变量的名字，是普通的名字查找）。`nm` 里大写（`D`、`B`、`R`、`T`）是外部，小写（`d`、`b`、`r`、`t`）是内部或局部，`u` 是 inline 变量的"唯一全局"符号（实测）。

#### 2. 三档与各自的名单

   A name can have external linkage, module linkage(since C++20), internal linkage, or no linkage:

##### a. external linkage

   An entity whose name has external linkage can be redeclared in another translation unit. Any of the following names declared at namespace scope have external linkage, unless they are declared in an unnamed namespace:

   1. variables and functions not listed below (that is, functions not declared `static`, non-`const` variables not declared `static`, and any variables declared `extern`);
   2. enumerations;
   3. names of classes, their member functions, `static` data members (`const` or not), nested classes and enumerations, and functions first introduced with `friend` declarations inside class bodies;
   4. names of all templates (that is, not function templates declared `static`).

   Any of the following names first declared at block scope have external linkage:

   1. names of variables declared `extern`;
   2. names of functions.

   边角：类的成员（成员函数、静态数据成员、嵌套类和枚举）的链接与所在类的名字相同，所以类在匿名命名空间里时，它们也是内部链接（C++20 [basic.link]/5；g++ 实测匿名命名空间里类的静态数据成员是本地符号 `d`）。

##### b. internal linkage

   An entity whose name has internal linkage can be redeclared in another scope in the same translation unit. Any of the following names declared at namespace scope have internal linkage:

   1. variables, functions, or function templates declared `static`;
   2. non-template variables of non-`volatile` `const`-qualified type, unless they are `inline` (since C++17), explicitly declared `extern`, or previously declared and the prior declaration did not have internal linkage;
   3. data members of anonymous unions;
   4. all names declared in unnamed namespaces or a namespace within an unnamed namespace, even ones explicitly declared `extern`.

##### c. no linkage

   An entity whose name has no linkage can only be redeclared in the same scope. Any of the following names declared at block scope have no linkage:

   1. variables that are not explicitly declared `extern` (regardless of the `static` modifier);
   2. local classes and their member functions;
   3. other names declared at block scope such as typedefs, enumerations, and enumerators.

   Names not specified with external, module, or internal linkage also have no linkage, regardless of which scope they are declared in.

##### d. module linkage

   **module linkage**（since C++20），暂不展开。

#### 3. `const` 默认 internal linkage

   C 里文件作用域的 `const` 是外部链接，C++ 里是内部链接。标准 Annex C 给的理由（[diff.basic]）：const 对象在 C++ 里可以当编译期的值用，所以要求写初始化器；这样也就能把 const 对象放进被多个翻译单元包含的头文件，每个翻译单元各有一份私有拷贝（实测：`const int c1 = 1;` 取地址后是本地符号 `r c1`）。要让它 external，写 `extern const int c = 3;`。这条规则的判据随版本改过几次，见 Note iii。

#### 4. 语言链接：`extern "C"`（language linkage）

   C++ 用名字改编（name mangling）来区分重载，C 没有；实际上，要链接 C 写的函数、或让 C 调用 C++ 写的函数，得按 C 的方式生成符号名。名字怎么编码是实现的事，标准没有规定（N3337 [dcl.link]/1 的 Note：某种语言链接可以对应某种名字表示或调用约定）。标准的说法：函数类型、external linkage 的函数名和变量名都有语言链接，默认是 `"C++"`，实现必须支持 `"C"` 和 `"C++"`（N3337 [dcl.link]/1、/3）。

   写法是 `extern "C" int f(int);`，或者 `extern "C" { ... }`，后者可以包住整个头文件。它只能出现在命名空间作用域，不建立作用域，嵌套时最内层的生效（N3337 [dcl.link]/4）。同时给 C 和 C++ 编译的头文件，用预定义宏 `__cplusplus`：

   ```cpp
   #ifdef __cplusplus
   extern "C" {
   #endif
   int c_add2(int, int);   // the same header can be included from C and C++
   #ifdef __cplusplus
   }
   #endif
   ```

   限制：

   1. 同名函数最多一个有 C 链接，所以**不能重载**；不同命名空间里同名的 C 链接声明指同一个函数（N3337 [dcl.link]/6，例子见 How ii.5）。g++ 对第二个同名声明报 `conflicting declaration of C function`。
   2. 类成员忽略 C 链接（N3337 [dcl.link]/4）。
   3. 语言链接是函数类型的一部分，C 函数指针和 C++ 函数指针是不同的类型（N3337 [dcl.link]/1，Primer 19.8 也这么写）。**实测 g++ 11.4 和 clang 14 都不区分，互相赋值能通过**【常见实现】。

### v. 一个定义规则（ODR）

<!-- 【你的材料】odr.md (What and How; the second half of its Why). 【外部补充】the references of odr.md, now in the Reference of this note; the link to the startup note was corrected to its current file name; [basic.def.odr]/13.3 in C++20 and /5 in N3337 (the exception for const objects and references), [basic.def.odr]/10 (rule 2 does not depend on linkage); measured with g++ 11.4 and clang 14 (an odr-used static function without a definition fails to link) -->

   链接回答了“是不是同一个实体”，ODR 回答“这个实体有几份定义”。

#### 1. 约定与三条规则

   ODR 是这两头之间的约定：哪些实体只能定义一次，哪些可以每个 TU 各定义一次，以及“各一次”时这些定义要满足什么条件。条件满足，程序的行为**如同只有一个定义**。

   条件没人替你检查。典型工具链里，编译器一次只看一个 TU，链接器只按符号名拼接，没有谁能把两个 TU 里的定义拿来比较。标准的选择是不要求诊断，把责任交给程序员：WG21 1994 年的提案 N0369 说得很直白，这样实现可以假设程序员遵守了 ODR，不用去检查；1995 年的 N0716 补了理由：理论上能做出检查 ODR 的系统，但当时多数系统都不做，不想把这笔实现负担压给厂商。

   > **Note:** 名字有点误导，规则里既有“只有一个定义”，也有“多个定义必须相同”。N0716 的作者自己就说，叫“多重定义规则”（MDR）更贴切，只是 ODR 已经成了惯用名。

   **ODR：一个实体默认只有一个定义；少数必须在每个 TU 里出现的实体例外，可以每个 TU 各定义一次，条件是各份相同。**

   拆成三条规则：

   1. **规则 1：** 同一个 TU 里，同一个变量、函数、类、枚举、模板……至多一个定义。
   2. **规则 2：** 被 ODR-use 的非 inline 函数和变量，整个程序里恰好一个定义。
   3. **规则 3：** 类、枚举、inline 函数和变量、模板可以在每个 TU 里各定义一次，但各份必须相同。

   判断一段代码守不守约，按顺序问三件事：

   ```text
   这两个名字，是不是同一个实体？              ← 链接（linkage）
           │ 是
           ▼
   这个实体有几个定义？                        ← 规则 1（TU 内）、规则 2（全程序）
           │ 不同 TU 里各有一个
           ▼
   属于可以重复的那几类吗？各份相同吗？         ← 规则 3
   ```

   | 实体 | 定义放哪 | 全程序里的定义数 |
   |---|---|---|
   | 非 inline 函数和变量（外部链接） | 一个 .cpp | 恰好 1 个（被 ODR-use 时） |
   | 类、枚举、inline 函数和变量（C++17）、模板 | 头文件 | 每个需要它的 TU 各 1 个，各份相同，是同一个实体 |
   | 内部链接的名字（`static`、匿名命名空间、命名空间作用域的 `const`） | 头文件或 .cpp | 每个 TU 各有一个**不同**的实体，互不相干 |

#### 2. 先看是不是同一个实体

   链接决定不同 TU 里的同名声明指的是不是同一个实体：

   1. 外部链接：是同一个实体。
   2. 内部链接和无链接：不是。内部链接的实体只属于它所在的 TU，别的 TU 里的名字指不到它。

   所以“全程序有几个定义”要先看是哪个实体：外部链接（C++20 起还有模块链接）的名字，定义数在全程序里数；内部链接的名字，每个 TU 里是各自的实体，各数各的，被 ODR-use 的非 inline 函数和变量，每一个仍要在自己的 TU 里有且只有一个定义（规则 2 不看链接，[basic.def.odr]/10）。头文件里写 `static int x = 0;`，每个 TU 得到自己的一个 `x`，两个 .cpp 里各有一个定义也不冲突；写 `int x = 0;`，就是同一个实体被定义了两次。

#### 3. 规则 1 和规则 2：定义的数量

   **规则 1：** 违反是编译错误。头文件保护宏（`#ifndef`、`#pragma once`）解决的正是它：防止同一个头文件在一个 TU 里展开两次。

   **规则 2：** 没有定义，链接通常报 undefined reference；定义多了，通常报 multiple definition。头文件保护宏管不了它：保护宏只管一个 TU，管不了每个 TU 各展开一次。inline 函数和变量不在这条之内，它们要求每个 ODR-use 它的 TU 里都能看到定义。

   只有被 ODR-use 的实体才需要定义。**ODR-use：这次使用需要的是实体本身，而不只是它的值。** 调用函数、取地址、绑定引用、读写变量都是；`sizeof(x)`、`decltype(x)` 这类不求值的写法，以及只取编译期常量的值，不是。典型实现里有个简单的判断办法：ODR-use 会让目标文件出现对该实体的符号引用，定义不在本 TU 时，在 `nm` 里就是 `U`，要靠链接去找它的定义。

   ```cpp
   struct A { static const int value = 10; };
   int read()        { return A::value; }   // 只取值：不是 ODR-use，目标文件里没有 A::value
   const int& bind() { return A::value; }   // 绑定引用：ODR-use，nm 里出现 U A::value，需要类外定义
   ```

   （g++ 11.4、clang 14，`-O0` 实测。ODR-use 在推迟初始化里的用法见 [03-static-storage-initialization.md](../02-class-object-oop/01-object-foundation/01-initialization/03-static-storage-initialization.md) §2.3.2.2，静态数据成员的定义见 [static-data-members.md](../02-class-object-oop/02-class-and-oop/static-data-members.md)。）

#### 4. 规则 3：重复的定义必须相同

   可以每个 TU 各有一个定义的实体：类、枚举、inline 函数和变量、模板化实体（另有默认实参、默认模板实参）。它们的共同点是，**编译时必须在使用的地方看到完整定义**，所以每个用到它们的 TU 都得有一份：

   | 实体 | 使用点为什么要看到定义 |
   |---|---|
   | 类、枚举 | `sizeof`、成员访问、继承都要知道布局和成员 |
   | inline 函数 | 内联展开要看到函数体。N0369 就是这样解释函数为什么允许多处定义的 |
   | 模板 | 实例化要看到模板定义（按条文推的，标准没把它写成理由） |
   | inline 变量（C++17） | 把 inline 函数的这项权利给了变量，头文件里才能放变量定义 |

   > **Note:** 类内定义的成员函数、`constexpr` 函数、`constexpr` 静态数据成员（C++17）隐含 inline，同样享有这项许可。函数模板不是隐含 inline，它凭“模板化实体”的身份在清单上。

   “各份相同”的判据是机械的，不比较行为：

   1. **记号序列相同**，在预处理之后比较。空白、注释不影响；宏展开后不同，就是不同。
   2. **名字所指相同**：每个名字查找之后，必须指向同一个实体（例外见下面的 Note）。记号一样，名字却指向各 TU 里不同的实体，也算违约。

   > **Note:** 第 2 条有一个例外（C++20 [basic.def.odr]/13.3；N3337 在 /5，写作“只用它的值、不用它的地址”，没有引用的那一半）：internal 或 no linkage 的 non-volatile `const` 对象，如果各份定义里类型相同、用常量表达式初始化、没有被 ODR-use、值也相同，各 TU 里可以是各自的对象；用常量表达式初始化的引用，只要各份指向同一个实体也一样。例如头文件里的 `const int n = 5;`，inline 函数里只取它的值，合规，取它的地址就违约；下面的 `helper` 是函数，不在例外里。

   ```cpp nocheck
   // common.h
   inline int get_value() { return helper(); }

   // a.cpp
   namespace { int helper() { return 10; } }   // 匿名命名空间：内部链接，每个 TU 各有一个 helper
   #include "common.h"                          // 记号相同，但 helper 指向 a.cpp 里的那个

   // b.cpp
   namespace { int helper() { return 20; } }   // 另一个 helper
   #include "common.h"                          // 名字所指不同：违反规则 3
   ```

   不比较“行为是否等价”，是因为语义等价没法机械判断：N0716 说越定义越陷进去（quagmire），N0369 说它本质上不可判定。

   满足条件后，程序的行为**如同只有一个实体、一个定义**：inline 函数的地址在所有 TU 相同，其中的 `static` 局部变量只有一份。N0716 对这条规则用意的说法是：让系统能从任何一份现有的定义里得到“真正的”定义。典型实现靠弱符号做到：这些实体在每个 .o 里各有一份，符号是弱的（`nm` 里的 `W`、`V`；g++ 的 inline 变量是 `u`），链接器只留一份，不比较内容，留哪份都行。所以各份必须相同：链接器留哪份，程序都得是对的。

#### 5. 违约的后果

   | 违反 | 标准怎么说 | 通常看到 |
   |---|---|---|
   | 规则 1 | 必须诊断 | 编译错误 |
   | 规则 2 | ill-formed，无需诊断 | 链接报 undefined reference 或 multiple definition；`-O2` 下常量被折叠时可能什么都不报（见 [static-data-members.md](../02-class-object-oop/02-class-and-oop/static-data-members.md)） |
   | 规则 3 | C++11 到 C++17：行为未定义。C++20 起：ill-formed，无需诊断（CWG 2300；附属于命名模块的实体除外） | 编译、链接都通过；结果取决于链接器留了哪份、编译器内联了哪份（见 Example ii） |

   “无需诊断”不等于没事：标准规定，违反了一条无需诊断的规则，标准对实现处理这个程序**不再有任何要求**。所以规则 3 的措辞从“未定义行为”改成 ill-formed，并没有变轻。

   工具只能抓一部分：g++ 开启链接时优化（`-flto`）后能报类定义不一致（`-Wodr`，g++ 11.4 实测）；普通编译链接，以及 clang 14 的 `-flto`，都没有提示。

### vi. 头文件与构建（Headers and the build）

<!-- 【你的材料】the first draft of this note (from the Primer 2.6, Cherno 2, 3 and 38 notes). 【外部补充】[cpp.include]/3 in N3337; Core Guidelines SF.2 and SF.8 (cited in odr.md); measured with g++ 11.4 -->

   ODR 的三条规则落到文件上，就是头文件里能放什么、不能放什么。

#### 1. 头文件放什么

   声明，以及可以在每个翻译单元里各定义一次的东西（类定义、`inline` 函数、模板、internal linkage 的 `const` 变量）。**不要放**非 `inline` 函数和变量的定义：被多个翻译单元包含就有多份定义，这违反 ODR 的规则 2，标准不要求诊断，GNU ld 会报 `multiple definition`。各种写法的结果见 Relation i 的表。

#### 2. 两种 `#include`

   `#include "x"` 先按实现定义的方式查找（通常是当前文件所在的目录），找不到就当作 `#include <x>` 处理（N3337 [cpp.include]/3）。

#### 3. include guard

   同一个翻译单元里同一个头文件可能被直接、间接多次包含，类定义会重复（g++：`redefinition of 'struct S'`），这是规则 1。include guard 防的就是这个，防不了规则 2：它只管**同一个翻译单元内**的重复；跨翻译单元，类定义各出现一次是规则 3 允许的。

   ```cpp
   #ifndef UTIL_H   // first inclusion: UTIL_H is not defined yet, so the body is kept
   #define UTIL_H
   struct S {};
   #endif
   ```

   `#pragma once` 的作用相同，不是标准的一部分，主流编译器都支持。

#### 4. 构建流程

   预处理（展开 `#include`、`#define`、条件编译、`#pragma`）→ 编译（词法与语法分析，生成目标码）→ 链接（把各目标文件里的名字按 linkage 对上）。声明了却没有定义：编译通过，链接报 `undefined reference`（g++：`undefined reference to 'g()'`）。预编译头（precompiled header）节省编译时间，缺点是可读性差。

### vii. 存储期（Storage duration）

<!-- 【你的材料】storage-duration.md; storage-class-specifiers-and-linkage.md (the storage class specifiers part). 【外部补充】the table of static and extern by position is from the first draft of this note (from the Cherno 8 and Primer 7 notes); [dcl.stc] in N3337; measured with g++ 11.4; CWG 1634 (the storage duration of temporaries) -->

   链接说的是名字，接下来说对象：它的存储属于哪一类、能存在多久。

#### 1. 存储期是什么

   1. The storage duration is the property of an object that defines the minimum potential lifetime of the storage containing the object. The storage duration is determined by the construct used to create the object.
   2. Some rules:
      1. The storage duration categories apply to references as well.
      2. The storage duration of subobjects and reference members is that of their complete object.

#### 2. 四种存储期

##### a. static

   **static** storage duration：A variable satisfying all following conditions has static storage duration；存储持续整个程序期间。每个这样的变量（实体）只有一个对象；内部链接的名字（如头文件里命名空间作用域的 `static` 变量）在每个翻译单元里各是一个实体，所以每个翻译单元各有一个对象（How iv）。

   1. It belongs to a namespace scope or is first declared with `static` or `extern`.
   2. It does not have thread storage duration.(since C++11)
   3. 字符串字面量对象也是静态存储期，它不是变量，不在上面的条件里。

##### b. thread

   **thread** storage duration (since C++11)：声明为 `thread_local` 的变量，每个线程各有一份，线程开始时分配、结束时释放（暂不展开）。

##### c. automatic

   **automatic** storage duration：

   1. Variables that belong to a block scope and are not explicitly declared `static`, `thread_local`,(since C++11) or `extern`. 存储持续到所在的块退出。
   2. Variables that belong to a parameter scope (i.e. function parameters). 存储持续到形参销毁之后。
   3. Temporary objects：标准说临时对象的存储期是静态、线程、自动三者之一（C++20 [basic.stc]/2），通常是自动。cppreference 的 Automatic 一节只写了“临时对象也是自动存储期”，它开头一句则说三种存储期都可以与临时对象相关。临时对象因绑定到引用而被延长生命周期时，存储期跟着那个引用走：命名空间作用域的 `const int& r = 5;`，临时对象活到引用的生命周期结束，也就是程序结束，销毁时要和其他静态存储期对象一起排序（C++20 [class.temporary]/6、/7，/8 的例子）。标准没有单独一句话说“跟着引用走”，这是从 /7 的“与临时对象存储期相同的对象”和 /8 的例子读出来的（CWG 1634 也这样读，并说标准没写明，状态 open）；函数里的同类写法则是自动存储期。实现观察（g++ 实测，不是语言保证）：前者的临时对象放在 `.rodata`（符号 `_ZGR1r_`），后者在栈上。

##### d. dynamic

   **dynamic** storage duration：`new` 表达式创建的对象，存储由分配函数分配、由释放函数回收，何时结束由程序显式决定，不由作用域决定。在已有存储上隐式创建的对象也是动态存储期（现行草案 [basic.stc.general]/2）。

#### 3. 存储类说明符（storage class specifiers）

   The following keywords are storage class specifiers: `auto` (until C++11), `register` (until C++17), `static`, `thread_local` (since C++11), `extern`, `mutable`.

   作用：与名字所在的作用域一起，控制名字的存储期（How vii.2）和链接（How iv）这两个相互独立的属性；`mutable` 除外，它与这两者都无关（见下）。

   1. 一个声明里最多一个存储类说明符，唯一的例外是 `thread_local` 可以和 `static` 或 `extern` 同用。
   2. `mutable` 虽然列在这里，但与存储期、链接都无关，它的作用是让非静态数据成员在 `const` 对象里仍可修改（How ix.2）。
   3. `static` 只能修饰变量、函数和匿名联合，不能修饰类型；`extern` 不能用于类成员（N3337 [dcl.stc]）。两者的含义随位置变：

   | 位置 | `static` | `extern` |
   |---|---|---|
   | 命名空间作用域 | internal linkage | 声明一个 external linkage 的实体，别处定义，是否真的有定义由链接器检查 |
   | 块作用域 | static storage duration，no linkage | 声明一个命名空间作用域的实体（How ii.4） |
   | 类内 | 静态数据成员：属于类而不属于对象，静态存储期，链接与类名相同 | 不允许 |

### viii. 生命周期（Lifetime）

<!-- 【你的材料】lifetime.md -->

   存储期给出的是存储，生命周期说的是对象：它从什么时候起才算一个可以使用的对象，到什么时候为止。

#### 1. 对象与引用的生命周期

   Lifetime is a runtime property, which applies to every object and reference.

##### a. Object

   The lifetime of an object **begins** when: storage with the proper alignment and size for its type is obtained, and its initialization (if any) is complete (including vacuous initialization).

   The lifetime of an object **ends** when:

   1. if it is of a non-class type, the object is destroyed (maybe via a pseudo-destructor call), or
   2. if it is of a class type, the destructor call starts, or
   3. the storage which the object occupies is released, or is reused by an object that is not nested within it.

##### b. Reference

   The lifetime of a reference begins when its initialization is complete. The lifetime of a reference ends as if it were a scalar object.

   作用：对象的各种性质只在它的生命周期内成立，生命周期之前和之后使用对象受到严格限制（[basic.life]）。

#### 2. 边角

   1. vacuous initialization 也算初始化完成：`int x;`（默认初始化，什么也不做）的生命周期，在获得存储时就开始了。vacuous initialization 是标准术语（C++20 [basic.life]/1）：变量被默认初始化，且若是类类型，该类的默认构造函数是平凡的；现行草案（[basic.life]/2）改成：被默认初始化、没有别的初始化动作，且若是类类型，默认初始化选中的是平凡构造函数。
   2. 对象在构造期间、析构期间也占着存储，但此时生命周期还没开始、或已经结束，只允许特定操作（[class.cdtor]，例如虚函数调用只解析到当前正在构造或析构的那个类）。
   3. 委托构造：初始化在目标（非委托）构造函数返回时就算完成，所以生命周期可以在所有委托构造函数完成前开始。委托者的函数体抛异常时，析构函数会被调用；非委托构造函数的函数体抛异常则不会（g++ 11.4 与 clang 14 实测一致，见 [constructors-and-destructors.md](../02-class-object-oop/02-class-and-oop/constructors-and-destructors.md) 的委托构造函数一节）。
   4. 存储可以被复用：在已有对象的存储上用 placement new 建新对象，旧对象的生命周期随之结束。
   5. 引用可以悬空：被引用对象的生命周期可以先于引用结束。
   6. 联合体：联合体成员（及其子对象）的生命周期，只有当它是联合体里被初始化的成员时才开始（或按 [class.union]、[class.copy.ctor] 的规定），C++20 [basic.life]/1。

### ix. const

<!-- 【你的材料】const.md (a staging note, not reviewed before). 【外部补充】[dcl.type.cv]/4 and [expr.const.cast] in N3337 and C++20; [dcl.stc] in N3337 and C++20; 【为连贯补充】the sentence linking to How iv.3 -->

#### 1. const 对象

   1. **A const object**, such as `const int ci = 3;`. It must not be modified during its lifetime, except for its `mutable` members. Modifying it is undefined behavior, even if a `const_cast` has removed the `const` first ([dcl.type.cv]/4; the `const_cast` case is [expr.const.cast]/6 in C++20 and /7 in N3337).

   A const object must be initialized, because it cannot be assigned to afterwards: `const int ci;` is an error. The rules for class types (`const std::string s;` compiles, `const int x;` does not) are in [01-initialization-basics.md](../02-class-object-oop/01-object-foundation/01-initialization/01-initialization-basics.md), section 2.2. 命名空间作用域里的 `const` 对象默认是 internal linkage（How iv.3）。

#### 2. mutable

   A data member declared `mutable` is exempt from the constness of its object ([dcl.stc]/9 in C++20, /11 in N3337). This does not contradict `const`: the class author decides which members are exempt. Details: class basics (planned, N3).

## Relation

### i. Issues（常见的坑与易混）

<!-- 【你的材料】odr.md Relation (the table and the four pitfalls). 【为连贯补充】the first three pitfalls, from the questions in 02-class-object-oop/README.md and the static note in storage-class-specifiers-and-linkage.md -->

- **作用域不等于生命周期。** 名字不可见了，对象可以还在；作用域结束了，对象也可以还活着。

```cpp
int* make() { int* p = new int(1); return p; }  // p goes out of scope here; the int it points to (dynamic storage duration) lives on until delete
int next() { static int n = 0; return ++n; }    // n is visible only in next(); the object (static storage duration) lives to the end of the program
```

- **链接不等于存储期，`static` 有三种意思。** 命名空间作用域里是内部链接，块作用域里是静态存储期（无链接），类内是静态成员（How vii.3 的表）。`const` 全局变量是内部链接，存储期仍是静态。
- **以为 `const` 全局变量能像别的全局变量一样跨文件共享。** 它默认是 internal linkage，别的文件里看到的是另一个对象（Example i 的 `limit`）；要共享就写 `extern const`。

两个 .cpp 都 include 同一个头文件，头文件里不同写法的结果（g++ 11.4、clang 14，C++17 实测）：

| 头文件里的写法 | 结果 |
|---|---|
| `int g = 1;`、`int f() { return 1; }` | 链接报 multiple definition |
| `struct S { int f(); };` 加 `int S::f() { return 1; }` | 链接报 multiple definition |
| `inline int g = 1;`、`inline int f() { return 1; }`、`inline int S::f() { return 1; }` | 通过；全程序一个实体 |
| `static int g = 1;`、`const int g = 1;`、匿名命名空间里的 `int g = 1;` | 通过；每个 TU 各一个，地址不同 |
| `extern int g;`，加某个 .cpp 里的 `int g = 1;` | 通过；全程序一个实体 |
| 类、枚举、模板的定义 | 通过 |

- **以为头文件保护宏能防重复定义。** 它只防规则 1，防不了规则 2。
- **以为 `inline` 只是“请求内联”。** 编译器是否内联不由它决定，它现在主要意味着允许多处定义（见 Note ii）。
- **同一个头文件，在不同 TU 里展开成不同的记号。** 宏、条件编译都能做到：头文件相同不等于定义相同（见 Example ii）。
- **inline 函数引用了 TU 私有的名字。** 匿名命名空间或 `static` 的函数、变量，被头文件里的 inline 函数用到，名字所指就因 TU 而异。

### ii. Connection（做法与链接）

<!-- 【你的材料】odr.md Relation (怎么选, See also), const.md (See also), storage-duration.md and lifetime.md (links). 【为连贯补充】the table. Every cell is backed by the sections it points to; the rows for a block-scope static, a class static data member and thread_local were also checked in Example i. 【外部补充】[basic.link]/4 in C++20 (the sentence under the table); measured with g++ 11.4 (nm: the members of an unnamed namespace are local symbols) -->

一个名字落在哪些属性上，按种类查下表：作用域和链接看声明的位置，存储期看创建对象的方式，定义数见 How v。“—”表示不适用。

| 种类 | 作用域 | 链接 | 存储期 | 全程序里的定义数 |
|---|---|---|---|---|
| `int g;`（命名空间作用域，非 `const`） | 命名空间 | external | static | 1（被 ODR-use 时） |
| `static int g;`（命名空间作用域） | 命名空间 | internal | static | 每个 TU 各 1 个，是不同的实体 |
| `const int g = 1;`（命名空间作用域） | 命名空间 | internal | static | 每个 TU 各 1 个，是不同的实体 |
| `extern const int g = 1;` | 命名空间 | external | static | 1 |
| 匿名命名空间里的变量 | 命名空间 | internal | static | 每个 TU 各 1 个，是不同的实体 |
| `inline` 变量（C++17） | 命名空间 | external | static | 每个 TU 各 1 份，各份相同，是同一个实体 |
| 非 `static`、非 `inline` 的函数 | 命名空间 | external | — | 1（被 ODR-use 时） |
| `static` 函数，匿名命名空间里的函数 | 命名空间 | internal | — | 每个 TU 各 1 个，是不同的实体 |
| `inline` 函数、类、枚举、模板 | 命名空间 | external | — | 每个用到它的 TU 各 1 份，各份相同，是同一个实体 |
| 块作用域的普通变量 | 块 | none | automatic | —（每次进入块创建一个对象） |
| 块作用域的 `static` 变量 | 块 | none | static | — |
| 块作用域的 `extern int x;` | 名字在块里，实体属于外围命名空间（How ii.4） | external（可见的先前声明另有链接时，跟随它） | static | 别处 1 个 |
| 类的静态数据成员 | 类 | 与类名相同 | static | 类外 1 个；`inline static`（C++17）则每个 TU 各 1 份，是同一个实体 |
| 函数形参 | 形参作用域 | none | automatic | — |
| `thread_local` 变量 | 按位置（命名空间或块） | 按位置，规则同上 | thread | 按位置，规则同上 |
| `new` 出来的对象 | 无名字 | — | dynamic | — |
| 临时对象 | 无名字 | — | 通常 automatic（How vii.2.c） | — |

表里的 external 都指名字不在匿名命名空间里：匿名命名空间里的名字，包括类、枚举、模板和 inline 函数，一律是 internal（C++20 [basic.link]/4，How iv.2.b）。C++20 起，附属于命名模块又没有导出的名字是 module linkage（同一条），本篇不展开。

怎么选：

- 普通函数和变量：头文件里只放声明，定义放进一个 .cpp；C++17 起也可以在头文件里用 `inline` 变量。Core Guidelines SF.2 把它写成了规则：头文件不得包含对象定义或非 inline 函数定义，能放的是类定义、模板、inline 函数定义、`constexpr` 和 `const` 定义、声明。
- 类、模板、inline 函数：定义放头文件，并保证每个 TU 展开出的记号一致，不要让宏或条件编译改变它。
- 只想给一个 TU 用的东西：放进匿名命名空间（或 `static`），让它成为各 TU 自己的实体，不进入跨 TU 的 ODR 约束。

**See also:**

- [03-static-storage-initialization.md](../02-class-object-oop/01-object-foundation/01-initialization/03-static-storage-initialization.md)：ODR-use 在推迟初始化里怎么用（§2.3.2.2）；静态变量什么时候初始化。
- [static-data-members.md](../02-class-object-oop/02-class-and-oop/static-data-members.md)：类的静态数据成员的定义，`inline static`；把这里的问题在一个变量上走一遍的案例。
- [constructors-and-destructors.md](../02-class-object-oop/02-class-and-oop/constructors-and-destructors.md)：委托构造函数里生命周期何时开始（How viii.2）。
- [pointer-reference.md](../01-basic/pointer-reference.md)：`const` 在指针和引用上：const access path、top-level 和 low-level const、qualification conversions。
- [function.md](../01-basic/function.md)：`inline`、`constexpr` 函数的语义；它们的链接与 ODR 例外在本篇。
- [new-delete.md](../03-memory-resource/new-delete.md)：创建对象 = 分配存储 + 初始化，销毁反过来（How vii.2.d）。
- Name lookup and ADL (planned, T03); class basics (planned, N3): `const` 成员函数、`this` 和 `mutable`。

## Example

### i. 链接与存储期：三个文件

<!-- 【为连贯补充】a three-file program written for this note (it extends the first draft's example with a block-scope static, a class static data member and a thread_local); every claim in Verifies is checked against the output below. The nm letters are an ELF and GNU binutils observation, not a language rule. -->

三个文件，编译成两个目标文件再链接（g++ 11.4，`-std=c++11`；g++、clang++ 在 c++11 到 c++20 的 8 个组合下都零警告，程序输出相同）：

```cpp nocheck
// util.h
#ifndef UTIL_H
#define UTIL_H

extern int counter;                    // declaration only: the definition is in util.cpp
const int limit = 10;                  // const at namespace scope: internal linkage, one copy per translation unit
int twice(int x);                      // function declaration: external linkage
extern "C" int c_add(int, int);        // C language linkage: unmangled name, cannot be overloaded
const int* limit_addr();               // returns the address of util.cpp's own copy of limit
struct Counter { static int total; };  // declares a static data member
int next_id();                         // contains a block-scope static variable
extern thread_local int per_thread;    // thread storage duration

#endif
```

```cpp nocheck
// util.cpp
#include "util.h"

int counter = 0;                       // definition: external linkage, static storage duration
static int hidden = 42;                // internal linkage
namespace { int anon = 7; }            // unnamed namespace: also internal linkage
int Counter::total = 0;                // definition of the static data member
thread_local int per_thread = 0;       // thread storage duration

int twice(int x) { ++counter; return 2 * x; }
extern "C" int c_add(int a, int b) { return a + b + hidden + anon - 49; }
const int* limit_addr() { return &limit; }
int next_id() { static int id = 0; return ++id; }   // no linkage, static storage duration
```

```cpp nocheck
// main.cpp
#include <cstdio>
#include "util.h"

int main() {
    std::printf("twice(21) = %d, c_add(1, 2) = %d\n", twice(21), c_add(1, 2));
    std::printf("counter = %d\n", counter);
    std::printf("same limit object in both TUs? %s\n", limit_addr() == &limit ? "yes" : "no");
    int a = next_id();
    int b = next_id();
    std::printf("next_id: %d then %d\n", a, b);
    Counter::total += 2;
    per_thread = 5;
    std::printf("total = %d, per_thread = %d\n", Counter::total, per_thread);
}
```

```text
$ g++ -std=c++11 -Wall -Wextra -c util.cpp main.cpp
$ g++ util.o main.o -o app && ./app
twice(21) = 42, c_add(1, 2) = 3
counter = 1
same limit object in both TUs? no
next_id: 1 then 2
total = 2, per_thread = 5
$ nm -C util.o      # selected lines
0000000000000000 B counter
0000000000000004 B Counter::total
0000000000000000 B per_thread
0000000000000000 T twice(int)
0000000000000021 T c_add
0000000000000000 d hidden
0000000000000004 d (anonymous namespace)::anon
0000000000000000 r limit
0000000000000008 b next_id()::id
$ nm -C main.o      # selected lines
                 U counter
                 U twice(int)
                 U c_add
                 U Counter::total
0000000000000000 r limit
$ nm util.o | grep -E ' (_Z5twicei|c_add)$'
0000000000000000 T _Z5twicei
0000000000000021 T c_add
```

Verifies:

- `counter`：`util.o` 里是 `B`（全局的 bss 符号），`main.o` 里是 `U`（未定义），链接器把 `main.o` 的引用接到 `util.o` 的定义上。输出 `counter = 1` 说明 `main.cpp` 里的 `counter` 就是 `util.cpp` 里被 `twice` 改过的那个：external linkage 的名字靠链接器按名字匹配。
- `limit`（命名空间作用域的 `const`）：两个目标文件里各有一个小写 `r`（本地符号），输出 `no` 说明两个翻译单元里是两个不同的对象：internal linkage，每个翻译单元一份。
- `hidden`（`static`）和 `anon`（匿名命名空间）：小写 `d`，是本地符号，链接器看不到它们。
- `twice` 的符号是改编过的 `_Z5twicei`，`c_add` 的符号就是 `c_add`：g++ 对 `extern "C"` 的函数不做名字改编（这是实现的做法，标准不规定符号怎么写）。
- `Counter::total`（类的静态数据成员）：`util.o` 里是 `B`，`main.o` 里是 `U`，和 `counter` 一样是 external linkage、静态存储期，定义写在类外的一个 `.cpp` 里。
- `next_id()::id`（块作用域的 `static` 变量）：小写 `b`，本地符号，没有链接，别的作用域指代不到；输出 `next_id: 1 then 2` 说明它的存储跨调用保留，是静态存储期。
- `per_thread`（`thread_local`）：`util.o` 里是全局符号 `B`，是 external linkage；程序只有一个线程，“每个线程各有一份”这一点没有演示。

### ii. 违反规则 3：同一个头文件展开成不同的记号

<!-- 【你的材料】odr.md Example (the output was re-run on 2026-12-22 with g++ 11.4 and clang++ 14, c++17 and c++20, both optimization levels and both link orders: unchanged) -->

```cpp nocheck
// common.h
inline int scale(int x) { return x * FACTOR; }

// a.cpp
#define FACTOR 2
#include "common.h"
int from_a() { return scale(10); }

// b.cpp
#define FACTOR 3
#include "common.h"         // 同一个头文件，预处理后 scale 的记号不同：违反规则 3
int from_b() { return scale(10); }

// main.cpp
#include <cstdio>
int from_a();
int from_b();
int main() { std::printf("from_a=%d from_b=%d\n", from_a(), from_b()); }
```

构建：`g++ -std=c++17 -Wall -Wextra -pedantic-errors a.cpp b.cpp main.cpp`，分别用 `-O0`、`-O2`，每种再把 `a.cpp b.cpp` 换成 `b.cpp a.cpp`（改变链接顺序）。编译和链接都没有任何提示。

Output:

```text
-O0, a.cpp b.cpp:  from_a=20 from_b=20
-O0, b.cpp a.cpp:  from_a=30 from_b=30
-O2, 两种顺序:     from_a=20 from_b=30
```

Verifies:

- 编译器和链接器都不提示：规则 3 没人检查。
- `-O0` 下两个 TU 调用的是同一个 `scale`（两个 .o 里都是弱符号，链接器只留先出现的那份），结果由链接顺序决定：同一份源码，换个顺序结果就变。
- `-O2` 下各 TU 把自己的那份内联掉，结果又变成 20/30：优化级别也会改变结果。所以不能靠“跑出来对不对”判断有没有违约。
- 违约来自预处理之后的记号不同，不是头文件本身有问题：把两个 .cpp 里的 `FACTOR` 定义成同一个值，程序就合法了，两边都得 20。

环境：g++ 11.4、clang++ 14，`-std=c++17` 与 `-std=c++20`，输出相同。

## Note

### i. ODR 的演进（History of the ODR）

<!-- 【你的材料】odr.md Note -->

| 时间 | 变化 |
|---|---|
| 标准成文前（1994–1995） | WG21 的文件已在专门讨论 ODR：N0369 说明 C++ 为什么要在 C 的“一个定义”之外允许重复定义；N0716 提出“如同只有一个定义”、“记号相同加名字相同”两条判据、违约不要求诊断 |
| C++11 | 移除模板的 `export`（C++03 里有效，允许同一个模板在别的 TU 里只声明、不定义；附录 C 给的理由是 No implementation consensus），模板只剩“定义放头文件”一条路；`constexpr` 函数隐含 inline |
| C++17 | inline 变量，允许多处定义的清单加上它；`constexpr` 静态数据成员隐含 inline |
| C++20 | 模块：附属于命名模块的定义不在许可之内，重复定义时只要先前的定义可达就必须诊断；规则 3 违约的措辞由“行为未定义”改为“ill-formed，无需诊断”（CWG 2300） |
| 现行草案 | 把“可以被定义的东西”统称 definable item；“恰好一个定义”拆成“被 ODR-use 的至少一个”加“非 inline 非模板的函数或变量有多处定义则 ill-formed” |

更早的来历（ARM 时代，1990 年前后）没有查到可核对的原文，这里不写。

### ii. `inline` 含义的变迁（What `inline` means）

<!-- 【你的材料】odr.md Note -->

   `inline` 原本是对优化的请求。N0369 解释了 C++ 为什么要允许函数多处定义：函数的定义在 TU 里可见时才可能内联；要在多个 TU 里内联，每个 TU 就得有定义。所以“允许多处定义”原本是为内联服务的。

后来内联与否由编译器自己判断。条文从 C++11 到现行草案都写着同一段话：`inline` 表示倾向内联替换，但实现不要求这样做，即使不做，inline 函数的其他规则仍须遵守。标准语义里可观察的，只剩 ODR 这一层。cppreference 的概括是：从 C++98 起，函数的 `inline` 就意味着“允许多处定义”，而不是“倾向内联”；C++17 把这层意思原样给了变量，变量谈不上内联展开，`inline` 对它就只有这一个意思。

### iii. `const` 的 internal linkage：判据的变迁（Changes in the rule for `const`）

<!-- 【你的材料】storage-class-specifiers-and-linkage.md. 【外部补充】[basic.link]/3 in N3337; measured with g++ 11.4 -std=c++17 (the first draft of this note) -->

   这条规则的判据后来改过几次：C++11 原文是"显式声明为 `const` 或 `constexpr`"，缺陷报告 CWG 1686（追溯适用）改成"类型是 const 限定的"；变量模板不适用（缺陷报告 CWG 2387）；C++17 起 `inline` 变量不适用，`inline const int c2 = 2;` 是外部链接（实测符号 `u c2`）；C++20 起还有模块链接。

g++ 11.4 `-std=c++17` 实测：

```text
r _ZL2c1   const int c1 = 1;               (local: internal linkage)
u c2       inline const int c2 = 2;        (unique global: external linkage)
R c3       extern const int c3 = 3;        (global: external linkage)
```

### iv. 匿名命名空间的链接（Linkage of unnamed namespaces）

<!-- 【你的材料】storage-class-specifiers-and-linkage.md. 【外部补充】[basic.link]/4 in N3337; CWG 1113 -->

   匿名命名空间：C++11 起整体是内部链接；C++03 里只是名字唯一，仍是外部链接。N3337 [basic.link]/4 就是 C++11 的写法，CWG 1113 在 2010 年 11 月并入 C++11。

### v. 存储类说明符的历史（History of the storage class specifiers）

<!-- 【你的材料】storage-class-specifiers-and-linkage.md -->

   历史：

- `auto` 作为存储类说明符到 C++11 被移除，改作类型推导；C++03 里的 `auto int x;` 可能因此不合法（Annex C [diff.cpp03.dcl.dcl]）。
- `register` C++11 起弃用，C++17 起移除，关键字保留，理由是"为将来重新利用这个关键字"（Annex C [diff.cpp14.dcl.dcl]）。

### vi. 生命周期的缺陷报告（Core issues about lifetime）

<!-- 【你的材料】lifetime.md -->

   历史（都是缺陷报告，追溯适用于旧版本）：

- CWG 119：最初只有"带非平凡构造函数的类对象"要等构造函数完成才开始生命周期；现在是"初始化完成（含 vacuous initialization）"。
- CWG 2012：引用的生命周期原本与存储期一致，extern 引用在初始化器运行前就算"活着"；现在从初始化完成时开始。
- CWG 2256：原来非类类型（和平凡析构的类）的生命周期到存储期结束才结束，类类型对象按构造的逆序结束，两套规则不一致；现在统一成：非类类型在对象被销毁时结束，类类型在析构函数调用开始时结束。

## Reference

- cppreference：[Definitions and ODR](https://en.cppreference.com/w/cpp/language/definition)；[inline specifier](https://en.cppreference.com/w/cpp/language/inline)（`inline` 含义的变迁、inline 变量）；[export](https://en.cppreference.com/w/cpp/keyword/export)（C++11 前的模板 `export`）
- WG21 早期文件：
  - [N0369](https://open-std.org/JTC1/sc22/wg21/docs/papers/1993/N0369.asc)（1994-01-27，John Max Skaller，The “ONE DEFINITION RULE”）：C 与 C++ 的对照、为什么允许重复定义、哪些部分无法诊断
  - [N0716](https://open-std.org/Jtc1/sc22/wg21/docs/papers/1995/N0716.htm)（1995，Jerry Schwarz，The One Definition Rule）：ODR 的意图、“如同只有一个定义”、记号相同和名字相同、违约不要求诊断
- [CWG 2300](https://cplusplus.github.io/CWG/issues/2300.html)：Lambdas in multiple definitions，2019 年 7 月作为缺陷报告接受，同时把规则 3 违约的后果由“行为未定义”改为“ill-formed，无需诊断”
- C++ standard (draft)，段号按 C++20（N4861），现行草案的编号有变：
  - [lex.separate](https://eel.is/c++draft/lex.separate)：/1 的注，程序不必一次翻译完
  - [basic.link](https://eel.is/c++draft/basic.link)：/2 外部链接、内部链接、无链接各自能指到哪
  - [basic.def.odr](https://eel.is/c++draft/basic.def.odr)：/1 规则 1；/10 规则 2（被 odr-use 的非 inline 函数和变量恰有一个定义，无需诊断）；/11 inline 函数和变量的定义要可达；/13 允许多处定义的清单和各份要满足的要求；/14 如同只有一个实体；/15 不满足时 ill-formed
  - [dcl.inline](https://eel.is/c++draft/dcl.inline)：/2 内联替换只是倾向、其他规则仍须遵守；/6 的注：inline 函数和变量的地址、`static` 局部变量、类型在各 TU 相同
  - [dcl.constexpr](https://eel.is/c++draft/dcl.constexpr)：/1 `constexpr` 函数和静态数据成员隐含 inline
  - [intro.compliance](https://eel.is/c++draft/intro.compliance)：/2 的第三条，违反无需诊断的规则时，标准对实现不再有要求
  - [diff.cpp03.temp](https://eel.is/c++draft/diff.cpp03.temp)：移除 `export`
  - 版本差异（N3337 = C++11，N4659 = C++17，现行草案 2026-11 取）：N3337 [basic.def.odr]/3 规则 2、/5 允许多处定义的清单（没有 inline 变量，末尾写“行为未定义”）；N4659 /6 清单加上 inline 变量，仍写“行为未定义”；现行草案 /1 definable item、/12 至少一个定义、/16 非 inline 非模板的函数或变量有多处定义则 ill-formed
- [C++ Core Guidelines](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines)：[SF.2](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#rs-inline) A header file must not contain object definitions or non-inline function definitions；[SF.8](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#rs-guards) Use `#include` guards for all header files
- cppreference（其余页面）：[Scope](https://en.cppreference.com/w/cpp/language/scope)，[Storage class specifiers](https://en.cppreference.com/w/cpp/language/storage_duration)（链接与存储期），[Namespaces](https://en.cppreference.com/w/cpp/language/namespace)，[Language linkage](https://en.cppreference.com/w/cpp/language/language_linkage)
- Bjarne Stroustrup，[C++ Style and Technique FAQ](https://www.stroustrup.com/bs_faq2.html#in-class)：每个对象有唯一的定义
- 提案：[P1787R6](https://wg21.link/P1787R6)（重写 [basic.scope]，How ii.1）
- 缺陷报告：[CWG 1113](https://cplusplus.github.io/CWG/issues/1113.html)（匿名命名空间里的名字）、[CWG 1686](https://cplusplus.github.io/CWG/issues/1686.html)（`const` 的判据）、[CWG 2387](https://cplusplus.github.io/CWG/issues/2387.html)（变量模板）；生命周期的 CWG 119、2012、2256 见 Note vi
- C++ standard（N3337，C++11 草案），取自本篇初稿的部分按稳定名行内引用：[basic.def]、[dcl.type.cv]、[dcl.stc]、[dcl.link]、[namespace.def]、[namespace.unnamed]、[namespace.udecl]、[namespace.udir]、[cpp.include]、[expr.const.cast]
