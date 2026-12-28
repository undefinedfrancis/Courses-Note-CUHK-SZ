---
title: "CSC3200 · L07｜Structs, Classes and Templates：从对象封装到泛型"
course: CSC3200
lecture: 7
source: lecture-07-structs-classes-templates-student.pdf
aliases: ["CSC3200 L7", "Structs Classes Templates"]
tags: [CSC3200, C++, OOP, Encapsulation, RAII, Templates, 类]
---

# L07 · Structs, Classes and Templates｜设计有规则的对象

> [!abstract] 本讲一句话
> **结构体能把数据放在一起；类让数据与合法操作结合；构造和析构控制对象生命周期；模板让同一份逻辑适用于不同类型。** 贯穿所有例子的重点是：如何让程序保持对象的**有效状态（Valid State）**。

> [!info] 阅读说明
> 基于 Lecture 7（**46 页**）。`Pxx` 指对应 PDF 页面；这里采用从“设计问题”导入的引导式教学，并将课堂 `Player`、`Buffer`、`Session`、`Box<T>` 等示例解释到每一步。

## 本讲路线

| 阶段 | 关键问题 | 页码 |
|---|---|---|
| 数据与行为 | 为什么仅用 `struct` 存字段还不够？ | P02–P11 |
| 对象访问 | `.`, `->`, `this`, `const` | P12–P15 |
| 对象出生与消失 | 构造器、初始化列表、析构器 | P16–P24 |
| 资源管理 | 容器成员、浅拷贝与禁用复制 | P26–P29 |
| 对象组合 | Composition、Inheritance、成员构造顺序 | P30–P38 |
| 泛型 | Function/Class Template 与要求 | P39–P44 |

---

## 1. 为什么给数据定义一个类型还不够？（P02–P06）

### 1.1 `struct` 能组织数据

```cpp
struct Player {
    int volume = 50;
    bool playing = false;
};

Player a;
a.volume = 30;
a.playing = true;
```

这种写法使**状态（State）**与对象联系在一起：不同的 Player 保存自己的音量与播放状态。`a` 与 `b` 是两个对象，它们的成员各自独立。

### 1.2 还可以添加成员函数（Member Function，P03）

```cpp
struct Player {
    int volume = 50;
    bool playing = false;

    void play() { playing = true; }
    void pause() { playing = false; }
};
```

调用 `a.play()` 的意思是“让对象 `a` 执行播放操作”，不是独立的全局函数。

### 1.3 为什么 `a.volume=500` 是设计问题？

假设软件要求音量只能处于 `[0,100]`：

```cpp
Player a;
a.volume = 500; // 对上面的 struct 而言，语法上合法；但业务状态不合法
```

这说明**“数据聚合”还没保护好“规则”**。为了让对象不能被任意改成无效状态，我们需要 **封装（Encapsulation）**：隐藏内部状态，只允许通过校验过的操作修改。

---

## 2. `class` vs `struct`：默认可见性，不是能力高低（P07–P11）⭐⭐

### 2.1 两个关键字的主要默认差异

```cpp
struct A { int x=0; }; // 成员默认 public
class B  { int x=0; }; // 成员默认 private
```

`A a; a.x=3;` 合法；`B b; b.x=3;` 不合法。**class 和 struct 本质上都能拥有成员函数、构造器、析构器、继承与模板**，只是默认成员访问和默认继承方式不同。

### 2.2 用 `private` + `public` 维护状态不变量（Invariant）

```cpp
class Player {
private:
    int volume = 50;
    bool playing = false;
public:
    void play() { playing = true; }
    void pause() { playing = false; }

    bool setVolume(int level) {
        if (level < 0 || level > 100) return false;
        volume = level;
        return true;
    }

    int getVolume() const { return volume; }
};
```

调用过程：

```text
Player a → 初始音量 50
setVolume(30) → 合法 → volume=30，返回 true
setVolume(500) → 不合法 → volume 仍为 30，返回 false
```

**状态不变量（Class Invariant）**：一个正常可用的 Player 对象始终满足 $0\le volume\le100$。`private` 的价值在于阻止调用者绕过校验。

> [!tip] 什么是 Public Interface？
> **公开接口（Public Interface）**是其他代码被允许调用的方法；**私有状态（Private State）**是实现细节。接口负责规定“怎么合法使用”，而不是把内部所有字段都暴露出去。

### 2.3 为什么对象仍然能被复制？（P04）

```cpp
Player a;
Player b = a; // 普通情况下得到一个独立的新 Player 对象
b.play();
```

