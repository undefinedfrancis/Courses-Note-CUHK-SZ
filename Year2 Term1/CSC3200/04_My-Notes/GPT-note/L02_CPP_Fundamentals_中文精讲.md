---
title: "CSC3200 · L02｜C++ Fundamentals：类型、表达式、控制流与算法练习"
course: CSC3200
lecture: 2
source: lecture-02-cpp-fundamentals-student.pdf
aliases: ["CSC3200 L2", "C++ Fundamentals"]
tags: [CSC3200, C++, 类型系统, 整数运算, 控制流, LeetCode]
---

# L02 · C++ Fundamentals｜把基础语法学成可预测的执行过程

> [!abstract] 本讲主线
> **先判断表达式的类型，再判断操作顺序与值，最后判断是否合法。** C++ 的许多坑并不是语法难，而是“写出来的表达式”和“你以为它执行的事情”并不一致。

> [!info] 来源与使用
> 对应教授 **Lecture 2（52 页）**；`Pxx` 是 PDF 页码。每一节按「直觉 → 精确定义 → 例子 → 错误 → 迁移」组织。若代码片段没有 `main()`，可作为函数放入 LeetCode 或自己的程序中。

## 学习导航

| 板块 | 核心问题 | 页码 |
|---|---|---|
| 编译与类型 | 程序怎样从源码运行？变量为什么需要类型？ | P02–P10 |
| 表达式 | `/`、`%`、`++`、溢出怎样运算？ | P11–P23 |
| 判断与循环 | `&&` 为什么能保护数组访问？ | P24–P32 |
| 现代语法 | `auto`、`pair`、`struct` 解决什么问题？ | P34–P42 |
| 算法练习 | 1342、1281、509、9、991 | P44–P49 |

---

## 1. 从源码到程序：编译（Compilation，P02–P06）

一个 C++ 文件：

```cpp
#include <iostream>
using namespace std;

int main() {
    int n = 0;
    cin >> n;
    cout << n * 2 << '\n';
    return 0;
}
```

**代码不是直接“让电脑懂了”**。典型步骤为：

```text
main.cpp（Source Code）
    ↓ 编译 Compiler + 链接 Linker
可执行文件（Executable）
    ↓ 运行 Run
读取输入、计算、输出
```

编译示例：

```bash
g++ -std=c++20 -Wall -Wextra -g main.cpp -o main
./main
```

- `-std=c++20`：指定语言标准（也可使用课程要求的 C++17）。
- `-Wall -Wextra`：启用较多**警告（Warnings）**；不是所有逻辑错误都会被发现。
- `-g`：生成调试信息（Debug Symbols）。
- `-o main`：指定生成的可执行文件名。

### 1.1 何为静态类型（Static Typing）？

```cpp
int x = 3;
x = 8;        // 合法：仍然是 int
// x = "hi";  // 非法：类型不匹配
```

变量声明不只是“起个名字”，还是给编译器的**类型契约（Type Contract）**：此对象存什么、能参与哪些运算、大小与表示范围是什么。

---

## 2. 常用类型、初始化与未初始化变量（P07–P10）

| 类型 | 存什么 | 典型写法 | 注意 |
|---|---|---|---|
| `int` | 有符号整数 | `int n = 10;` | 通常 32 位，但标准不保证总是 32 位 |
| `long long` | 更大范围的整数 | `long long x = 1LL;` | 也有上限 |
| `unsigned int` | 非负整数（无符号） | `unsigned int u = 1U;` | 会模 $2^w$ 回绕 |
| `double` | 浮点数 | `double pi = 3.14;` | 浮点表示有误差 |
| `bool` | 真/假 | `bool ok = true;` | 默认输出 `1/0` |
| `char` | 字符 | `char c = 'A';` | 单引号字符，不等于字符串 |

### 2.1 为什么 `int x;` 要小心？

```cpp
int x;       // 局部自动变量；这里没有给确定的初始值
// cout << x; // 错误：读取未初始化值
int y{};     // 值初始化为 0
int z = 0;   // 清晰的初始化
```

> [!danger] 未初始化（Uninitialized）≠ 0
> 局部标量变量不应在赋值前读取。调试器中看到“刚好是 0”不是语言保证。**建议始终初始化。**

### 2.2 三种初始化形式

```cpp
int a = 4;  // copy initialization
int b(4);   // direct initialization
int c{4};   // list initialization；能阻止某些窄化转换
```

例如 `int n{3.5};` 通常会因**窄化（Narrowing Conversion）**而报错。这是花括号初始化的实用价值。

---

## 3. 表达式的“读法”：值与副作用（P11–P15）⭐

