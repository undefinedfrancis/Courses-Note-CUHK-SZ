# Lecture 07: Structs, Classes and Templates

> **课程：** CSC3200 — Data Structures and Advanced Programming
> **Lecture：** 07 — Structs, Classes and Templates（结构体、类与模板）
> **主讲：** Jingbang Chen
> **说明：** 本笔记以中文讲解为主，关键术语首次出现时标注 PPT 上的英文原文。
> **承接：** 前六节课把"数据"和"操作"分开写；本节课把二者绑进同一个类型，正式进入面向对象编程（Object-Oriented Programming, OOP）。

---

## 目录

1. [从我们已经认识的 struct 开始](#1-从我们已经认识的-struct-开始)
2. [为什么要 class：控制访问](#2-为什么要-class控制访问)
3. [对象、引用、指针与 this 指针](#3-对象引用指针与-this-指针)
4. [const 成员函数](#4-const-成员函数)
5. [构造函数 Constructors](#5-构造函数-constructors)
6. [析构函数 Destructors 与对象生命周期](#6-析构函数-destructors-与对象生命周期)
7. [资源管理：谁来负责清理](#7-资源管理谁来负责清理)
8. [组合 Composition 与继承 Inheritance](#8-组合-composition-与继承-inheritance)
9. [模板 Templates：一份代码，多种类型](#9-模板-templates一份代码多种类型)
10. [总结：全课知识地图](#10-总结全课知识地图)
11. [高危考点速查清单](#11-高危考点速查清单)
12. [自测题与答案](#12-自测题与答案)

---

## 1. 从我们已经认识的 struct 开始

### 1.1 纯数据的 struct

前六节课里，我们已经多次使用过 struct——`std::pair`（Lecture 2）、`Point`（Lecture 5）、链表节点 `Node`（Lecture 6）。它们的共同点是：**只打包数据，操作它们的函数写在外面**。

```cpp
struct Player { int volume = 50; bool playing = false; };
Player a;
a.volume = 30;
```

`a` 是一个 `Player` 对象（object），此时它的状态是 `volume = 30`、`playing = false`。

### 1.2 给 struct 加上成员函数（Member Functions）

struct 不只能装数据，还能**在类型内部定义对数据的操作**：

```cpp
struct Player {
    int volume = 50;
    bool playing = false;
    void play()  { playing = true; }
    void pause() { playing = false; }
};

Player a;
a.play();
a.pause();
```

**关键理解（教授原话）：** *In `a.play()`, `playing` means the `playing` member of `a`.*

也就是说：成员函数**自动知道"自己属于哪个对象"**。`a.play()` 里的 `playing` 就是 `a.playing`，不需要额外传参。这是 struct 的质变——**同一个类型既定义了数据长什么样，也定义了能对它做什么**。

### 1.3 一个类型，两个对象（One Type, Two Objects）

```cpp
Player a, b;
a.play();         // 只改 a
b.volume = 20;    // 只改 b
a.pause();        // 还是只改 a
```

```
  a                          b
┌──────────────────┐        ┌──────────────────┐
│ volume  = 50     │        │ volume  = 20     │
│ playing = false  │        │ playing = false  │
└──────────────────┘        └──────────────────┘
   独立的数据成员                独立的数据成员
```

> **教授原话：** *The operation is shared; the state belongs to each object.*
> **行为（Behavior）共享，状态（State）各自独立。**

- `play()` 这份**代码只有一份**，写在类型里；
- `a` 和 `b` 各有一份 `volume` / `playing`，互不干扰。

这与 Lecture 5 中"数组类型只有一份、数组元素各是各的"、Lecture 6 中"Node 类型只有一份、每个节点各是各的"是同一思想的升级版。

### 1.4 什么是面向对象编程（OOP）

教授给出的三要素对照表：

| 概念 | 含义 | 本例中 |
|------|------|--------|
| **Type（类型）** | 一个对象**包含什么**、**能做什么** | `Player` |
| **Object（对象）** | 一个带**自己状态**的实例（instance） | `Player a` 和 `Player b` |
| **Behavior（行为）** | 对状态的操作 | `a.play()`、`a.pause()` |

> 💡 你其实早就在用对象接口了：`vector<int> values; values.push_back(7);` ——`vector` 是类型，`values` 是对象，`push_back` 是行为。**标准库本身就是 OOP 的**（Lecture 3）。

### 1.5 只分组数据是不够的（Grouping Data Is Not Enough）

假设设计要求音量必须在 0~100 之间：

```cpp
Player a;
a.volume = 500;   // 合法的 C++，但这是无效的玩家状态！
```

> **教授原话：** *Every caller can currently bypass this rule.*
> **每个调用者都能绕过这条规则。**
> *We need controlled operations, not just related fields.*
> **我们需要"受控的操作"，而不只是"相关的字段"。**

这正是 `class` 登场的原因——如果没人把关，任何代码都能写出 `volume = 500`。

---

## 2. 为什么要 class：控制访问

### 2.1 struct 与 class 的唯一本质区别

```cpp
struct A { int value = 0; };
class  B { int value = 0; };

A a; a.value = 5;   // ✅ struct 默认 public
B b; b.value = 5;   // ❌ class 默认 private → 编译错误
```

> **核心结论（教授原话）：** *The keyword changes default access, not the available features.*
> **关键字只改变"默认访问级别"，不改变可用功能。**

两者能力对照：

| 能力 | `struct` | `class` |
|------|:--------:|:-------:|
| 数据成员 + 成员函数 | ✅ | ✅ |
| 构造函数与析构函数（constructors & destructors） | ✅ | ✅ |
| 继承与模板（inheritance & templates） | ✅ | ✅ |
| **默认成员访问（default member access）** | **public** | **private** |

> 💡 **这是设计惯例（design convention），不是语言限制（language restriction）：**
> - `struct` → 用于"公开分组的数据"（openly grouped data）
> - `class` → 用于"控制自身状态的接口"（an interface that controls its state）
>
> 考试判断题高频考点：**struct 和 class 功能完全相同，只差默认访问权限。**

### 2.2 公有接口，私有状态（Public Interface, Private State）

```cpp
class Player {
private:
    int volume = 50;
    bool playing = false;
public:
    void play()  { playing = true; }
    void pause() { playing = false; }
    bool setVolume(int level);
    int getVolume() const { return volume; }
};

Player a;
a.play();         // ✅ OK
a.volume = 500;   // ❌ 编译错误！volume 是 private
```

**两条规则：**
1. 调用者只能使用 **public 操作**（public operations）；
2. **成员函数可以访问 private 数据**（member functions can access private data）——访问检查以"函数在不在类里"为界，不以"谁调用它"为界。

> 📌 `public:` / `private:` 是**访问标签（access labels）**，可以重复出现多次；之后的所有成员都属于该级别，直到遇到下一个标签。

### 2.3 让对象始终保持有效状态（Keep the Object in a Valid State）

把校验收进唯一的入口：

```cpp
bool setVolume(int level) {
    if (level < 0 || level > 100)
        return false;          // 拒绝非法请求，不碰 volume
    volume = level;
    return true;
}
```

**请求 `volume = 500` 时的流程：**

```
调用者 → a.setVolume(500)
            ↓
     校验 500 ∈ [0, 100]？ → 否
            ↓
     return false，私有状态保持 volume = 30（原有效值不变）
```

非法请求被**拒绝（reject）**，对象**保持之前的有效状态**——这正是封装要保护的东西。

### 2.4 为什么要用对象接口（Why Use an Object Interface）

设想三个调用场景：键盘快捷键、音量滑块、恢复的设置——它们全部汇聚到同一个入口：

```
任意调用源 ──→ setVolume(level) ──→ 校验 → 更新 volume
```

**封装（Encapsulation）的三个好处（教授原话）：**

1. *The rule is implemented **once**, rather than repeated by every caller.*
   规则**只实现一次**，不需要每个调用者重复写；
2. *Each Player keeps **its own** volume and playback state.*
   每个对象维护自己的状态；
3. *Internal details can change while the public operations remain stable.*
   **内部实现可以改，public 接口保持稳定**——日后把 `volume` 换成别的实现，调用者一行都不用改。

> **定义：** *Encapsulation means controlling how state is accessed and changed.*
> **封装 = 控制状态如何被访问、如何被修改。**

### 2.5 Java 与 C++ 的文化差异

| | Java | C++ |
|---|---|---|
| 组织方式 | 以 class 为中心：方法和字段都围绕 class | class 之外还支持**自由函数（free functions）**和**泛型编程（generic programming）** |
| 基本类型 | `int` 等原始类型**不是对象**（primitive values are not objects） | `int` 同样不是 class |

> 💡 Java 强烈面向对象，但也不是"一切皆对象"；**C++ 是多范式（multi-paradigm）语言**——这个结论 Lecture 1 就埋下了伏笔。

---

## 3. 对象、引用、指针与 this 指针

### 3.1 三种调用方式

```cpp
Player a;
Player& r = a;
Player* ptr = &a;

a.play();       // 通过对象调用
r.play();       // 通过对象的引用（另一个名字）调用
ptr->play();    // 通过指向对象的指针调用
```

| 表达式 | 含义 | 来源知识 |
|--------|------|---------|
| `a.play()` | 通过**对象**直接调用 | Lecture 1-2 |
| `r.play()` | 通过**引用**调用 | Lecture 4 |
| `ptr->play()` | 通过**指针**调用（`->` = `(*ptr).`） | Lecture 5 |

> 🔑 **教授原话：** *All three calls operate on `a`. None creates a second `Player`.*
> **三次调用作用于同一个 `a`，都没有创建第二个 Player。**
> 引用是别名、指针存地址——旧知识在对象世界原样适用。

### 3.2 this 指针（The this Pointer）

```cpp
class Player {
    bool playing;
public:
    void play() { this->playing = true; }
};

Player a, b;
a.play();   // this 指向 a
b.play();   // this 指向 b
```

**非静态成员函数（non-static member function）知道是哪个对象接收了调用**——接收者地址就藏在隐藏参数 `this` 里。

- `playing` 和 `this->playing` **指的是同一个成员**：`playing` 是简写，编译器自动补成 `this->playing`；
- `a.play()` 等价于 `a.play(&a)`（概念上），`b.play()` 同理。

**`this` 最常见的用途：参数与成员同名时消除歧义（disambiguation）：**

```cpp
void setVolume(int volume) {              // 参数叫 volume
    this->volume = volume;                // this->volume = 成员；volume = 参数
}
```

> 📌 `this` 的类型：普通成员函数内是 `T*`；**const 成员函数内是 `const T*`**（下一节讲）。

### 3.3 一个类型安全细节：`this` 为什么"特别有用"

不写 `this->` 时，编译器按作用域查找规则解析名字：**局部变量/参数优先于成员**。所以同名时裸写 `volume` 拿到的是参数，`this->volume` 才是成员。**养成同名参数必加 `this->` 的习惯**，可读性也更好。

---

## 4. const 成员函数

### 4.1 定义与规则

```cpp
class Player {
public:
    int getVolume() const { return volume; }   // 尾部的 const
};

Player a;
const Player& view = a;
cout << view.getVolume();   // ✅ OK
view.play();                // ❌ 编译错误（play 不是 const 成员函数）
```

**三条规则：**

1. **尾部的 `const` 描述"接收调用的对象"**（*The trailing const describes the object receiving the call*）——承诺"这个函数不修改对象的状态"；
2. `const Player&` 给出**只读访问且不复制对象**（*read-only access without copying the object*）——这是 Lecture 4 `const T&` 参数在成员函数上的对应形态；
3. **const 对象只能调用 const 成员函数。**

### 4.2 记法总结

| 写法 | 读法 | 含义 |
|------|------|------|
| `int getVolume() const;` | "getVolume 是**只读**成员函数" | 内部 `this` 是 `const Player*` |
| `const Player& view` | "view 是 Player 的**只读**引用" | 通过 view 不能调非 const 函数 |

> 💡 **命名习惯（设计约定）：**
> - **读取状态**的成员函数（getter/观察器 observer）→ 加 `const`
> - **修改状态**的成员函数（setter/修改器 mutator）→ 不加 `const`
>
> ⚠️ **考试易错**：`getVolume()` 忘标 `const`，则 `const Player& view` 上调用它会**编译失败**——这是最常见的 const 漏标场景。

---

## 5. 构造函数 Constructors

### 5.1 什么是构造函数

**定义：** *A constructor establishes the initial state when an object is created.*
**构造函数在对象创建时建立初始状态。**

```cpp
class Player {
    int volume;
    bool playing;
public:
    Player() : volume(50), playing(false) {}                 // 默认构造
    Player(int level) : volume(50), playing(false) {         // 带参构造
        setVolume(level);
    }
    // 其他成员函数不变……
};

Player a;       // 初始 volume = 50
Player b(30);   // 初始 volume = 30
```

**三条语法规则（教授强调）：**
1. **与类同名**（Same name as the class）——`Player` 的构造函数就叫 `Player`；
2. **没有返回类型，连 `void` 都没有**（*no return type, not even `void`*）；
3. 对象创建时**自动调用**——你不能像普通函数那样手动"再调一次构造"。

### 5.2 成员初始化列表（The Member Initializer List）

```cpp
Player(int level) : volume(50), playing(false) {
    setVolume(level);
}
//     ↑ 初始化列表（冒号开头）      ↑ 构造函数体
```

| 部分 | 执行时机 | 职责 |
|------|---------|------|
| `: volume(50), playing(false)` | **函数体之前**（Before the body） | **初始化（initialize）** 成员 |
| `{ setVolume(level); }` | 之后（In the body） | **校验并应用请求**（validate and apply） |

**两条关键规则：**

1. ***Initialization and later assignment are different operations.***
   **初始化和后来的赋值是两种不同的操作**——初始化列表是"生而如此"，函数体里的 `volume = x` 是"先出生再改"；
2. ***Members are initialized in their declaration order, not their order after the colon.***
   **成员按"声明顺序"初始化，而不是按冒号后的书写顺序！**

```cpp
class Bad {
    int a;
    int b;
public:
    Bad() : b(2), a(1) {}   // 实际顺序仍是 先 a 后 b（按声明顺序）
};
```

> ⚠️ **考试重点**：写初始化列表时**按成员声明顺序排列**，否则读代码的人（和你自己）会被误导。

### 5.3 构造的完整过程（Construction Step by Step）

`Player b(30);` 到底发生了什么？

| 阶段 | 动作 | b 的状态 |
|------|------|---------|
| ① 初始化列表 | `volume = 50`，`playing = false` | volume=50（合法值起步） |
| ② 构造函数体 | `setVolume(30)` → 校验通过 → `volume = 30` | volume=30 |
| ③ 构造完成 | 调用者开始使用 b | ✅ 有效状态 |

**一个巧妙的防御性设计**——`Player c(500)` 时：
- 初始化列表先给 `volume = 50`（**永远从合法值起步**）；
- 函数体 `setVolume(500)` **拒绝非法请求**，volume 保持 50。

> 💡 **对象在任何时刻都是有效状态**——连"构造一个非法对象"这条路都被堵死了。这就是把校验放进唯一入口的回报。

### 5.4 默认构造与重载构造（Default and Overloaded Constructors）

| 声明 | 选用的构造函数 | 初始 volume |
|------|--------------|------------|
| `Player a;` | `Player()` | 50 |
| `Player b(30);` | `Player(int)` | 30 |
| `Player c(500);` | `Player(int)` | 50（500 被拒绝） |

> ⚠️ **教授原话：** *If we declare only `Player(int)`, the compiler does **not** also invent `Player()`.*
> **如果你只写了带参构造，编译器不会"顺手"再生成无参构造！**

此时 `Player a;` 会**编译错误**（找不到无参构造）。三种修法：

```cpp
Player() = default;          // 方式1：显式要求编译器生成默认构造
Player() : volume(50), playing(false) {}   // 方式2：手写
// 或者改为带默认参数的构造：Player(int level = 50);
```

> 📌 这与 Lecture 4 的**函数重载（overloading）**规则一脉相承：**自己写了构造，编译器自动生成的默认版本就被"抑制"了**。

---

## 6. 析构函数 Destructors 与对象生命周期

### 6.1 Tracer 示例：让生命周期"看得见"

```cpp
class Tracer {
    string name;
public:
    Tracer(string s) : name(s) { cout << "Construct " << name << '\n'; }
    ~Tracer()                  { cout << "Destroy "   << name << '\n'; }
};
```

> 📌 **`~Tracer()` 就是析构函数（destructor）：没有返回类型，没有参数。**
> `~` 在这里读作 "de-structor"——构造的逆操作。

### 6.2 单个对象的生命周期（One Object's Lifetime）

```cpp
{
    Tracer a("a");
    cout << "Use a\n";
}   // 离开作用域
```

**输出：**
```
Construct a
Use a
Destroy a
```

| 时间点 | a 的状态 |
|--------|---------|
| 进入 `{` | 不存在 |
| `Tracer a("a")` | **存活**（构造函数运行） |
| `Use a` | 存活 |
| 离开 `}` | **不再存活**（析构函数自动运行） |

> *Leaving the scope invokes `~Tracer()` automatically.*
> **作用域退出自动触发析构**——这就是 Lecture 5"自动生命周期（automatic lifetime）"在 class 上的具体化。

### 6.3 嵌套作用域（Nested Scopes）：先死后生的逆序规则

```cpp
{
    Tracer a("a");
    {
        Tracer b("b");
    }
}
```

**输出：**
```
Construct a
Construct b
Destroy b      ← 内层作用域先结束，b 先死
Destroy a      ← 外层作用域结束，a 后死
```

> 💡 **析构顺序 = 构造顺序的逆序（LIFO，后进先出）。** 这条规律在"多对象""多成员""继承层次"里反复出现，务必记住。

### 6.4 局部对象 vs 动态对象（Local and Dynamic Objects）

```cpp
// 局部对象：作用域结束自动析构
{
    Tracer a("a");
}   // ← 析构函数在这里运行

// 动态对象：必须手动 delete
Tracer* p = new Tracer("x");
// ... 使用对象 ...
delete p;   // ← 析构函数运行，然后存储被释放
```

> ⚠️ **教授原话：** *A pointer going out of scope does not delete the object it points to.*
> **指针离开作用域，并不会删除它指向的对象。**
>
> 这正是 Lecture 5 讲过的**内存泄漏（memory leak）**。Lecture 6 的 `clearList` 手动 `delete` 每个节点——那是"还没有 RAII 时的原始做法"。

### 6.5 总要手写构造/析构吗？（Do We Always Write These Functions?）

```cpp
struct Point { int x = 0; int y = 0; };
Point p;   // 不需要手写任何构造/析构
```

- *The compiler can provide special member functions when the language rules allow.*
  语言规则允许时，**编译器自动生成**构造/析构（对 `Point` 这种纯数据类型，默认版本就是"逐成员初始化/无事可做"）；
- **什么时候需要手写**：初始化需要特殊行为（校验、分配资源），或清理需要特殊行为（释放资源）；
- 📌 ***Construction and destruction apply to `struct` objects too!***
  **struct 对象同样有构造和析构**——只是通常用默认的。

---

## 7. 资源管理：谁来负责清理

### 7.1 成员自己管理资源（Members Can Manage Their Own Resources）

```cpp
class Playlist {
    vector<string> songs;
public:
    void add(const string& song) { songs.push_back(song); }
};

Playlist a;
a.add("Asphodelus");
Playlist b = a;    // 拷贝
```

**三个关键结论（RAII 的胜利）：**

1. *Copying the vector copies its strings into **independent storage**.*
   拷贝 vector = 把字符串拷进**独立存储**（Lecture 1 的值语义）；
2. *When a Playlist is destroyed, its vector member **cleans up automatically**.*
   Playlist 析构时，vector 成员**自动清理**它的元素存储；
3. ***Playlist needs no hand-written destructor or copy operation.***
   **Playlist 根本不需要手写析构函数和拷贝操作！**

> 🔑 **这就是 RAII 的精髓（Lecture 5 §4.10 的回响）：让成员（vector）替你管理内存，你的 class 就几乎不写清理代码。** 资源管理被"下沉"到了最擅长它的类型里。

### 7.2 当对象拥有原始分配（When an Object Owns a Raw Allocation）

```cpp
class Buffer {
    int* data;
public:
    Buffer(int count) : data(new int[count]{}) {}   // 构造 = 获取资源
    ~Buffer() { delete[] data; }                     // 析构 = 释放资源

    Buffer(const Buffer&) = delete;               // 禁止拷贝构造
    Buffer& operator=(const Buffer&) = delete;    // 禁止拷贝赋值
};
```

> 💡 *Construction acquires the storage; destruction releases it.*
> **构造获取资源（acquire），析构释放资源（release）**——这正是 **RAII（Resource Acquisition Is Initialization，资源获取即初始化）** 名字的由来。

后两行为什么必须 `= delete`？看下一节。

### 7.3 为什么要禁止拷贝？（Why Disable Copying?）

假设删掉那两行：

```cpp
Buffer a(3);
Buffer b = a;   // 假设的默认拷贝
```

**默认拷贝是浅拷贝（shallow copy）——拷贝指针的地址值，不拷贝分配的数组本身：**

```
  a.data                    b.data
    ↓                         ↓
    └─────────┐   ┌───────────┘
              ↓   ↓
        ┌──────────────┐
        │   一个 int[3] │   ← 只有一份分配！
        └──────────────┘

后果：两个 ~Buffer() 都执行 delete[] → Double Free（双重释放）
```

- *Copying a pointer copies its address, not the allocated elements.*
  **拷贝指针拷的是地址，不是分配的元素**；
- *Both destructors would try to release the same allocation: **undefined behavior**.*
  **两个析构函数会试图释放同一份分配：未定义行为。**

> ⚠️ 这就是 Lecture 5 §4.8 的**双重释放（Double Delete）**灾难——只不过这次的雷是**编译器的默认拷贝**替你埋的。

### 7.4 让拷贝策略显式（Make the Copy Policy Explicit）

```cpp
Buffer(const Buffer&) = delete;              // 禁止拷贝构造
Buffer& operator=(const Buffer&) = delete;   // 禁止拷贝赋值

Buffer a(3);
Buffer b = a;        // ❌ 错误：copy construction 被禁用
Buffer c(5);
c = a;               // ❌ 错误：copy assignment 被禁用
Buffer& r = a;       // ✅ OK：只是 a 的另一个名字，不涉及拷贝
```

> ⚠️ **`= delete` 是"禁用这个函数"，不是"释放内存"（It does not free memory）。**
> 这是 C++11 的**显式删除（deleted function）**——比"注释掉/干脆不声明"给出的报错信息清晰得多。

**三种拷贝行为对照（串联 Lecture 1 与 5）：**

| 类型 | 默认拷贝行为 | 安全吗 | 处理方式 |
|------|------------|:---:|---------|
| `vector<int>` | 深拷贝（值语义） | ✅ | 直接用 |
| `Player`（纯数据） | 逐成员拷贝 | ✅ | 直接用 |
| `Buffer`（拥有 `int*`） | 浅拷贝地址 | ❌ Double Free | **`= delete` 或自己写深拷贝** |

> 📌 **一句话总结（教授原话）：**
> *Independent copies need a copying strategy; resource-owning members such as `vector` often provide it for us.*
> **独立拷贝需要有拷贝策略**——vector 这类资源管理型成员自带策略，原始分配则要你自己二选一：**写深拷贝，或禁止拷贝。**

---

## 8. 组合 Composition 与继承 Inheritance

### 8.1 组合：对象作为成员（Composition: Objects as Members）

```cpp
class MusicApp {
    Player player;
    Playlist playlist;
public:
    void start() { player.play(); }
};
```

```
MusicApp 对象
├── Player player       （内嵌对象）
└── Playlist playlist   （内嵌对象）
```

> 💡 *The containing object brings its member objects into and out of existence.*
> **包含对象的生死，决定成员对象的生死**——MusicApp 析构时，`player` 和 `playlist` 自动跟着析构，完全不需要手动管理。

### 8.2 成员的构造与析构顺序（Construction and Destruction of Members）

```cpp
class Session {
    Tracer first;
    Tracer second;
public:
    Session() : first("first"), second("second") {
        cout << "Session body\n";
    }
    ~Session() { cout << "Session cleanup\n"; }
};

{ Session s; }
```

**完整输出：**
```
Construct first        ← ① 先构造成员 first
Construct second       ← ② 再构造成员 second（按声明顺序）
Session body           ← ③ 最后运行构造函数体
Session cleanup        ← ④ 先运行析构函数体
Destroy second         ← ⑤ 再逆序析构成员 second
Destroy first          ← ⑥ 最后析构成员 first
```

**完整成员生命周期顺序（The Complete Member Lifetime Order）：**

| 时机 | 动作 | 顺序口诀 |
|------|------|---------|
| 创建时 | 构造成员 → 运行构造函数体 | **"声明顺序进"** |
| 销毁时 | 运行析构函数体 → 逆序析构成员 | **"逆序出"** |

> 🔑 **函数体永远夹在中间：构造时最后跑，析构时最先跑。**
> 这与 §5.2 初始化列表"按声明顺序初始化"是同一条规则的两次出现——**成员声明顺序是一切的基准**。

### 8.3 继承：扩展现有类型（Inheritance: Extend an Existing Type）

```cpp
class AlarmPlayer : public Player {
public:
    void ring() { setVolume(100); play(); }
};

AlarmPlayer alarm;
alarm.ring();
alarm.pause();   // 继承来的 public 操作（Inherited public operation）
```

- `AlarmPlayer` 是**派生类（derived class）**，`Player` 是**基类（base class）**；
- `AlarmPlayer` **是一个（is-a）带额外 `ring()` 操作的 Player**；
- *The derived class builds on the base class's interface.*
  **派生类在基类的接口之上构建**——`alarm` 同时拥有 `ring()`（自己的）和 `pause()`（继承的）。

### 8.4 AlarmPlayer 对象里面有什么？

```
AlarmPlayer 对象
├── Player 基类部分（base part）
│   ├── volume    （Player 中是 private）
│   └── playing   （Player 中是 private）
└── 追加行为 ring()
```

**在 `AlarmPlayer::ring()` 里逐条检查：**

| 语句 | 允许吗？ | 原因 |
|------|:---:|------|
| `setVolume(100);` | ✅ | Player 的 **public** 成员函数 |
| `play();` | ✅ | Player 的 **public** 成员函数 |
| `volume = 100;` | ❌ | `Player::volume` 是 **private** |

> 🔑 **教授原话：** *The base data exists in the object, but `private` does not become public through inheritance.*
> **基类数据确实存在于对象中，但 `private` 不会因为继承变成 `public`！**
>
> 派生类能访问基类的 **public 和 protected** 成员，**永远碰不到 private**——**封装不被继承破坏**。这是考试的高频判断点。

### 8.5 继承也适用于 struct（Inheritance Works with struct Too）

```cpp
struct A : Player {};              // public 继承（struct 默认 public）
class  B : Player {};              // private 继承（class 默认 private）
class  C : public Player {};       // 显式 public
```

| 继承写法 | 默认继承方式 |
|---------|:---:|
| `struct X : Y` | **public** |
| `class X : Y` | **private** |
| `class X : public Y` | public（**推荐显式写出**） |

> 💡 *Write `public` explicitly when you intend this public "is-a" relationship.*
> *Constructors, destructors and inheritance are **not exclusive to class**.*
>
> **构造、析构、继承都不是 class 专属**——struct 全都能用。但为了清晰，**只要想表达 "is-a" 关系，就显式写 `public`**。

### 8.6 派生类的构造（Construction of an AlarmPlayer）

```cpp
class AlarmPlayer : public Player {
public:
    AlarmPlayer() : Player(30) {
        // 执行到这里时，Player 基类部分已经构造完毕，volume = 30
    }
};
```

**过程与析构：**

1. **基类部分先构造**（调用 `Player(30)` → volume = 30）；
2. 然后**派生类构造函数体**运行；
3. 析构时**完全逆序**：派生类析构函数体 → 派生成员 → **基类部分最后析构**。

> *The base part is ready before the derived constructor body runs.*
> **基类部分在派生构造函数体运行之前就已就绪。**

> 📌 这与 §8.2 成员的顺序**完全同构**——继承本质上是一种特殊的"包含"（对象里包着一个基类子对象），顺序规则一致：**被包含的先构造、后析构**。

### 8.7 组合还是继承？（Composition or Inheritance?）

| 关系 | 含义 | 例子 | 写法 |
|------|------|------|------|
| **has-a**（组合） | 把另一个对象作为**成员** | MusicApp **has a** Player | `class MusicApp { Player player; };` |
| **is-a**（继承） | **暴露并扩展**基类接口 | AlarmPlayer **is a** Player | `class AlarmPlayer : public Player {};` |

> ⚠️ **教授警告：** *Use the relationship that matches the design — **not inheritance simply to reuse a few lines**.*
> **选择符合设计的关系，不要仅仅为了复用几行代码就滥用继承！**
>
> 判断口诀：能用"是（is-a）"造句 → 继承；只能用"有（has-a）"造句 → 组合。
> （例：`Dog is a Animal` ✅；`Car is a Engine` ❌、`Car has a Engine` ✅）

### 8.8 类外定义成员函数（Member Definitions Outside the Class）

```cpp
// ① 类内只写声明（Declaration）
class Player {
    int volume = 50;
public:
    int getVolume() const;
};

// ② 类外写定义（Definition）
int Player::getVolume() const { return volume; }
```

> 💡 **`Player::` 表明这是 Player 的成员函数，不是自由函数**（*not a free function*）。
>
> **为什么要分开写？** 类内放声明（简洁、便于阅读），实现放外面（可以放到别的编译单元）——这是工程组织手段，也是下一节"模板定义必须可见"的铺垫。

---

## 9. 模板 Templates：一份代码，多种类型

### 9.1 函数模板（Function Templates）

**问题**：同一段 swap 逻辑，int 一份、string 一份，难道要写两遍？

```cpp
template <typename T>
void swapValues(T& a, T& b) {
    T saved = a;
    a = b;
    b = saved;
}

int x = 3, y = 8;
swapValues(x, y);              // T = int

string a = "left", b = "right";
swapValues(a, b);              // T = string
```

- `template <typename T>` 声明**类型参数（type parameter）** `T`——这就是 `vector<int>` 里那个东西的原理；
- **参数用 `T&`**：swap 必须修改原对象（Lecture 4 引用参数的直接应用）；
- *The compiler instantiates the function for the types used.*
  **编译器为实际用到的类型各生成一份函数**（模板实例化 instantiation）。

### 9.2 模板参数推导（Template Argument Deduction）

| 实参类型 | 推导出的 `T` | 结果 |
|---------|----------|------|
| `int; int` | `int` | ✅ 正常工作 |
| `string; string` | `string` | ✅ 正常工作 |
| `int; double` | **冲突** | ❌ 编译错误 |

**三条规则：**

1. *Deduction happens at compile time — not by watching later operations.*
   **推导发生在编译期**，靠的是**实参类型**本身，不看你后续怎么用它；
2. 两个参数必须能推导出**同一个 T**，否则冲突报错；
3. *T must support the copying and assignment used in the function body.*
   **T 必须支持函数体里用到的操作**（拷贝、赋值）——模板不检查"看起来像不像"，只检查"能不能编译"。

### 9.3 模板是有要求的（Templates Still Have Requirements）

```cpp
template <typename T>
T larger(T a, T b) { return a < b ? b : a; }
```

| 调用 | 结果 | 说明 |
|------|------|------|
| `larger(2, 7)` | `7` ✅ | 推导 `T = int` |
| `larger(2, 3.5)` | ❌ 编译错误 | 推导冲突：int vs double |
| `larger<double>(2, 3.5)` | `3.5` ✅ | **显式指定 `T = double`**，两个参数都按 double 处理 |
| `larger(p, q)`（两个 Player） | ❌ 编译错误 | **Player 没有定义 `<` 运算** |

> ⚠️ **教授原话：** *A template does not invent the operations a type is missing.*
> **模板不会凭空发明类型缺少的操作！**
>
> **两种指定 T 的方式：**
> - **隐式推导**：`larger(2, 3.5)` ——编译器自己猜，猜不出来就报错；
> - **显式指定**：`larger<double>(2, 3.5)` ——你告诉编译器 `T = double`（尖括号直接跟在模板名后面）。
>
> 📌 这与 Lecture 4 的**函数重载按参数选择**一脉相承——只是模板是**按类型生成代码**。

### 9.4 类模板（Class Templates）

```cpp
template <typename T>
class Box {
    T value;
public:
    Box(const T& initial) : value(initial) {}
    T get() const { return value; }
    void set(const T& next) { value = next; }
};

Box<int>    score(10);
Box<string> word("hello");
```

- `Box<int>` 和 `Box<string>` 是**完全不同的两个类型**（各自实例化一份）；
- *This is the same type-parameter idea you have used with `vector`.*
  **这就是你一直在用的 `vector<int>` 的背后原理**——Lecture 3 的知识在这里闭环。

### 9.5 泛型链表节点（A Generic Node）

```cpp
template <typename T>
struct Node {
    T value;
    Node<T>* next = nullptr;
};

Node<int>    a{10};
Node<string> b{"song"};
```

| 类型 | 存储值 | 链接类型 |
|------|--------|---------|
| `Node<int>` | `int` | `Node<int>*` |
| `Node<string>` | `string` | `Node<string>*` |

> 💡 *Change the stored value type; keep the same node structure.*
> **只换存储值的类型，链表结构一模一样。**
>
> 📌 **对比 Lecture 6**：当时的 `struct Node { int value; ... }` 只能存 int；有了模板，**同一份节点代码支持任意类型**——这就是"数据结构 + 泛型"的真正形态。

### 9.6 模板定义应该放在哪里？（Where Template Definitions Go）

**推荐的文件结构：**

```
Box.hpp                         main.cpp
├── template <typename T>       ├── #include "Box.hpp"
│   class Box {                 ├── ...
│       // 完整定义 + 成员函数体  ├── Box<int> score(10);
│   };                          │
```

> ⚠️ **教授原话：** *The compiler normally needs the definition where it instantiates a template.*
> **编译器需要在"实例化点"看到模板的完整定义**（只有声明不够——因为要为具体类型当场生成代码）。
>
> **做法**：模板定义（含成员函数体）放**头文件（header）**或同一个源文件，用 `#include` 引入使用点。
>
> 📌 **这解释了为什么 `<vector>`、`<string>` 都是头文件**——标准库的模板全部定义在头文件里。这也解释了为什么**模板没有"独立编译好的实现"可以链接**。

---

## 10. 总结：全课知识地图

### 教授的总结（Summary 原文 + 中文）

> *Both `struct` and `class` define types with **state and behavior**.*
> **struct 和 class 都定义了带"状态 + 行为"的类型。**
>
> *Access control **protects the interface**; construction and destruction **organize an object's lifetime**.*
> **访问控制保护接口；构造与析构组织对象的生命周期。**
>
> *Composition **combines** objects; inheritance **extends** a type.*
> **组合把对象拼起来；继承把类型扩展开。**
>
> *Templates **reuse a design** with different types, while the compiler **still checks** the required operations.*
> **模板让一份设计服务多种类型，而编译器仍然检查所需操作。**

### 四层递进结构

```
① struct（分组数据 + 成员函数）
        ↓ 问题：外部代码能绕过规则
② class（public / private 访问控制 → 封装）
        ↓ 问题：对象如何获得初始状态、如何清理
③ 构造 / 析构（生命周期管理 → RAII）
        ↓ 问题：如何复用设计
④ 组合（has-a）/ 继承（is-a）/ 模板（多类型复用）
```

### 与前六节课的完整串联

| 本课概念 | 前置知识 | 关键连接 |
|---------|---------|---------|
| 成员函数自动知道 `this` | L4 引用与指针 | `this` 就是 `T*`，接收者藏在隐藏参数里 |
| `const` 成员函数 | L4 `const T&` 参数 | 尾部 const 约束的是**接收调用的对象** |
| 构造/析构的自动时机 | L5 自动生命周期 | 作用域退出触发 `~T()`；LIFO 逆序 |
| `Buffer` 禁止拷贝 | L5 Double Free | **默认浅拷贝 = 编译器埋雷** → `= delete` |
| 成员是 vector 就不用写析构 | L3 vector + L5 RAII | **RAII 让 class 几乎免费** |
| 组合的构造顺序 | L5/L6 对象生命周期 | "声明顺序进、逆序出、函数体在中间" |
| `Node<T>` 泛型节点 | L6 链表 | 一份模板代码支持所有类型 |
| `vector<int>` 类模板 | L3 标准库 | L3 用它，L7 揭示它的原理 |
| 模板按类型生成 | L4 函数重载 | 都是"编译期选择"，模板按类型选 |

---

## 11. 高危考点速查清单

| # | 考点 | 常见错误 |
|:---:|------|---------|
| 1 | struct vs class | **只差默认访问**（public vs private），其余功能（构造/析构/继承/模板）**完全相同** |
| 2 | private 不因继承变 public | 派生类**碰不到**基类 private 成员（哪怕数据就在对象里） |
| 3 | 成员初始化顺序 | **按声明顺序**，不是冒号后书写顺序 |
| 4 | 构造函数识别 | 与类同名、**无返回类型（连 void 都没有）** |
| 5 | 有 `Player(int)` 就没有 `Player()` | 编译器**不会**自动补默认构造 → `Player a;` 报错 |
| 6 | const 成员函数 | 尾部 const 约束 `this`；**const 对象只能调 const 成员函数** |
| 7 | 析构顺序 | **逆构造序（LIFO）**；成员"声明顺序进、逆序出、函数体在中间" |
| 8 | 指针出作用域 ≠ 删除对象 | 仍是 L5 内存泄漏；`new` 必须配 `delete` |
| 9 | 默认拷贝 + 裸指针成员 | 浅拷贝 → **Double Free（L5 灾难）** → 二选一：深拷贝或 `= delete` |
| 10 | `= delete` 的含义 | **禁用该函数**，不是"释放内存" |
| 11 | 继承默认访问 | `struct X : Y` = public；`class X : Y` = private；**想表达 is-a 就显式写 public** |
| 12 | has-a vs is-a | 组合存成员，继承扩展接口；**别为复用几行代码滥用继承** |
| 13 | 模板不发明操作 | `Player` 没有 `<` → `larger(p,q)` **编译错误**，无解（除非重载 `<`） |
| 14 | 模板推导冲突 | `larger(2, 3.5)` 报错；用 `larger<double>(2, 3.5)` 显式指定 |
| 15 | 模板定义位置 | 必须在**实例化点可见** → 放**头文件**或同源文件 |

---

## 12. 自测题与答案

**Q1**：`class A { int x; };` 和 `struct B { int x; };`，除了默认访问权限还有什么区别？

**Q2**：`Player(int level) : volume(50), playing(false) {...}` 中，初始化列表和函数体谁先执行？成员初始化按什么顺序？

**Q3**：只声明了 `Player(int)` 后，`Player a;` 能编译吗？为什么？怎么修？

**Q4**：`const Player& view = a;` 下 `view.getVolume();` 成功但 `view.play();` 失败——为什么？

**Q5**：`Buffer a(3); Buffer b = a;` 如果不禁用拷贝，运行时会发生什么？对应 Lecture 5 的哪个灾难？

**Q6**：`AlarmPlayer::ring()` 里写 `volume = 100;` 为什么不行？

**Q7**：`larger(p, q)`（两个 Player）为什么编译错误？能用 `larger<double>` 这种方式修吗？

**Q8**：模板的定义为什么不能像普通函数那样放 `.cpp` 里单独编译？

**Q9**：给 Session 的完整输出排序：`Session body`、`Destroy first`、`Construct second`、`Session cleanup`、`Construct first`、`Destroy second`。

<details>
<summary>点击展开答案</summary>

**A1**：**没有其他区别。** 两者都定义 class type，成员函数、构造析构、继承、模板全都支持，唯一差别是默认成员访问（struct → public，class → private）。

**A2**：**初始化列表先执行**（函数体之前）。成员按**声明顺序（declaration order）**初始化，与冒号后的书写顺序无关——所以列表要按声明顺序写。

**A3**：**不能编译。** 声明 `Player(int)` 后，编译器**不会**再生成 `Player()`；`Player a;` 需要无参构造却找不到。修法：补 `Player() = default;`、手写 `Player()`，或给参数默认值 `Player(int level = 50)`。

**A4**：`getVolume()` 标了**尾部 const**（只读成员函数），`play()` 没标（会改 `playing`）。`view` 是 `const Player&`——**const 对象只能调用 const 成员函数**，`view.play()` 会修改 const 对象 → 编译错误。

**A5**：默认拷贝是**浅拷贝**，`b.data` 与 `a.data` 指向**同一块** `new int[3]`。两个 `~Buffer()` 各执行一次 `delete[]` → **Double Free（双重释放，Lecture 5 §4.8 的灾难）**，未定义行为。

**A6**：`volume` 在 `Player` 中是 **private**；**private 不因继承变成 public**——`AlarmPlayer` 即使"拥有"这份数据也无权直接访问。必须走 public 的 `setVolume(100)`。

**A7**：**模板不会发明类型缺少的操作——`Player` 没有定义 `<`** → 编译错误。**不能**用 `larger<double>` 修（那只是换 T 的类型，改变不了 Player 没有 `<` 的事实）；正确修法是给 `Player` 重载 `operator<`，或改写成接受比较函数（如 L4 的 lambda 比较器）的版本。

**A8**：编译器在**实例化点**需要看到模板的**完整定义**——它要为具体类型当场生成代码，必须知道函数体/类体。普通函数只需声明即可链接到"已编译好的实现"；**模板没有预先编译好的实现可链接**，所以定义必须放头文件（或同一源文件）随 `#include` 展开。

**A9**：正确顺序（与 §8.2 输出一致）：
```
Construct first
Construct second
Session body
Session cleanup
Destroy second
Destroy first
```
口诀：**成员声明顺序进 → 构造函数体 → 析构函数体 → 成员逆序出。**
</details>

---

## 附录：配套阅读

- **Lecture 3 笔记**：`Lecture-03-Standard-Library.md`（vector = 类模板的使用者视角）
- **Lecture 5 笔记**：`Lecture-05-Arrays-Pointers-Memory.md`（RAII、Double Free、生命周期）
- **Lecture 6 笔记**：`Lecture-06-Linked-Lists.md`（Node 结构 → 本课 `Node<T>` 的前身）