注意：`b` 与 `a` 是两个对象，而 `Player& r=a` 则是对 `a` 的别名。是否允许复制、复制语义是否正确，后面还要看成员是否拥有动态资源。

---

## 3. 对象、引用、指针及 `this`（P12–P15）

### 3.1 同一个对象的三种调用方式

```cpp
Player a;
Player& r = a;
Player* p = &a;

a.play();  // 对象
r.play();  // 引用别名
p->play(); // 指针
```

三个调用都操作同一个 `a`。`p->play()` 相当于 `(*p).play()`，前提是 `p` 确实指向存活的对象。

### 3.2 `this` 指针属于谁？

```cpp
void play() {
    this->playing = true;
}
```

在非静态成员函数中，`this` 表示**收到本次调用的对象的地址**：

- `a.play()` 内，`this` 指向 `a`；
- `b.play()` 内，`this` 指向 `b`。

当函数参数与成员同名时，`this->member` 能消除歧义：

```cpp
void setRawVolume(int volume) {
    this->volume = volume; // 左边是成员；右边是形参
}
```

这里仅用于解释同名语法，**实际 Player 不应暴露绕过范围检查的 setRawVolume**。

### 3.3 成员函数结尾的 `const` 修饰哪个对象？（P15）⭐

```cpp
int getVolume() const { return volume; }
```

结尾的 `const` 表示该函数承诺不通过正常的非 `mutable` 成员访问改变这个对象的可观察状态（简化理解）。

```cpp
Player a;
const Player& view = a;
cout << view.getVolume(); // 合法
// view.play();           // 不合法：通过 const 访问不能调用非 const play()
```

**对比**：

- `const Player&`：参数/引用的只读性；
- `getVolume() const`：成员函数对其接收对象的只读承诺。

---

## 4. 构造器（Constructor）与初始化列表（P16–P19）⭐⭐

### 4.1 为什么构造器的意义不只是“自动运行的函数”？

构造器负责确保新对象一出生就符合规则。

```cpp
class Player {
    int volume;
    bool playing;
public:
    Player() : volume(50), playing(false) {}
    Player(int level) : volume(50), playing(false) {
        setVolume(level);  // 借助已有接口做检查
    }
    bool setVolume(int level) {
        if (level < 0 || level > 100) return false;
        volume = level;
        return true;
    }
    int getVolume() const { return volume; }
};
```

构造器名称和类名相同，**没有返回类型，连 `void` 都不能写**。

### 4.2 课堂追踪：三个 Player 的初始化（P19）

| 代码 | 选中构造器 | 初始音量 | 为什么 |
|---|---|---:|---|
| `Player a;` | `Player()` | 50 | 默认构造器 |
| `Player b(30);` | `Player(int)` | 30 | 通过校验并更新 |
| `Player c(500);` | `Player(int)` | 50 | 500 被拒绝，保留合法默认值 |

`Player b(30)` 具体顺序：

1. 为对象及成员准备存储；
2. 执行成员初始化列表，先令 `volume=50, playing=false`；
3. 进入构造器函数体，执行 `setVolume(30)`；
4. 检查成功后更新为 `30`；
5. 构造结束，对象交给调用者。

### 4.3 成员初始化列表（Member Initializer List）比“在函数体赋值”更早

```cpp
Player(int level) : volume(50), playing(false) {
    setVolume(level);
}
```

`:` 后初始化在构造函数体执行**之前**发生；对于某些成员（例如 `const` 成员、引用成员）必须使用初始化方式。还有一个容易考的顺序问题：

> [!warning] 成员按**声明顺序**初始化，而不是按冒号后列出的书写顺序
> 例如类中先声明 `a` 后声明 `b`，即使初始化列表写 `b(...), a(...)`，实际上仍先初始化 `a`。避免成员间依赖形成错误。

### 4.4 显式构造器会影响默认构造器是否自动生成

若类只定义 `Player(int)`，编译器不会因你没有写 `Player()` 就帮你再生成一个无参构造器。因此 `Player x;` 可能编译失败。根据需要自行声明/定义默认构造器。

---

## 5. 析构器（Destructor）：对象结束时会发生什么？（P20–P24）⭐⭐

### 5.1 用 Tracer 来观察对象寿命

```cpp
class Tracer {
    string name;
public:
    Tracer(string s) : name(s) {
        cout << "Construct " << name << '\n';
    }
    ~Tracer() {
        cout << "Destroy " << name << '\n';
    }
};
```