### 3.1 先区分一元、二元运算符

`-x` 是**一元（Unary）**，`a-b` 是**二元（Binary）**。同样的符号可能在不同上下文具有不同作用，如 `*p`（解引用）与 `a*b`（乘法）在 L5 会继续学习。

### 3.2 前置与后置自增（Prefix/Postfix Increment）

```cpp
int x = 3;
int a = x++; // a = 3，随后 x = 4

int y = 3;
int b = ++y; // 先 y = 4，再让 b = 4
```

直观记忆：

| 表达式 | 本次表达式“交出的值” | 变量最终值 |
|---|---|---|
| `x++`，原 `x=3` | 3 | 4 |
| `++x`，原 `x=3` | 4 | 4 |
| `x--`，原 `x=3` | 3 | 2 |
| `--x`，原 `x=3` | 2 | 2 |

### 3.3 课堂 Predict the Values 逐步做（P14）

**题 1**：`x=3; y=x++*2;`

1. `x++` 在表达式中提供旧值 `3`；
2. 计算 `3*2=6`，所以 `y=6`；
3. `x` 变为 `4`。

结果：**`x=4, y=6`**。

**题 2**：`x=3; y=++x*2;`

1. 先将 `x` 更新为 `4`；
2. 算 `4*2=8`，因此 `y=8`。

结果：**`x=4, y=8`**。

**题 3**：`x=3; y=x++; y+=++x;`

1. 第一句后：`y=3, x=4`；
2. 第二句前置自增：`x=5`；
3. `y=3+5=8`。

结果：**`x=5, y=8`**。

**题 4**：`x=3; y=x--+10;` → `y=13, x=2`。

> [!warning] 运算符优先级不等于求值顺序
> 例如 `*` 比 `+` 绑定得更紧，但**不能用优先级推断一个表达式的所有操作数先计算谁**。遇到同一变量多次修改的复杂表达式，请拆为多条语句，避免未定义行为及混乱。

### 3.4 最重要的优先级顺序（P15）

从高到低（只列本讲常见部分）：

```text
后置 ++ --
前置 ++ -- ! 一元- 
* / %
+ -
< <= > >=
== !=
&&
||
= += -= ...
```

例如 `a + b * c` 是 `a+(b*c)`；`a||b&&c` 是 `a||(b&&c)`。**不确定时直接写括号**。

---

## 4. 整数除法、余数与溢出（P16–P23）⭐⭐

### 4.1 `7 / 2` 为什么不是 `3.5`？

```cpp
int a = 7, b = 2;
double x = a / b;              // 3.0
// 因为右边先进行 int / int → int(3)，再转换成 double

double y = 1.0 * a / b;        // 3.5
double z = static_cast<double>(a) / b; // 3.5
double w = a / b * 1.0;        // 3.0，已经截断后才乘 1.0
```

**核心规则**：结果变量是什么类型，不会ย้อนย้อน改变“右边运算已经发生时”的操作数类型。

### 4.2 负数除法是向零截断（Truncation Toward Zero）

| 表达式 | C++ 结果 | Python `//`（对比） |
|---|---:|---:|
| `7 / 3` | 2 | 2 |
| `-7 / 3` | -2 | -3 |
| `7 / -3` | -2 | -3 |
| `-7 / -3` | 2 | 2 |

在 C++ 里，合法整数除法满足：

$$a=(a/b)\cdot b+(a\%b).$$

`-7 % 3 == -1`、`7 % -3 == 1`。**判断奇数应写 `x%2!=0` 而不是 `x%2==1`**，因为负奇数对 2 的余数可为 `-1`。

`/0` 与 `%0` 都不合法；有符号整数 `INT_MIN / -1` 也超出可表示范围，不应执行。

### 4.3 何为整数溢出（Integer Overflow）？

假设 `int` 为 32 位，其最大值是 $2^{31}-1=2147483647$。此时：

```cpp
int x = 2147483647;
// ++x;  // 有符号整数溢出：未定义行为（Undefined Behavior）
```

**未定义行为（UB）**不代表一定崩溃，也不代表一定回绕；编译器可能利用“合法程序不会出现 UB”的假设进行优化。

### 4.4 无符号回绕（Unsigned Wraparound）也不等于安全

对 $w$ 位无符号整数，运算结果按 $2^w$ 取模。例如在 32 位 `unsigned` 上，最大值再加 1 回到 0。**混合有符号与无符号比较**会触发隐式转换，常出反直觉结果：

```cpp
int a = -1;
unsigned int b = 1;
// a < b 通常为 false：a 先转换为很大的 unsigned 值
```