`~Tracer()` 是析构器，没有参数、没有返回类型。一般情况下，自动存储期对象在离开其作用域时正常析构。

### 5.2 课堂题：两个嵌套作用域的输出（P22）

```cpp
{
    Tracer a("a");
    {
        Tracer b("b");
    }
}
```

逐步：

```text
Construct a     ← 创建外层对象
Construct b     ← 创建内层对象
Destroy b       ← 内层作用域结束
Destroy a       ← 外层作用域结束
```

**要点**：普通局部对象在各自作用域结束时析构，效果常呈现出与创建相反的顺序。

### 5.3 动态分配的对象不同（P23）

```cpp
Tracer* p = new Tracer("a"); // 构造对象
// ...
delete p; // 调用析构器，然后释放存储
```

`p` 自己只是局部指针变量；如果指针离开作用域却没有 `delete p`，目标对象不会因指针消失而自动销毁。这就是 L5 所学**资源所有权（Ownership）**的重要性。

---

## 6. 对象管理资源：为什么 `vector` 成员很省心？（P26–P29）⭐⭐

### 6.1 通过组合优先使用有所有权的标准容器（P26）

```cpp
class Playlist {
    vector<string> songs;
public:
    void add(const string& song) { songs.push_back(song); }
};

Playlist a;
a.add("Asphodelus");
Playlist b = a; // b 的 vector 包含独立元素副本
```

正常复制 `Playlist` 会复制其 `vector` 成员；成员的内存释放又由 `vector` 自动处理。对于这种设计，不需要额外编写自己的 `delete[]`。

### 6.2 自己拿原始指针持有资源，问题就多了

```cpp
class Buffer {
    int* data;
public:
    Buffer(int count) : data(new int[count]{}) {}
    ~Buffer() { delete[] data; }
    Buffer(const Buffer&) = delete;
    Buffer& operator=(const Buffer&) = delete;
};
```

这段代码表达两个规则：

- **构造 → 获得资源（Acquisition）**，**析构 → 释放资源（Release）**；
- 暂时禁止复制，因为默认复制会复制指针地址，不会自动复制整个分配区域。

### 6.3 课堂题：如果把 `=delete` 去掉会怎样？（P28）⭐

```text
Buffer a(3)
  a.data ───┐
            ├──→ 同一块动态 int 数组
Buffer b=a  │
  b.data ───┘
```

默认拷贝可能令 `a.data==b.data`。两个 `Buffer` 各自析构时都会 `delete[]` 同一块存储，造成 **Double Delete（重复释放）**，属于未定义行为。

`Buffer(const Buffer&)=delete` 禁止**复制构造（Copy Construction）**；`Buffer& operator=(const Buffer&)=delete` 禁止**复制赋值（Copy Assignment）**。

> [!important] `= delete` 不是删除资源
> 它是“这个函数不允许被调用”的声明语法。它阻止会出错的复制路径，本身不会执行任何释放操作。

### 6.4 为什么不直接实现深拷贝？

可以，但你必须正确处理分配新数组、复制元素、赋值时原资源释放、异常安全、自我赋值等细节。本课程此处强调先明确**复制策略（Copy Policy）**，普通动态存储优先使用 `std::vector`。

**补充提醒**：带自定义析构器、禁用复制的原始资源类，不应未经设计就假定可安全移动（Move）或随便传值；本讲的 `Buffer` 用作“资源所有权与复制风险”演示。

---

## 7. Composition（组合）与成员生命周期（P30–P32）⭐⭐

### 7.1 “has-a”：音乐 App 拥有 Player 与 Playlist

```cpp
class MusicApp {
    Player player;
    Playlist playlist;
public:
    void start() { player.play(); }
};
```

MusicApp 是一个对象，内部的 `player` 和 `playlist` 也是完整的成员对象。**组合（Composition）**体现“有一个（has-a）”的关系。

### 7.2 成员构造、析构的完整顺序（P31–P32）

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
```

`{ Session s; }` 输出：

```text
Construct first
Construct second
Session body
Session cleanup
Destroy second
Destroy first
```

**为什么是这个顺序？**

1. 初始化成员 `first`；
2. 初始化成员 `second`；
3. 执行 `Session` 构造函数体；
4. 离开作用域先执行 `Session` 析构函数体；
5. 成员按**声明顺序的逆序**逐个销毁。

> [!tip] 口诀
> **成员先出生，外壳后完成；外壳先清理，成员反着退出。**

---

## 8. Inheritance（继承）与 “is-a”（P33–P37）

### 8.1 继承不是简单复制源代码

```cpp
class AlarmPlayer : public Player {
public:
    void ring() {
        setVolume(100);
        play();
    }
};