### 4.5 先拓宽操作数，再运算（Widen Before the Operation，P22）

```cpp
int a = 100000;
// long long wrong = a * a; // 乘法作为 int 先溢出；赋给 long long 为时已晚
long long right = 1LL * a * a; // 10000000000
```

> [!success] 自检方法
> 看表达式 `a*b`，先写下 **a 的类型、b 的类型、乘法的结果类型、目标变量的类型**。其中“乘法结果类型”才直接决定乘法会不会溢出。

---

## 5. 布尔表达式与短路求值（Short-Circuit Evaluation，P24–P26）

`&&` 表示逻辑与，`||` 表示逻辑或，`!` 表示逻辑非。C++ 的逻辑与、逻辑或保证**从左到右短路求值**：

- `a && b`：如果 `a` 为 `false`，**不会计算** `b`；
- `a || b`：如果 `a` 为 `true`，**不会计算** `b`。

这不仅是加速，也是安全保障：

```cpp
int a[3] = {10, 20, 30};
int i = 5;
bool found = (i >= 0 && i < 3 && a[i] == 20);
// i < 3 已为 false，后面的 a[i] 根本不会执行
```

错误写法：

```cpp
// C++ 不能写“Python 风格的连锁比较”
// bool ok = (0 <= x <= 100);  // 会错误地被解读为 (0<=x)<=100
bool ok = (0 <= x && x <= 100);
```

> [!tip] 为什么错误表达式还能编译？
> `(0 <= x)` 的结果是 `bool`，在需要时可转为 `0/1`，于是再与 `100` 比较几乎总是 `true`。**能通过编译不等于符合题意。**

---

## 6. 条件、循环与三种跳转（P27–P32）

### 6.1 `if / else if / else`

```cpp
if (score >= 90) cout << "A\n";
else if (score >= 60) cout << "Pass\n";
else cout << "Fail\n";
```

条件逐个检查；**一旦某分支执行，其余分支跳过**。不要把相关的互斥条件都写成独立 `if` 而造成重复执行。

### 6.2 `for` 与 `while`

```cpp
for (int i = 0; i < n; ++i) {
    cout << i << ' ';
}

int remaining = n;
while (remaining > 0) {
    --remaining;
}
```

- `for` 适合能明确描述**初始化 → 条件 → 每轮更新**的循环；
- `while` 适合不知道会重复多少次，只知道停止条件的过程；
- `do { ... } while (condition);` 至少执行一次，结尾有分号。

### 6.3 `break`、`continue`、`return` 与 `exit`

| 语句 | 作用 |
|---|---|
| `break` | 退出当前最内层的循环或 `switch` |
| `continue` | 跳过本轮余下代码，进入下一轮迭代 |
| `return` | 结束当前函数并返回 |
| `std::exit(...)` | 终止程序进程；与正常的局部作用域退出不完全一样 |

**课堂式追踪**：

```cpp
for (int i = 1; i <= 5; ++i) {
    if (i == 3) continue;
    cout << i << ' ';
}
// 1 2 4 5
```

把 `continue` 换为 `break`，输出变为 `1 2`。注意：`continue` 不等于“退出循环”。

---

## 7. `auto`：省去重复写类型，不是 Python 动态类型（P34–P37）

```cpp
auto x = 3;      // int
auto y = 3.0;    // double
auto z = 3.0f;   // float
auto q = 7 / 2;  // int，值为 3
auto r = 7 / 2.0;// double，值为 3.5
```

**先给初始化表达式求类型，再用它确定 `auto` 的类型**。推导后类型不再“跟着赋值改变”。

```cpp
auto x = 3;
x = 4.9; // 合法但发生数值转换：x 仍是 int，最终得到 4
```

这体现：`auto` 省掉的是重复写下的类型信息，并没有取消**静态类型检查**。

---

## 8. 从 `pair` 到 `struct`：让数据带上意义（P38–P42）

### 8.1 为什么使用 `std::pair`？

```cpp
#include <utility>
std::pair<int, int> location{3, 7};
cout << location.first << ' ' << location.second;
```

当恰好有两个位置含义明确的值时，`pair` 简洁；但一旦嵌套，`result.second.first` 就难以一眼看懂。

### 8.2 课堂例子：求二次方程的结果

```cpp
struct QuadraticResult {
    bool hasRealRoots;
    double firstRoot;
    double secondRoot;
}; // 定义类型后记得分号！

QuadraticResult result{true, 1.0, 2.0};
if (result.hasRealRoots) {
    cout << result.firstRoot << ' ' << result.secondRoot;
}
```