AlarmPlayer a;
a.ring();
a.pause(); // 继承的公开操作仍可使用
```

**派生类（Derived Class）**对象中包含一个**基类子对象（Base Subobject）**，可使用基类公开的操作。

### 8.2 为什么子类不能直接访问父类 private 成员？

在 `AlarmPlayer::ring()` 中：

- `setVolume(100)`：✅ 公开基类方法；
- `play()`：✅ 公开基类方法；
- `volume=100`：❌ `Player::volume` 是私有成员。

继承并没有破坏基类封装，应该继续通过公开接口维护不变量。

### 8.3 struct/class 继承的默认权限（P35）

```cpp
struct A : Player { };        // 默认 public 继承
class  B : Player { };        // 默认 private 继承
class  C : public Player { }; // 显式 public 继承
```

若确实要表达公开的“is-a”关系，明确写 `public Player` 更清楚。

### 8.4 基类与派生类的寿命（P36）

构造大致顺序：**基类部分 → 派生类成员 → 派生类构造函数体**。

析构的相关顺序反过来：**派生类析构函数体 → 派生类成员销毁 → 基类部分销毁**。

```cpp
class AlarmPlayer : public Player {
public:
    AlarmPlayer() : Player(30) {}
};
```

`Player(30)` 在派生类主体工作之前构造好基类部分。

### 8.5 何时用组合，何时用继承？

| 关系 | 问自己 | 例子 |
|---|---|---|
| Composition（has-a） | X **拥有一个** Y 吗？ | MusicApp 有一个 Player |
| Inheritance（is-a） | X **是一种** Y 吗？ | AlarmPlayer 是特殊 Player |

**不要为了少写几行代码就滥用继承**。一个部件用到了另一个部件的能力，并不意味着两者应该形成父子关系。

### 8.6 类外定义成员函数（P38）

```cpp
class Player {
    int volume = 50;
public:
    int getVolume() const;
};

int Player::getVolume() const {
    return volume;
}
```

`Player::` 使用**作用域解析运算符（Scope Resolution Operator）**，表示该函数是 `Player` 的成员，不是独立的全局函数。`const` 的位置依旧不可省。

---

## 9. 模板（Template）：一份算法、很多类型（P39–P44）⭐⭐

### 9.1 函数模板（Function Template）解决什么重复？

如果想交换两个 `int`、两个 `string`，实际上交换逻辑完全一样：

```cpp
template <typename T>
void swapValues(T& a, T& b) {
    T saved = a;
    a = b;
    b = saved;
}

int x=3, y=8;
swapValues(x,y); // T 推导为 int

string a="left", b="right";
swapValues(a,b); // T 推导为 string
```

`T` 是**类型参数（Type Parameter）**。编译器在实例化（Instantiation）时，为实际类型形成可执行的具体代码。

### 9.2 模板实参推导（Template Argument Deduction）常见失败

```cpp
template <typename T>
T larger(T a, T b) { return a < b ? b : a; }

larger(2,7);            // T = int，返回 7
// larger(2,3.5);      // 两个形参要求同一个 T，却推导出冲突类型
larger<double>(2,3.5); // 显式指定 T=double，返回 3.5
```

**与 `auto` 类似**：模板不是运行时“看值再猜类型”；类型推导和实例化一般在编译期完成。

### 9.3 模板不是万能：类型必须支持代码所用的操作

`swapValues<T>` 要求该类型在相关语义下支持复制与赋值；`larger<T>` 要求能比较 `a<b`。如果把两个没有定义 `<` 比较的 `Player` 传入 `larger`，编译会失败。**泛型不等于没有约束（Type Requirements）**。

### 9.4 类模板（Class Template）让容器保存多种类型

```cpp
template <typename T>
class Box {
    T value;
public:
    Box(const T& initial) : value(initial) {}
    T get() const { return value; }
    void set(const T& next) { value = next; }
};

Box<int> score(10);
Box<string> word("hello");
```

`Box<int>` 和 `Box<string>` 是**不同的实例化类型**。这就是 `vector<int>`、`vector<string>` 等容器声明的基础思路。

### 9.5 用通用节点串起 L6 与 L7（P43）

```cpp
template <typename T>
struct Node {
    T value;
    Node<T>* next = nullptr;
};