这里 `hasRealRoots` 表示根是否有意义；字段名（Member Names）比层层 `.first/.second` 更能解释数据。

`auto copy = result;` 会复制该简单结构体的成员；改 `copy.firstRoot` 不会改原来的 `result.firstRoot`。

> [!warning] 自定义 `struct` 不会自动有全部运算符
> `result + result`、`cout << result`、`result == result`（就此处定义而言）不能凭空使用。你需要针对这些行为另行实现；讲义后面 L7 会更深入讨论类（Class）与接口。

---

## 9. 课堂算法实战：5 道 LeetCode 逐题讲（P44–P49）⭐⭐

### 9.1 LeetCode 1342 · Number of Steps to Reduce a Number to Zero（P44）

**题意**：整数 `num`，偶数除以 2，奇数减去 1，问变为 0 要多少步。

**例子**：`14→7→6→3→2→1→0`，共 **6 步**。

**引导**：每次操作会让数字减小，所以 `while(num>0)` 最自然。每轮恰好计 1 步，不要只在某一个分支加计数器。

```cpp
class Solution {
public:
    int numberOfSteps(int num) {
        int steps = 0;
        while (num > 0) {
            if (num % 2 == 0) num /= 2;
            else --num;
            ++steps;
        }
        return steps;
    }
};
```

- `num=0`：循环不进入，返回 0；
- 复杂度：$O(\log n)$ 时间（正整数情况下），$O(1)$ 额外空间。

### 9.2 LeetCode 1281 · Subtract the Product and Sum of Digits（P45）

**题意**：求数字各位数乘积减去各位数和。

**从 234 出发**：

| 当前 n | 取末位 `n%10` | 累加 sum | 累乘 product |
|---|---:|---:|---:|
| 234 | 4 | 4 | 4 |
| 23 | 3 | 7 | 12 |
| 2 | 2 | 9 | 24 |

最终 `24-9=15`。

```cpp
int subtractProductAndSum(int n) {
    int sum = 0;
    int product = 1; // 乘法单位元：1
    while (n > 0) {
        int digit = n % 10;
        sum += digit;
        product *= digit;
        n /= 10; // 必须缩小 n，避免死循环
    }
    return product - sum;
}
```

> [!important] 为什么 `product=1`？
> 乘积从 0 开始会永远是 0；从 1 开始才不会改变第一个乘数。LeetCode 此题输入为正整数，`n=0` 不属于其原题约束。

### 9.3 LeetCode 509 · Fibonacci Number（P46）

递推：$F(0)=0,F(1)=1,F(n)=F(n-1)+F(n-2)$。

不用存下所有历史，只需两个状态：`previous` 与 `current`。

```cpp
int fib(int n) {
    if (n == 0) return 0;
    int previous = 0, current = 1;
    for (int i = 2; i <= n; ++i) {
        int next = previous + current;
        previous = current;
        current = next;
    }
    return current;
}
```

**为什么要先计算 `next`？** 不然覆盖 `previous` 后可能丢掉用于计算的旧值。时间 $O(n)$，额外空间 $O(1)$。

### 9.4 LeetCode 9 · Palindrome Number（P47）

回文数从左往右和从右往左相同，禁止直接转字符串时，可以逆转数字。

```cpp
bool isPalindrome(int x) {
    if (x < 0) return false;
    int original = x;
    long long reversed = 0;
    while (x > 0) {
        reversed = reversed * 10 + x % 10;
        x /= 10;
    }
    return reversed == original;
}
```

`121` 的状态依次为 `(x=12, reversed=1)`、`(x=1, reversed=12)`、`(x=0, reversed=121)`。

**易错点**：负数、以 0 结尾的非零数字（如 `10`）、构造反向数时溢出；这里使用 `long long` 处理题目中 32 位输入。

> [!tip] 进阶思考
> 你也可以只反转数字的后半部分，避免完整数字翻转。这是另一种常见优化，先掌握完整逆转再研究即可。

### 9.5 LeetCode 991 · Broken Calculator（P48–P49）⭐

**原题操作**：从 `startValue` 变成 `target`，只能“乘 2”或“减 1”。要求最少操作次数。

`start=3,target=10`：

```text
不佳：3 → 6 → 12 → 11 → 10      4 次
更好：3 → 6 → 5 → 10            3 次
```

为什么**倒着想（Reverse / Work Backward）**更简单？

```text
正向：×2 或 -1
逆向：÷2（仅偶数时）或 +1
```

如果 `target` 是奇数，不能由整数一步“乘 2”得到它（逆向除以 2 不合法），所以逆向只能 **+1**；如果是偶数，优先除以 2，能更快缩小与起点的距离。

**倒推状态（start=3,target=10）**：

| 当前 target | 操作 | 新 target | 累计 |
|---:|---|---:|---:|
| 10 | 偶数，除以 2 | 5 | 1 |
| 5 | 奇数，加 1 | 6 | 2 |
| 6 | 偶数，除以 2 | 3 | 3 |

```cpp
int brokenCalc(int startValue, int target) {
    int steps = 0;
    while (target > startValue) {
        if (target % 2 == 1) ++target;
        else target /= 2;
        ++steps;
    }
    return steps + (startValue - target);
}
```

**为什么当 `target<=start` 就停？** 逆向“除以 2”或“加 1”不能通过任意有利操作降低到更小的起点；此时原方向直接做 `start-target` 次减 1 即可。

**为什么偶数时优先 `/2` 有道理？** 若先做两次 `+1` 再 `/2`，如 `10→11→12→6` 共 3 步；先 `/2` 再 `+1`，`10→5→6` 只要 2 步。成对的逆向加法可交换并被缩减，不会让该贪心方案更差。

- 边界：`start=target` 返回 0；`start=10,target=3` 返回 7。
- 时间：大致 $O(\log target + |start-target|)$ 为松界，常以逆向循环次数与末尾差值分析；额外空间 $O(1)$。

---

## 10. 复习时最容易混淆的 8 组概念

| 容易混的东西 | 正确分辨 |
|---|---|
| `int` vs `long long` | 前者通常范围小；后者也非无限精度 |
| `double x = a/b` vs `double x = 1.0*a/b` | **右边**运算类型不同 |
| `-7/3` vs Python `-7//3` | C++ 向 0 截断，Python 向下取整 |
| `++x` vs `x++` | 前者表达式提供新值，后者提供旧值 |
| 优先级 vs 求值顺序 | 前者决定绑定关系，不决定所有求值先后 |
| signed vs unsigned | signed 溢出 UB，unsigned 模 $2^w$ 回绕 |
| `&&` vs `&` | 逻辑与有短路；按位与没有该逻辑短路规则 |
| `auto` vs Python 变量 | `auto` 推导后类型固定，仍是静态类型 |

### 自测（先思考，展开后对照）

**Q1** `int a=5,b=2; double r = a/b;`，`r` 是多少？

<details><summary>答案</summary>

`2.0`。`a/b` 先得到整型 2，再转换给 `double`。

</details>

**Q2** `int x=-5; x%2==1` 与 `x%2!=0` 哪个判断奇数正确？

<details><summary>答案</summary>

`x%2!=0`，前者对负奇数不成立。

</details>

**Q3** `int a=100000; long long x=a*a;` 为何不安全？

<details><summary>答案</summary>

乘法以 `int` 运算，赋值给 `long long` 太晚；写 `1LL*a*a`。

</details>

**Q4** `start=10,target=3` 的 Broken Calculator 答案？

<details><summary>答案</summary>

7 次：从 10 连续减到 3。逆向代码的 while 不会执行，直接返回 `10-3`。

</details>

---

## 11. 高频英文术语与考前速记

| English | 中文 | 最易考查的细节 |
|---|---|---|
| Compilation / Compiler | 编译 / 编译器 | `-Wall -Wextra -g` |
| Static Typing | 静态类型 | `auto` 推断后固定 |
| Initialization | 初始化 | 未初始化局部变量不能读取 |
| Operand / Operator | 操作数 / 运算符 | 运算依赖**操作数类型** |
| Prefix / Postfix Increment | 前置 / 后置自增 | 表达式返回新值 / 旧值 |
| Truncation toward Zero | 向零截断 | `-7/3 == -2` |
| Remainder | 余数 | 负数与 `%` |
| Undefined Behavior (UB) | 未定义行为 | 有符号整数溢出 |
| Short-Circuit Evaluation | 短路求值 | 防止越界访问 |
| Control Flow | 控制流 | `break` vs `continue` |
| Type Deduction | 类型推导 | `auto` 看初始化表达式 |
| Struct / Member | 结构体 / 成员 | `result.firstRoot` |
| Greedy Algorithm | 贪心算法 | Broken Calculator 反向分析 |

> [!success] 一句话复盘
> 看到一段 C++ 代码，先问**各变量的类型是什么？每一步表达式得到什么值？会不会访问无效对象或溢出？循环何时终止？** 能答出这些问题，才算真正掌握 L02。

**下一讲**：[[L03_Standard_Library_中文精讲|L03 · Standard Library]] 将把 `cin`、`string`、`vector`、`std::find` 等标准库工具作为数据结构的第一步使用。