Node<int> a{10};
Node<string> b{"song"};
```

节点的结构不变；存储的值类型可以变。`Node<int>*` 与 `Node<string>*` 不可随意互换，因为它们是不同类型的指针。

### 9.6 为什么模板常写在 `.hpp` 中？（P44）

模板通常在实例化处需要看到**定义（Definition）**而不是仅看声明，因此常把模板及成员函数定义放在头文件中：

```text
Box.hpp        → template<typename T> class Box { ... };
main.cpp       → #include "Box.hpp"；创建 Box<int>
```

普通非模板函数经常使用“头文件声明 + cpp 文件定义”的分离方式；模板的实例化机制要求不同。存在显式实例化等进阶方案，但当前无需掌握。

---

## 10. 课堂重点训练：不看答案，先判断输出与合法性

**Q1：** `Player c(500)` 的音量最后是多少？

<details><summary>答案与推演</summary>

先用初始化列表设置 50；然后 `setVolume(500)` 检查失败，不修改成员，所以最终仍为 50。</details>

**Q2：** 为什么 `const Player& view=a; view.play();` 编译失败？

<details><summary>答案与推演</summary>

`play()` 是非 const 成员函数，调用可能修改对象。经由 const 引用只能调用允许的 const 成员接口（这里可用 `getVolume() const`）。</details>

**Q3：** `Session` 有 `Tracer first/second`，构造与销毁顺序？

<details><summary>答案与推演</summary>

先 `first`、再 `second`、再 `Session` 构造体；离开作用域先 `Session` 析构体，随后销毁 `second`、`first`。</details>

**Q4：** 为什么默认拷贝拥有原始动态数组的 `Buffer` 会危险？

<details><summary>答案与推演</summary>

默认复制裸指针只复制地址，两个对象可能以为自己都拥有同一资源，两个析构函数都尝试释放，发生重复释放的 UB。</details>

**Q5：** 为什么 `larger(2,3.5)` 对该模板推导不成功？

<details><summary>答案与推演</summary>

函数只有一个 `T`，两个形参都要作为 `T` 参与推导，但一个实参是 `int`、另一个是 `double`，推导冲突。可写 `larger<double>(2,3.5)`。</details>

**Q6：** `Node<int>` 和 `Node<string>` 是否是同一种已实例化类型？

<details><summary>答案与推演</summary>

不是。同一个模板生成不同的具体类型，各自成员的 `value` 类型不同，其 `next` 指针类型也不同。</details>

---

## 11. 最后复习：四组一定要会分辨的关系

| 关系 | 一个正确的心智模型 |
|---|---|
| public / private | 外部承诺 / 内部实现，不让调用者破坏状态 |
| Constructor / Destructor | 对象建立合法状态 / 对象结束前清理 |
| Copy / Reference | 新对象副本 / 同一对象的另一个名字 |
| Composition / Inheritance | 拥有另一个对象 / 是一种特殊的另一个类型 |

### 英文术语速查

| English | 中文 | 容易出题处 |
|---|---|---|
| Object / Member | 对象 / 成员 | 不同对象拥有独立成员 |
| Encapsulation | 封装 | private 数据，public 操作 |
| Invariant | 不变量 | volume 始终在有效区间 |
| Public Interface | 公共接口 | 控制合法调用方式 |
| `this` Pointer | this 指针 | 指向接收成员调用的对象 |
| Const Member Function | 常量成员函数 | 结尾 `const` |
| Constructor | 构造函数 | 初始化成员与状态 |
| Member Initializer List | 成员初始化列表 | 声明顺序才是初始化顺序 |
| Destructor | 析构函数 | 以 `~` 开头 |
| RAII | 资源获取即初始化 | 资源随对象寿命管理 |
| Copy Constructor | 复制构造 | `Buffer b=a` |
| Copy Assignment | 复制赋值 | `b=a` |
| Composition / Inheritance | 组合 / 继承 | has-a / is-a |
| Base / Derived Class | 基类 / 派生类 | 基类部分先构造 |
| Template Parameter | 模板类型参数 | `typename T` |
| Instantiation | 实例化 | `Box<int>` 与 `Box<string>` |
| Type Requirement | 类型要求 | 模板不会凭空提供 `<` |

> [!success] 本讲终极思路
> **把不变量放在类的接口里；让资源归明确的对象管理；明确复制策略；利用模板抽象“与类型无关”的共同行为。**

**下一讲**：[[L08_Stacks_Queues_Sets_Maps_中文精讲|L08 · Stacks, Queues, Sets and Maps]] 将让这些类型与抽象接口真正应用于常用 ADT 和标准容器。
