# C++面试八股

## 目录

- [第一章 C++ 基础](#第一章-c-基础)（63 题，含四种强制类型转换）
- [第二章 C++11 常用与进阶特性](#第二章-c11-常用与进阶特性)（22 题）
- [第三章 C++14 核心特性](#第三章-c14-核心特性)（5 题）
- [第四章 C++17 核心特性](#第四章-c17-核心特性)（8 题）
- [第五章 C++20 核心特性](#第五章-c20-核心特性)（8 题 + 现代 C++ 考前 3 分钟速查表）
- [第六章 STL 容器基础](#第六章-stl-容器基础)（31 题）
- [第七章 计算机网络](#第七章-计算机网络)（69 题，含网络与并发完整解答）
- [第八章 操作系统](#第八章-操作系统)（80 题）
- [第九章 设计模式](#第九章-设计模式)（GoF 23 种设计模式 + 简单工厂）

---

# 第一章 C++ 基础

## 1. C++ 三大特性？

| 特性 | 描述 | 访问修饰符 / 实现方式 | 示例应用 |
| :--- | :--- | :--- | :--- |
| **封装** | 将数据（属性）和代码（方法）绑定在一起，隐藏内部实现细节，提高安全性与可维护性。 | `public`、`private`、`protected` | 用私有成员变量保护数据，通过公有接口提供受控访问。 |
| **继承** | 允许派生类复用基类的属性和方法，并在此基础上重写或扩展功能。 | `public`、`protected`、`private` 继承 | 定义通用基类（如车辆），派生出汽车、自行车等子类。 |
| **多态** | 同一接口在不同对象上呈现不同行为，支持接口复用与动态扩展。 | 静态多态（重载、模板）；动态多态（虚函数 + 继承） | 定义基类绘图接口，不同派生类各自实现具体绘图逻辑。 |

```cpp
#include <iostream>
#include <string>
#include <vector>

class Animal {
protected:
    std::string name; // 封装：隐藏内部数据
    int age;

public:
    Animal(std::string n, int a) : name(std::move(n)), age(a) {}

    // 多态：虚函数定义统一接口
    virtual void speak() const {
        std::cout << "Some animal sound" << std::endl;
    }
    virtual void info() const {
        std::cout << "Name: " << name << ", Age: " << age << std::endl;
    }
    virtual ~Animal() = default; // 虚析构函数，确保通过基类指针正确销毁派生类对象
};

class Dog : public Animal {
public:
    Dog(std::string n, int a) : Animal(std::move(n), a) {}
    void speak() const override {
        std::cout << "Woof!" << std::endl;
    }
    void info() const override {
        std::cout << "Dog -> ";
        Animal::info();
    }
};

class Cat : public Animal {
public:
    Cat(std::string n, int a) : Animal(std::move(n), a) {}
    void speak() const override {
        std::cout << "Meow!" << std::endl;
    }
    void info() const override {
        std::cout << "Cat -> ";
        Animal::info();
    }
};

int main() {
    std::vector<Animal*> zoo;
    zoo.push_back(new Dog("Buddy", 5));
    zoo.push_back(new Cat("Whiskers", 3));

    for (auto animal : zoo) {
        animal->info();  // 多态调用
        animal->speak(); // 多态调用
    }

    for (auto animal : zoo) {
        delete animal;
    }
    zoo.clear();
    return 0;
}
```

---

## 2. C++ 中 `struct` 和 `class` 的区别？

| 特性 | `struct` | `class` |
| :--- | :--- | :--- |
| **默认成员访问权限** | `public`（公有） | `private`（私有） |
| **默认继承方式** | `public` 继承 | `private` 继承 |
| **模板类型参数** | 不能用 `template <struct T>` | 可用 `template <class T>` 或 `template <typename T>` |
| **常见用途** | 偏重纯数据聚合（POD / 标准布局结构体） | 偏重数据封装与复杂行为抽象 |
| **功能支持** | 支持成员函数、构造/析构、继承、多态 | 完全相同 |
| **C 语言兼容性** | 仅不含 C++ 特有语法的普通结构体可与 C 兼容 | C 语言无 `class` 关键字 |

**总结**：在 C++ 中，`struct` 与 `class` 在语言能力上几乎等价，核心语义区别仅在于**默认成员访问权限**与**默认继承权限**（以及模板参数只能用 `class`/`typename`）。

```cpp
#include <iostream>
#include <string>

struct Person {
    std::string name; // 默认 public
    int age;
    void display() const {
        std::cout << "Name: " << name << ", Age: " << age << std::endl;
    }
};

class Person01 {
private:
    std::string name; // class 默认即为 private
    int age;
public:
    void setName(const std::string& n) { name = n; }
    void setAge(int a) { age = a; }
    void display() const {
        std::cout << "Name: " << name << ", Age: " << age << std::endl;
    }
};

int main() {
    Person person;
    person.name = "Alice";
    person.age = 30;
    person.display();

    Person01 person01;
    person01.setName("Bob");
    person01.setAge(25);
    person01.display();
    return 0;
}
```

---

## 3. 结构体 `struct` 和联合体 `union` 的区别？

| 特性 | `struct` | `union` |
| :--- | :--- | :--- |
| **内存分配** | 每个成员拥有各自独立的内存空间 | 所有成员共享同一块起始地址相同的内存区域 |
| **内存大小** | ≥ 所有成员大小之和（受成员对齐与尾部填充影响，总大小为最大对齐值的整数倍） | ≥ 最大成员的大小，且向上对齐到**所有成员最大对齐值（`alignof`）的整数倍** |
| **成员访问** | 可同时读写多个成员，互不干扰 | 同一时刻只有一个活跃成员有效，写入新成员会覆盖旧成员内存 |
| **适用场景** | 组合多个相关字段 | 节省内存、多类型互斥存储（现代 C++ 更推荐类型安全的 `std::variant`） |

```cpp
#include <cstring>
#include <iostream>

struct StructExample {
    int intValue;
    float floatValue;
    char str[20];
};

union UnionExample {
    int intValue;
    float floatValue;
    char str[18]; // 最大成员 18 字节，因 int/float 需 4 字节对齐，sizeof 为 20 而非 18
};

int main() {
    StructExample s{};
    s.intValue = 10;
    s.floatValue = 3.14f;
    std::strncpy(s.str, "Hello", sizeof(s.str) - 1);
    std::cout << "Struct: " << s.intValue << ", " << s.floatValue << ", " << s.str << "\n";

    UnionExample u{};
    std::cout << "sizeof(UnionExample) = " << sizeof(UnionExample) << "\n"; // 通常输出 20
    u.intValue = 10;
    std::cout << "Union int: " << u.intValue << "\n";
    u.floatValue = 3.14f; // 覆盖 intValue
    std::cout << "Union float: " << u.floatValue << "\n";
    std::strncpy(u.str, "Hello", sizeof(u.str) - 1);
    std::cout << "Union str: " << u.str << "\n";
    return 0;
}
```

---

## 4. 指针和引用的区别？

| 特性 | 指针（Pointer） | 引用（Reference） |
| :--- | :--- | :--- |
| **本质定义** | 存储另一个变量内存地址的独立变量 | 已存在变量的别名（底层常以指针实现，但语法无独立实体） |
| **初始化** | 可以不初始化（不推荐），可初始化为 `nullptr` | 定义时**必须**初始化，语法上不存在空引用 |
| **可变性** | 可以随时重新指向其他地址 | 一旦绑定目标对象，终身不能改绑其他对象 |
| **多级性** | 支持多级指针（如 `int** p`） | 不存在“引用的引用”（触发引用折叠规则） |
| **`sizeof`** | 指针本身的大小（32 位 4 字节，64 位 8 字节） | 被绑定对象类型的大小 |
| **自增 `++`** | 指针地址向后偏移 `sizeof(T)` 字节 | 被引用对象自身的值加 1 |
| **作为函数参数** | 传地址值，修改指针本身不影响实参，解引用可改实参 | 直接操作实参本身 |
| **常见场景** | 动态内存、数组遍历、可选空值参数、多态指针 | 函数参数/返回值传递（避免大对象拷贝）、运算符重载 |

```cpp
#include <iostream>

int main() {
    int x = 10, y = 20;

    int* ptr = &x;
    std::cout << "Pointer to x: " << *ptr << "\n"; // 10
    ptr = &y; // 改变指向
    std::cout << "Pointer to y: " << *ptr << "\n"; // 20

    int& ref = x;
    std::cout << "Ref to x: " << ref << "\n"; // 10
    ref = y; // 并非改绑，而是把 y 的值赋给 x
    std::cout << "x after ref = y: " << x << "\n"; // 20
    return 0;
}
```

---

## 5. 空类能实例化吗？

**可以。** 尽管空类没有任何非静态成员变量或成员函数，但仍可正常实例化。每个完整空类实例至少占用 **1 字节**（`sizeof(Empty) == 1`），以确保不同对象在内存中拥有唯一的地址。

> **补充（EBCO 空基类优化）**：当空类作为派生类的**基类**时，编译器通常触发空基类优化，不再为其分配这 1 字节；C++20 的 `[[no_unique_address]]` 属性可让空类成员也享受类似优化。

```cpp
#include <iostream>

class Empty {};

int main() {
    Empty e1, e2;
    std::cout << "sizeof(Empty): " << sizeof(Empty) << "\n"; // 1
    std::cout << "Addresses: " << &e1 << " " << &e2 << "\n"; // 两个不同地址
    return 0;
}
```

---

## 6. 当一个类中没有任何成员变量和成员函数，这时 `sizeof(A)` 是多少？

结果是 **`1`**。原因与上题一致：C++ 规定任何两个不同的完整对象不能拥有相同的内存地址，因此编译器为空类插入 1 字节占位空间。

> **注意**：若类中仅包含**普通非虚成员函数**或**静态成员变量/函数**，它们不存储在对象实例内部，`sizeof(A)` 依然是 `1`；一旦包含**虚函数**，对象内会多出一个虚表指针 `vptr`，`sizeof(A)` 变为指针大小（通常 4 或 8 字节）。

---

## 7. 子类不能继承父类的函数有哪些？

需要注意区分 **“不能继承”** 与 **“继承了但无权访问”**：

| 函数类型 | 是否可继承 / 说明 |
| :--- | :--- |
| **构造函数** | 默认不能继承（C++11 起可通过 `using Base::Base;` 显式引入继承构造函数） |
| **析构函数** | 不能继承（派生类析构会自动调用基类析构） |
| **拷贝构造 / 移动构造** | 不能继承（派生类需自行定义或由编译器合成） |
| **拷贝赋值 / 移动赋值运算符** | 不能继承（派生类会隐藏基类的 `operator=`） |
| **友元函数** | 友元关系不能继承（基类的友元不自动成为派生类的友元） |
| **私有成员函数（易混淆）** | **会被继承，只是派生类无权直接调用**；基类的 `private` 虚函数甚至可以在派生类中被 `override`（NVI 非虚接口惯用法） |

```cpp
#include <iostream>

class Base {
private:
    void privateFunc() { std::cout << "Base private\n"; }
public:
    Base() { std::cout << "Base ctor\n"; }
    Base(const Base&) { std::cout << "Base copy ctor\n"; }
    Base& operator=(const Base&) {
        std::cout << "Base copy assign\n";
        return *this;
    }
    virtual ~Base() { std::cout << "Base dtor\n"; }
};

class Derived : public Base {
public:
    Derived() { std::cout << "Derived ctor\n"; }
    Derived(const Derived& d) : Base(d) { std::cout << "Derived copy ctor\n"; }
    Derived& operator=(const Derived& d) {
        Base::operator=(d);
        std::cout << "Derived copy assign\n";
        return *this;
    }
    ~Derived() override { std::cout << "Derived dtor\n"; }
};

int main() {
    Derived d1;
    Derived d2 = d1;
    d1 = d2;
    return 0;
}
```

---

## 8. C++ 类构造函数初始化列表执行顺序？

严格按照以下固定顺序执行，**与初始化列表中的书写顺序无关**：

1. **虚基类构造函数**：若有虚继承，最先按继承层次顺序构造虚基类（且仅由最派生类负责构造一次）。
2. **直接非虚基类构造函数**：按类定义中**继承列表的声明顺序**依次调用。
3. **非静态成员变量初始化**：按成员变量在**类中声明的顺序**依次初始化。
4. **构造函数函数体**：最后执行当前类构造函数主体代码。

```cpp
#include <iostream>

class Base {
public:
    Base() { std::cout << "1. Base ctor\n"; }
};

class Member {
    int id;
public:
    explicit Member(int i) : id(i) {
        std::cout << "Member " << id << " ctor\n";
    }
};

class Derived : public Base {
private:
    Member member1; // 先声明
    Member member2; // 后声明
public:
    // 尽管初始化列表把 member2 写在前面，实际仍先构造 member1 再构造 member2
    Derived() : member2(2), member1(1) {
        std::cout << "4. Derived ctor body\n";
    }
};

int main() {
    Derived d;
    return 0;
}
```

---

## 9. 构造函数的顺序与析构函数的顺序？

**析构顺序与构造顺序严格相反**（后构造的先析构）：

- **构造顺序**：虚基类 → 普通基类（按继承顺序） → 成员变量（按类内声明顺序） → 派生类构造函数体。
- **析构顺序**：派生类析构函数体 → 成员变量（按类内声明的**逆序**） → 普通基类（按继承的**逆序**） → 虚基类。

```cpp
#include <iostream>

class Base {
public:
    Base() { std::cout << "Base ctor\n"; }
    virtual ~Base() { std::cout << "Base dtor\n"; }
};

class Member {
    int id;
public:
    explicit Member(int i) : id(i) { std::cout << "Member " << id << " ctor\n"; }
    ~Member() { std::cout << "Member " << id << " dtor\n"; }
};

class Derived : public Base {
    Member m1{1};
    Member m2{2};
public:
    Derived() { std::cout << "Derived ctor\n"; }
    ~Derived() override { std::cout << "Derived dtor\n"; }
};

int main() {
    Derived d;
    return 0;
}
// 输出顺序：
// Base ctor -> Member 1 ctor -> Member 2 ctor -> Derived ctor
// Derived dtor -> Member 2 dtor -> Member 1 dtor -> Base dtor
```

---

## 10. C++ 有哪些构造函数？

| 构造函数类型 | 描述 |
| :--- | :--- |
| **默认构造函数** | 无参数、或**所有参数均有默认值**的构造函数（可无参调用） |
| **参数化构造函数** | 接受一个或多个参数以初始化对象 |
| **拷贝构造函数** | 形如 `T(const T&)`，用已有对象初始化新对象 |
| **移动构造函数** | 形如 `T(T&&) noexcept`，从右值“窃取”资源初始化新对象（C++11） |
| **委托构造函数** | 在初始化列表中调用同类的另一个构造函数（C++11） |
| **显式构造函数** | 用 `explicit` 修饰，禁止单参/列表引发的隐式类型转换 |

```cpp
#include <cstddef>

// 示意代码：展示各类构造函数的写法
class MyClass {
public:
    int x = 0;
    int y = 0;
    int* data = nullptr;

    // 1. 默认构造函数
    MyClass() = default;

    // 2. 参数化构造函数（同时作为委托目标）
    MyClass(int val1, int val2) : x(val1), y(val2), data(new int(val1)) {}

    // 3. 委托构造函数 + 显式构造函数（explicit 防止 int 隐式转为 MyClass）
    explicit MyClass(int val) : MyClass(val, 0) {}

    // 4. 拷贝构造函数（深拷贝）
    MyClass(const MyClass& other)
        : x(other.x), y(other.y),
          data(other.data ? new int(*other.data) : nullptr) {}

    // 5. 移动构造函数（转移资源，并加 noexcept 以便容器扩容优先采用）
    MyClass(MyClass&& other) noexcept
        : x(other.x), y(other.y), data(other.data) {
        other.data = nullptr;
    }

    ~MyClass() { delete data; }
};
```

---

## 11. 成员变量初始化顺序？

成员变量的初始化顺序**严格按照它们在类中声明的先后顺序**执行，与构造函数初始化列表中书写的顺序无关。

> **避坑建议**：书写初始化列表时务必与成员声明顺序保持一致；若先声明的成员在初始化列表中依赖后声明的成员，会读到未初始化的垃圾值（未定义行为）。

```cpp
#include <iostream>

class Example {
    int a; // 先初始化
    int b; // 后初始化
public:
    // 写法上 b 在前、a 在后，实际仍先执行 a(x) 再执行 b(y)
    Example(int x, int y) : b(y), a(x) {
        std::cout << "a: " << a << ", b: " << b << "\n";
    }
};

int main() {
    Example ex(1, 2);
    return 0;
}
```

---

## 12. 全局变量和局部变量的区别？

| 特性 | 全局变量 | 局部变量 |
| :--- | :--- | :--- |
| **作用范围** | 全局作用域（可通过 `extern` 跨文件访问） | 仅在定义它的代码块 `{}` 内有效 |
| **生命周期** | 随程序启动创建，随程序结束销毁（静态存储期） | 进入代码块创建，离开代码块销毁（自动存储期；局部 `static` 除外） |
| **存储位置** | 数据段（已初始化在 `.data`，未初始化或零初始化在 `.bss`） | 通常在栈上（或被优化进寄存器） |
| **默认初始值** | 内置类型默认零初始化 | 内置类型未初始化时为未定义垃圾值（读取即 UB） |

```cpp
#include <iostream>

int globalVar = 10;

void func() {
    int localVar = 20;
    std::cout << "Local: " << localVar << "\n";
}

int main() {
    std::cout << "Global: " << globalVar << "\n";
    func();
    return 0;
}
```

---

## 13. 常量指针和指针常量的区别？

记住助记规则：**看 `const` 和 `*` 的相对位置（从右向左读）**。

| 名称 | 声明形式 | 含义 | 可否改指向 | 可否改所指数据 |
| :--- | :--- | :--- | :---: | :---: |
| **常量指针**（底层 `const`） | `const int* ptr` 或 `int const* ptr` | 指向常量的指针 | 可以 | **不可以** |
| **指针常量**（顶层 `const`） | `int* const ptr` | 指针本身是常量（定义时须初始化） | **不可以** | 可以 |
| **指向常量的指针常量** | `const int* const ptr` | 指向与数据均不可改 | **不可以** | **不可以** |

```cpp
#include <iostream>

int main() {
    int x = 10, y = 20;

    // 常量指针：不能通过 ptr1 修改数据，但可改指向
    const int* ptr1 = &x;
    ptr1 = &y;       // OK
    // *ptr1 = 25;   // 编译错误

    // 指针常量：不能改指向，但可通过 ptr2 修改数据
    int* const ptr2 = &x;
    *ptr2 = 30;      // OK
    // ptr2 = &y;    // 编译错误

    std::cout << "x = " << x << ", y = " << y << "\n"; // x = 30, y = 20
    return 0;
}
```

---

## 14. 智能指针有什么缺点？

1. **性能与空间开销**：`std::shared_ptr` 需要维护堆上的控制块（引用计数 + 弱计数 + 删除器等），且引用计数增减使用原子操作，存在额外内存占用与多线程缓存行同步开销（`std::unique_ptr` 在默认删除器下几乎零开销）。
2. **循环引用导致内存泄漏**：两个或多个对象通过 `std::shared_ptr` 互相持有时，引用计数永远无法归零，必须借助 `std::weak_ptr` 打破环。
3. **误用风险**：用同一裸指针构造多个独立的 `shared_ptr` 会导致双重释放（Double Free）；在 `std::make_shared` 场景下，若有长生命周期 `weak_ptr` 存活，整块内存释放会被延迟。

```cpp
#include <iostream>
#include <memory>

struct Node {
    std::shared_ptr<Node> next;
    ~Node() { std::cout << "Node destroyed\n"; }
};

int main() {
    auto node1 = std::make_shared<Node>();
    auto node2 = std::make_shared<Node>();
    node1->next = node2;
    node2->next = node1; // 循环引用：析构函数不会被调用，内存泄漏
    return 0;
}
```

---

## 15. `shared_ptr` 是不是线程安全的？

必须分**三个层面**回答（面试高频追问点）：

| 层面 | 是否线程安全 | 说明 |
| :--- | :---: | :--- |
| **1. 控制块的引用计数增减** | **是** | 内部采用原子操作，多线程并发拷贝、析构**各自不同的 `shared_ptr` 副本**（共享同一对象）是线程安全的。 |
| **2. 同一个 `shared_ptr` 实例本身** | **否** | `shared_ptr` 含对象指针和控制块指针两个成员，对**同一个** `shared_ptr` 变量并发读写（如一线程 `reset`/赋值、另一线程读取）存在数据竞争，需加锁或使用 C++20 `std::atomic<std::shared_ptr<T>>`。 |
| **3. 所管理的底层对象本身** | **否** | 多线程并发读写 `*sp` 指向的对象数据，必须自行加锁或做同步保护。 |

```cpp
#include <iostream>
#include <memory>
#include <mutex>
#include <thread>
#include <vector>

std::mutex coutMtx;

// 按值传参：每个线程拿到独立的 shared_ptr 副本，引用计数原子增减安全
void threadFunc(std::shared_ptr<int> ptr) {
    std::lock_guard<std::mutex> lock(coutMtx);
    std::cout << "Thread " << std::this_thread::get_id() << ", val = " << *ptr << "\n";
}

int main() {
    auto sp = std::make_shared<int>(100);
    std::vector<std::thread> threads;
    for (int i = 0; i < 4; ++i) {
        threads.emplace_back(threadFunc, sp);
    }
    for (auto& t : threads) t.join();
    return 0;
}
```

---

## 16. 什么时候用智能指针？什么时候用裸指针？

- **优先使用智能指针（表示所有权）**：
  1. 需要自动管理动态资源生命周期（RAII）、防止内存泄漏；
  2. 需要保证异常抛出时资源也能自动释放（异常安全）；
  3. 明确表达独占所有权（`std::unique_ptr`）或共享所有权（`std::shared_ptr`）。
- **使用裸指针 / 引用（不拥有所有权，仅作观察）**：
  1. 函数参数仅借用/观察对象，不接管其生命周期（非空优先用引用 `T&`/`const T&`，可空用裸指针 `T*`）；
  2. 与 C 语言接口、操作系统底层 API 交互；
  3. 极端性能敏感的底层数据结构（如手写内存池、侵入式链表节点）。

---

## 17. `shared_ptr` 与 `weak_ptr` 的区别与联系？

| 特性 | `std::shared_ptr` | `std::weak_ptr` |
| :--- | :--- | :--- |
| **所有权** | 拥有资源的共享所有权 | 不拥有所有权，仅作弱观察 |
| **引用计数** | 增加强引用计数（`shared_count`） | 只增加弱引用计数（`weak_count`），不影响 `shared_count` |
| **生命周期控制** | 控制对象销毁（`shared_count` 归 0 时析构对象） | 不阻止对象销毁 |
| **对象访问** | 直接通过 `*` / `->` 访问 | 无 `*` / `->`，须先调用 `lock()` 升级为临时 `shared_ptr` 后判空再访问 |
| **核心用途** | 共享资源管理 | 打破 `shared_ptr` 循环引用、缓存/观察者模式防悬空 |

```cpp
#include <iostream>
#include <memory>

struct SafeNode {
    std::shared_ptr<SafeNode> next;
    std::weak_ptr<SafeNode> prev; // 使用 weak_ptr 打破循环引用
    ~SafeNode() { std::cout << "SafeNode destroyed\n"; }
};

int main() {
    auto n1 = std::make_shared<SafeNode>();
    auto n2 = std::make_shared<SafeNode>();
    n1->next = n2;
    n2->prev = n1; // 弱引用不增加强引用计数，离开作用域两者均正常析构
    return 0;
}
```

---

## 18. 引用作为函数参数有哪些好处？

1. **避免拷贝开销**：传递大型对象（如 `std::vector`、`std::string`）时无需拷贝，只传地址（配合 `const T&` 既高效又只读）。
2. **支持修改实参**：传入非 `const` 引用可直接修改外部实参或充当输出参数。
3. **语法简洁一致**：函数内直接按普通变量使用，无需像指针那样频繁解引用与判空。
4. **支持临时对象绑定**：`const T&` 既能接收左值也能接收右值/隐式转换结果。

```cpp
#include <iostream>
#include <string>
#include <vector>

void processLargeVector(const std::vector<int>& vec) {
    std::cout << "Vector size: " << vec.size() << "\n";
}

void updateValue(int& x) { x = 42; }

void printValue(const std::size_t& x) {
    std::cout << "Value: " << x << "\n";
}

int main() {
    int a = 10;
    updateValue(a);
    std::cout << "Updated a: " << a << "\n";

    std::vector<int> bigVec(100000, 1);
    processLargeVector(bigVec);

    std::string s(1000, 'a');
    printValue(s.length()); // const 引用可绑定右值临时对象
    return 0;
}
```

---

## 19. 模板是在什么时候进行实例化的？

| 阶段 / 方式 | 描述 |
| :--- | :--- |
| **隐式实例化（编译期）** | 编译器在编译某翻译单元时，遇到模板的具体使用（如 `MyClass<int> obj;` 或调用模板函数）时，根据模板定义生成对应具体类型的代码。类模板的成员函数按需实例化（未调用的成员函数不实例化）。 |
| **显式实例化（编译期）** | 开发者可通过 `template class MyClass<int>;` 强制在指定 `.cpp` 中提前生成代码，减少多处重复实例化。 |
| **链接期去重** | 多个 `.obj`/`.o` 若实例化了同一模板特化，链接器会合并重复符号（Weak Symbol / COMDAT）。 |

```cpp
#include <iostream>

template <typename T>
class MyClass {
public:
    T data;
    explicit MyClass(T d) : data(d) {}
    void display() const { std::cout << "Data: " << data << "\n"; }
};

int main() {
    MyClass<int> obj1(42);       // 编译期实例化 MyClass<int>
    MyClass<double> obj2(3.14);  // 编译期实例化 MyClass<double>
    obj1.display();
    obj2.display();
    return 0;
}
```

---

## 20. 为什么模板类一般都放在头文件中？

| 原因 | 描述 |
| :--- | :--- |
| **编译期按需实例化** | C++ 按单个 `.cpp`（翻译单元）独立编译。编译器在调用点实例化模板时，必须看到模板的**完整定义**才能生成具体类型的机器码。 |
| **避免链接错误** | 若把模板声明放 `.h`、实现放 `.cpp`，编译实现文件时不知外部会用到哪些类型，不会生成具体代码；编译调用方时又看不到实现，最终导致链接期报 `undefined reference`。 |

> **例外**：如果模板只会被有限几种已知类型使用，也可以把实现放 `.cpp` 并在该 `.cpp` 末尾加上**显式实例化**（如 `template class MyClass<int>;`），从而隐藏实现并加快编译。

---

## 21. `#define` 宏定义、`const` 和 `static` 的区别？

| 特性 | `#define` 宏定义 | `const` | `static` |
| :--- | :--- | :--- | :--- |
| **处理阶段** | **预处理阶段**纯文本替换 | 编译期检查与处理 | 编译期与链接期处理 |
| **类型检查** | 无类型检查，易引发优先级与副作用坑 | 有严格类型检查 | 有严格类型检查 |
| **作用域** | 从定义处到文件末尾（或 `#undef`），不遵守块/类作用域 | 遵守块/类/命名空间作用域 | 局部静态：块作用域；文件静态：本翻译单元（内部链接）；类静态：类作用域 |
| **存储与生命周期** | 不分配内存（纯替换） | 运行期只读对象（未必是编译期常量，编译期常量用 `constexpr`）；未取地址的编译期常量可能被折叠进指令 | 静态存储区（`.data`/`.bss`），生命周期贯穿整个程序 |
| **调试支持** | 符号表中无宏名，调试困难 | 可调试查看变量值 | 可调试查看变量值 |

```cpp
#include <iostream>

#define PI 3.14159
const int MAX_SIZE = 100;
static int fileCounter = 0; // 仅本文件可见

void incrementCounter() {
    static int localCounter = 0; // 只初始化一次，生命周期贯穿程序
    ++localCounter;
    ++fileCounter;
    std::cout << "Local: " << localCounter << ", File: " << fileCounter << "\n";
}

int main() {
    std::cout << "PI: " << PI << ", MAX_SIZE: " << MAX_SIZE << "\n";
    incrementCounter();
    incrementCounter();
    return 0;
}
```

---

## 22. `new` 和 `malloc` 申请的是哪里的内存？如何减少内存碎片？

| 特性 | `new` | `malloc` |
| :--- | :--- | :--- |
| **性质** | C++ 运算符（可重载 `operator new`） | C 标准库函数 |
| **内存位置** | 自由存储区（默认底层通常在堆区，常调用 `malloc`） | 堆区 |
| **构造与初始化** | 分配内存后**自动调用构造函数** | 仅分配原始未初始化字节，不调用构造函数 |
| **返回类型** | 返回具体类型指针 `T*`，类型安全 | 返回 `void*`，在 C++ 中必须显式强转 |
| **大小计算** | 编译器自动计算所需字节数 | 需手动传入 `sizeof(...)` |
| **失败处理** | 默认抛出 `std::bad_alloc` 异常（`new(std::nothrow)` 返回 `nullptr`） | 返回 `NULL` / `nullptr` |
| **释放方式** | 配对 `delete` / `delete[]`（先调用析构函数） | 配对 `free`（仅释放内存） |

**减少内存碎片的策略**：
1. **使用内存池 / 对象池**：预分配大块内存并按固定尺寸切分复用，避免外部碎片；
2. **批量 / 预分配内存**：如 `std::vector::reserve`，减少频繁小块申请与释放；
3. **合并相邻空闲块**（如伙伴系统 Buddy Allocator）与使用现代高性能分配器（`jemalloc`、`tcmalloc`）；
4. **生命周期相近的对象集中分配**（Arena / Region 分配器，整体释放）。

```cpp
#include <cstdlib>
#include <iostream>

int main() {
    int* p1 = new int(5);
    std::cout << "new: " << *p1 << "\n";
    delete p1;

    int* p2 = static_cast<int*>(std::malloc(sizeof(int)));
    if (p2 != nullptr) {
        *p2 = 10;
        std::cout << "malloc: " << *p2 << "\n";
        std::free(p2);
    }
    return 0;
}
```

---

## 23. 实际情况中想动态分配内存但不确定大小怎么做？

1. **优先使用标准动态容器（最推荐）**：使用 `std::vector`、`std::string`、`std::deque` 等，按需自动扩容且符合 RAII（还可配合 `reserve()` 减少扩容次数）。
2. **运行时确定大小后一次性分配**：若在运行期拿到具体数量 `n` 且后续不再变长，可用 `std::make_unique<int[]>(n)`（或 `new int[n]` + `delete[]`，推荐智能指针管理数组）。
3. **手写动态扩容缓冲（底层场景）**：先申请初始容量，写满时按 1.5~2 倍重新分配、移动数据并释放旧内存（即 `std::vector` 的核心原理）。

```cpp
#include <iostream>
#include <memory>
#include <vector>

int main() {
    // 方式 1：数量完全未知，边读边扩容 -> std::vector
    std::vector<int> dynamicVec;
    for (int i = 0; i < 10; ++i) dynamicVec.push_back(i);

    // 方式 2：运行时拿到长度 n 且后续定长 -> std::unique_ptr<int[]>
    int n = 5;
    auto arr = std::make_unique<int[]>(n);
    for (int i = 0; i < n; ++i) arr[i] = i * 10;
    std::cout << "arr[4] = " << arr[4] << "\n";
    return 0;
}
```

---

## 24. 堆和栈的区别？

| 特性 | 堆（Heap） | 栈（Stack） |
| :--- | :--- | :--- |
| **管理方式** | 由程序员手动管理（`new`/`delete`、`malloc`/`free`）或通过 RAII 智能指针自动管理 | 由编译器和 CPU 自动分配与释放（随函数栈帧进出） |
| **存储内容** | 动态分配的对象与大块数据 | 局部变量、函数参数、返回地址、保存的寄存器上下文 |
| **空间大小** | 很大（受限于可用虚拟内存 / 物理内存） | 较小且有上限（Linux 默认通常 8MB，Windows 默认通常 1MB） |
| **分配效率** | 较慢（需查找空闲链表、可能加锁或触发系统调用） | 极快（只需移动栈指针 `SP` 一条指令） |
| **内存连续性与碎片** | 频繁申请释放易产生外部碎片，局部性较差 | 连续分配，无碎片，CPU 缓存命中率极高 |
| **生长方向** | 通常由低地址向高地址增长 | 多数架构（如 x86）由高地址向低地址增长 |
| **典型风险** | 内存泄漏、悬空指针、双重释放、内存碎片 | 栈溢出（Stack Overflow） |

---

## 25. C++ 栈溢出问题？如何防止栈溢出？

### 常见原因
| 情况 | 描述 | 示例 |
| :--- | :--- | :--- |
| **递归调用过深** | 虽有终止条件，但递归深度超出栈容量 | 深度达 $10^5$ 层的线性递归 |
| **无限递归** | 缺少终止条件或终止条件永远无法满足 | 递归函数无基准退出分支 |
| **过大的局部变量** | 在栈帧中声明超大数组或大结构体 | `int arr[10000000];`（约 40MB） |
| **过深的函数嵌套调用** | 大量函数层层嵌套调用且栈帧较大 | `funcA -> funcB -> funcC -> ...` |

### 防止措施
1. **大数据移至堆上**：大数组/大对象改用 `std::vector` 或 `std::make_unique<T[]>`；
2. **限制递归深度 / 改迭代**：将深层递归改写为显式栈（`std::stack`）迭代，或利用尾递归优化；
3. **确保递归有正确基准条件**；
4. **按需调整线程栈大小**（如 Linux `ulimit -s` 或 `pthread_attr_setstacksize`）。

```cpp
#include <iostream>
#include <vector>

// 演示多函数嵌套调用（若层级过深且局部变量大易栈溢出）
void funcC(int x) { std::cout << "funcC: " << x << "\n"; }
void funcB(int x) { funcC(x + 1); }
void funcA(int x) { funcB(x + 1); }

// 正确做法：大数据分配在堆上（用 vector 保证 RAII）
void safeLargeBuffer() {
    std::vector<int> arr(1000000, 0);
    arr[0] = 1;
    std::cout << "Allocated on heap safely, arr[0] = " << arr[0] << "\n";
}

int main() {
    funcA(1);
    safeLargeBuffer();
    return 0;
}
```

---

## 26. C++ 内存泄漏及检测工具？

**内存泄漏（Memory Leak）**：程序动态申请了堆内存，但在不再使用后未能释放（或丢失了指向该内存的所有指针），导致这部分内存在进程结束前无法被再次回收利用。长时间运行的服务会因此耗尽内存（OOM）。

**常见成因**：`new`/`malloc` 后忘记释放、函数提前 `return` 或抛出异常跳过 `delete`、`shared_ptr` 循环引用、基类缺少虚析构函数。

| 检测工具 | 特点与描述 |
| :--- | :--- |
| **AddressSanitizer (ASan)** | GCC/Clang/MSVC 内置编译器插桩工具（`-fsanitize=address`），高效检测越界、UAF 及内存泄漏（默认集成 LSan），性能开销小（约 2x）。 |
| **LeakSanitizer (LSan)** | 专门用于检测内存泄漏的轻量级工具（`-fsanitize=leak`），几乎无运行时性能开销。 |
| **Valgrind (Memcheck)** | Linux 下老牌强大的动态内存分析工具，无需重新编译代码，可查泄漏、未初始化读、非法访问，但运行慢（10x~50x）。 |
| **Visual Studio 诊断工具 / CRT 调试堆** | Windows 下内置内存快照对比与 `_CrtDumpMemoryLeaks()` 泄漏定位。 |

---

## 27. 介绍一下 RAII 思想，它是怎么保证没有资源泄漏的？

**RAII（Resource Acquisition Is Initialization，资源获取即初始化）** 是 C++ 管理资源（内存、文件句柄、互斥锁、网络连接等）的核心范式：

| 原则 | 描述 |
| :--- | :--- |
| **构造即获取** | 在对象的构造函数中获取资源，确保对象一旦构造完成即持有有效资源。 |
| **析构即释放** | 在对象的析构函数中释放资源，并通常禁止拷贝或正确实现移动/引用计数语义。 |
| **作用域绑定** | 利用栈对象离开作用域时由编译器**自动调用析构函数**的机制绑定资源生命周期。 |
| **异常安全** | 即使中途提前 `return` 或抛出异常触发栈展开（Stack Unwinding），局部 RAII 对象的析构函数依然会被保证执行，彻底杜绝资源泄漏。 |

典型标准库体现：`std::unique_ptr`、`std::shared_ptr`、`std::lock_guard`、`std::unique_lock`、`std::fstream`。

```cpp
#include <fstream>
#include <iostream>
#include <stdexcept>
#include <string>

class FileRAII {
    std::fstream file;
public:
    explicit FileRAII(const std::string& filename) {
        file.open(filename, std::ios::out | std::ios::trunc);
        if (!file.is_open()) {
            throw std::runtime_error("Unable to open file");
        }
    }
    FileRAII(const FileRAII&) = delete;
    FileRAII& operator=(const FileRAII&) = delete;

    ~FileRAII() {
        if (file.is_open()) {
            file.close(); // 无论正常退出还是抛异常都会自动关闭
        }
    }

    void write(const std::string& content) {
        if (file.is_open()) {
            file << content << "\n";
        }
    }
};

int main() {
    try {
        FileRAII f("example.txt");
        f.write("Hello, RAII!");
    } catch (const std::exception& e) {
        std::cerr << "Exception: " << e.what() << "\n";
    }
    return 0;
}
```

---

## 28. 友元函数？

**定义**：在类内用 `friend` 关键字声明的非成员函数（或另一个类的成员函数）。它**不是当前类的成员函数**（没有 `this` 指针），但被授予访问当前类 `private` 和 `protected` 成员的权限。常用于重载 `operator<<` / `operator>>` 等双目运算符。

```cpp
#include <iostream>

class MyClass {
private:
    int data;
public:
    explicit MyClass(int d) : data(d) {}
    friend void displayData(const MyClass& obj);
};

void displayData(const MyClass& obj) {
    std::cout << "Data: " << obj.data << "\n";
}

int main() {
    MyClass obj(42);
    displayData(obj);
    return 0;
}
```

---

## 29. 友元类？

**定义**：在类 A 中声明 `friend class B;`，则类 B 的所有成员函数都可以访问类 A 的 `private` 和 `protected` 成员。

**特点**：友元关系是**单向的**（B 是 A 的友元不代表 A 是 B 的友元）、**不可传递的**（C 是 B 的友元不代表 C 是 A 的友元）、**不可继承的**。

```cpp
#include <iostream>

class B;

class A {
private:
    int data;
public:
    explicit A(int d) : data(d) {}
    friend class B; // B 是 A 的友元类
};

class B {
public:
    void displayData(const A& obj) const {
        std::cout << "Data: " << obj.data << "\n";
    }
};

int main() {
    A objA(42);
    B objB;
    objB.displayData(objA);
    return 0;
}
```

---

## 30. 什么是虚函数？

1. **动态绑定（运行时多态）**：用 `virtual` 修饰的成员函数，当通过**基类指针或基类引用**调用时，会在运行期根据对象实际类型决定调用哪个重写版本。
2. **虚函数表（vtable）**：每个含虚函数的类在编译期生成一张函数指针数组，存放该类各虚函数的入口地址。
3. **虚表指针（vptr）**：每个含虚函数的类对象实例中隐含一个指向本类 `vtable` 的指针，在构造函数中完成初始化。

```cpp
#include <iostream>

class Base {
public:
    virtual void show() const { std::cout << "Base::show\n"; }
    virtual ~Base() = default;
};

class Derived : public Base {
public:
    void show() const override { std::cout << "Derived::show\n"; }
};

void callShow(const Base& b) {
    b.show(); // 运行期动态绑定
}

int main() {
    Base b;
    Derived d;
    callShow(b); // Base::show
    callShow(d); // Derived::show
    return 0;
}
```

---

## 31. 什么函数不能声明为虚函数？

| 函数类型 | 原因 |
| :--- | :--- |
| **构造函数** | 虚函数调用依赖对象内的 `vptr`，而 `vptr` 是在构造函数执行期间才完成初始化的，对象未构造完成前无法多态分发。 |
| **静态成员函数（`static`）** | 属于类本身而非具体对象，没有 `this` 指针，无法访问 `vptr`。 |
| **成员函数模板** | 虚函数表的条目数量和布局必须在编译期固定，而模板可被任意多种类型实例化，无法预先确定虚表大小。 |
| **普通非成员函数 / 友元函数** | 均不属于类的成员函数，不存在继承与重写概念。 |
| **内联函数（`inline`，特殊说明）** | **语法上可以声明为虚函数**。通过基类指针/引用动态多态调用时无法内联（退化为普通虚调用）；但通过对象本身静态调用（如 `obj.func()`）时编译器仍可内联展开。 |

---

## 32. 构造函数和析构函数能不能是虚函数？说明原因。

1. **构造函数不能是虚函数**：
   - 虚调用需要借助对象的 `vptr` 查找 `vtable`，而对象在构造开始前尚未存在、`vptr` 还未初始化，产生“鸡生蛋”矛盾。
   - 构造对象时类型在编译期必然明确，没有多态需求。
2. **析构函数可以是虚函数（且多态基类强烈建议声明为虚析构函数）**：
   - 对象销毁时 `vptr` 已经正确指向最终派生类的 `vtable`。
   - 当通过基类指针 `delete` 派生类对象时，若基类析构为虚函数，会先动态绑定调用派生类析构函数，再逐级向上调用基类析构函数；否则只调基类析构，导致派生类资源泄漏（且按 C++ 标准属于未定义行为 UB）。

---

## 33. 虚函数表在哪个阶段创建与分配？

1. **编译阶段**：编译器分析类定义，为每个含虚函数的类生成对应的虚函数表数据结构（写入目标文件的只读数据段）。
2. **链接阶段**：链接器合并各目标文件，对同名类的重复虚表去重（COMDAT），为每张虚表分配最终的只读内存地址，并解析填入各虚函数的实际地址。
3. **运行阶段**：创建对象时，在构造函数体执行前（基类构造→派生类构造过程中），由编译器插入的隐藏代码将对象内部的 `vptr` 依次初始化/更新为当前正在构造类的 `vtable` 地址。

---

## 34. 没有虚函数的话，C++ 如何实现多态？

| 方式 | 多态类型 | 描述 |
| :--- | :--- | :--- |
| **函数重载 / 模板（含 CRTP 奇异递归模板模式）** | 编译期静态多态 | 零运行时开销，可内联优化（如 `class Derived : public Base<Derived>`）。 |
| **函数指针 / 回调结构体** | 运行期动态多态 | C 风格手动虚表（如 Linux 内核的 `file_operations` 结构体）。 |
| **`std::function` + Lambda** | 运行期动态多态 | 基于类型擦除的统一可调用接口。 |
| **`std::variant` + `std::visit`** | 运行期闭集多态 | C++17 值语义多态，无堆分配、无虚函数表开销，适合候选类型已知的集合。 |

---

## 35. 同一个类的不同对象的虚函数表是同一个吗？

**是的。** 同一个类的所有对象实例共享同一张全局唯一的虚函数表（`vtable`），每个对象各自保存一个 `vptr` 指针，全部指向这张共享的 `vtable`。

```cpp
#include <iostream>

class Base {
public:
    virtual void show() { std::cout << "Base show\n"; }
    virtual ~Base() { std::cout << "Base dtor\n"; }
};

class Derived : public Base {
public:
    void show() override { std::cout << "Derived show\n"; }
    ~Derived() override { std::cout << "Derived dtor\n"; }
};

int main() {
    Base* b = new Derived();
    b->show(); // 通过 Derived 的 vtable 调用 Derived::show
    delete b;  // 通过虚析构依次调用 ~Derived -> ~Base
    return 0;
}
```

---

## 36. 虚函数表存放在内存的什么区？`vptr` 的初始化时机与位置？

### 虚函数表（`vtable`）
- **归属与共享**：属于**类**所有，全局共享，编译链接期已确定大小与内容，不在堆区动态分配。
- **存储区域**：在 Linux/ELF 下通常位于只读数据段（`.rodata` 或 `.data.rel.ro`）；在 Windows/PE 下通常位于只读常量段（`.rdata`）。

### 虚表指针（`vptr`）
- **归属与区域**：作为对象实例隐藏成员，随对象存储在对应区域（局部对象在栈上，`new` 对象在堆上，全局对象在数据段）。
- **对象内位置**：主流编译器（GCC/Clang/MSVC）在单继承下通常将 `vptr` 放在对象内存布局最前端；多继承场景下对象内可能包含多个 `vptr`（分布于各个带虚函数的基类子对象起始处）。
- **初始化时机**：在**构造函数执行期间**初始化。构造派生类时，`vptr` 会先指向基类虚表，基类构造完成后再更新为派生类虚表（因此构造和析构期间调用虚函数不会动态绑定到子类）。

---

## 37. 虚函数表是对象拥有还是类拥有？

**类拥有。** 每个含虚函数的类只有一张 `vtable`；而每个对象实例各自拥有一个指向该表的指针 `vptr`。

---

## 38. 虚函数内部调用非虚函数，调用的是基类还是派生类的？

**核心结论**：非虚函数是**编译期静态绑定**的，绑定依据是**当前正在执行的虚函数体所属类（即 `this` 指针的静态类型）**，而非调用方手里的基类指针类型或对象的实际动态类型。

- 若派生类**重写了**该虚函数：运行期进入 `Derived::show()`，此时 `this` 类型为 `Derived*`，其内部调用非虚函数 `print()` 会静态绑定到 **`Derived::print()`**。
- 若派生类**未重写**该虚函数：运行期进入 `Base::show()`，此时 `this` 类型为 `Base*`，即便实际对象是 `Derived`，其内部调用非虚函数 `print()` 依然静态绑定到 **`Base::print()`**。

```cpp
#include <iostream>

class Base {
public:
    virtual void show1() { print(); } // this 为 Base* -> 固定调 Base::print()
    virtual void show2() { print(); } // this 为 Base* -> 固定调 Base::print()
    void print() { std::cout << "Base::print\n"; }
    virtual ~Base() = default;
};

class Derived : public Base {
public:
    void show1() override { print(); } // this 为 Derived* -> 固定调 Derived::print()
    // 未重写 show2()
    void print() { std::cout << "Derived::print\n"; }
};

int main() {
    Derived d;
    Base* b = &d;
    b->show1(); // 进入 Derived::show1() -> 输出 Derived::print
    b->show2(); // 进入 Base::show2()    -> 输出 Base::print（而非 Derived::print！）
    return 0;
}
```

---

## 39. 纯虚函数的实现原理？

- **语法**：在虚函数声明末尾加 `= 0`（如 `virtual void show() = 0;`）。包含至少一个纯虚函数的类称为**抽象类**，不能直接实例化。
- **底层原理**：抽象类依然有自己的 `vtable`，其中纯虚函数对应的槽位通常填入一个运行期占位错误处理函数（GCC/Clang 为 `__cxa_pure_virtual`，MSVC 为 `_purecall`），以防在基类构造/析构期间意外触发纯虚调用。派生类重写所有纯虚函数后，派生类的 `vtable` 中对应槽位被替换为具体实现地址，即可实例化。
- **常见误区**：纯虚函数**可以有函数体实现**（必须在类外定义），派生类可通过 `Base::show()` 显式调用其默认逻辑；特别是**纯虚析构函数必须提供类外定义**，因为派生类析构最后一定会调用基类析构函数。

```cpp
#include <iostream>

class Base {
public:
    virtual void show() = 0;
    virtual ~Base() = default;
};

class Derived : public Base {
public:
    void show() override {
        std::cout << "Derived::show\n";
    }
};

int main() {
    Derived d;
    Base* b = &d;
    b->show();
    return 0;
}
```

---

## 40. 纯虚函数的使用场景有哪些？

1. **定义纯接口（Interface / 契约）**：强制所有具体派生类必须实现统一的行为规范（如插件接口、驱动接口、回调接口）。
2. **框架与策略解耦（多态调用）**：上层框架只依赖抽象基类指针或引用编程，新增业务实现时无需修改框架代码（符合开闭原则）。

```cpp
#include <iostream>

class Shape {
public:
    virtual void draw() const = 0;
    virtual ~Shape() = default;
};

class Circle : public Shape {
public:
    void draw() const override { std::cout << "Drawing Circle\n"; }
};

class Square : public Shape {
public:
    void draw() const override { std::cout << "Drawing Square\n"; }
};

void renderShape(const Shape& shape) { shape.draw(); }

int main() {
    Circle c;
    Square s;
    renderShape(c);
    renderShape(s);
    return 0;
}
```

---

## 41. 虚继承解决什么问题？

**解决多继承中的菱形继承（钻石继承）问题**：当 `Derived1` 和 `Derived2` 都继承自 `Base`，而 `Final` 同时继承 `Derived1` 和 `Derived2` 时，普通继承会导致 `Final` 内部存在**两份 `Base` 子对象**，引起数据冗余和访问二义性。

通过 **`virtual` 继承**，编译器借助虚基类表/虚基类指针（`vbtable` / `vbptr` 或 Itanium ABI 中的 `vtable` 虚基类偏移）保证最派生类 `Final` 中**只存在唯一一份共享的 `Base` 子对象**。

```cpp
#include <iostream>

class Base {
public:
    int value = 0;
};

class Derived1 : virtual public Base {};
class Derived2 : virtual public Base {};
class Final : public Derived1, public Derived2 {};

int main() {
    Final f;
    f.value = 10; // 无二义性，且只有一份 Base::value
    std::cout << "Final value: " << f.value << "\n";
    return 0;
}
```

---

## 42. 野指针和悬空指针的概念与区别？

| 类型 | 定义 | 常见原因 | 预防措施 |
| :--- | :--- | :--- | :--- |
| **野指针（Wild Pointer）** | 指向随机、未知、无效内存地址的指针 | 指针声明后**未初始化**即使用 | 定义时即初始化为有效地址或 `nullptr` |
| **悬空指针（Dangling Pointer）** | 曾经指向合法对象，但该对象已被释放或超出作用域后仍指向原地址的指针 | `delete`/`free` 后未置空；返回局部变量的地址 | 释放后立即置 `nullptr`；优先使用智能指针（`unique_ptr`/`shared_ptr`/`weak_ptr`） |

```cpp
#include <iostream>

int main() {
    int* safePtr = nullptr; // 避免未初始化成为野指针

    int* p = new int(10);
    delete p;
    p = nullptr; // 释放后置空，避免成为悬空指针
    (void)safePtr;
    return 0;
}
```

---

## 43. 内存对齐？

### 为什么要内存对齐？
1. **提高 CPU 访存效率**：CPU 按字长（如 4/8 字节）粒度读取内存，对齐的数据一次访存即可取完，未对齐可能跨总线边界触发两次读取与拼接。
2. **硬件平台限制**：部分 RISC 架构（早期 ARM、SPARC、MIPS 等）访问未对齐地址会直接触发硬件总线异常（`SIGBUS`）。
3. **提高缓存行利用率与原子性**：减少数据跨 Cache Line（通常 64 字节）分裂，且硬件原子操作通常要求操作数自然对齐。

### 结构体对齐规则
1. 第一个成员偏移量为 0；后续每个成员的偏移量必须是 `min(自身大小, 对齐模数)` 的整数倍；
2. 结构体总大小必须是 `min(最大成员对齐值, 对齐模数)` 的整数倍。

```cpp
#include <iostream>

// 默认自然对齐（假设 int 为 4 字节）
// 内存布局：[char x (1) + pad (3)] [int a (4)] [char y (1) + pad (3)] [int b (4)] [char z (1) + pad (3)] [int c (4)]
// 总大小 = 24 字节
struct NaturalAligned {
    char x; // offset 0
    int a;  // offset 4（前填 3 字节）
    char y; // offset 8
    int b;  // offset 12（前填 3 字节）
    char z; // offset 16
    int c;  // offset 20（前填 3 字节）
};

// 强制按 1 字节紧凑对齐（无任何填充字节）
// 内存布局：[char x (1)][int a (4)][char y (1)][int b (4)][char z (1)][int c (4)]
// 总大小 = 15 字节（常用于网络协议头紧凑序列化，但可能降低访问性能）
#pragma pack(push, 1)
struct PackedStruct {
    char x;
    int a;
    char y;
    int b;
    char z;
    int c;
};
#pragma pack(pop)

int main() {
    std::cout << "NaturalAligned: " << sizeof(NaturalAligned) << "\n"; // 24
    std::cout << "PackedStruct:   " << sizeof(PackedStruct) << "\n";   // 15
    return 0;
}
```

---

## 44. `extern` 关键字的作用？

`extern` 在 C++ 中有三大核心用途：

1. **声明外部变量或函数（跨文件共享）**：
   - 表示该变量/函数在**其他翻译单元（`.cpp`）中定义**，此处仅为声明，不分配存储空间（默认函数声明自带 `extern`，全局变量则需显式写 `extern int g_val;`）。
   - 对 `const` 全局变量加上 `extern` 可将其默认的内部链接性改为外部链接性。
2. **`extern "C"`（C/C++ 混合编程链接规范）**：
   - C++ 为支持重载会对函数名做名称改编（Name Mangling）；`extern "C"` 指示 C++ 编译器按 **C 语言的符号命名与调用约定**编译/链接函数，从而允许 C++ 调用 C 编译的库，或向 C 暴露 C++ 接口。
   - 注意：`extern "C"` 块内**不能**出现函数重载，且因取消了名称修饰，反而需要开发者自行避免全局符号重名。
3. **`extern template`（C++11 显式实例化声明）**：
   - 告诉编译器不要在当前 `.cpp` 中重复实例化指定模板（如 `extern template class std::vector<int>;`），链接时使用其他 `.cpp` 中显式实例化的版本，加快大型工程编译速度。

```cpp
// 常见兼容 C 和 C++ 的头文件写法：
#ifdef __cplusplus
extern "C" {
#endif

void c_library_func(int x);

#ifdef __cplusplus
}
#endif
```

---

## 45. C++ 编译流程？

| 阶段 | 工具 | 核心任务 | 典型产物 |
| :--- | :--- | :--- | :--- |
| **1. 预处理** | 预处理器（`cpp`） | 展开 `#include`、替换 `#define` 宏、处理条件编译（`#if`/`#ifdef`）、删除注释 | `.i` / `.ii` |
| **2. 编译** | 编译器（`cc1plus`） | 词法分析 → 语法分析 → 语义分析 → 中间代码（IR）生成与优化 → 生成汇编代码 | `.s` |
| **3. 汇编** | 汇编器（`as`） | 将汇编代码逐条翻译为机器指令，生成可重定位目标文件 | `.o` / `.obj` |
| **4. 链接** | 链接器（`ld`） | 合并多个目标文件与静态/动态库，完成符号解析与地址重定位，生成可执行文件 | 可执行文件 / `.so` / `.dll` |

---

## 46. 编译器在底层如何实现函数重载？

通过 **名称改编（Name Mangling / 名字修饰）**：编译器在编译阶段把函数名、所在命名空间/类名以及**形参类型列表**（不含返回类型）编码成唯一的底层符号名，供汇编器与链接器区分。

```cpp
void foo(int) {}    // GCC/Clang (Itanium ABI) 改编后可能为 _Z3fooi
void foo(double) {} // GCC/Clang (Itanium ABI) 改编后可能为 _Z3food
```

> **为什么不能仅靠返回值不同来重载？** 因为调用处经常忽略返回值（如直接写 `foo(1);`），编译器无法仅凭调用表达式确定要匹配哪个版本，因此返回类型不参与重载决议与符号区分。

---

## 47. C++ 函数调用的传参与压栈过程？

函数调用的具体细节取决于 CPU 架构与**调用约定（Calling Convention）**：

1. **参数传递**：
   - **现代 64 位系统（x86-64 System V ABI / Linux）**：前 6 个整型/指针参数依次通过寄存器 `RDI, RSI, RDX, RCX, R8, R9` 传递，浮点参数用 `XMM0~XMM7`，超出部分才**从右到左**压栈。（Windows x64 则用 `RCX, RDX, R8, R9`）。
   - **传统 32 位 x86（`cdecl`）**：全部参数从右到左压入栈中。
2. **保存返回地址并跳转**：执行 `CALL` 指令，将下一条指令地址（返回地址）压栈，并跳转到被调函数入口。
3. **建立新栈帧（Prologue）**：将调用方的基址指针 `RBP`/`EBP` 压栈，令当前 `RBP = RSP`，再下移 `RSP` 为局部变量分配空间并保存 callee-saved 寄存器。
4. **执行函数体并存返回值**：返回值通常存入 `RAX`/`EAX`（或浮点 `XMM0`，大对象通过隐藏指针写回调用方栈空间）。
5. **销毁栈帧并返回（Epilogue）**：恢复被保存寄存器与旧 `RBP`、释放局部栈空间，执行 `RET` 弹出返回地址跳回调用点（由调用方或被调方按约定清理栈上传参）。

---

## 48. 什么是回调函数？回调函数的使用场景？

**定义**：通过将函数指针、`std::function` 或 Lambda 作为参数传递给另一个函数/模块，由对方在特定事件发生或条件满足时“反向调用”的函数。

| 使用场景 | 描述 | 示例 |
| :--- | :--- | :--- |
| **事件驱动 / GUI** | 响应用户交互事件 | 按钮点击回调、鼠标键盘事件回调 |
| **异步 I/O 与网络编程** | I/O 就绪或任务完成时触发后续处理 | `epoll` 事件处理器、HTTP 异步响应回调 |
| **定时器** | 定时到期自动触发逻辑 | 心跳发送、超时检测回调 |
| **算法定制 / 函数式** | 注入自定义策略或比较规则 | `std::sort` 比较器、`std::for_each` |

```cpp
#include <iostream>

using Callback = void (*)(int);

void performAction(int value, Callback cb) {
    if (value > 0 && cb != nullptr) {
        cb(value);
    }
}

void myCallback(int num) {
    std::cout << "Callback called with: " << num << "\n";
}

int main() {
    performAction(5, myCallback);
    return 0;
}
```

---

## 49. 内联函数和宏定义的区别？

| 特性 | 内联函数（`inline`） | 宏定义（`#define`） |
| :--- | :--- | :--- |
| **处理阶段** | **编译阶段**由编译器按需内联展开 | **预处理阶段**机械文本替换 |
| **类型检查** | 完整参数与返回值类型检查 | 无类型检查 |
| **作用域** | 遵守类/命名空间/块作用域，可访问类私有成员 | 无作用域概念，易污染全局名称 |
| **求值安全性** | 实参仅求值一次，无优先级与副作用陷阱 | 缺括号会算错，带括号遇到 `++a` 仍会多次求值 |
| **调试支持** | 支持断点与单步调试 | 预处理后宏名消失，难以调试 |

```cpp
#include <iostream>

#define SQUARE_NO_PAREN(x) x * x       // 缺括号：运算符优先级错误
#define SQUARE_PAREN(x)    ((x) * (x)) // 有括号：但仍有参数多次求值副作用

inline int square(int x) { return x * x; }

int main() {
    int a = 5;
    std::cout << "No paren macro: " << SQUARE_NO_PAREN(a + 1) << "\n"; // 展开 5 + 1 * 5 + 1 = 11（错）
    std::cout << "Paren macro:    " << SQUARE_PAREN(a + 1) << "\n";    // 展开 ((5+1)*(5+1)) = 36

    int b = 5;
    std::cout << "Macro side-effect: " << SQUARE_PAREN(++b) << "\n";   // ++b 被执行两次！结果未定义/非预期
    int c = 5;
    std::cout << "Inline safe:       " << square(++c) << "\n";         // ++c 只求值一次，结果 36
    return 0;
}
```

---

## 50. 如何正确使用内联函数？

1. **适用场景**：函数体短小（通常几行代码、无复杂循环/递归）、调用非常频繁（如 getter/setter、小型数学工具函数）。
2. **理解 `inline` 的真实语义**：
   - 对**内联展开**：`inline` 只是给编译器的**建议**，最终是否展开由编译器综合函数体积、复杂度、优化等级（`-O2`/`-O3`）决定；
   - 对**链接属性**（现代 C++ 更核心的作用）：允许同一函数定义出现在多个翻译单元（如头文件）中而不违反 ODR（单一定义规则）。
3. **常见误区**：过大的函数强行内联会导致**代码膨胀**，降低指令缓存（I-Cache）命中率，反而拖慢程序。

---

## 51. 浅拷贝和深拷贝的区别？

| 特性 | 浅拷贝（Shallow Copy） | 深拷贝（Deep Copy） |
| :--- | :--- | :--- |
| **复制内容** | 仅按位复制对象成员的值（指针成员只复制地址值） | 为指针成员重新申请独立堆内存，并复制所指向的数据 |
| **资源归属** | 多个对象共享同一块底层内存 | 每个对象拥有各自独立的内存副本 |
| **潜在危害** | 修改一方会影响另一方；对象析构时会发生 **Double Free（双重释放）崩溃** | 彼此完全隔离，析构安全（代价是额外内存分配与拷贝开销） |

```cpp
#include <iostream>

// 正确实现深拷贝（遵循三/五法则）
class DeepBuffer {
private:
    int* data;
public:
    explicit DeepBuffer(int val) : data(new int(val)) {}

    // 深拷贝构造：重新分配独立内存
    DeepBuffer(const DeepBuffer& other) : data(new int(*other.data)) {}

    // 深拷贝赋值（注意自赋值检查）
    DeepBuffer& operator=(const DeepBuffer& other) {
        if (this != &other) {
            *data = *other.data;
        }
        return *this;
    }

    ~DeepBuffer() { delete data; }

    int get() const { return *data; }
    void set(int val) { *data = val; }
};

int main() {
    DeepBuffer b1(100);
    DeepBuffer b2 = b1; // 深拷贝：各自拥有独立堆内存，析构不会 Double Free
    b2.set(200);
    std::cout << "b1 = " << b1.get() << ", b2 = " << b2.get() << "\n"; // 100, 200
    return 0;
}
```

---

## 52. 隐式转换及如何消除隐式转换？

- **隐式类型转换**：编译器在无需程序员显式指定的情况下，自动将一种类型转换为另一种类型（包括内置类型提升/截断、单参数构造函数触发的转换、用户自定义类型转换运算符触发的转换）。
- **消除方法**：
  1. 在单参数构造函数（或除第一个外均有默认值的构造函数）前加 **`explicit`**；
  2. C++11 起，在**类型转换运算符**前加 **`explicit`**（如 `explicit operator bool() const;`），防止对象在算术表达式中被意外隐式转为 `bool`/`int`（但仍可用于 `if (obj)` 等上下文布尔判断）。

---

## 53. 说一下零拷贝？

**定义**：在数据传输（如文件读写、网络发包）过程中，尽量消除或减少数据在**内核空间与用户空间之间**的 CPU 拷贝次数以及上下文切换次数，从而大幅降低 CPU 负载与内存带宽占用。

**常见实现技术（Linux）**：
1. **`mmap` + `write`**：将文件内核页缓存映射到用户进程虚拟地址空间，免去内核到用户的拷贝（减少为 1 次 CPU 拷贝 + 2 次 DMA 拷贝）。
2. **`sendfile`**：数据直接在内核态从文件描述符发往 Socket 缓冲区，不经过用户空间；配合网卡 **SG-DMA（Scatter-Gather DMA）** 可做到 **0 次 CPU 拷贝**。
3. **`splice`**：借助内核管道在两个文件描述符之间直接移动数据，无需拷贝到用户态。
4. **DMA（Direct Memory Access）**：硬件外设直接与主存传输数据，无需 CPU 逐字节搬运。

---

## 54. `strlen` 和 `sizeof` 的区别？

| 特性 | `strlen` | `sizeof` |
| :--- | :--- | :--- |
| **本质** | C 标准库函数（`<cstring>`） | C/C++ 编译期运算符（不求值表达式） |
| **计算时机** | **运行期**逐字节扫描直到遇到第一个 `'\0'` | **编译期**确定（C99 变长数组除外） |
| **参数要求** | 必须是以 `'\0'` 结尾的 `const char*` 指针 | 变量、类型名、数组、指针或表达式均可 |
| **结果含义** | 字符串实际字符数，**不包含**末尾 `'\0'` | 所占内存总字节数；对字符数组**包含**末尾 `'\0'` |
| **返回类型** | `std::size_t` | `std::size_t` |

```cpp
#include <cstring>
#include <iostream>

int main() {
    char str[] = "Hello";
    std::cout << "strlen(str): " << std::strlen(str) << "\n"; // 5
    std::cout << "sizeof(str): " << sizeof(str) << "\n";      // 6（含 '\0'）

    int arr[] = {1, 2, 3, 4, 5};
    std::cout << "array count: " << sizeof(arr) / sizeof(arr[0]) << "\n"; // 5
    return 0;
}
```

---

## 55. 头文件如何避免重复包含与重定义问题？

1. **传统头文件保护符（Include Guards，100% 符合 C++ 标准）**：
   ```cpp
   #ifndef MY_HEADER_H
   #define MY_HEADER_H
   // 头文件内容
   #endif
   ```
2. **`#pragma once`**：主流编译器（GCC/Clang/MSVC）均支持，简洁无宏名冲突风险（非严格 ISO 标准，但工程广泛使用）。
3. **避免链接期重定义**：头文件中只放声明、类定义、模板定义、`inline` 函数、`constexpr` 或 C++17 `inline` 变量，不要在头文件中直接定义普通的非 `inline` 全局变量或非 `inline` 普通函数。

---

## 56. 静态多态与动态多态的区别？

| 特性 | 静态多态（编译期多态） | 动态多态（运行期多态） |
| :--- | :--- | :--- |
| **实现方式** | 函数重载、运算符重载、模板（泛型编程 / CRTP） | 继承 + 虚函数（`vtable` / `vptr`） |
| **绑定时机** | 编译期确定调用目标 | 运行期通过 `vptr` 查 `vtable` 决定 |
| **运行性能** | 极高，可内联优化，无虚表空间/查表开销 | 存在一次间接寻址开销且通常难以内联 |
| **灵活性** | 需在编译期知晓所有类型，易造成代码膨胀 | 支持异构容器（如 `vector<Base*>`）与运行期动态扩展（如插件 `.so`） |

---

## 57. 重载、重写与隐藏的区别？

| 特性 | 重载（Overload） | 重写 / 覆盖（Override） | 隐藏 / 重定义（Hide） |
| :--- | :--- | :--- | :--- |
| **作用域** | **同一作用域**内 | 基类与派生类之间 | 基类与派生类之间 |
| **函数签名** | 同名、**参数列表不同**（与返回值无关） | 同名、**参数列表和 const 限定完全相同**（返回值相同或协变） | 同名，但**基类非虚**，或虽为虚但**参数列表不同** |
| **关键字** | 无需特殊关键字 | 基类须有 `virtual`，派生类建议加 `override` | 无需特殊关键字 |
| **多态性** | 静态多态 | 动态多态 | 无动态多态（派生类名字遮蔽基类同名函数） |

```cpp
#include <iostream>

class Base {
public:
    virtual void display() const { std::cout << "Base::display\n"; }
    virtual ~Base() = default;
};

class Derived : public Base {
public:
    void display() const override { std::cout << "Derived::display (override)\n"; }
    void display(int x) const { std::cout << "Derived::display(int): " << x << " (overload)\n"; }
};

int main() {
    Base* ptr = new Derived();
    ptr->display(); // 重写：动态绑定到 Derived::display()
    delete ptr;

    Derived d;
    d.display();    // Derived::display()
    d.display(10);  // Derived 内的重载版本
    return 0;
}
```

---

## 58. 临时对象在什么时候会产生？生命周期何时延长？

### 常见产生场景
1. **隐式类型转换**：如实参类型与形参类型不一致（传 `"abc"` 给 `const std::string&`），构造临时对象。
2. **按值传递 / 按值返回**（在未触发拷贝消除/RVO 时）。
3. **表达式求值与运算符重载**：如 `a + b`、`it++` 后置自增。
4. **显式构造匿名对象**：如 `MyClass(1, 2)`。

### 临时对象的生命周期规则
- **默认规则**：临时对象在创建它的**完整表达式（Full-expression）结束（即分号 `;` 处）**立即销毁。
- **生命周期延长**：当局部临时对象直接绑定到一个**局部 `const` 左值引用（`const T&`）**或**局部右值引用（`T&&`）**时，其生命周期延长至与该引用变量相同。
- **⚠️ 严禁踩坑**：
  - 函数参数中的 `const T&` 只在函数调用期间存活（源于调用方的完整表达式），**不会**跨出调用点；
  - **函数返回局部临时对象的 `const T&` 绝不会延长其生命周期**！函数返回后临时对象立刻销毁，返回的是**悬空引用（未定义行为）**！

---

## 59. C++ 的返回值优化（RVO / NRVO）？

1. **RVO（Return Value Optimization，针对纯右值匿名临时对象）**：
   - 如 `return MyClass();`。编译器直接在调用方接收对象的内存地址上构造对象，跳过临时对象创建与拷贝/移动。
   - **C++17 起写入标准为强制拷贝消除（Guaranteed Copy Elision）**：即使将拷贝构造和移动构造都 `= delete`，`return MyClass();` 也能正常编译！
2. **NRVO（Named Return Value Optimization，针对具名局部对象）**：
   - 如 `MyClass obj; return obj;`。属于编译器**可选优化**（即使在 C++17 下也非强制，例如多分支返回不同局部对象时无法触发），因此仍要求类具有可访问的移动或拷贝构造函数。

```cpp
#include <iostream>

class MyClass {
public:
    MyClass() { std::cout << "Ctor\n"; }
    MyClass(const MyClass&) { std::cout << "Copy Ctor\n"; }
    MyClass(MyClass&&) noexcept { std::cout << "Move Ctor\n"; }
    ~MyClass() { std::cout << "Dtor\n"; }
};

MyClass createRVO() {
    return MyClass(); // RVO（C++17 强制原地构造）
}

MyClass createNRVO() {
    MyClass obj;
    return obj;       // NRVO（编译器常见优化，不建议写成 return std::move(obj)，会破坏 NRVO）
}

int main() {
    MyClass a = createRVO();
    MyClass b = createNRVO();
    return 0;
}
```

---

## 60. 局部 `static` 变量为什么是线程安全的？

- **C++11 标准保证（Magic Statics）**：控制流首次经过块作用域（函数内）的局部静态变量声明时，若多个线程并发进入，**标准保证仅有一个线程执行初始化，其他线程阻塞等待直到初始化完成**；若初始化抛异常，则视为未完成，等待线程会再次尝试。
- **底层实现机制**：编译器在初始化代码外围自动生成隐式守护变量（Guard Variable），通过类似**双重检查锁定（DCLP）+ 原子读取/互斥锁**（如 Itanium ABI 的 `__cxa_guard_acquire` / `__cxa_guard_release`）保证一次性初始化且后续访问近乎零锁开销。
- **⚠️ 必须注意的边界**：
  - 线程安全**仅限于“首次初始化”阶段**！初始化完成后，多线程对该局部 `static` 变量的**后续并发读写并不线程安全**，仍需自行加锁或使用原子操作；
  - 全局/类静态变量的动态初始化在 `main()` 之前单线程阶段执行（无并发问题），但同样不保证后续读写线程安全，且跨文件存在静态初始化顺序问题（可用 C++20 `constinit` 或局部静态单例规避）。

---

## 61. `memcpy`、`memmove` 和 `strcpy` 的区别？

| 函数 | 复制内容 | 结束条件 | 内存重叠安全 |
| :--- | :--- | :--- | :---: |
| **`memcpy`** | 任意二进制内存块 | 指定字节数 `n` | **否**（源与目的重叠为 UB） |
| **`memmove`** | 任意二进制内存块 | 指定字节数 `n` | **是**（根据地址高低选择正向或反向拷贝） |
| **`strcpy`** | C 风格字符串 | 遇到 `'\0'` 停止（连同 `'\0'` 一起拷贝） | **否**（且易缓冲区溢出，推荐使用 `strncpy` 或 `std::string`） |

---

## 62. 在成员函数中调用 `delete this` 会出现什么问题？

类成员函数的代码存放在代码段，对象内存仅包含数据成员和 `vptr`。调用 `delete this` 在语法上是允许的，但极度危险，**仅在同时满足以下全部前提时行为才良定义**：
1. 当前对象**必须**是通过普通 `new` 分配在堆上的（栈对象、全局对象、`new[]` 数组元素调用 `delete this` 直接导致未定义行为/崩溃）；
2. 调用 `delete this` 之后，**绝不能再访问任何非静态成员变量、虚函数（依赖 `vptr`）或任何隐式使用 `this` 的表达式**；
3. 调用结束后，外部调用方**绝不能再解引用指向该对象的指针**，且不能出现析构链中重复 `delete this`。

一旦违反上述任意一条，结果均为**未定义行为（UB）**。现代 C++ 中应使用 `std::shared_ptr` / `std::enable_shared_from_this` 替代 `delete this`。

---

## 63. C++ 的四种强制类型转换是什么？

相比 C 风格 `(Type)expr` 的粗暴转换，C++ 提供四种语义明确、便于静态检索和编译器检查的转换运算符：

| 转换运算符 | 主要用途与检查机制 | 常见面试注意点 |
| :--- | :--- | :--- |
| **`static_cast<T>(expr)`** | 编译期良性转换：基础类型互转（`int ↔ double`）、`void*` 转回具体指针、有继承关系的指针/引用向上转（安全）或向下转（无运行期检查）。 | 不能去掉 `const`/`volatile`；无继承关系的指针不能互转；**虚继承下不能从虚基类向下转为派生类**。 |
| **`dynamic_cast<T>(expr)`** | 运行期安全的多态向下转型与交叉转型，依赖虚表中的 **RTTI**（运行时类型信息）。 | **向下/交叉转型时源基类必须至少有一个虚函数**（向上转型无需虚函数）。失败时：指针返回 `nullptr`，引用抛出 `std::bad_cast` 异常。有运行期开销。 |
| **`const_cast<T>(expr)`** | **唯一能去掉**底层 `const` / `volatile` 属性的转换（仅限指针、引用或指向数据成员的指针）。 | 若原对象本身就是真 `const`（可能位于只读内存），强行 `const_cast` 后修改仍是**未定义行为（UB）**。 |
| **`reinterpret_cast<T>(expr)`** | 底层比特位重解释：任意无关指针类型互转、指针与整数（`std::uintptr_t`）互转。 | 几乎无类型安全检查，强依赖硬件平台与字节序，仅在底层系统编程中谨慎使用。 |

---

# 第二章 C++11 常用与进阶特性

## 1. 自动类型推导（`auto`）

`auto` 允许编译器根据初始化表达式自动推导变量类型，大幅简化迭代器、模板等冗长类型书写。

- **规则**：`auto` 按值推导时会**丢弃顶层 `const` 和引用**；如需保留，须显式写 `const auto&` 或 `auto&`。
- **限制**：`auto` 变量必须初始化；C++11 中不能用于函数形参（C++20 简写函数模板才支持）和类非静态成员变量。

```cpp
#include <iostream>
#include <map>
#include <string>
#include <vector>

// C++11 尾置返回类型
auto add(int a, int b) -> decltype(a + b) { return a + b; }

int main() {
    auto i = 42;      // int
    auto d = 3.14;    // double
    auto s = "Hello"; // const char*

    std::vector<int> vec = {1, 2, 3};
    auto it = vec.begin(); // std::vector<int>::iterator

    std::map<int, std::string> mp = {{1, "one"}, {2, "two"}};
    auto mit = mp.begin();
    std::cout << i << ", " << d << ", " << s << ", " << *it << ", " << mit->second
              << ", sum=" << add(3, 4) << "\n";
    return 0;
}
```

---

## 2. 范围 `for` 循环

语法：`for (declaration : expression)`，适用于原生数组及所有提供 `begin()`/`end()` 迭代器的容器。

- **只读遍历大对象**：推荐 `const auto&`（避免拷贝）。
- **原地修改元素**：使用 `auto&`。
- **注意**：遍历期间不要对容器做会导致迭代器失效的增删操作（如 `vector::push_back`）。

```cpp
#include <iostream>
#include <map>
#include <string>
#include <vector>

int main() {
    std::vector<int> vec = {1, 2, 3, 4, 5};
    for (auto& v : vec) v *= 2;
    for (const auto& v : vec) std::cout << v << " ";
    std::cout << "\n";

    std::map<int, std::string> mp = {{1, "one"}, {2, "two"}};
    for (const auto& kv : mp) {
        std::cout << kv.first << " => " << kv.second << "\n";
    }
    return 0;
}
```

---

## 3. Lambda 表达式

匿名函数对象语法：`[捕获列表](参数列表) mutable(可选) noexcept(可选) -> 返回类型(可选) { 函数体 }`。

- **底层原理**：编译器为每个 Lambda 生成一个唯一的匿名闭包类（Functor），捕获的变量成为其成员变量，函数体成为重载的 `operator()`（默认为 `const`，加 `mutable` 后才可在函数体内修改按值捕获的副本）。
- **常见捕获方式**：
  - `[]`：不捕获；`[=]`：按值默认捕获；`[&]`：按引用默认捕获；
  - `[x, &y]`：混合捕获；`[this]`：捕获当前对象指针。
- **避坑**：异步/脱离当前作用域执行的 Lambda 慎用 `[&]`，极易捕获已销毁局部变量的悬空引用。

```cpp
#include <iostream>
#include <string>

int main() {
    auto add = [](int a, int b) -> int { return a + b; };
    std::cout << add(3, 4) << "\n"; // 7

    int x = 10, y = 20;
    auto printX = [x]() { std::cout << "x = " << x << "\n"; };
    auto incY = [&y]() { ++y; };
    printX();
    incY();
    std::cout << "y = " << y << "\n"; // 21

    auto greet = [](const std::string& name = "World") {
        std::cout << "Hello, " << name << "!\n";
    };
    greet();
    greet("Alice");
    return 0;
}
```

---

## 4. 类型别名（`using`）

语法：`using Alias = ExistingType;`。相比传统的 `typedef`：
1. 可读性更强（特别是函数指针别名 `using Fn = void(*)(int);`）；
2. **支持模板别名（Alias Template）**，而 `typedef` 无法直接模板化。

```cpp
#include <iostream>
#include <map>
#include <string>
#include <vector>

template <typename T>
using Vec = std::vector<T>; // 模板类型别名（typedef 无法直接实现）

using StringMap = std::map<std::string, std::string>;

int main() {
    Vec<int> numbers = {1, 2, 3, 4, 5};
    for (const auto& num : numbers) std::cout << num << " ";
    std::cout << "\n";

    StringMap myMap = {{"name", "Alice"}, {"age", "30"}};
    for (const auto& kv : myMap) {
        std::cout << kv.first << ": " << kv.second << "\n";
    }
    return 0;
}
```

---

## 5. 原子操作（`std::atomic`）

C++11 在 `<atomic>` 中引入 `std::atomic<T>`，提供对共享变量的原子读、写、读-改-写（`fetch_add`、`fetch_sub`、`exchange`、`compare_exchange_weak/strong`），避免数据竞争并支持指定内存序（`std::memory_order`）。

- **⚠️ 高频面试考点**：`std::atomic<T>` **不一定是无锁（Lock-Free）的**！对于基本整数/指针类型通常编译为硬件原子指令（如 x86 `LOCK XADD`、`CMPXCHG`），但对于较大的自定义结构体，标准库底层会自动退化为内部互斥锁实现。可通过 `a.is_lock_free()`（C++17 可用 `std::atomic<T>::is_always_lock_free`）检测。标准仅强制保证 `std::atomic_flag` 无锁。

```cpp
#include <atomic>
#include <iostream>
#include <thread>
#include <vector>

std::atomic<int> counter{0};

void increment(int n) {
    for (int i = 0; i < n; ++i) {
        counter.fetch_add(1, std::memory_order_relaxed);
    }
}

int main() {
    std::vector<std::thread> threads;
    for (int i = 0; i < 10; ++i) {
        threads.emplace_back(increment, 1000);
    }
    for (auto& t : threads) t.join();
    std::cout << "Final counter: " << counter.load() << "\n"; // 10000
    return 0;
}
```

---

## 6. `nullptr`

`nullptr` 是 C++11 引入的空指针字面量，类型为 `std::nullptr_t`，可隐式转换为任意指针类型，但**不能**隐式转换为整数。它彻底解决了传统宏 `NULL`（在 C++ 中常定义为 `0` 或 `0L`）在函数重载（`f(int)` vs `f(void*)`）与模板推导中被当成整数的歧义问题。

---

## 7. 移动语义、右值引用（`&&`）与 `std::move`

- **右值引用（`T&&`）**：绑定到右值（临时对象、字面量、将亡值 `xvalue`）的引用类型，用来识别“资源即将被销毁、可以安全窃取”的对象。
- **移动语义**：通过**移动构造函数**和**移动赋值运算符**，直接接管源对象的堆内存/文件句柄等底层资源，并将源对象置为有效但可析构的空状态，避免昂贵的深拷贝。
- **`std::move`**：**本身不做任何内存移动**，只是无条件将实参强制转换为右值引用（等价于 `static_cast<typename std::remove_reference<T>::type&&>(x)`），从而使编译器在重载决议时优先匹配移动构造/移动赋值。

---

## 8. `std::thread`

C++11 跨平台线程库（`<thread>`）：
- 创建后必须显式调用 **`join()`**（等待结束）或 **`detach()`**（分离后台运行）；若 `std::thread` 析构时仍处于 `joinable()` 状态，程序会直接调用 `std::terminate()` 崩溃。
- **传参陷阱**：`std::thread` 构造函数默认按值拷贝参数；若线程函数需要接收**引用参数**，传递时必须用 `std::ref(x)` / `std::cref(x)` 包装。

```cpp
#include <iostream>
#include <thread>

void printNumber(int n) { std::cout << "Number: " << n << "\n"; }

int main() {
    std::thread t1(printNumber, 42);
    std::thread t2([]() { std::cout << "Hello from lambda thread!\n"; });
    t1.join();
    t2.join();
    return 0;
}
```

---

## 9. 强类型枚举（`enum class`）

解决了传统 C 风格 `enum` 的三大痛点：
1. **作用域隔离**：枚举值必须通过 `Color::Red` 限定访问，避免全局命名污染与冲突；
2. **禁止隐式转整型**：不能把 `Color::Red` 直接当 `int` 参与运算或跨枚举比较，提升类型安全；
3. **可指定底层类型与前向声明**：如 `enum class Color : uint8_t { Red, Green, Blue };`，节省内存且支持前向声明。

```cpp
#include <cstdint>
#include <iostream>

enum class Color : std::uint8_t { Red, Green, Blue };
enum class TrafficLight { Red, Yellow, Green }; // 不会与 Color::Red 冲突

int main() {
    Color c = Color::Red;
    TrafficLight tl = TrafficLight::Red;
    if (c == Color::Red && tl == TrafficLight::Red) {
        std::cout << "No name collision!\n";
    }
    return 0;
}
```

---

## 10. `std::chrono` 时间库

三大核心组件：
- **时钟（Clock）**：`system_clock`（系统挂钟时间，可与 `time_t` 互转，可能受校时跳变）、`steady_clock`（单调递增时钟，**测量代码耗时首选**）、`high_resolution_clock`（高精度时钟，多为前两者之一的别名）。
- **时间点（`time_point`）**：某时钟上的具体时刻。
- **时间段（`duration`）**：时间间隔（如 `milliseconds`、`seconds`），支持类型安全的加减与 `duration_cast`。

```cpp
#include <chrono>
#include <ctime>
#include <iostream>
#include <thread>

int main() {
    // 1. 获取当前系统时间
    auto now = std::chrono::system_clock::now();
    std::time_t now_c = std::chrono::system_clock::to_time_t(now);
    std::cout << "Current time: " << std::ctime(&now_c);

    // 2. 测量代码耗时（推荐使用 steady_clock，不受系统校时影响）
    auto start = std::chrono::steady_clock::now();
    std::this_thread::sleep_for(std::chrono::milliseconds(50));
    auto end = std::chrono::steady_clock::now();
    std::chrono::duration<double, std::milli> elapsed = end - start;
    std::cout << "Elapsed: " << elapsed.count() << " ms\n";
    return 0;
}
```

---

## 11. 默认与删除函数（`= default` 和 `= delete`）

- **`= default`**：显式要求编译器生成默认特殊成员函数（如定义了带参构造后，用 `MyClass() = default;` 恢复默认构造，且保持平凡性）。
- **`= delete`**：显式禁止调用某函数，不仅可用于禁用拷贝构造/赋值（替代 C++98 的 `private` 不实现），还可用于**普通函数/模板特化**以禁止特定类型的隐式转换调用（如 `void foo(double) = delete;`）。

```cpp
class NonCopyable {
public:
    NonCopyable() = default;
    ~NonCopyable() = default;
    NonCopyable(const NonCopyable&) = delete;
    NonCopyable& operator=(const NonCopyable&) = delete;
};
```

---

## 12. 列表初始化（Uniform Initialization）

使用花括号 `{}` 统一初始化数组、结构体、STL 容器及自定义类对象。

- **重要优点**：**禁止窄化转换（Narrowing Conversion）**，如 `int x{3.14};` 会直接编译报错，避免隐式截断丢精度。
- **常见陷阱**：若类提供了 `std::initializer_list` 构造函数，花括号 `{}` 会强烈优先匹配它（如 `std::vector<int> v{5, 1};` 含 2 个元素 `{5, 1}`，而非 5 个 `1`）。

---

## 13. `shared_ptr` 底层实现与线程安全性

- **内部结构**：一个 `std::shared_ptr<T>` 通常包含两个指针（大小为 `2 * sizeof(void*)`）：
  1. **对象指针**：指向被管理对象（支持别名构造 aliasing constructor）；
  2. **控制块指针**：指向堆上的控制块（Control Block），内含**强引用计数 `shared_count`**（原子）、**弱引用计数 `weak_count`**（原子）、自定义删除器与分配器。
- **销毁流程**：
  - `shared_count` 减至 0 时，调用删除器析构被管理对象；
  - `weak_count` 也归 0 时，销毁控制块本身（若用 `std::make_shared` 合并分配，对象内存要等控制块销毁时才一起归还系统）。
- **线程安全（三层结论）**：引用计数原子安全；**同一个** `shared_ptr` 实例本身的并发读写非线程安全；底层托管对象非线程安全。

---

## 14. `shared_ptr` 构造/赋值给 `weak_ptr` 时内部做了什么？

1. **获取控制块指针与对象指针**：令 `weak_ptr` 指向与 `shared_ptr` 相同的控制块。
2. **原子递增弱计数**：仅对控制块中的 `weak_count` 执行原子 `+1`，**绝不改变 `shared_count`**。
3. **⚠️ 常见误区**：`weak_ptr::use_count()` 返回的是**强引用计数（`shared_count`）**，并不是 `weak_count`！

```cpp
#include <iostream>
#include <memory>

int main() {
    auto sp = std::make_shared<int>(42);
    std::weak_ptr<int> wp = sp;
    // wp.use_count() 返回的是强引用计数（与 sp.use_count() 相同）
    std::cout << "shared_count via sp: " << sp.use_count() << "\n"; // 1
    std::cout << "shared_count via wp: " << wp.use_count() << "\n"; // 1
    if (auto locked = wp.lock()) {
        std::cout << "value: " << *locked << ", count while locked: " << locked.use_count() << "\n"; // 2
    }
    return 0;
}
```

---

## 15. 万能引用、引用折叠与完美转发（`std::forward`）

- **右值引用 vs 万能引用（转发引用）**：
  - 只有**正在发生类型推导**且形式严格为 `T&&`（函数模板参数 `T&&` 或 `auto&&`）才是万能引用，既能绑定左值也能绑定右值；
  - 具体类型 `Widget&&`、`const T&&`、以及**类模板成员函数里的 `T&&`**（如 `template<typename T> struct Vec { void push_back(T&&); };`，实例化后 `T` 已固定不再推导）都只是普通右值引用！
- **引用折叠规则**：出现多层引用时，**只要含左值引用 `&` 就折叠为 `&`**，全为右值引用 `&&` 才折叠为 `&&`：
  - `T& &`、`T& &&`、`T&& &` → `T&`
  - `T&& &&` → `T&&`
- **`std::forward<T>(x)`**：有条件强转——外部传入右值时转为右值引用，传入左值时保持左值引用，解决“具名右值引用形参本身是左值”导致的转发退化问题。

```cpp
#include <iostream>
#include <utility>

void process(int&)  { std::cout << "lvalue\n"; }
void process(int&&) { std::cout << "rvalue\n"; }

template <typename T>
void wrapper(T&& arg) {
    // 若直接写 process(arg)，因 arg 有名字是左值，永远只调 lvalue 版本
    process(std::forward<T>(arg));
}

int main() {
    int a = 10;
    wrapper(a);  // T = int&, 形参 int&  -> 调用 process(int&)
    wrapper(20); // T = int,  形参 int&& -> 调用 process(int&&)
    return 0;
}
```

---

## 16. `constexpr` 与 `const` 的区别？

| 对比项 | `const` | `constexpr` |
| :--- | :--- | :--- |
| **核心语义** | 运行期只读（不可修改） | 编译期常量 / 编译期求值能力 |
| **初始化时机** | 可在编译期或运行期初始化 | 变量**必须**用常量表达式初始化 |
| **编译期使用** | 仅用常量表达式初始化的 `const` 整型/枚举可用于常量表达式 | 所有字面量类型均可用于数组长度、模板非类型参数等 |
| **修饰指针** | `const int*`（底层）/ `int* const`（顶层） | `constexpr int* p` 等价于顶层 `const`（指针本身常量） |
| **修饰函数** | 修饰成员函数表示不修改成员（或修饰参数/返回值只读） | 传入编译期常量时可在编译期算结果，传入运行期变量时退化为普通运行期函数 |

```cpp
constexpr int square(int x) { return x * x; }

int main() {
    int n = 5;
    const int a = n;          // 合法：运行期初始化，之后只读
    // constexpr int b = n;   // 编译错误：n 不是编译期常量
    constexpr int c = square(4); // 编译期直接算出 16
    int arr[c];               // 合法：可用于编译期数组长度
    (void)a; (void)arr;
    return 0;
}
```

---

## 17. `decltype` 与 `decltype(auto)`

- **`decltype(expr)`**：在不实际求值的前提下，精确保留表达式的类型（包括引用和 `const`/`volatile` 限定符）：
  - 若 `expr` 是未加括号的变量名/成员访问：推导为该实体声明的精确类型；
  - 若 `expr` 是其他表达式（含**加了括号的变量名 `(x)`**）：左值推为 `T&`（含 `const`），将亡值推为 `T&&`，纯右值推为 `T`。
- **C++14 `decltype(auto)`**：用 `decltype` 规则做 `auto` 推导，常用于完美转发函数返回值而不丢失引用属性。
- **⚠️ 避坑**：`decltype(auto)` 函数中绝不要手滑给局部返回变量套括号 `return (x);`，否则会推导成 `int&` 导致返回局部变量的悬空引用！

```cpp
#include <cstddef>

int x = 10;
decltype(x)   a = x; // int
decltype((x)) b = x; // int&（修改 b 会改变 x）

template <typename Container>
decltype(auto) getElem(Container& c, std::size_t i) {
    return c[i]; // 若 c[i] 返回 T&，函数返回 T& 而非拷贝 T
}
```

---

## 18. `std::unique_ptr` 深度解析

- **独占所有权**：拷贝构造和拷贝赋值均为 `= delete`，只能通过 `std::move` 转移所有权。
- **零额外开销**：默认删除器（`std::default_delete<T>`）下，`sizeof(std::unique_ptr<T>) == sizeof(T*)`。
- **`reset()` vs `release()`**：
  - `p.reset(new_ptr)`：先释放当前托管对象，再接管 `new_ptr`（传空则仅释放并置空）；
  - `p.release()`：**放弃控制权并返回裸指针，不会 `delete` 对象**，调用方须接管释放否则内存泄漏。
- **数组特化**：`std::unique_ptr<int[]> arr(new int[10]);` 自动调用 `delete[]` 并支持 `arr[i]`。
- **自定义删除器差异**：`unique_ptr<T, Deleter>` 将删除器作为模板参数，无状态仿函数/无捕获 Lambda 触发空基类优化（EBO）不占额外体积（若传函数指针则会使体积翻倍）；`shared_ptr` 将删除器擦除后存入堆上控制块，不同删除器仍是同一 `shared_ptr<T>` 类型。

```cpp
#include <cstdio>
#include <memory>

auto fileCloser = [](std::FILE* f) { std::fclose(f); }; // unique_ptr 仅在非空时调用删除器
std::unique_ptr<std::FILE, decltype(fileCloser)> fp(std::fopen("a.txt", "r"), fileCloser);
```

---

## 19. `std::function` 与 `std::bind`

- **`std::function<R(Args...)>`**：通用多态可调用包装器，通过**类型擦除**统一封装普通函数、函数指针、带捕获 Lambda、仿函数及成员函数指针。
- **性能代价**：比模板传参多一次间接调用（妨碍内联），且捕获对象超出小对象优化（SBO）缓冲时触发堆分配；另外 C++11~20 中要求目标**可拷贝**（无法装入移动捕获 `unique_ptr` 的 Lambda，C++23 提供 `std::move_only_function`）。
- **`std::bind`**：预先绑定部分参数与占位符（`std::placeholders::_1`）。现代 C++ 中更推荐直接用 **Lambda** 替代 `std::bind`，可读性更好且更易被编译器内联。

```cpp
#include <functional>
#include <iostream>

int add(int a, int b) { return a + b; }

int main() {
    std::function<int(int, int)> fn = add;
    auto add10 = std::bind(add, std::placeholders::_1, 10);
    std::cout << fn(1, 2) << ", " << add10(5) << "\n"; // 3, 15
    return 0;
}
```

---

## 20. `noexcept`、`final`、`static_assert`、`std::initializer_list`

- **`noexcept`**：声明函数不抛异常。若异常逃出 `noexcept` 函数，程序直接调用 `std::terminate()` 终止（是否栈展开由实现定义，编译器借此可大幅优化代码）。
  - **为什么移动构造函数一定要加 `noexcept`？** `std::vector` 扩容搬迁旧元素时，为保证**强异常安全**（中途抛异常不能破坏原容器数据），标准库规定：仅当元素的移动构造是 `noexcept`（或元素不可拷贝）时才使用移动，否则退化为拷贝构造！
- **`final`**：修饰类禁止被继承（`class A final {}`）；修饰虚函数禁止子类继续重写（`void foo() override final;`）。
- **`static_assert(常量表达式, "提示")`**：编译期断言，条件为假直接编译报错（C++17 起可省略提示字符串）。
- **`std::initializer_list<T>`**：轻量级只读视图（底层为指向常量数组的指针 + 长度，拷贝是浅拷贝）。注意其内部元素恒为 **`const T`**，**不能从中 `std::move`**（因此无法直接用花括号列表初始化 `std::vector<std::unique_ptr<int>>`）。

---

## 21. 可变参数模板（Variadic Templates）

允许模板接受任意数量、任意类型的参数，是 `emplace_back`、`std::make_shared`、线程池 `submit` 的底层基石。C++11 通常通过“递归展开 + 终止重载”展开参数包，`sizeof...(Args)` 用于编译期获取参数个数。

```cpp
#include <iostream>

void print() { std::cout << "\n"; } // 递归终止函数

template <typename T, typename... Args>
void print(const T& first, const Args&... rest) {
    std::cout << first << (sizeof...(rest) ? ", " : "");
    print(rest...); // 参数包展开
}

int main() {
    print(1, "hello", 3.14);
    return 0;
}
```

---

## 22. 异步并发工具：`future` / `promise` / `packaged_task` / `async` / `call_once`

| 工具 | 作用与考点 |
| :--- | :--- |
| **`std::future<T>`** | 异步结果的“取货单”，`.get()` 阻塞取结果且**只能调用一次**（多线程共享读取用 `std::shared_future`）。 |
| **`std::promise<T>`** | 在生产者线程显式 `set_value()` / `set_exception()`，通过 `get_future()` 交付消费者。 |
| **`std::packaged_task<R(Args...)>`** | 包装可调用对象，执行结果自动写入关联的 `future`（手写线程池 `submit` 标准套路）。 |
| **`std::async`** | 高层异步任务启动器，直接返回 `std::future`。 |
| **`std::call_once` + `std::once_flag`** | 保证初始化逻辑在多线程下严格仅成功执行一次（若回调抛异常则不算完成，其他线程会再次尝试）。 |

> **⚠️ `std::async` 两大经典面试坑**：
> 1. 默认策略是 `std::launch::async | std::launch::deferred`，**不保证一定创建新线程**；需要强制异步应显式传 `std::launch::async`。
> 2. **仅由 `std::async` 异步启动返回的 `future`**（且是最后一个持有共享状态的），在其**析构时会阻塞等待任务结束**！若忘记接收返回值（直接写 `std::async(std::launch::async, f);`），临时 `future` 当场析构阻塞，退化为同步串行执行！（注：`promise` / `packaged_task` 产生的 `future` 析构时**不会**阻塞）。

```cpp
#include <future>
#include <iostream>

int main() {
    auto fut = std::async(std::launch::async, [](int x) { return x * 2; }, 21);
    std::cout << fut.get() << "\n"; // 42
    return 0;
}
```

---

# 第三章 C++14 核心特性

> C++14 主要是对 C++11 的补齐与体验优化，面试最高频的是 **Lambda 初始化捕获**、**`std::make_unique`** 与 **`constexpr` 放宽**。

## 1. 泛型 Lambda 与初始化捕获（广义捕获）

- **泛型 Lambda**：参数直接写 `auto`，编译器将其闭包类的 `operator()` 生成为函数模板。
- **初始化捕获（Init Capture）**：允许在捕获列表 `[]` 中直接定义新变量并初始化，解决了 C++11 无法将 **`std::unique_ptr` 等只移对象移动捕获**进 Lambda 的难题。
- **⚠️ 注意**：移动捕获了 `unique_ptr` 的 Lambda 是 move-only（不可拷贝）的，无法直接存入 C++11~20 的 `std::function`。

```cpp
#include <iostream>
#include <memory>

int main() {
    auto add = [](auto a, auto b) { return a + b; }; // 泛型 Lambda
    auto ptr = std::make_unique<int>(42);
    auto task = [p = std::move(ptr)]() { return *p; }; // 移动捕获（原 ptr 变空）
    std::cout << add(1, 2.5) << ", " << task() << "\n";
    return 0;
}
```

---

## 2. `std::make_unique`（及与 `std::make_shared` 对比）

- **为什么优先用 `std::make_unique<T>(args...)` 而非 `unique_ptr<T>(new T(args...))`？**
  1. **异常安全**：在 C++17 之前，对 `func(std::unique_ptr<A>(new A), mayThrow())`，编译器可能先 `new A` 再执行 `mayThrow()`，若后者抛异常则 `new A` 泄漏；`make_unique` 可杜绝此问题。
  2. **简洁避免重复写类型 `T`**。
- **对比 `std::make_shared` 的优势与缺陷**：
  - 优势：一次内存分配同时容纳控制块与对象，减少堆分配次数、提高缓存局部性。
  - 缺陷：只要仍有 `std::weak_ptr` 指向控制块，即使 `shared_count` 归 0 对象已析构，**对象原本占用的大块内存也必须等到最后一个 `weak_ptr` 销毁后才一起释放**。
- **共同限制**：两者都**不支持自定义删除器**，不能直接访问私有/保护构造函数，且不能直接通过 `{...}` 触发 `initializer_list` 构造。

---

## 3. 普通函数返回类型自动推导（`auto`）

C++14 允许普通函数直接写 `auto func(...)` 推导返回类型，无需再写尾置 `-> decltype(...)`：
- 函数体内多个 `return` 语句推导出的类型必须一致；
- **不能用于虚函数**（虚表需编译期固定签名）；
- 递归函数必须在首次递归调用之前至少有一条能确定返回类型的 `return` 语句。

---

## 4. `constexpr` 放宽限制、变量模板与数字字面量

- **`constexpr` 放宽**：C++11 的 `constexpr` 函数基本只能包含一条 `return`；C++14 起允许定义局部变量、使用 `if`/`switch` 分支和 `for`/`while` 循环，且取消了 `constexpr` 成员函数隐式加 `const` 的限制。
- **变量模板**：允许定义泛型变量常量。
- **二进制字面量与数字分隔符**：`0b1100'0011`、`1'000'000`（单引号仅提升可读性）。

```cpp
template <typename T>
constexpr T pi = T(3.1415926535897932385L); // 可用 pi<double>、pi<float>
```

---

## 5. `std::shared_timed_mutex` 与 `std::shared_lock`

C++14 在 `<shared_mutex>` 中引入支持超时的读写锁 `std::shared_timed_mutex` 及共享锁守卫 `std::shared_lock`：
- **读线程（共享锁）**：`std::shared_lock<std::shared_timed_mutex> lock(rwMtx);`（多读并发）。
- **写线程（独占锁）**：`std::unique_lock<std::shared_timed_mutex> lock(rwMtx);`（写者独占）。
- **补充**：若不需要超时功能，C++17 引入的 **`std::shared_mutex`** 性能更佳（无需维护定时状态）。

---

# 第四章 C++17 核心特性

> 目前大厂 C++ 面试普遍默认开启 C++17，其中 **`std::string_view`**、**`optional / variant / any`**、**`if constexpr`**、**结构化绑定**、**强制拷贝消除**、**`inline` 变量** 为最高频考点。

## 1. 结构化绑定（Structured Bindings）

一键拆解数组、`std::pair`、`std::tuple`、实现 tuple 协议的类型，或所有非静态数据成员均为公有（且位于同一继承层级类）的结构体：

```cpp
#include <iostream>
#include <map>
#include <string>
#include <tuple>

std::tuple<int, std::string> getUser() { return {1, "Alice"}; }

int main() {
    auto [id, name] = getUser(); // 按值拆解
    std::cout << id << ": " << name << "\n";

    std::map<std::string, int> scores{{"Tom", 95}, {"Bob", 88}};
    for (const auto& [k, v] : scores) { // 推荐 const auto& 避免拷贝
        std::cout << k << " -> " << v << "\n";
    }
    return 0;
}
```

---

## 2. `std::string_view`

本质是 `{ const char* ptr, std::size_t len }`，是一个**非拥有（non-owning）的只读字符串视图**。接收字符串字面量、`std::string` 或做 `substr()` 切片时均为 $O(1)$ 零堆分配、零拷贝。

> **⚠️ 面试必追问的两大坑**：
> 1. **极易悬空（Dangling）**：不管理底层内存生命周期，严禁绑定临时 `std::string`（如 `std::string_view sv = std::string("hi") + "!";`）或从函数返回指向局部 `std::string` 的 `string_view`。
> 2. **不保证以 `'\0'` 结尾**：经 `substr()` / `remove_suffix()` 切分后的视图末尾没有 `'\0'`，因此它没有 `.c_str()` 方法，切忌直接把 `.data()` 传给 `printf` / `fopen` 等 C 风格接口！

```cpp
#include <iostream>
#include <string_view>

void logMsg(std::string_view sv) {
    auto sub = sv.substr(0, 3); // O(1) 切片（若长度不足 3 会自动截断，但 pos > size() 会抛异常）
    std::cout << sub << "\n";
}
```

---

## 3. 三大实用工具类型：`std::optional` / `std::variant` / `std::any`

| 类型 | 头文件 | 核心用途 | 存储方式（通常） | 常见访问方式 |
| :--- | :--- | :--- | :--- | :--- |
| **`std::optional<T>`** | `<optional>` | 表示“可能有值，也可能为空”，替代 `-1`/`nullptr` 等魔法值 | 对象内部直接内嵌 `T` + 标志位（无额外堆分配） | `has_value()`、`*opt`、`value_or(def)` |
| **`std::variant<Ts...>`** | `<variant>` | 类型安全的 `union`，同一时刻保存多种候选类型之一 | 对象内部按最大候选类型内嵌 + 类型索引（无额外堆分配） | `std::get<T>(v)`、`std::get_if<T>(&v)`、`std::visit` |
| **`std::any`** | `<any>` | 类型安全的 `void*`，可存放任意可拷贝构造的类型 | 小对象内部缓冲（SBO），大对象堆分配 | `std::any_cast<T>(a)`（不匹配抛 `std::bad_any_cast`） |

> **小坑提示**：`std::variant` 切换类型时若新类型构造抛异常，可能进入 `valueless_by_exception` 无值状态；另外在 C++17 中 `std::variant<bool, std::string> v = "hi";` 会意外匹配 `bool`（C++20 已修复）。

```cpp
#include <any>
#include <iostream>
#include <optional>
#include <string>
#include <variant>

std::optional<int> parsePort(const std::string& s) {
    if (s.empty()) return std::nullopt;
    return 8080;
}

int main() {
    int port = parsePort("").value_or(80); // 80
    std::variant<int, std::string> v = "hello";
    std::visit([](const auto& val) { std::cout << val << "\n"; }, v);

    std::any a = 42;
    std::cout << port << ", " << std::any_cast<int>(a) << "\n";
    return 0;
}
```

---

## 4. `if constexpr`（编译期分支）

在模板中根据编译期常量条件裁剪分支——**未命中的分支不会被实例化**，大幅替代过去晦涩的 `std::enable_if`（SFINAE）和重载标签分发。

> **避坑**：在 C++17/20 中，不要在未命中分支直接写不依赖模板参数的 `static_assert(false, ...)`，否则仍会触发编译报错（需写成依赖模板参数的 `always_false<T>`；直到 C++23 才允许直接写 `static_assert(false)`）。

```cpp
#include <string>
#include <type_traits>

template <typename T>
std::string toStr(const T& x) {
    if constexpr (std::is_same_v<T, std::string>) {
        return x; // 若 T 为 int，该分支不参与实例化
    } else {
        return std::to_string(x);
    }
}
```

---

## 5. 折叠表达式（Fold Expressions）

配合可变参数模板，一行代码完成参数包运算，彻底告别 C++11 繁琐的递归终止函数：

```cpp
template <typename... Args>
auto sum(Args... args) {
    return (args + ...);      // 一元右折叠：(a1 + (a2 + a3))
    // 若允许空参数包，写为 (args + ... + 0)
}
```

---

## 6. 强制拷贝消除（Guaranteed Copy Elision）

- **C++11/14**：RVO 仅是编译器“允许做的优化”，即便实际未发生拷贝，类仍必须具备可访问的拷贝或移动构造函数，否则编译报错。
- **C++17**：将**纯右值（prvalue）**的传递与返回写入语言强制规则——`return MyClass();` 和 `MyClass x = MyClass();` 直接在目标内存中原地构造，**即使显式将拷贝和移动构造都 `= delete` 也能正常编译**。
- **注意区别**：返回具名局部变量（NRVO，如 `MyClass obj; return obj;`）在 C++17 下仍是可选优化，依旧要求具备可访问的移动或拷贝构造。

---

## 7. `inline` 变量

C++17 之前，类的静态非常量成员变量在头文件类内声明后，必须在某个 `.cpp` 中单独定义一次。C++17 允许使用 `inline` 修饰静态成员变量或全局变量，直接写在头文件中定义并初始化也不会引发链接期重定义错误（`constexpr` 静态成员变量从 C++17 起隐式为 `inline`）：

```cpp
struct Config {
    inline static int version = 1; // 头文件直接定义，无需再去 .cpp 定义
};
```

---

## 8. 其他 C++17 实用特性速览

- **带初始化语句的 `if` / `switch`**：`if (auto it = m.find(key); it != m.end()) { ... }`，缩小临时变量作用域。
- **类模板参数推导（CTAD）**：构造对象时省略模板实参，如 `std::pair p(1, 2.5);`、`std::lock_guard lock(mtx);`；配合 **`std::scoped_lock lock(m1, m2);`** 可一次性安全加多把锁防死锁。
- **`std::shared_mutex`**：无超时功能的纯读写锁，性能优于 C++14 的 `shared_timed_mutex`。
- **`map` / `unordered_map` 新插入接口**：
  - `try_emplace(key, args...)`：键已存在时**绝不构造临时值对象**（克服了 `emplace` 即使键存在也可能先构造再销毁的缺陷）；
  - `insert_or_assign(key, val)`：不存在则插入，存在则更新（相比 `operator[]` 不要求值类型可默认构造）。
- **`std::filesystem`**：官方跨平台文件系统库。
- **STL 并行算法（`<execution>`）**：如 `std::sort(std::execution::par, v.begin(), v.end());`（GCC/Linux 下通常需链接 `-ltbb`）。
- **标准属性**：`[[nodiscard]]`、`[[fallthrough]]`、`[[maybe_unused]]`。

---

# 第五章 C++20 核心特性

> C++20 是自 C++11 以来变化最大的版本，核心“四大件”为 **Concepts（概念）**、**Ranges（范围）**、**Coroutines（协程）**、**Modules（模块）**。

## 1. 概念与约束（Concepts & `requires`）

用于在编译期对模板参数施加语义约束，取代晦涩的 SFINAE，意图直观且编译报错极其清晰。

```cpp
#include <concepts>

template <typename T>
concept Addable = requires(T a, T b) {
    { a + b } -> std::convertible_to<T>;
};

// 要求 a 与 b 为同一类型 T
template <Addable T>
T addSame(T a, T b) {
    return a + b;
}

// 简写函数模板：注意此处两个 Addable auto 彼此独立，允许 a 与 b 为不同类型！
auto addAny(Addable auto a, Addable auto b) {
    return a + b;
}
```

---

## 2. 范围库（Ranges & Views）

- **容器直传算法**：`std::ranges::sort(vec);`，告别反复手写 `vec.begin(), vec.end()`，且原生支持投影（projection）。
- **视图（`std::views`）惰性求值 + 管道 `|` 组合**：不创建中间临时容器、零额外堆分配，直到真正迭代消费时才逐元素计算（注意部分视图如 `views::filter` 会缓存首元素，不能对 `const` 视图遍历）。

```cpp
#include <iostream>
#include <ranges>
#include <vector>

int main() {
    std::vector<int> nums{1, 2, 3, 4, 5, 6};
    auto view = nums
        | std::views::filter([](int x) { return x % 2 == 0; })
        | std::views::transform([](int x) { return x * x; });

    for (int v : view) std::cout << v << " "; // 惰性计算并输出: 4 16 36
    return 0;
}
```

---

## 3. 协程（Coroutines：`co_await` / `co_yield` / `co_return`）

- **无栈协程（Stackless）**：与 Go 的有栈协程不同，C++20 协程在编译期被改写为**状态机**，挂起时只将局部状态和恢复点保存在**协程帧（Coroutine Frame）**中（默认堆分配，编译器可做 HALO 栈上消除优化）。切换极轻量，但只能在协程函数顶层挂起（无法在普通嵌套子函数中直接 `co_await`）。
- **三大关键字**：
  - `co_await expr`：挂起当前协程，等待异步操作完成再恢复；
  - `co_yield val`：产出一个值并挂起（生成器模式）；
  - `co_return val`：结束协程并返回值/清理状态。
- **工程现状**：C++20 仅提供底层基础设施（`promise_type`、`std::coroutine_handle`），开箱即用的 `std::generator` 在 C++23 才正式加入标准库。

---

## 4. 模块（Modules：`export` / `import`）

旨在彻底取代 `#include` 的文本复制预处理机制：
1. **编译更快**：模块只编译一次生成二进制接口文件（BMI），`import` 不再重复解析头文件。
2. **隔离性更好**：宏默认不穿透模块边界，消除宏污染与命名冲突，不再需要 `#ifndef` 头文件保护符。
3. **现状**：标准已定稿，各编译器与 CMake 构建链仍在逐步成熟普及中。

---

## 5. 三路比较运算符（`<=>` 太空船运算符）

- **`= default` 的 `operator<=>`**：编译器按成员声明顺序字典序比较，并**隐式合成 `operator==`**，从而一次性支持全部 6 个比较运算符（`==`、`!=`、`<`、`<=`、`>`、`>=`）。
- **⚠️ 重要区分**：如果是**用户自定义实现**（非 `= default`）的 `operator<=>`，C++20 **只自动生成 `<, <=, >, >=`**，**不会**自动生成 `==` 和 `!=`（因很多场景下手写 `==` 性能远高于 `<=>`，如字符串可先比较长度）。
- **三种排序类别**：
  - `std::strong_ordering`：强序（相等即完全不可区分，如 `int`）；
  - `std::weak_ordering`：弱序（等价但内部可有差异，如不区分大小写的字符串）；
  - `std::partial_ordering`：偏序（允许不可比较的值，如浮点数 `NaN`）。

```cpp
#include <compare>

struct Point {
    int x, y;
    auto operator<=>(const Point&) const = default; // 自动生成全部 6 个比较运算符
};
```

---

## 6. `std::span`

类似 `std::string_view`，`std::span<T>` 是对任意连续内存序列的非拥有视图（本质 `{ T* ptr, std::size_t count }`）。可零拷贝统一接收 C 原生数组、`std::array`、`std::vector`，且既可只读（`std::span<const int>`）也可原地修改（`std::span<int>`）。同样需防范悬空内存。

```cpp
#include <span>
#include <vector>

void fillZero(std::span<int> s) {
    for (int& x : s) x = 0;
}

int main() {
    int arr[4]{1, 2, 3, 4};
    std::vector<int> vec{1, 2, 3};
    fillZero(arr);
    fillZero(vec);
    return 0;
}
```

---

## 7. 新一代并发原语：`jthread` / `semaphore` / `latch` / `barrier`

- **`std::jthread`（`<thread>`）**：
  1. **RAII 自动 `join()`**：析构时自动调用 `request_stop()` 并 `join()`，彻底杜绝忘记 `join()`/`detach()` 触发 `std::terminate()`；
  2. **协作式取消**：内置 `std::stop_source` / `std::stop_token` 通知线程优雅退出。
- **`std::counting_semaphore` / `std::binary_semaphore`（`<semaphore>`）**：标准库原生信号量。
- **`std::latch`（`<latch>`）**：一次性倒计时门闩（减到 0 唤醒全部等待线程，不可复用）。
- **`std::barrier`（`<barrier>`）**：可复用的多阶段同步屏障，支持每轮完成回调。

---

## 8. 其他 C++20 实用特性速览

- **`std::format`（`<format>`）**：类型安全且高性能的格式化字符串（类似 `{fmt}` / Python f-string），替代笨重的 `iostream` 拼接与不安全的 `printf`。
- **`consteval` 与 `constinit`**：
  - `consteval`（立即函数）：**必须**在编译期求值，禁止运行期调用；
  - `constinit`：强制静态/线程局部变量必须进行编译期常量初始化（杜绝“静态初始化顺序惨案”），但变量本身运行期仍可修改。
- **指定初始化器（Designated Initializers）**：`Point p{.x = 10, .y = 20};`（必须按成员声明顺序书写）。
- **分支预测提示**：`[[likely]]` / `[[unlikely]]`。
- **常用小糖**：`map/set::contains(key)`、`string::starts_with/ends_with`、`std::erase_if(vec, pred)`、`std::bit_cast<To>(from)`（要求大小相同且均为可平凡拷贝类型）。

---

## 现代 C++ 考前 3 分钟速查表

| 标准版本 | 必背核心关键字 / 标准库组件 | 一句话核心卖点 |
| :--- | :--- | :--- |
| **C++11** | `T&&` / `std::move` / `std::forward` | 移动语义免深拷贝；万能引用 + 引用折叠 + 完美转发保持值类别 |
| **C++11** | `constexpr` / `noexcept` / `decltype` | 编译期求值；`noexcept` 决定 `vector` 扩容走移动还是拷贝 |
| **C++11** | `unique_ptr` / `shared_ptr` / `weak_ptr` | RAII 内存管理（独占零开销 / 共享原子计数 / 弱引用破环） |
| **C++11** | `std::function` / `future` / `async` / `atomic` | 类型擦除可调用对象、异步取货、原子无锁/同步原语 |
| **C++14** | `[p = std::move(u)]` / `[](auto x)` | 初始化移动捕获 `unique_ptr`、泛型 Lambda |
| **C++14** | `std::make_unique` / `auto` 返回值 / 放宽 `constexpr` | 异常安全创建独占指针、普通函数返回推导、`constexpr` 支持循环分支 |
| **C++17** | `auto [k, v]` / `std::string_view` | 结构化绑定、零拷贝只读字符串视图（防悬空与无 `'\0'` 坑） |
| **C++17** | `optional` / `variant` / `any` | 替代魔法值、类型安全联合体、类型安全任意值 |
| **C++17** | `if constexpr` / 折叠表达式 / `inline` 变量 / 强制拷贝消除 | 编译期分支裁剪、一行展开参数包、头文件静成员直定、纯右值原地构造 |
| **C++20** | `concept` / `requires` / `std::views` | 编译期模板约束（取代 SFINAE）、惰性求值零拷贝范围管道 |
| **C++20** | `co_await` 无栈协程 / `export` 模块 / `<=>` | 编译期状态机协程、告别头文件重复编译、默认三路比较生成六种比较 |
| **C++20** | `std::span` / `std::jthread` / `consteval` / `std::format` | 连续内存零拷贝视图、自动 `join` + 可取消线程、强制编译期函数、安全格式化 |

---

# 第六章 STL 容器基础

## 1. STL 容器是线程安全的吗？如何在多线程环境下使用？

**结论**：STL 容器本身**不是线程安全的**。C++ 标准仅保证：
1. **并发读同一容器**是安全的；
2. **并发读写不同容器实例**是安全的；
3. **多线程并发写同一容器**，或**一写一读同一容器**均存在数据竞争（UB），必须配合外部同步机制（`std::mutex`、`std::shared_mutex` 等）或使用并发容器库（如 TBB）。

```cpp
#include <mutex>
#include <thread>
#include <vector>

std::vector<int> vec;
std::mutex vecMtx;

void addToVector(int value) {
    std::lock_guard<std::mutex> lock(vecMtx);
    vec.push_back(value);
}

int main() {
    std::thread t1(addToVector, 1);
    std::thread t2(addToVector, 2);
    t1.join();
    t2.join();
    return 0;
}
```

---

## 2. `std::map` 和 `std::unordered_map` 有什么区别？

| 特性 | `std::map` | `std::unordered_map` |
| :--- | :--- | :--- |
| **底层实现** | 红黑树（自平衡二叉搜索树） | 哈希表（数组 + 拉链法） |
| **元素有序性** | 按键（Key）自动升序排列（可自定义比较器） | 无序 |
| **查找 / 插入 / 删除复杂度** | 稳定 $O(\log n)$ | 平均 $O(1)$，哈希冲突严重时最坏 $O(n)$ |
| **Key 要求** | 需支持严格弱序比较（`<`） | 需提供哈希函数 `std::hash<K>` 与相等比较 `==` |
| **迭代器有效性** | 插入不失效；删除仅使**指向被删元素的迭代器**失效 | 插入触发 rehash 时所有迭代器失效（指针/引用仍有效）；删除仅使被删元素迭代器失效 |
| **内存开销** | 每个节点含颜色与 3 个树指针，空间稳定 | 除链表节点外还需预留大量哈希桶数组空间，通常**以空间换时间**，内存占用常高于或接近 `map` |
| **适用场景** | 需要有序遍历、范围查询（`lower_bound`/`upper_bound`）、性能稳定无抖动 | 追求极致单点查找速度、不关心顺序 |

```cpp
#include <iostream>
#include <map>
#include <string>
#include <unordered_map>

int main() {
    std::map<int, std::string> orderedMap{{2, "two"}, {1, "one"}, {3, "three"}};
    std::unordered_map<int, std::string> unorderedMap{{2, "two"}, {1, "one"}, {3, "three"}};

    std::cout << "Ordered Map:\n";
    for (const auto& kv : orderedMap) std::cout << kv.first << ": " << kv.second << "\n";

    std::cout << "Unordered Map:\n";
    for (const auto& kv : unorderedMap) std::cout << kv.first << ": " << kv.second << "\n";
    return 0;
}
```

---

## 3. 红黑树和哈希表的复杂度对比？

| 操作 | 红黑树（`std::map` / `std::set`） | 哈希表（`std::unordered_map` / `std::unordered_set`） |
| :--- | :--- | :--- |
| **查找** | $O(\log n)$（最坏也稳定） | 平均 $O(1)$，最坏 $O(n)$ |
| **插入** | $O(\log n)$ | 平均 $O(1)$（rehash 时单次 $O(n)$），最坏 $O(n)$ |
| **删除** | $O(\log n)$ | 平均 $O(1)$，最坏 $O(n)$ |
| **范围查询 / 排序遍历** | 支持（中序遍历 $O(n)$ 有序） | 不支持 |
| **空间特点** | 每节点额外存父/左/右指针与颜色位 | 需维护额外桶数组（负载因子控制），常为“空间换时间” |

---

## 4. 哈希表的底层实现与扩容平衡机制？

### 底层实现
1. **底层数组（桶数组）+ 哈希函数**：将键映射为整型哈希值再取模落入对应桶索引。
2. **冲突解决方法**：
   - **拉链法（Separate Chaining）**：每个桶维护一条链表（C++ STL 采用此法；Java HashMap 链表过长还会转红黑树）。
   - **开放寻址法（Open Addressing）**：冲突时按探测序列在数组内部找空槽，包括**线性探测**、**二次探测**、**双重哈希**（删除需使用墓碑标记以免截断探测链）。

### 扩容与负载因子
- **负载因子（Load Factor）**：$\alpha = \frac{\text{元素总数}}{\text{桶数量}}$。
- **动态扩容（Rehash）**：当负载因子超过阈值（`max_load_factor`，STL 默认通常为 `1.0`）时，分配更大的桶数组（通常选质数或 2 倍大小），重新计算映射关系并迁移节点，避免链表过长退化。

```cpp
#include <functional>
#include <iostream>
#include <list>
#include <utility>
#include <vector>

class HashTable {
public:
    explicit HashTable(std::size_t bucketCount = 16)
        : table(bucketCount > 0 ? bucketCount : 16), numElements(0), maxLoadFactor(0.75) {}

    void insert(int key, int value) {
        if (static_cast<double>(numElements + 1) / table.size() > maxLoadFactor) {
            rehash(table.size() * 2);
        }
        std::size_t idx = hashIndex(key, table.size());
        for (auto& kv : table[idx]) {
            if (kv.first == key) {
                kv.second = value;
                return;
            }
        }
        table[idx].emplace_back(key, value);
        ++numElements;
    }

    bool find(int key, int& value) const {
        std::size_t idx = hashIndex(key, table.size());
        for (const auto& kv : table[idx]) {
            if (kv.first == key) {
                value = kv.second;
                return true;
            }
        }
        return false;
    }

    void remove(int key) {
        std::size_t idx = hashIndex(key, table.size());
        auto& bucket = table[idx];
        for (auto it = bucket.begin(); it != bucket.end(); ++it) {
            if (it->first == key) {
                bucket.erase(it);
                --numElements;
                return;
            }
        }
    }

private:
    static std::size_t hashIndex(int key, std::size_t bucketCount) {
        return std::hash<int>{}(key) % bucketCount; // 兼容负数 key
    }

    void rehash(std::size_t newSize) {
        std::vector<std::list<std::pair<int, int>>> newTable(newSize);
        for (const auto& bucket : table) {
            for (const auto& kv : bucket) {
                newTable[hashIndex(kv.first, newSize)].emplace_back(kv);
            }
        }
        table = std::move(newTable);
    }

    std::vector<std::list<std::pair<int, int>>> table;
    std::size_t numElements;
    double maxLoadFactor;
};

int main() {
    HashTable ht(10);
    ht.insert(1, 100);
    ht.insert(11, 200);
    ht.insert(-5, 300);
    int val = 0;
    if (ht.find(11, val)) std::cout << "Key 11: " << val << "\n";
    ht.remove(11);
    std::cout << "Key 11 after remove: " << (ht.find(11, val) ? "found" : "not found") << "\n";
    return 0;
}
```

---

## 5. 红黑树有什么好处？（为何比 AVL 树更常用于工程？）

红黑树是一种近似平衡的自平衡二叉搜索树（最长路径不超过最短路径的 2 倍）：
1. **稳定高效**：查找、插入、删除时间复杂度严格保证 $O(\log n)$，杜绝普通 BST 退化成链表。
2. **插入删除旋转更少**：相比严格平衡的 AVL 树，红黑树放宽了平衡约束，插入最多只需 2 次旋转、删除最多只需 3 次旋转，在**频繁插入/删除**场景下综合性能更优（`std::map`/`std::set`、Linux 内核 `epoll` 与调度器均采用红黑树）。
3. **保持元素有序性**：中序遍历即有序序列，支持范围查找。

---

## 6. Linux 的进程/线程调度底层是不是红黑树？

**是的。** Linux 经典的**完全公平调度器（CFS, Completely Fair Scheduler）**底层使用红黑树管理可运行队列（注：Linux 6.6 起引入的继任调度器 **EEVDF** 底层同样基于红黑树）：

1. **虚拟运行时间（`vruntime`）**：每个可运行任务按权重（优先级）折算实际运行时间累加为 `vruntime`，作为红黑树的排序键。
2. **核心操作复杂度**：
   - **任务入队（插入）**：按 `vruntime` 插入红黑树，复杂度 $O(\log n)$；
   - **任务出队（删除）**：从红黑树移除节点，复杂度 $O(\log n)$；
   - **选择下一个运行任务**：CFS 在红黑树结构中**额外缓存了最左节点指针 `rb_leftmost`**（即 `vruntime` 最小的任务），因此选取下一个运行进程的时间复杂度为 **$O(1)$**！

---

## 7. `std::vector` 底层实现？

`std::vector` 底层是一块**连续内存的动态数组**，内部通常维护三个指针（64 位下 `sizeof(std::vector<T>) == 24` 字节）：
- `start`（首元素地址）
- `finish`（当前最后一个有效元素的下一位置，`size() = finish - start`）
- `end_of_storage`（已分配缓冲区的末尾，`capacity() = end_of_storage - start`）

特点：支持 $O(1)$ 随机访问、CPU 缓存极度友好；尾部插入均摊 $O(1)$，头部/中间插入删除需搬移后续元素为 $O(n)$。

---

## 8. `std::vector` 默认构造的大小和容量？

默认构造 `std::vector<T> vec;` 时为空：**`size() == 0` 且 `capacity() == 0`**，此时**不会分配任何堆内存**（对象本身仅占栈上 3 个指针的固定体积）。

---

## 9. `std::vector` 的扩容机制？

当插入元素导致 `size() == capacity()` 空间不足时触发扩容：
1. **申请新内存**：按固定倍率扩大容量（GCC `libstdc++` 通常按 **2 倍**，MSVC 通常按 **1.5 倍**；成倍扩容可保证 `push_back` 均摊时间复杂度为 $O(1)$，而 1.5 倍在多次扩容后更有利于复用先前释放的内存块）。
2. **迁移旧元素**：若元素类型的移动构造函数标记了 **`noexcept`**（或不可拷贝），则执行**移动构造**，否则退化为**拷贝构造**以保证强异常安全。
3. **析构旧元素并释放旧内存**：原迭代器、指针、引用**全部失效**。

```cpp
#include <iostream>
#include <vector>

int main() {
    std::vector<int> vec;
    for (int i = 0; i < 10; ++i) {
        vec.push_back(i);
        std::cout << "Size: " << vec.size() << ", Capacity: " << vec.capacity() << "\n";
    }
    return 0;
}
```

---

## 10. 迭代器的 `++it` 和 `it++` 哪个好？

**推荐使用前置递增 `++it`。**
- **`++it`**：直接原地递增迭代器并返回自身引用（`Iterator&`），**无临时对象创建与拷贝**。
- **`it++`**：必须先保存递增前的旧值临时副本，再递增自身，最后按值返回旧副本。对于自定义类迭代器（如 `std::list`、`std::map`），可能引入额外开销。

---

## 11. `std::vector` 与 `std::list` 的区别？

| 特性 | `std::vector` | `std::list` |
| :--- | :--- | :--- |
| **底层结构** | 连续内存动态数组 | 双向链表 |
| **随机访问** | 支持，`operator[]` $O(1)$ | 不支持，需遍历 $O(n)$ |
| **插入 / 删除** | 尾部均摊 $O(1)$，头部/中间 $O(n)$ | 已知节点迭代器位置时任意位置 $O(1)$ |
| **空间开销与缓存** | 紧凑连续、无额外指针、缓存命中率极高 | 每节点多存 `prev`/`next` 指针、内存分散、缓存不友好 |
| **迭代器稳定性** | 扩容全失效，增删使后续失效 | 插入不失效，删除仅使被删节点迭代器失效 |

---

## 12. STL 中 `std::list` 与 `std::deque` 的区别？

| 特性 | `std::list` | `std::deque` |
| :--- | :--- | :--- |
| **底层结构** | 双向链表 | 双端队列（中控指针数组 + 多个定长连续缓冲区） |
| **内存布局** | 完全分散的独立节点 | 分段连续（块内连续，块间不连续） |
| **随机访问** | 不支持（$O(n)$） | 支持 $O(1)$ 随机访问（略慢于 `vector`，需两次解引用计算偏移） |
| **两端插入/删除** | $O(1)$ | 两端均 $O(1)$（无需整体搬迁扩容） |
| **中间插入/删除** | 已知位置 $O(1)$ | $O(n)$（需移动前/后半段元素） |

---

## 13. `std::vector` 如何释放多余空间？

`clear()`、`erase()` 和 `pop_back()` 只会析构元素并减小 `size()`，**不会释放底层已分配的 `capacity()`**。释放多余容量有两种方法：
1. **C++11 `shrink_to_fit()`**：向容器发出**非强制性请求（non-binding request）**，建议将 `capacity` 缩减到与 `size` 匹配（主流实现均会重新分配更小缓冲区并释放旧内存）。
2. **`swap` 惯用法（C++98 通用且强效）**：`std::vector<int>(vec).swap(vec);`（若想彻底清空并释放内存：`std::vector<int>().swap(vec);`）。

```cpp
#include <iostream>
#include <vector>

int main() {
    std::vector<int> vec = {1, 2, 3, 4, 5};
    vec.clear();
    std::cout << "After clear: size=" << vec.size() << ", cap=" << vec.capacity() << "\n";
    vec.shrink_to_fit();
    std::cout << "After shrink_to_fit: size=" << vec.size() << ", cap=" << vec.capacity() << "\n";
    return 0;
}
```

---

## 14. `std::map` 插入方式有哪几种？区别是什么？

| 插入方式 | 行为与特点 |
| :--- | :--- |
| **`insert`** | 键不存在时插入，**键已存在时不覆盖原值**；返回 `std::pair<iterator, bool>`（`second` 表示是否插入成功）。 |
| **`operator[]`** | 键不存在时先默认构造一个值再赋值；**键已存在时覆盖原值**（要求值类型可默认构造）。 |
| **`emplace` (C++11)** | 直接在节点内原地构造 `pair`，减少临时对象拷贝/移动；键已存在时不覆盖（但部分实现仍可能先构造再销毁临时节点）。 |
| **`try_emplace` (C++17)** | 键已存在时**绝不构造**值对象，性能最优。 |
| **`insert_or_assign` (C++17)** | 不存在则插入，存在则覆盖更新，且**不要求值类型可默认构造**。 |

```cpp
#include <iostream>
#include <map>
#include <string>

int main() {
    std::map<int, std::string> m;
    m.insert({1, "one"});
    m[2] = "two";
    m.emplace(3, "three");
    for (const auto& [k, v] : m) { // C++17 结构化绑定
        std::cout << k << ": " << v << "\n";
    }
    return 0;
}
```

---

## 15. 各大 STL 容器的迭代器失效情况？

| 容器 | 插入操作 | 删除操作 |
| :--- | :--- | :--- |
| **`std::vector`** | **触发扩容**：所有迭代器、指针、引用全失效；**未扩容**：插入点及之后的迭代器/引用失效，之前的有效。 | 被删元素及之后的迭代器、指针、引用失效（含 `end()`）；之前的有效。 |
| **`std::deque`** | **首尾插入**：所有迭代器失效，但元素的指针和引用仍有效；**中间插入**：所有迭代器、指针、引用全失效。 | **首尾删除**：仅被删元素迭代器（及尾删时的 `end()`）失效；**中间删除**：全失效。 |
| **`std::list` / `std::map` / `std::set`** | **均不失效**。 | 仅**指向被删元素**的迭代器/指针/引用失效，其他全部有效（遍历删除须用 `it = c.erase(it);`）。 |
| **`std::unordered_map` / `std::unordered_set`** | **触发 rehash**：所有迭代器失效，但指向元素的**指针和引用依然有效**；未 rehash 则不失效。 | 仅指向被删元素的迭代器/指针/引用失效。 |

---

## 16. `std::vector` 避免 `push_back` 时反复扩容开销的办法？

在预知大致元素数量时，提前调用 **`vec.reserve(n)`** 一次性预留足够容量，避免多次重新申请堆内存与元素搬移（也可批量构造或使用 `emplace_back` 避免临时对象）。

---

## 17. 哈希冲突 STL 是怎么解决的？

C++ STL 的 `std::unordered_map` / `std::unordered_set` 统一采用**拉链法（Separate Chaining）**（C++11 标准要求节点内存地址在 rehash 后保持稳定，因此不支持开放寻址法）：
- 底层维护一个桶指针数组，冲突元素挂入单向链表（GCC `libstdc++` 中所有元素甚至串在一条全局单链表里，桶数组存前驱指针，以实现 $O(1)$ 遍历下一个非空桶）。
- 通过 `load_factor()` 查看当前负载因子，通过 `max_load_factor()` 控制扩容阈值（默认 `1.0`）；超过阈值时自动触发 **Rehashing** 增加桶数量并重新挂链。

| 冲突方案 | 优点 | 缺点 |
| :--- | :--- | :--- |
| **拉链法（STL 采用）** | 冲突处理简单、删除方便、对高负载因子宽容、节点地址稳定 | 需额外指针空间、链表内存不连续（缓存局部性弱于数组） |
| **开放寻址法** | 连续数组存储、缓存极友好、无链表指针开销（如 Google SwissTable / Abseil `flat_hash_map`） | 高负载因子下聚集严重、删除需墓碑标记、扩容后元素地址改变 |

---

## 18. `std::vector` 的 `resize()` 和 `reserve()` 区别？

| 方法 | 修改 `size()` | 修改 `capacity()` | 是否构造/析构元素 |
| :--- | :---: | :---: | :---: |
| **`resize(n)`** | **是**（设为 `n`） | 若 `n > capacity()` 则扩容；缩小不减容量 | 变大时构造新元素（默认或指定值）；变小时析构尾部多余元素 |
| **`reserve(n)`** | **否**（不变） | 若 `n > capacity()` 则扩容到至少 `n`；`n <= capacity()` 时无操作 | **否**（仅预分配原始未初始化内存，不可直接用 `[]` 访问超出 `size()` 的下标） |

---

## 19. `std::vector` 的 `emplace_back()` 和 `push_back()` 区别？

- **`push_back(obj)`**：接收一个**已经构造好的对象**（左值或右值），将其拷贝或移动到容器尾部；若传入构造参数（如 `vec.push_back({1, "a"})`），需先创建临时对象再移动入容器最后销毁临时对象。
- **`emplace_back(args...)`**：通过**可变参数模板 + 完美转发（`std::forward`）**，将构造参数直接传给定位 `new`（Placement New），在 `vector` 尾部预留内存上**原地直接构造对象**，彻底省去临时对象的构造、移动与析构开销。
- **注意**：如果传入的本身就是已存在的同类型对象，`emplace_back(obj)` 与 `push_back(obj)` 效果相同；只有传入**构造参数**时 `emplace_back` 才能体现零额外拷贝/移动优势。

---

## 20. `std::priority_queue` 的底层原理及使用场景？

- **底层原理**：容器适配器，默认使用 **`std::vector`** 作为底层容器，配合堆算法（`std::make_heap`、`std::push_heap`、`std::pop_heap`）维护一棵**二叉堆**（默认比较器 `std::less<T>` 构成**大顶堆**；传 `std::greater<T>` 构成小顶堆）。
- **复杂度**：访问堆顶 `top()` 为 $O(1)$；插入 `push()`、弹出 `pop()` 均为 $O(\log n)$。
- **典型场景**：Top-K 问题、Dijkstra 最短路径、合并 K 个有序链表、任务优先级调度、定时器管理。

---

## 21. 何时应使用 `std::forward_list`？

`std::forward_list`（C++11）是**单向链表**，每个节点只存 1 个 `next` 指针（比 `std::list` 省一半指针内存），且为了极致轻量甚至**不提供 `size()` 成员函数**（避免维护计数器开销）。适用于内存高度受限、仅需单向遍历且需在已知前驱位置 $O(1)$ 增删的场景（如哈希表桶链表）。

---

## 22. 什么时候使用 `std::stack`？底层容器是什么？

- **用途**：后进先出（LIFO）容器适配器，常用于括号匹配、表达式求值、DFS 非递归遍历、撤销（Undo）操作栈。
- **底层容器**：**默认使用 `std::deque`**（两端操作高效且扩容无需像 `vector` 那样整体搬迁），也可显式指定为 `std::vector` 或 `std::list`（如 `std::stack<int, std::vector<int>>`）。

---

## 23. 如何优化 `std::vector` 大量数据的插入处理？

1. **提前 `reserve(n)`**：一次性分配目标容量，杜绝反复扩容与拷贝；
2. **使用 `emplace_back`**：原地构造复杂对象，避免临时对象移动/拷贝；
3. **批量范围插入（`insert(end, first, last)` / 范围构造）**：内部先算总长度一次性扩容，再批量拷贝，优于循环逐个 `push_back`；
4. **为自定义元素移动构造加 `noexcept`**：保证万一扩容时走移动而非拷贝。

---

## 24. `std::vector::at()` 与 `std::vector::operator[]` 的区别？

- **`at(i)`**：执行**边界检查**，若 `i >= size()` 则抛出 `std::out_of_range` 异常；安全但有微小分支判断开销。
- **`operator[](i)`**：**不做边界检查**，越界访问直接导致**未定义行为（UB）**；性能极致，适用于已确保下标合法的热路径。

```cpp
#include <iostream>
#include <stdexcept>
#include <vector>

int main() {
    std::vector<int> vec = {1, 2, 3};
    try {
        std::cout << vec.at(2) << "\n"; // 合法，输出 3
        std::cout << vec.at(5) << "\n"; // 越界，抛出 std::out_of_range
    } catch (const std::out_of_range& e) {
        std::cerr << "Caught: " << e.what() << "\n";
    }
    std::cout << vec[2] << "\n"; // 合法访问（注意：若写成 vec[5] 则是未定义行为）
    return 0;
}
```

---

## 25. STL 中排序算法如何工作？对迭代器有何要求？

- **`std::sort`**：通常采用 **Introsort（内省排序）**——结合**快速排序**（平均高效）、**堆排序**（递归深度超过 $2\log n$ 时切换，保证最坏仍为 $O(n\log n)$ 防止快排退化）和**插入排序**（子区间元素少于阈值如 16 时切换，常数极小）。**不稳定**，**仅要求随机访问迭代器**（如 `vector`、`deque`、原生数组）。
- **`std::stable_sort`**：通常采用**归并排序**（额外内存足够时 $O(n\log n)$，内存不足时原地归并 $O(n\log^2 n)$），保证相等元素相对顺序不变。**同样仅支持随机访问迭代器**！
- **链表排序**：`std::list` 和 `std::forward_list` 不是随机访问迭代器，不能调用 `std::sort` / `std::stable_sort`，必须调用它们自带的成员函数 **`list::sort()`**（基于链表归并排序）。

---

## 26. STL 迭代器和指针有什么区别？

| 特性 | 指针（Pointer） | 迭代器（Iterator） |
| :--- | :--- | :--- |
| **本质** | 语言内置基础类型，直接表示内存地址 | 泛型编程抽象（类对象或原生指针），通过重载 `*`/`->`/`++` 提供统一访问接口 |
| **适用范围** | 仅适合连续内存（如原生数组） | 统一遍历连续与非连续容器（链表、红黑树、哈希表等） |
| **支持运算** | 始终支持加减偏移、比较大小 | 取决于迭代器类别（输入/输出/前向/双向/随机访问），例如 `list` 迭代器不支持 `it + 3` |
| **安全性** | 弱，易越界与野指针 | 结合容器接口与类型区分更安全（如 `const_iterator`） |

---

## 27. `std::deque` 的底层实现？

1. **内部结构**：由一个**中控数组（Map，存储指向各缓冲区的指针）**和若干**固定大小的连续内存块（Buffer，如每块 512 字节或若干元素）**组成。
2. **迭代器设计**：一个 `deque` 迭代器通常包含 4 个指针：`cur`（当前元素）、`first`（当前块首）、`last`（当前块尾）、`node`（指向中控数组中对应槽位）。跨越块边界时通过 `node` 跳转至相邻缓冲区。
3. **核心操作**：
   - **随机访问 $O(1)$**：通过索引整除与取模定位目标块与块内偏移；
   - **头尾增删 $O(1)$**：当前首/尾块满时申请新块挂到中控数组两端（仅中控数组满时重新分配指针数组，**无需搬移元素本身**）。

---

## 28. `std::vector` 扩容后只使用了一小部分，怎么释放后面的空间？

1. **`shrink_to_fit()`（C++11）**：`v.shrink_to_fit();`（请求容器缩容至匹配 `size()`）。
2. **`swap` 技巧**：`std::vector<int>(v).swap(v);`（用 `v` 的有效元素拷贝构造一个紧凑临时 `vector`，再与 `v` 交换底层指针，临时对象析构时自动释放原大块内存）。

---

## 29. 常用 STL 容器底层实现汇总

| STL 容器 | 底层实现 | 核心特点 |
| :--- | :--- | :--- |
| `vector` | 动态连续数组 | $O(1)$ 随机访问、尾部增删均摊 $O(1)$、缓存友好 |
| `deque` | 中控数组 + 定长分段缓冲区 | 两端 $O(1)$ 增删、支持 $O(1)$ 随机访问 |
| `list` | 双向链表 | 任意位置 $O(1)$ 增删、不支持随机访问 |
| `forward_list` | 单向链表 | 极致省内存、仅单向遍历 |
| `set` / `multiset` | 红黑树 | 自动有序、$O(\log n)$ 增删查（`set` 唯一，`multiset` 允许重复） |
| `map` / `multimap` | 红黑树 | 按键有序键值对、$O(\log n)$ 增删查 |
| `unordered_set` / `unordered_map` | 哈希表（拉链法） | 无序、平均 $O(1)$ 查找 |
| `stack` | 容器适配器（默认 `deque`，可选 `vector`/`list`） | LIFO 后进先出 |
| `queue` | 容器适配器（默认 `deque`，可选 `list`） | FIFO 先进先出 |
| `priority_queue` | 容器适配器（默认 `vector` + 二叉堆） | $O(1)$ 取最值、$O(\log n)$ 插入弹出 |

---

## 30. `std::map` 和 `std::set` 插入删除有什么区别？

两者底层均为红黑树，增删时间复杂度均为 $O(\log n)$，区别在于存储内容与可修改性：
- **`std::map`**：节点存储 `std::pair<const Key, Value>`。键 `Key` 不可直接修改（否则破坏红黑树有序性），但值 `Value` 可通过迭代器直接原地修改；`operator[]` 可在键不存在时默认插入、存在时覆盖。
- **`std::set`**：节点仅存储 `Key`（键即值）。为保证树结构有序，**迭代器解引用恒为只读（`const`）**，不能直接通过迭代器修改元素值（如需修改，须先 `erase` 旧值再 `insert` 新值，或 C++17 使用 `extract` 取出节点修改后再插回）。

---

## 31. `std::vector::clear()` 是清空所有元素还是清空内存？

**只销毁所有元素，不释放已分配的内存。**
`clear()` 会依次调用每个元素的析构函数并将 `size()` 置为 `0`，但 **`capacity()` 保持不变**（保留缓冲区以便后续复用）。如需同时释放内存，需随后调用 `shrink_to_fit()` 或 `std::vector<T>().swap(v)`。

---

# 第七章 计算机网络

## 一、基础知识

### 1. OSI 七层模型和 TCP/IP 模型的区别？

| OSI 七层模型 | TCP/IP 四层模型 | 核心作用与典型协议 |
| :--- | :--- | :--- |
| 应用层 | **应用层** | 为应用程序提供网络服务（HTTP、FTP、SMTP、DNS） |
| 表示层 | （归入应用层） | 数据格式转换、加密解密、压缩解压缩 |
| 会话层 | （归入应用层） | 建立、管理、终止会话连接 |
| 传输层 | **传输层** | 端到端（进程到进程）通信服务（TCP、UDP） |
| 网络层 | **网络层** | 数据包路由选择与跨网络转发（IP、ICMP、ARP） |
| 数据链路层 | **网络接口层** | 相邻节点间数据帧封装、MAC 寻址与差错检测（以太网） |
| 物理层 | （归入网络接口层） | 物理媒介上的原始比特流传输 |

---

### 2. TCP 和 UDP 的区别？

| 特性 | TCP | UDP |
| :--- | :--- | :--- |
| **连接性** | 面向连接（需三次握手建立、四次挥手释放） | 无连接（直接发送） |
| **可靠性** | 可靠传输（序列号、确认应答、超时重传、流量与拥塞控制） | 尽最大努力交付，不保证到达、不保证顺序 |
| **数据边界** | **面向字节流**（无消息边界，存在粘包/拆包问题） | **面向报文**（保留应用层消息边界，一次 `recv` 读一个完整报文） |
| **通信模式** | 仅支持一对一单播 | 支持一对一、一对多（广播/多播） |
| **首部开销** | 较大（最小 20 字节，含选项最大 60 字节） | 极小（固定 8 字节） |
| **适用场景** | HTTP/HTTPS、文件传输（FTP）、邮件、SSH、数据库连接 | 音视频实时流、VoIP、在线游戏、DNS、DHCP、QUIC（HTTP/3） |

---

### 3. IPv4 地址的分类及其作用？

| 类别 | 网络号前缀 | 地址范围 | 可用网络数 | 每网络可用主机数 | 典型用途 |
| :--- | :---: | :--- | :---: | :---: | :--- |
| **A 类** | `0` | `1.0.0.0` ~ `126.255.255.255`（0 和 127 保留） | 126（$2^7 - 2$） | $16,777,214$（$2^{24}-2$） | 大型网络 |
| **B 类** | `10` | `128.0.0.0` ~ `191.255.255.255` | $16,384$（$2^{14}$） | $65,534$（$2^{16}-2$） | 中型网络 |
| **C 类** | `110` | `192.0.0.0` ~ `223.255.255.255` | $2,097,152$（$2^{21}$） | $254$（$2^8-2$） | 小型网络 |
| **D 类** | `1110` | `224.0.0.0` ~ `239.255.255.255` | — | — | 多播（组播） |
| **E 类** | `1111` | `240.0.0.0` ~ `255.255.255.255` | — | — | 实验保留 |

> **说明**：现代互联网已全面采用无类别域间路由 **CIDR**（如 `192.168.1.0/24`）替代传统的分类编址。

---

### 4. 什么是子网掩码？如何进行子网划分？

**子网掩码（Subnet Mask）** 用于与 IP 地址按位做“与”运算，区分网络号（掩码为 `1` 的位）与主机号（掩码为 `0` 的位）。默认掩码：A 类 `255.0.0.0`（`/8`）、B 类 `255.255.0.0`（`/16`）、C 类 `255.255.255.0`（`/24`）。

**子网划分示例**：将 B 类网络 `172.16.0.0/16` 划分为 16 个子网：
1. 借用子网位数：因 $2^4 = 16$，需从主机位借 4 位；
2. 新子网掩码：原 16 位 + 4 位 = `/20`，即 `255.255.240.0`；
3. 每子网可用主机数：$2^{32-20} - 2 = 4096 - 2 = 4094$（减去全 0 网络地址和全 1 广播地址）。

---

### 5. MAC 地址和 IP 地址的区别？

| 特性 | MAC 地址 | IP 地址 |
| :--- | :--- | :--- |
| **所属层级** | 数据链路层 | 网络层 |
| **长度** | 48 位（6 字节，如 `00:1A:2B:3C:4D:5E`） | 32 位（IPv4） / 128 位（IPv6） |
| **作用范围** | 局域网相邻两跳之间的物理交付（每经一个路由器，源/目 MAC 都会变化） | 端到端逻辑寻址与路由（除 NAT 外，全程源/目 IP 不变） |
| **分配与可变性** | 网卡出厂烧录，全球唯一（软件层面可伪造） | 由网络管理员/DHCP 动态配置，可随时更改 |

---

### 6. 解释网络带宽的概念及其优化方法？

- **网络带宽**：链路单位时间内能够传输的最大数据速率，通常以比特每秒（bps、Mbps、Gbps）衡量。
- **优化方法**：升级物理链路与网络设备、数据压缩（gzip/brotli/protobuf）、CDN 边缘缓存、负载均衡分散流量、QoS 流量整形与拥塞控制。

---

### 7. 什么是丢包和延迟？如何处理？

- **丢包（Packet Loss）**：数据包在传输中因拥塞、缓冲区溢出或链路干扰未能到达接收端。处理：采用可靠协议（TCP/QUIC/KCP 重传）、扩容带宽与设备缓冲区、FEC 前向纠错、拥塞控制。
- **延迟（Latency）**：数据包从发送端到接收端耗时（传输延迟 + 传播延迟 + 处理延迟 + 排队延迟）。处理：优化路由路径与减少跳数、部署 CDN 与边缘计算、长连接复用（减少握手 RTT）、启用 HTTP/2 或 HTTP/3。

---

### 8. 端口有效范围是多少？

端口号为 16 位无符号整数，范围 **`0 ~ 65535`**（共 65536 个，其中 0 通常保留表示让 OS 随机分配）：
- **`0 ~ 1023`（知名/系统端口）**：保留给常见系统服务（HTTP 80、HTTPS 443、FTP 21、SSH 22、DNS 53 等）；
- **`1024 ~ 49151`（注册/用户端口）**：供一般应用程序与服务注册使用（MySQL 3306、Redis 6379 等）；
- **`49152 ~ 65535`（动态/临时端口）**：由操作系统动态分配给客户端发起临时连接（Linux 可通过 `/proc/sys/net/ipv4/ip_local_port_range` 调整）。

---

## 二、TCP/IP 协议

### 9. TCP 三次握手？

```text
Client (CLOSED)                         Server (CLOSED -> LISTEN)
  |                                       |
  |--- 1. SYN=1, seq=x ------------------>|  Client: SYN_SENT
  |                                       |  Server: SYN_RCVD
  |<-- 2. SYN=1, ACK=1, seq=y, ack=x+1 ---|
  |                                       |
  |--- 3. ACK=1, seq=x+1, ack=y+1 ------->|  Client: ESTABLISHED
  |                                       |  Server: ESTABLISHED
```

1. **第一次握手（SYN）**：客户端选定初始序列号 `seq=x`，发 `SYN` 报文，进入 `SYN_SENT`。
2. **第二次握手（SYN-ACK）**：服务端收到后选定初始序列号 `seq=y`，回复 `SYN=1, ACK=1, seq=y, ack=x+1`，进入 `SYN_RCVD`。
3. **第三次握手（ACK）**：客户端回复 `ACK=1, seq=x+1, ack=y+1`（**此报文已可携带应用层数据**），双方进入 `ESTABLISHED`，连接建立。

---

### 10. TCP 四次挥手？

```text
Client (ESTABLISHED)                    Server (ESTABLISHED)
  |                                       |
  |--- 1. FIN=1, seq=u ------------------>|  Client: FIN_WAIT_1
  |                                       |  Server: CLOSE_WAIT
  |<-- 2. ACK=1, seq=v, ack=u+1 ----------|  Client: FIN_WAIT_2
  |         (Server 仍可继续发剩余数据)      |
  |<-- 3. FIN=1, ACK=1, seq=w, ack=u+1 ---|  Server: LAST_ACK
  |                                       |
  |--- 4. ACK=1, seq=u+1, ack=w+1 ------->|  Client: TIME_WAIT (等待 2MSL -> CLOSED)
  |                                       |  Server: CLOSED
```

1. **第一次挥手**：主动关闭方发送 `FIN`（表示自己不再发数据），进入 `FIN_WAIT_1`。
2. **第二次挥手**：被动关闭方回复 `ACK`，进入 `CLOSE_WAIT`（半关闭状态，此时被动方仍可继续发送未发完的数据）；主动方收到 `ACK` 后进入 `FIN_WAIT_2`。
3. **第三次挥手**：被动方数据发完并调用 `close()` 后发送 `FIN`，进入 `LAST_ACK`。
4. **第四次挥手**：主动方收到 `FIN` 回复 `ACK`，进入 **`TIME_WAIT`** 并等待 **2MSL** 后进入 `CLOSED`；被动方收到 `ACK` 后立刻进入 `CLOSED`。

---

### 11. 三次握手中如果数据包丢失怎么处理？

- **第一次握手 `SYN` 丢失**：客户端收不到 `SYN-ACK`，触发超时重传（采用**指数退避**，Linux 默认间隔 1s, 2s, 4s, 8s...，最大次数由 `tcp_syn_retries` 控制），超过上限后报错超时退出。
- **第二次握手 `SYN-ACK` 丢失**：客户端超时重传 `SYN`，服务端超时也会重传 `SYN-ACK`（次数由 `tcp_synack_retries` 控制）。
- **第三次握手 `ACK` 丢失**：服务端收不到 `ACK` 会定时重传 `SYN-ACK`，客户端收到重传的 `SYN-ACK` 后补发 `ACK`（若客户端随后直接发数据，数据包自身携带的 `ACK` 也能推动服务端进入 `ESTABLISHED`）。

---

### 12. TCP 和 UDP 的头部结构？

- **TCP 头部（固定 20 字节 + 可选 0~40 字节）**：
  1. 16 位源端口 + 16 位目的端口；
  2. 32 位序列号（Sequence Number）；
  3. 32 位确认号（Acknowledgment Number）；
  4. 4 位数据偏移（头部长度，以 4 字节为单位）+ 保留位 + 控制标志位（传统 6 位 `URG, ACK, PSH, RST, SYN, FIN`，现代扩展含 ECN 位 `CWR, ECE`）+ 16 位接收窗口大小；
  5. 16 位校验和 + 16 位紧急指针；
  6. 可选项（如 MSS、窗口扩大因子、SACK、时间戳）与填充。
- **UDP 头部（固定 8 字节）**：16 位源端口、16 位目的端口、16 位 UDP 总长度（头+数据）、16 位校验和。

---

### 13. TCP 流量控制？

流量控制旨在**防止发送方发得太快淹没接收方的接收缓冲区**，基于**滑动窗口（Sliding Window）**实现：
1. 接收方在每次回复的 `ACK` 报文中通过头部 `Window Size` 字段通告自己当前剩余可用的接收窗口（`rwnd`）。
2. 发送方动态限制“已发送但未确认的数据量”不超过 `rwnd`。
3. **零窗口处理**：若接收方缓冲区满通告 `rwnd = 0`，发送方暂停发送并启动**持续计时器（Persist Timer）**，周期性发送 **Zero Window Probe（零窗口探测包）** 询问接收窗口是否已恢复非零，防止后续非零窗口通告丢失导致双方死锁。

---

### 14. TCP 拥塞控制机制？

拥塞控制防止发送方过多数据压垮**整个网络链路**，发送窗口取 `min(rwnd, cwnd)`。经典 TCP Reno 包含四个核心算法：

1. **慢启动（Slow Start）**：
   - 连接建立初期，`cwnd` 从初始值（如 1~10 MSS）开始，慢启动阈值 `ssthresh` 设为较大值（如 65535 字节）。
   - **增长规则**：**每收到 1 个新的 `ACK`，`cwnd` 增加 1 个 MSS** —— 因此**每经过一个 RTT，`cwnd` 翻倍**（呈指数增长），直到 `cwnd >= ssthresh`。
2. **拥塞避免（Congestion Avoidance）**：
   - 当 `cwnd >= ssthresh` 后进入拥塞避免，转为线性慢速增长：
   - **增长规则**：**每经过一个 RTT，`cwnd` 仅增加 1 个 MSS**（即每收到 1 个 `ACK`，`cwnd += 1 / cwnd`）。
3. **快重传（Fast Retransmit）**：
   - 当接收方收到失序报文时立即回复对期望字节的重复 `ACK`；发送方一旦连续收到 **3 个冗余重复 `ACK`**，不等超时定时器到期，立刻重传丢失的报文段。
4. **快恢复（Fast Recovery）**：
   - 触发快重传时，认为网络只是轻度丢包而非严重瘫痪：
     - 将慢启动阈值减半：**`ssthresh = cwnd / 2`**；
     - 将拥塞窗口设为新的阈值：**`cwnd = ssthresh`**（在标准 TCP Reno 中设为 `ssthresh + 3`，每再收一个冗余 ACK 加 1，收到新数据确认后回到 `ssthresh` 进入拥塞避免），**避免直接暴跌回 1**。
   - **对比 RTO 超时重传**：若发生超时重传，说明网络严重拥塞，则置 `ssthresh = cwnd / 2`，并将 **`cwnd` 重置为 `1`**，重新进入慢启动。

---

### 15. 说一下 KCP？

KCP 是一个基于 **UDP** 实现的用户态可靠传输协议，设计哲学是**“以多浪费约 10%~20% 的带宽，换取比 TCP 低 30%~40% 的平均延迟”**，广泛用于实时竞技游戏（如 MOBA）、音视频信令等低延迟场景。

**相比 TCP 降低延迟的核心优化**：
1. **RTO 退避更激进**：超时重传 RTO 仅乘 1.5（而非 TCP 的翻倍 ×2）；
2. **选择性重传**：只重传真正丢失的分片；
3. **快速重传阈值可配**：跳过指定次数（如 2 次）即刻重传；
4. **非延迟 ACK 与非退让流控**：可关闭延迟 ACK，并允许跳过拥塞窗口限制直接发送。

---

### 16. 如何保证 UDP 下帧与帧之间的有序性？

在应用层自行叠加类 TCP 机制：
1. **递增序列号（Seq）**：发送端为每个数据包分配唯一递增序列号；
2. **接收端重排序缓冲区（Reorder Buffer）**：按序到达直接交付上层，乱序到达先按 Seq 缓存在缓冲区中，待缺失序号到达后再按序连续交付；
3. **ACK 确认与选择性超时重传（ARQ）**：或结合 **FEC（前向纠错）** 在不重传的情况下直接恢复少量丢包。

---

### 17. 为什么连接是三次握手，关闭却是四次挥手？

- **连接三次握手**：服务端收到客户端 `SYN` 后，处于被动监听状态，可以把对客户端的 `ACK` 和自己的 `SYN` **合并在同一个报文**中回复，因此 4 步压缩为 3 步。
- **关闭四次挥手**：TCP 是**全双工**连接，每个方向必须独立关闭。被动方收到对方的 `FIN` 时，仅表示对方发完了，**被动方自己往往还有未发完的数据**，因此只能先回 `ACK` 确认收到 `FIN`，等自己数据全部发送完毕后再单独发送自己的 `FIN`，`ACK` 和 `FIN` 通常无法合并（除非开启延迟确认且正好无待发数据，此时偶见三次挥手）。

---

### 18. 为什么要三次握手，不能两次吗？

1. **防止历史滞留的旧 `SYN` 报文导致无效连接（核心原因）**：若仅两次握手，客户端早先因网络延迟滞留的旧 `SYN` 突然到达服务端，服务端直接建立连接并分配资源且发数据，但客户端早已失效忽略该连接，造成服务端资源白白浪费；三次握手下，客户端收到旧 `SYN-ACK` 会回 `RST` 拒绝建立连接。
2. **同步双方初始序列号（ISN）并双向确认收发能力**：两次握手服务端无法确认自己的 `SYN`（发包能力）和客户端的收包能力是否正常。

---

### 19. 长连接如何维持与心跳机制？

长连接在空闲时容易被中间 NAT 路由器、防火墙断开映射，或因对端断电/断网变成“死连接”（半开连接）。
- **应用层心跳（推荐）**：定时由客户端或服务端发送轻量 `PING` 帧，对端回复 `PONG`；连续多次超时未收到回应则主动断开并触发重连。
- **TCP KeepAlive（内核层）**：默认空闲检测时间过长（Linux 默认 2 小时），且只能探测 TCP 存活无法探测应用进程假死，工程中通常优先做应用层心跳。

---

### 20. 第一次握手可以传输数据吗？

- **标准 TCP**：**通常不允许**在第一次握手携带应用数据并交付给应用层（防止攻击者在 `SYN` 泛洪时塞入大量数据消耗服务端接收缓存）。而**第三次握手（ACK 包）本身是可以携带数据的**，因为此时客户端已确认连接进入 `ESTABLISHED`。
- **现代扩展（TFO, TCP Fast Open）**：通过服务端下发的加密 Cookie，允许后续重连时在第一次 `SYN` 包中直接携带数据，实现 0-RTT 数据发送。

---

### 21. 超时重传如何实现？RTO 怎么确定？

发送方发出数据后启动重传定时器，若在 **RTO（Retransmission Timeout）** 内未收到对应 ACK，则重传该报文，并将 RTO 指数退避（翻倍）。

**RTO 动态计算（RFC 6298，基于往返时间 RTT）**：
1. 测量样本 `RTT`（注意：发生重传的报文不参与采样，避免 Karn 算法歧义）；
2. 平滑往返时间：`SRTT = (1 - α) * SRTT + α * RTT`（通常 $\alpha = 0.125$）；
3. 往返时间偏差：`RTTVAR = (1 - β) * RTTVAR + β * |SRTT - RTT|`（通常 $\beta = 0.25$）；
4. 计算超时时间：`RTO = SRTT + 4 * RTTVAR`。

```cpp
#include <chrono>
#include <cmath>
#include <cstdlib>
#include <ctime>
#include <iostream>
#include <thread>

class TCPConnection {
public:
    TCPConnection() : srtt(0.0), rttvar(0.0), rto(200) {}

    bool sendPacket(int seq) {
        std::cout << "发送数据包 seq=" << seq << "\n";
        auto start = std::chrono::steady_clock::now();
        std::this_thread::sleep_for(std::chrono::milliseconds(std::rand() % 60 + 20));

        if (std::rand() % 4 == 0) { // 模拟 25% 丢包
            std::cout << "  -> 数据包丢失 seq=" << seq << "\n";
            return false;
        }
        auto end = std::chrono::steady_clock::now();
        double rtt = std::chrono::duration<double, std::milli>(end - start).count();
        std::cout << "  -> 收到 ACK seq=" << seq << ", RTT=" << rtt << "ms\n";
        updateRTO(rtt);
        return true;
    }

    void sendWithRetry(int seq, int maxRetries = 3) {
        int curRto = rto;
        for (int attempt = 0; attempt <= maxRetries; ++attempt) {
            if (sendPacket(seq)) return;
            std::cout << "  -> 等待 RTO=" << curRto << "ms 后重传\n";
            std::this_thread::sleep_for(std::chrono::milliseconds(curRto));
            curRto *= 2; // 指数退避
        }
    }

private:
    void updateRTO(double rtt) {
        constexpr double alpha = 0.125, beta = 0.25;
        if (srtt == 0.0) {
            srtt = rtt;
            rttvar = rtt / 2.0;
        } else {
            rttvar = (1.0 - beta) * rttvar + beta * std::abs(srtt - rtt);
            srtt = (1.0 - alpha) * srtt + alpha * rtt;
        }
        rto = static_cast<int>(srtt + 4.0 * rttvar);
    }

    double srtt, rttvar;
    int rto;
};

int main() {
    std::srand(static_cast<unsigned>(std::time(nullptr)));
    TCPConnection conn;
    for (int i = 1; i <= 3; ++i) conn.sendWithRetry(i);
    return 0;
}
```

---

### 22. TCP `CLOSE_WAIT` 状态还能收发报文吗？

- **状态含义**：被动关闭方收到对端的 `FIN` 并回复 `ACK` 后进入 `CLOSE_WAIT`。对端发来 `FIN` 表明**对端已经没有应用数据要再发过来了**（对端的发送通道已关闭）。
- **收发能力**：
  - **本端仍可以继续向对端发送数据**（半关闭状态，直到本端应用程序调用 `close()` 发出自己的 `FIN` 转为 `LAST_ACK`）；
  - **不会再收到对端的新应用数据**，但仍会接收对端发来的 `ACK`（确认本端继续发出的数据）或网络重传的旧报文。
- **线上常见排查**：如果服务器出现大量 `CLOSE_WAIT` 连接，通常是**服务端代码漏调 `close()`**（或处理逻辑阻塞卡死导致迟迟未关闭 socket），属于服务端自身 Bug。

---

### 23. 两台服务器之间可以同时建立多条 TCP 连接吗？怎么实现？

**可以。** 每条 TCP 连接由唯一**四元组 `(源 IP, 源端口, 目的 IP, 目的端口)`** 标识。只要四元组中至少有一个元素不同，就是一条独立的 TCP 连接：
- 两台固定 IP 的机器之间，客户端每次发起 `connect` 时操作系统自动分配不同的**源端口**（或连接服务端不同的**目的端口**），即可同时建立成千上万条独立 TCP 连接；
- 服务端可以在**同一个监听端口**（如 80）上 `accept` 来自同一客户端 IP 但不同源端口的多条连接，每条连接对应一个独立的新连接套接字 `connfd`。

---

### 24. Linux 内核收包流程？

1. **网卡收包与 DMA**：网卡收到数据帧，通过 **DMA** 直接写入系统内存中预分配的环形缓冲区（**RingBuffer**），无需 CPU 拷贝。
2. **硬中断通知**：网卡经 PCIe 触发硬件中断，CPU 执行轻量级硬中断处理程序——关闭网卡中断、调度 **NAPI 轮询**，触发软中断 **`NET_RX_SOFTIRQ`** 后迅速退出。
3. **软中断拉包（`ksoftirqd`）**：软中断处理程序从 RingBuffer 批量取出数据帧封装为 **`sk_buff`（skb）**，交由内核网络协议栈逐层解包（链路层 → IP 层 → TCP/UDP 层）。
4. **入队与唤醒进程**：协议栈根据四元组找到对应 Socket，将数据放入该 Socket 的**接收队列**，并唤醒阻塞在 `recv`/`epoll_wait` 上的用户态进程将数据拷贝至用户空间。

---

### 25. 本机向本机发送请求，IP 填 `127.0.0.1` 和填本机网卡 IP 有区别吗？

- **核心事实（常考误区）**：无论是 `127.0.0.1` 还是本机实际网卡 IP，在 Linux/Windows 内核路由查表时都会命中 **`local` 本地路由表**，数据包**全部直接走内核软件回环接口 `lo`，根本不会经过物理网卡，也不会发到外部网线/交换机**（拔掉网线也能 ping 通本机网卡 IP）。
- **细微区别**：
  1. **服务端绑定限制**：若服务端 `bind("127.0.0.1")`，只接受发往 `127.0.0.1` 的本地连接，外部机器和发往网卡 IP 的请求会被拒；`bind("0.0.0.0")` 则两者皆可接收。
  2. **源 IP 与防火墙规则**：访问网卡 IP 时默认以该网卡 IP 为源 IP，且可能命中针对该网卡 IP 配置的 `iptables` 规则。

---

### 26. TCP 粘包/拆包问题如何解决？

**原因**：TCP 是**面向字节流**的协议，底层按 MSS/缓冲合并或拆分发送，不保留应用层消息边界。

**常见解决方案（应用层分帧协议）**：
1. **定长消息**：每条消息固定 N 字节，不足补齐。
2. **特殊分隔符**：如以 `\r\n`（HTTP 头、Redis RESP）作为消息边界（内容含分隔符时需转义）。
3. **消息头声明长度（Length-Prefixed，工程最常用）**：在消息前加固定字节包头标明消息体长度（TLV 格式），接收方先读长度再精确读满包体。

---

### 27. 滑动窗口过大怎么样，过小怎么样？

滑动窗口的理想大小应接近链路的**带宽延迟积（$\text{BDP} = \text{Bandwidth} \times \text{RTT}$）**：
- **窗口过小（$\ll \text{BDP}$）**：发送方很快用完窗口被迫停等 ACK，尤其在**高带宽、高延迟（长肥网络 LFN）**环境下带宽利用率极低、吞吐量惨淡。
- **窗口过大（$\gg \text{BDP}$）**：超过网络实际承载能力，易在中间路由器队列造成严重排队延迟（Bufferbloat）与丢包；在高丢包且未启用 SACK 时，一次丢包可能引发大量重传，加剧拥塞，同时占用发送/接收端过多内存。

---

### 28. 什么是流量控制？如何在 TCP 中实现？

见上文第 13 题：通过接收方在 ACK 报文中动态通告接收窗口 `rwnd`（滑动窗口机制）及零窗口探测机制，协调发送方与接收方之间的收发速率，防止接收缓冲区溢出。

---

### 29. TCP 的 Nagle 算法是什么？有什么坏处？

- **目的**：减少网络中大量只有几字节载荷的“小包”（如 Telnet 逐字符发送），降低 TCP/IP 40 字节头部占比。
- **规则**：若连接上仍有**已发送但未确认的数据**，则后续新的小数据包先在缓冲区合并暂存，直到满足以下任一条件才发包：① 收到前一个包的 ACK；② 缓冲数据积满一个 MSS。
- **坏处**：当发送端开启 **Nagle 算法**、接收端同时开启 **Delayed ACK（延迟确认，通常 40ms~200ms）** 时，双方互相等待（发送方等 ACK 才发下一包，接收方等下一包一起回 ACK），导致明显的 **40ms+ 额外延迟**！对实时性敏感的应用（游戏、高频交易、RPC）应通过 `setsockopt(..., TCP_NODELAY, 1)` 禁用 Nagle 算法。

---

### 30. UDP 有可靠性保证吗？如何在 UDP 上实现可靠传输？

UDP 本身无连接、不可靠。可在应用层实现可靠性（如 QUIC、KCP）：
1. **序列号与重排序缓冲**（保证有序与去重）；
2. **ACK / SACK 确认机制 + 超时重传**（保证不丢）；
3. **滑动窗口流量控制与拥塞控制**；
4. **FEC（前向纠错）**（加冗余校验包，减少重传延迟）。

---

### 31. UDP 常见的应用场景？

实时音视频流与视频会议（WebRTC/RTP）、VoIP 语音通话、低延迟在线游戏、简单请求-响应协议（DNS、NTP）、局域网广播/多播（DHCP、mDNS）、新一代可靠传输协议底层载体（QUIC / HTTP/3、KCP）。

---

### 32. 为什么主动关闭方的 `TIME_WAIT` 状态必须等待 2MSL？

**MSL（Maximum Segment Lifetime）** 是报文在网络中的最大生存时间，**2MSL 即两倍 MSL**（Linux 默认固定 60 秒）。等待 2MSL 有两大原因：
1. **可靠完成最后一次挥手**：若主动方发出的第 4 次挥手 `ACK` 丢失，被动方超时后会重传第 3 次挥手的 `FIN`。主动方停留在 `TIME_WAIT` 期间能够收到该重传 `FIN` 并补发 `ACK`（来回极限耗时约 2MSL）。
2. **让本次连接遗留的旧报文在网络中彻底消逝**：避免相同四元组的新连接立刻复用后，收到上一个连接延迟滞留的旧数据包导致数据错乱。

---

### 33. 什么是 MTU？如何处理 MTU 问题？

- **MTU（最大传输单元）**：数据链路层帧所能承载的最大网络层数据包大小，以太网典型值为 **1500 字节**。
- **MSS（最大报文段长度）**：TCP 单个报文段最大应用数据载荷，通常为 `MTU - 20(IP头) - 20(TCP头) = 1460 字节`。
- **避免 IP 分片的方法**：
  1. **TCP 握手协商 MSS**：双方在 `SYN` 包中交换 MSS 取较小值，从源头确保单个 TCP 段不超 MTU；
  2. **路径 MTU 发现（PMTUD）**：发送置位 `DF（Don't Fragment）` 的 IP 包，沿途遇小 MTU 路由器会丢包并返回 ICMP “需要分片”报文，源端据此下调 MTU。

---

### 34. IPv4 和 IPv6 的区别？

| 特性 | IPv4 | IPv6 |
| :--- | :--- | :--- |
| **地址长度与空间** | 32 位（约 43 亿个，已耗尽） | 128 位（$2^{128} \approx 3.4 \times 10^{38}$，约 340 万亿亿亿亿个） |
| **头部格式** | 变长 20~60 字节，含头部校验和 | 固定 40 字节 + 扩展头，取消头部校验和，路由器转发更快 |
| **NAT 需求** | 广泛依赖 NAT 缓解地址枯竭 | 地址充足，基本无需 NAT，支持端到端直连 |
| **分片机制** | 源端与中间路由器均可分片 | **仅源主机可分片**，路由器不分片 |
| **安全性与配置** | 外部可选 IPsec；依赖手动/DHCP | 原生集成 IPsec 支持（RFC 6434 起为推荐项）；支持无状态自动配置 SLAAC |

---

### 35. 什么是 NAT？它的作用是什么？

**NAT（网络地址转换）** 在路由器或防火墙上将局域网私有 IP（如 `192.168.x.x`）与公网 IP 互相转换（常见 NAPT 同时映射端口）：
1. **缓解 IPv4 地址短缺**：让成百上千台内网设备共享一个公网 IP 上网；
2. **隐藏内部网络拓扑**：外部主机默认无法主动直连内网私有地址，提升一定安全性。

---

### 36. IP 分片是什么？为什么需要 IP 分片？

当网络层待发送 IP 数据报总长度超过出口链路的 **MTU** 时，将其拆分成多个不超过 MTU 的较小分片独立传输，并在**最终目的主机**（而非中间路由器）根据 IP 头部的标识（ID）、标志（MF）和片偏移（Offset）重新组装。注意：任意一个分片丢失会导致整个 IP 数据报作废重传，因此工程上应尽量通过 MSS / PMTUD 避免 IP 分片。

---

### 37. 什么是 ICMP 协议？它的作用是什么？

**ICMP（互联网控制消息协议）** 属于网络层（封装在 IP 包内），用于在主机与路由器间传递**差错报告**和**网络诊断查询**：
- **差错报告**：目标不可达（Type 3）、时间超时（Type 11，数据包每经过一跳路由器 **TTL 跳数减 1**，归零时丢弃并返回此消息）、参数问题（Type 12）、重定向（Type 5）。
- **诊断工具**：
  - **`ping`**：利用 ICMP 回显请求（Type 8）与回显应答（Type 0）测连通性与 RTT；
  - **`traceroute`**：依次发送 TTL = 1, 2, 3... 的探测包，收集沿途各路由器返回的 ICMP 超时报文还原路由路径。

---

### 38. 如何防止 ARP 攻击（ARP 欺骗）？

1. **绑定静态 ARP 表项**（将网关 IP 与真实 MAC 写死）；
2. **交换机开启 DAI（动态 ARP 检测）与端口安全**（限制端口学习 MAC 数量）；
3. **部署 ARP 防护工具 / NIDS 入侵检测**监控异常 Gratuitous ARP 广播；
4. **划分 VLAN** 缩小广播域，隔离影响范围。

---

### 39. 什么是 TCP 的序列号机制？

TCP 是面向**字节流**的，**序列号（Seq）和确认号（Ack）均按字节（Byte）编号**（而非按数据包个数）：
- **序列号（Seq）**：本报文段载荷中**第一个字节**在整个字节流中的序号；
- **确认号（Ack）**：接收方**期望收到的下一个字节的序号**（累计确认，表明 `Ack - 1` 及之前的所有字节均已正确有序收到）。
- **作用**：实现乱序数据重组、重复报文去重、以及丢包检测与重传。

---

## 三、网络编程

### 40. Socket 编程的基本流程？

- **服务端**：`socket()` → `bind()`（绑定 IP 和端口）→ `listen()`（进入监听态）→ `accept()`（从全连接队列取出连接，返回通信新 fd）→ `recv()/send()` → `close()`。
- **客户端**：`socket()` → `connect()`（触发三次握手）→ `send()/recv()` → `close()`。

---

### 41. Linux 内核网络的半连接队列与全连接队列？

TCP 三次握手期间，Linux 内核为监听 Socket 维护两个队列：
1. **半连接队列（SYN Queue）**：服务端收到第 1 次握手 `SYN` 后创建 `request_sock` 存入此队列（状态 `SYN_RCVD`）。
2. **全连接队列（Accept Queue）**：服务端收到第 3 次握手 `ACK` 后，将连接从半连接队列移至全连接队列（状态 `ESTABLISHED`），等待应用进程调用 `accept()` 取走。

**长度限制与溢出行为**：
- **全连接队列最大长度**：`min(listen() 的 backlog, net.core.somaxconn)`（Linux 5.4 前 `somaxconn` 默认 128，5.4 起默认 4096；内核判断满用 `>`，实际可容纳 `max + 1`）。
  - 满时默认丢弃客户端 `ACK`（`tcp_abort_on_overflow = 0`）；若设为 `1` 则直接回 `RST` 让客户端快速失败。
- **半连接队列溢出的防御（SYN Flood）**：开启 **`net.ipv4.tcp_syncookies = 1`** 后，当半连接队列满时，内核**不会直接丢弃 `SYN`**，而是将连接信息哈希编码进初始序列号（SYN Cookie）直接回复 `SYN-ACK`，待收到合法 `ACK` 后再重建连接。
- **观测命令**：`ss -lnt` 查看 LISTEN 态 socket（`Recv-Q` 为当前全连接队列长度，`Send-Q` 为全连接队列上限）；`netstat -s | grep -i listen` 查看全/半连接溢出累计次数。

---

### 42. 什么是 I/O 多路复用？如何使用 `select` / `poll` / `epoll`？

**I/O 多路复用**：单个线程通过一次系统调用同时监视多个文件描述符（fd）的可读/可写/异常事件，哪个就绪就处理哪个，避免“一连接一线程”的巨大开销。

- **`select`**：使用固定大小位图 `fd_set`（默认上限 `FD_SETSIZE = 1024`），每次调用需在用户态/内核态间全量拷贝 `fd_set` 且内核线性扫描 $O(n)$。
- **`poll`**：使用 `struct pollfd` 数组，**突破 1024 数量限制**，但每次调用仍需全量拷贝数组与 $O(n)$ 线性扫描。
- **`epoll`（Linux 高并发首选）**：内核维护红黑树与就绪链表，仅在增删 fd 时调用 `epoll_ctl`，`epoll_wait` 直接返回就绪事件列表，复杂度接近 $O(k)$（$k$ 为活跃连接数），适合十万级高并发连接。

```cpp
// Linux epoll 核心使用示例
#include <sys/epoll.h>
#include <unistd.h>
#include <cstdio>

void runEpoll(int listenFd) {
    int epfd = epoll_create1(0);
    if (epfd == -1) { perror("epoll_create1"); return; }

    epoll_event ev{};
    ev.events = EPOLLIN;
    ev.data.fd = listenFd;
    epoll_ctl(epfd, EPOLL_CTL_ADD, listenFd, &ev);

    epoll_event events[1024];
    int nfds = epoll_wait(epfd, events, 1024, 5000); // 超时 5000ms
    if (nfds == -1) {
        perror("epoll_wait");
    } else {
        for (int i = 0; i < nfds; ++i) {
            if (events[i].data.fd == listenFd) {
                // 处理新连接到来 (accept)
            } else if (events[i].events & EPOLLIN) {
                // 处理已连接 fd 可读事件 (recv)
            }
        }
    }
    close(epfd);
}
```

---

### 43. 如何实现长连接和短连接？

- **长连接**：建立一次 TCP 连接后保持不断开，复用该连接收发多次业务请求与响应（配合心跳保活与连接池），如 HTTP/1.1 Keep-Alive、数据库连接、IM、RPC。
- **短连接**：每次业务请求前新建 TCP 连接，收到响应后立刻关闭（如早期 HTTP/1.0），实现简单但频繁握手挥手、易产生大量 `TIME_WAIT`。

---

### 44. 什么是端口号？常见端口号有哪些？

端口号用于在同一台主机（同一 IP）上区分不同的网络进程/服务（范围 `0~65535`）。常见端口：FTP（21）、SSH（22）、SMTP（25）、DNS（53）、HTTP（80）、POP3（110）、IMAP（143）、HTTPS（443）、MySQL（3306）、Redis（6379）。

---

### 45. 如何通过 Socket 实现可靠数据传输？

若用 TCP Socket（`SOCK_STREAM`），内核协议栈已内置序列号、确认重传、流量控制与拥塞控制，应用层只需做好**消息分帧（防粘包）+ 心跳重连 + 业务幂等确认**；若用 UDP Socket（`SOCK_DGRAM`），则需在应用层补齐序列号、ACK/重传、滑动窗口及拥塞控制。

---

## 四、网络安全

### 46. 常见的网络攻击方式有哪些？

DDoS（分布式拒绝服务，如 SYN Flood / HTTP Flood）、中间人攻击（MITM）、SQL 注入、跨站脚本攻击（XSS）、跨站请求伪造（CSRF）、钓鱼攻击、缓冲区溢出、ARP 欺骗。

---

### 47. 什么是防火墙？它的基本原理是什么？

控制进出网络流量的安全边界设备/软件，常见类型：
1. **包过滤防火墙**：基于 IP、端口、协议等五元组规则无状态过滤；
2. **状态检测防火墙**：跟踪每条 TCP/UDP 连接状态（如 Linux `netfilter/conntrack`），仅放行合法会话；
3. **应用层防火墙（WAF）**：深度解析 HTTP 等应用层载荷，拦截 SQL 注入、XSS 等攻击。

---

### 48. 什么是 VPN？它是如何工作的？

**VPN（虚拟专用网络）** 通过在公网之上建立加密隧道（如 IPsec、OpenVPN、WireGuard），将原始数据包加密封装后经 VPN 服务器转发，实现远程安全接入内网、隐藏真实 IP 与防窃听篡改。

---

### 49. 什么是 HTTPS？与 HTTP 的区别？

| 特性 | HTTP | HTTPS |
| :--- | :--- | :--- |
| **安全性** | 明文传输，易窃听、篡改、冒充 | 在 HTTP 与 TCP 间加入 **SSL/TLS 层**，保证机密性、完整性与身份认证 |
| **默认端口** | 80 | 443 |
| **证书** | 无需证书 | 需向可信 CA 申请数字证书验证服务端身份 |
| **开销** | 低 | 握手与对称加解密有轻微额外开销（现代硬件 AES-NI 下极小） |

---

### 50. SSL/TLS 的基本工作流程？

以现代主流的 **TLS 1.2（ECDHE 密钥交换，支持前向安全）** 为例（约 2-RTT）：
1. **Client Hello**：客户端发送支持的 TLS 版本、密码套件列表、随机数 `Client Random`。
2. **Server Hello + Certificate + Server Key Exchange + Server Hello Done**：服务端选定协议版本与密码套件，返回 `Server Random`、CA 签发的**数字证书**（含公钥），以及用私钥签名的**临时 ECDHE 公钥参数**。
3. **验证证书 & Client Key Exchange**：客户端校验 CA 证书链与签名，生成自己的临时 ECDHE 公钥发给服务端；双方独立用 ECDHE 算出相同的**预主密钥**，再结合两个随机数派生对称**会话密钥**。
4. **Change Cipher Spec & Finished**：双方互发加密后的握手摘要验证未被篡改，此后使用高效**对称加密（如 AES-GCM）**传输业务数据。

> **补充（TLS 1.3 优化）**：废弃了不具备前向安全的静态 RSA 密钥交换，客户端在 `Client Hello` 中直接携带密钥交换参数（Key Share），将完整握手压缩至 **1-RTT**（会话复用支持 0-RTT）。

---

## 五、应用层协议

### 51. HTTP/1.1、HTTP/2.0 和 HTTP/3.0 的区别？

| 特性 | HTTP/1.1 | HTTP/2.0 | HTTP/3.0 |
| :--- | :--- | :--- | :--- |
| **传输层协议** | TCP | TCP（通常配合 TLS） | **基于 UDP 的 QUIC**（内置 TLS 1.3） |
| **传输格式** | 纯文本协议 | **二进制分帧** | 二进制分帧 |
| **并发与队头阻塞** | 持久连接 + 管道化（实际很少用），**应用层队头阻塞严重** | **多路复用**（单 TCP 并发多流），解决应用层队头阻塞，但**仍受 TCP 层队头阻塞** | 各流在 QUIC 层完全独立，**彻底消除队头阻塞** |
| **头部压缩** | 无头部压缩，冗余大 | **HPACK**（静态表 + 动态表 + 哈夫曼编码） | **QPACK**（避免动态表依赖导致的阻塞） |
| **建连与迁移** | TCP + TLS 需 2~3 RTT | TCP + TLS 需 2~3 RTT | 传输与 TLS 合并 **1-RTT**（复用 0-RTT），且基于 Connection ID 支持 Wi-Fi/5G 无缝**连接迁移** |
| **其他** | 分块传输、丰富缓存控制 | 流优先级、服务器推送（注：现代浏览器已基本弃用 Server Push） | 改进拥塞与丢包恢复 |

---

### 52. DNS 解析的完整过程？

以访问 `www.example.com` 为例：
1. **浏览器 DNS 缓存**；
2. **操作系统 DNS 缓存**；
3. **本地 `hosts` 文件**；
4. **本地 DNS 服务器（LDNS / 递归解析器）**：若命中自身缓存直接返回；否则代客户端执行以下**迭代查询**：
   - 查询 **根 DNS 服务器（`.`）** → 返回 `.com` 顶级域服务器地址；
   - 查询 **顶级域名服务器（TLD，如 `.com`）** → 返回 `example.com` 的权威 DNS 服务器地址；
   - 查询 **权威 DNS 服务器** → 返回 `www.example.com` 最终的 IP 地址；
5. **缓存并返回**：LDNS 按 TTL 缓存该记录并返回给浏览器，浏览器随后向目标 IP 发起 TCP/HTTP 连接。

---

### 53. 什么是负载均衡？常见的负载均衡算法？

将并发流量分发至多台后端服务器以提升吞吐、消除单点故障。常见算法：
- **轮询（Round Robin）** / **加权轮询**：按顺序或按机器性能权重分发；
- **最小连接数** / **加权最小连接数**：优先分给当前活跃连接最少的节点，适合长连接或请求耗时差异大的场景；
- **源地址哈希（IP Hash）** / **一致性哈希**：同一来源固定路由到同一后端，利于会话保持与缓存命中（一致性哈希减少扩缩容时的抖动）；
- **随机** / **加权随机**；
- **最小响应时间**：实时统计延迟，优先分给响应最快的节点。

---

### 54. 什么是 CDN？它的工作原理是什么？

**CDN（内容分发网络）** 在全球各地边缘节点缓存静态资源（图片、视频、JS/CSS）：
1. 用户请求域名，智能 DNS（GSLB）根据用户地理位置与运营商，解析返回**距离最近的 CDN 边缘节点 IP**；
2. 若边缘节点**缓存命中**，直接高速返回给用户；
3. 若**缓存未命中**，边缘节点回源站拉取内容，缓存后再返回给用户。

优势：大幅降低延迟、减轻源站带宽与计算负载、隐藏源站 IP 提升抗 DDoS 能力。

---

### 55. 什么是 WebSocket？它与 HTTP 的区别？

**WebSocket** 是基于单个 TCP 连接的**全双工**通信协议，通过一次 HTTP Upgrade 握手升级协议后，双方即可随时主动双向推送二进制/文本帧。

| 特性 | HTTP（1.1 / 2） | WebSocket |
| :--- | :--- | :--- |
| **通信模式** | 客户端主动请求-服务端响应（半双工/单向发起） | 真正的**全双工双向实时推送** |
| **连接与开销** | HTTP/1.1 虽支持 Keep-Alive 复用连接，但每次请求仍需携带完整 HTTP 头部（HTTP/2 经 HPACK 压缩） | 仅初次握手用 HTTP 头，后续数据帧头部仅 2~14 字节，开销极低 |
| **状态性** | 无状态协议 | 有状态长连接 |
| **适用场景** | 普通网页、RESTful API、资源下载 | 在线聊天、实时协同、股票行情推送、网页游戏 |

---

### 56. 解释 FTP、SMTP、IMAP 和 POP3 的基本原理？

| 协议 | 默认端口 | 作用与核心区别 |
| :--- | :--- | :--- |
| **FTP** | 21(控制) / 20(数据) | 文件传输，双连接设计（控制连接传命令 + 数据连接传文件），分主动（PORT）与被动（PASV）模式。 |
| **SMTP** | 25 / 465 / 587 | **发送**和中继电子邮件（推协议）。 |
| **IMAP** | 143 / 993 | **收取与管理**邮件，邮件留在服务器并多端同步已读/文件夹状态（适合多设备）。 |
| **POP3** | 110 / 995 | **下载**邮件到本地（传统模式下载后从服务器删除，适合单设备离线查看）。 |

---

## 六、网络性能与优化

### 57. 如何监控和分析网络性能？

- **抓包与协议分析**：`tcpdump`、Wireshark；
- **连通与带宽基准测试**：`ping`、`traceroute`/`mtr`、`iPerf3`；
- **系统连接与流量监控**：`ss`、`netstat`、`iftop`、`sar -n DEV`、Prometheus + Grafana、ELK 日志分析；
- **关键指标**：带宽利用率、延迟（RTT）、抖动（Jitter）、丢包率、重传率、连接队列溢出数。

---

### 58. 常见的网络性能瓶颈有哪些？

带宽不足、物理距离与路由跳数过多导致的高延迟、丢包引发频繁重传与拥塞窗口骤降、中间设备/网卡软中断单核打满、网络抖动、DNS 解析慢、TCP 队列溢出或端口耗尽。

---

### 59. 如何优化网络传输性能？

1. **协议升级**：升级 HTTP/2 或 HTTP/3（QUIC），启用 TLS 1.3 会话复用与 TCP Fast Open（TFO）；
2. **传输层调优**：调大 TCP 读写缓冲与滑动窗口（配合窗口缩放）、启用 SACK、低延迟场景开启 `TCP_NODELAY`、使用 BBR 拥塞控制算法；
3. **应用层优化**：连接池/长连接复用、请求合并与批处理、响应体压缩（`gzip` / `brotli`；注：头部压缩靠 HTTP/2 HPACK 或 HTTP/3 QPACK）；
4. **架构层优化**：CDN 就近接入、DNS 预解析与缓存、多机房就近部署、网卡多队列（RSS）分散软中断压力。

---

### 60. 什么是 QoS？如何实现 QoS？

**QoS（Quality of Service，服务质量）** 是网络设备为不同业务流量提供差异化保障的机制，核心组件包括：流量分类与标记（DSCP）、流量监管/整形（令牌桶平滑突发）、拥塞管理（优先级队列/WFQ）、拥塞避免（RED 随机早期检测）和带宽预留。

---

### 61. 如何设计一个高效的聊天应用（IM）？

1. **接入层**：采用 **WebSocket**（或自定义 TCP/MQTT 长连接）+ 心跳保活，经 LVS/Nginx 负载均衡水平扩展接入网关集群；
2. **消息路由与解耦**：引入消息队列（Kafka / RocketMQ）削峰填谷与异步持久化；Redis 维护“用户 → 所在网关节点”路由映射与在线状态；
3. **存储层**：热数据/最近会话缓存于 Redis，历史聊天记录按会话分库分表持久化至 MySQL/TiDB/Cassandra；
4. **可靠性保障**：为每条消息分配全局递增 ID，采用**应用层 ACK + 客户端去重 + 离线消息拉取**保证不丢不重不乱序。

---

### 62. 如何确保数据传输的安全性？

1. **传输层加密**：全站 HTTPS（TLS 1.2/1.3）或网络层 IPsec VPN，防止窃听与篡改；
2. **端到端加密（E2EE）**：敏感消息仅通信两端持密钥加解密，服务端不可见；
3. **认证与鉴权**：OAuth 2.0、JWT、mTLS 双向证书认证、接口防重放签名；
4. **边界与审计**：WAF、IDS/IPS 与定期安全审计。

---

### 63. 消息队列的工作原理及其在分布式系统中的应用？

- **工作原理**：生产者发布消息至 Broker（队列/主题）持久化存储，消费者按推或拉模式获取处理并回送 **ACK 确认**；超时未确认则触发重试或入死信队列。
- **核心应用**：**异步处理**（降低主链路响应延迟）、**系统解耦**、**削峰填谷**（平滑突发流量防压垮 DB）、**分布式最终一致性与数据同步**。

---

### 64. 什么是零拷贝技术？

见第一章第 53 题：通过 `sendfile`（配合 SG-DMA 实现 0 次 CPU 拷贝）、`mmap + write`、`splice` 等机制消除数据在内核态与用户态间的冗余拷贝与上下文切换，极大提升文件服务器、Kafka 等大吞吐系统性能。

---

## 七、网络与并发

### 65. Reactor 和 Proactor 模式的区别及应用场景？

两者都是高性能事件驱动并发模式，本质区别在于**谁负责执行实际的内核 I/O 数据读写（同步 I/O vs 异步 I/O）**：

| 特性 | Reactor（反应器模式） | Proactor（前摄器模式） |
| :--- | :--- | :--- |
| **底层 I/O 模型** | **同步非阻塞 I/O** + I/O 多路复用（如 Linux `epoll`） | **异步 I/O**（如 Windows `IOCP`、Linux `io_uring`） |
| **通知的事件** | **I/O 就绪事件**（如“socket 可读了”） | **I/O 完成事件**（如“数据已由内核读进你的用户缓冲区”） |
| **数据读写执行者** | 由**用户态线程**在收到就绪通知后主动调用 `read()`/`write()` 拷贝数据 | 由**操作系统内核**在后台完成数据拷贝，完毕后回调用户处理逻辑 |
| **实现复杂度** | 相对简单，跨 Unix/Linux 生态极其成熟 | 依赖内核完善异步 I/O 支持，编程模型与内存生命周期管理更复杂 |
| **典型代表** | Nginx、Redis、Netty、Muduo、libevent | Windows IOCP 服务器、Boost.Asio（Windows 侧）、基于 `io_uring` 的新一代高吞吐存储/网络引擎 |

> **常见 Reactor 演进**：单 Reactor 单线程（Redis） → 单 Reactor 多线程 → **主从多 Reactor 多线程（Netty、Nginx、Muduo，主线程只管 `accept`，子 Reactor 线程各自运行 `epoll` 处理读写与业务）**。

---

### 66. 一台机器最多可以建立多少个 TCP 连接？

必须区分**客户端**和**服务端**两个视角（核心依据：TCP 连接由四元组唯一标识）：

1. **作为客户端（主动发起连接到同一个 `目标 IP:目标端口`）**：
   - 源 IP、目的 IP、目的端口均固定，**仅源端口可变**；
   - 受限于本地临时端口范围（`ip_local_port_range`，理论最多约 **65535**，Linux 默认约 2.8 万，调大可达 ~6.4 万）；
   - 若要突破 6.5 万：给客户端绑定**多个网卡/虚拟 IP**，或连接服务端**多个不同监听端口**。
2. **作为服务端（固定监听一个端口，如 80）**：
   - 目的 IP 和目的端口固定，但**客户端 IP（$2^{32}$）和客户端端口（$2^{16}$）均可变**，因此理论连接数上限约为 $2^{48}$（远不止 65535！）。
   - **实际瓶颈**：
     1. **文件描述符上限**：进程级 `ulimit -n`（`nofile`）和系统全局 `fs.file-max`；
     2. **内存上限**：每条空闲 TCP 连接在内核中约占 3~4KB 结构内存（加读写缓冲更多），百万连接约需 3~4GB+ 内存；
     3. **CPU 软中断与网卡吞吐**。

---

### 67. 网络通信中的阻塞和非阻塞 I/O 的区别？

核心区别在于：**当内核缓冲区数据未就绪（读时无数据，写时缓冲区满）时，系统调用是挂起线程等待还是立即返回**：

| 维度 | 阻塞 I/O（Blocking I/O） | 非阻塞 I/O（Non-blocking I/O，`O_NONBLOCK`） |
| :--- | :--- | :--- |
| **未就绪行为** | 进程/线程被内核**挂起休眠**（让出 CPU），直到数据就绪并拷贝完成才返回 | 立即返回 `-1`，并置 `errno` 为 **`EAGAIN` / `EWOULDBLOCK`** |
| **CPU 占用** | 等待期间不占 CPU，但高并发需开大量线程，上下文切换与栈内存开销巨大 | 若单纯死循环忙轮询会打满 CPU；工程中必须配合 **`epoll` 等 I/O 多路复用**使用 |
| **是否同步** | 同步（用户线程需等待数据拷贝完成） | 依然是**同步 I/O**（数据就绪后仍需用户线程主动调用 `read`/`write` 拷贝数据） |

---

### 68. Socket 通信中如何处理并发连接？

常见服务端并发架构演进：
1. **多进程模型（`fork` / 进程池）**：每来一个连接 `fork` 子进程（或预创建进程池），隔离性极好但创建和切换开销大，难以支撑万级并发。
2. **多线程模型（线程池）**：主线程 `accept`，将 `connfd` 投递给工作线程池；比多进程轻量，但阻塞 I/O 下并发连接数仍受线程数制约（C10K 瓶颈）。
3. **I/O 多路复用 + 非阻塞 I/O（主从 Reactor 模式，C++ 后端绝对主流）**：少量线程（如 CPU 核数）各自运行 `epoll` 事件循环，单机轻松支撑数十万并发连接（如 Nginx、Muduo）。
4. **I/O 多路复用 + 协程（M:N 调度）**：底层依然是 `epoll` 非阻塞驱动，上层封装为协程，遇到 `recv`/`send` 返回 `EAGAIN` 时挂起协程切走、事件就绪时恢复协程，兼具**同步代码的简洁可读性**与**异步事件的高并发性能**（如 Go netpoller、微信 libco、brpc bthread）。

---

### 69. I/O 多路复用（`select` / `poll` / `epoll`）的底层实现机制？

| 机制 | 底层数据结构 | 工作流程与拷贝开销 | 时间复杂度 | 触发模式 |
| :--- | :--- | :--- | :--- | :--- |
| **`select`** | 固定大小位图 `fd_set`（通常上限 1024） | 每次调用都需将全部位图从用户态拷贝到内核态；内核线性扫描并挂等待队列，唤醒后再全量扫描拷回用户态 | $O(n)$ | 仅 LT（水平触发） |
| **`poll`** | 用户态 `pollfd` 连续数组（内核按页拆成 `poll_list` 链表分段拷贝，**无 1024 限制**） | 同样每次全量拷贝与内核/用户态线性遍历 | $O(n)$ | 仅 LT |
| **`epoll`** | 内核维护一棵**红黑树**（存放所有监控的 fd，增删改 $O(\log n)$）+ 一条**就绪双向链表 `rdllist`** + **事件回调机制** | 仅 `epoll_ctl` 时向内核注册一次 fd 并挂载回调 `ep_poll_callback`；网卡收包就绪时内核自动回调将该 fd 加入 `rdllist`；`epoll_wait` 只需检查 `rdllist` 是否非空并**仅拷贝就绪事件**给用户态 | $O(1)$ 检测 / $O(k)$ 返回（$k$ 为就绪数） | **LT（水平触发）** 与 **ET（边缘触发）** |

> **LT vs ET 模式**：
> - **LT（水平触发，默认）**：只要缓冲区还有未读数据，`epoll_wait` 每次都会继续通知；编程简单不易漏数据。
> - **ET（边缘触发，`EPOLLET`）**：仅在状态从“无数据→有数据”变化时通知**一次**，可大幅减少重复通知次数；**必须搭配非阻塞 Socket 并在循环中一次性读/写到返回 `EAGAIN` 为止**，否则剩余数据会被饿死。

---

# 第八章 操作系统

## 一、进程、线程、协程

### 1. 进程、线程和协程的区别？

| 特性 | 进程（Process） | 线程（Thread） | 协程（Coroutine） |
| :--- | :--- | :--- | :--- |
| **定位** | 操作系统**资源分配**的基本单位 | 操作系统**CPU 调度**的基本单位 | **用户态**轻量级执行单元 |
| **资源占有** | 独立虚拟地址空间、页表、文件描述符表 | 共享所属进程地址空间，独占线程栈与寄存器/PC | 共享所属线程资源，仅保存极少量上下文或协程帧 |
| **创建与切换开销** | 极高（切换页表、刷新 TLB/缓存） | 中等（需陷入内核态保存/恢复内核上下文） | 极低（纯用户态切换寄存器或状态机跳转，纳秒级） |
| **调度者** | 操作系统内核（抢占式） | 操作系统内核（抢占式） | 用户态调度器/代码主动协作让出（协作式） |
| **并发与并行** | 可并发、多核可并行 | 可并发、多核可并行 | 支持**极高并发**；单线程内不可并行，搭配 **M:N 多线程调度**（如 Go GMP）可利用多核并行 |
| **通信方式** | IPC（管道、共享内存、消息队列、Socket） | 共享内存（配合锁/条件变量/原子） | 通道（Channel）、无锁队列、共享状态 |
| **适用场景** | 高安全强隔离独立服务 | CPU 密集计算、中等并发任务 | 高并发 I/O 密集型异步服务（网关、爬虫、微服务） |

```cpp
#include <coroutine>
#include <iostream>
#include <thread>

// 最小可编译运行的 C++20 协程返回类型
struct SimpleTask {
    struct promise_type {
        SimpleTask get_return_object() {
            return SimpleTask{std::coroutine_handle<promise_type>::from_promise(*this)};
        }
        std::suspend_never initial_suspend() noexcept { return {}; }
        std::suspend_always final_suspend() noexcept { return {}; }
        void return_void() noexcept {}
        void unhandled_exception() { std::terminate(); }
    };

    std::coroutine_handle<promise_type> handle;
    explicit SimpleTask(std::coroutine_handle<promise_type> h) : handle(h) {}
    ~SimpleTask() { if (handle) handle.destroy(); }
    void resume() { if (handle && !handle.done()) handle.resume(); }
};

SimpleTask coroutineFunc() {
    std::cout << "Coroutine step 1\n";
    co_await std::suspend_always{}; // 用户态挂起
    std::cout << "Coroutine step 2\n";
}

int main() {
    std::thread t([] { std::cout << "Hello from Thread\n"; });
    t.join();

    SimpleTask task = coroutineFunc(); // 执行到 co_await 暂停
    std::cout << "Back in main\n";
    task.resume();                     // 恢复执行 step 2
    return 0;
}
```

---

### 2. 进程和线程在上下文切换时切换了什么、共享了什么？

- **进程上下文切换**：
  - 需保存/恢复 CPU 寄存器、程序计数器（PC）、栈指针，并且**切换虚拟地址空间（加载新进程的页目录基址寄存器如 x86 `CR3`）**；
  - 切换页表会导致 **TLB（快表）失效**及 CPU 缓存局部性破坏，开销最大。
- **线程上下文切换（同进程内）**：
  - **共享**：进程的代码段、数据段、堆区、打开的文件描述符表、信号处理方式等；
  - **切换**：仅需保存/恢复当前线程的 CPU 寄存器、PC、栈指针（SP）及线程控制块调度状态，**不切换页表与虚拟地址空间**，开销远小于进程切换。

---

### 3. 线程独占什么资源？切换时内核执行了哪些操作？

- **线程独占资源**：
  1. **线程栈**（局部变量、函数调用链与返回地址）；
  2. **寄存器集与程序计数器（PC）**；
  3. **线程局部存储（TLS, `thread_local`）**；
  4. **线程 ID（TID）、信号掩码、独立 `errno` 与调度优先级/状态**。
- **切换时内核操作**：保存当前线程寄存器/PC/SP 到其内核控制块（Linux 中为 `task_struct`）→ 更新调度队列状态 → 选择下一个就绪线程 → 恢复新线程的寄存器与内核/用户栈指针 → 返回继续执行。

---

### 4. 进程的虚拟内存空间包括哪些部分？

以典型 64 位 Linux 进程虚拟地址空间为例，从**低地址到高地址**依次为：

```text
高地址  +----------------------------------+
        |            内核空间              |  (用户态不可直接访问)
        +----------------------------------+
        |         栈区 (Stack)  ↓          |  向下（低地址）增长：局部变量、函数调用帧
        |                 ...              |
        |   内存映射段 (mmap / .so 动态库) |  共享库、mmap 匿名大内存、文件映射
        |                 ...              |
        |         堆区 (Heap)   ↑          |  向上（高地址）增长：brk/malloc/new
        +----------------------------------+
        |    未初始化数据段 (.bss)         |  未初始化或初始化为 0 的全局/静态变量
        +----------------------------------+
        |     已初始化数据段 (.data)       |  已初始化的非零全局/静态变量
        +----------------------------------+
        |     代码段 (.text) & 只读常量    |  只读可执行机器指令、字符串字面量 (.rodata)
低地址  +----------------------------------+
```

> **注意**：程序计数器（PC）和通用寄存器位于 **CPU 硬件内部**，并不占用进程虚拟内存空间；`.bss` 段位于 `.data` 段**之上（更高地址）**。

---

### 5. 一个可执行文件如何变成进程？

1. **Shell 解析与发起创建**：终端通过 `fork()` 创建子进程，再调用 `execve()` 加载目标可执行文件（Linux 为 ELF，Windows 为 PE）。
2. **内核创建/重置进程控制块（PCB）**：分配 PID，初始化调度信息、打开文件描述符表与信号表。
3. **建立虚拟地址空间与映射**：解析 ELF 头部，将代码段（只读可执行）、数据段映射至虚拟内存区域（VMA），初始化堆与栈，设置内存页读写执行权限（采用按需分页，并不立即全部读入物理内存）。
4. **加载动态链接库**：若依赖 `.so`/`.dll`，由动态链接器（如 `ld-linux.so`）映射共享库并解析符号（延迟绑定 PLT/GOT）。
5. **初始化运行环境与入口**：将命令行参数 `argc/argv` 与环境变量 `envp` 压入用户栈，把程序计数器（PC）设为入口点（如 `_start` → C 运行时初始化 → `main()`）。
6. **加入调度队列执行**：由内核调度器选中分配 CPU 时间片开始运行。

---

### 6. 什么时候该用多线程，什么时候该用多进程？

- **适合多线程**：需要频繁共享大量内存数据/缓存、频繁创建销毁执行单元、对通信低延迟要求高（如游戏逻辑服、数据库引擎、GUI 后台加载）。
- **适合多进程**：对**稳定性与安全隔离**要求极高（单个进程崩溃不拖垮整体，如 Chrome 多进程标签页、Nginx Master-Worker 架构、网银/沙箱执行），或受语言 GIL 限制（如 Python CPU 密集任务）。

---

### 7. 僵尸进程、守护进程和孤儿进程的区别？

| 类型 | 定义 | 特点与危害 | 处理方式 |
| :--- | :--- | :--- | :--- |
| **僵尸进程（Zombie）** | 子进程已终止，但父进程尚未调用 `wait()`/`waitpid()` 回收其退出状态 | 已释放大部分内存与 CPU，但**仍占 PCB 和 PID**；大量堆积会耗尽系统 PID 导致无法创建新进程 | 父进程调用 `waitpid()` 或监听 `SIGCHLD` 回收；若父进程已死，会被 `init`/`systemd` 接管清理 |
| **孤儿进程（Orphan）** | 父进程先于子进程退出，仍在运行的子进程 | 自动被 **1 号进程（`init`/`systemd`）**（或 subreaper）收养，通常**无危害** | 退出后由 1 号进程自动回收，不会变僵尸 |
| **守护进程（Daemon）** | 脱离控制终端、长期在后台运行的系统服务进程（如 `sshd`、`crond`） | 独立会话与进程组、关闭标准输入输出、父进程通常为 1 号进程 | 通过两次 `fork()` + `setsid()` + 重定向标准 FD 创建 |

---

### 8. 什么情况适合用协程池、线程池、进程池？

| 特性 | 协程池 | 线程池 | 进程池 |
| :--- | :--- | :--- | :--- |
| **任务类型** | 超高并发 **I/O 密集型**、大量短粒度异步任务 | **CPU 密集型**或中等并发 I/O 任务 | **强隔离高风险**任务、大计算量任务 |
| **资源消耗** | 极低（KB 级协程栈/协程帧，用户态切换） | 中等（MB 级线程栈，内核态切换） | 最高（独立虚拟地址空间，IPC 开销大） |
| **多核利用** | 单线程协程池不可用多核；**M:N 多线程协程池**可充分利用多核 | 天然多核并行 | 天然多核并行且崩溃隔离 |
| **适用场景** | 高并发网关、异步爬虫、IM/RPC 服务 | 图像处理、后台定时任务、中等并发服务 | 沙箱执行、Web Server Worker（Nginx/Gunicorn） |

---

### 9. `fork` 与 `system` 调用的区别？

| 特性 | `fork()` | `system()` |
| :--- | :--- | :--- |
| **本质** | **操作系统底层系统调用** | **C 标准库函数**（底层封装 `fork()` + `exec("/bin/sh -c ...")` + `waitpid()`） |
| **功能** | 复制当前进程创建子进程（采用写时复制 COW） | 启动 Shell 执行指定的外部命令字符串 |
| **执行方式** | 父子进程并发异步执行，可精细控制 IPC 与同步 | **同步阻塞**，父进程等待命令执行结束并返回退出码 |
| **安全性与开销** | 开销小、无 Shell 注入风险 | 启动额外 Shell 进程开销大，拼接不可信字符串易引发命令注入漏洞 |

---

### 10. CPU 是如何调度进程的？介绍几种常见调度算法。

| 调度算法 | 核心原理 | 优点 | 缺点 |
| :--- | :--- | :--- | :--- |
| **先来先服务（FCFS）** | 按到达就绪队列先后顺序非抢占执行 | 实现最简单、**不会发生饥饿** | **护航效应**（长作业阻塞后面大量短作业），平均等待时间长 |
| **短作业优先（SJF / 抢占式 SRTF）** | 优先执行预计剩余运行时间最短的作业 | 理论上平均等待时间最短 | 难以预知作业运行时间；**长作业可能发生饥饿** |
| **时间片轮转（RR）** | 每进程轮流执行固定时间片，用完回队列尾 | 公平、响应快，适合交互式系统 | 时间片过小切换开销大，过大退化为 FCFS |
| **优先级调度** | 高优先级先执行 | 保障关键实时任务 | 低优先级可能**饥饿**（需老化 Aging 缓解），且需防**优先级反转** |
| **多级反馈队列（MLFQ）** | 设多个优先级队列，新任务进高优短时间片队列，未完逐级降级 | 兼顾短任务低响应与长任务吞吐（现代 OS 广泛借鉴） | 参数与防饥饿策略设计较复杂 |

---

### 11. 进程如何实现访问隔离？

1. **虚拟内存与独立页表（硬件 MMU 强制）**：每个进程有独立页表，虚拟地址经 MMU 隔离映射到各自物理页帧，无法直接读写他进程内存（越界触发 `SIGSEGV`）。
2. **CPU 特权级隔离（用户态 Ring 3 vs 内核态 Ring 0）**：敏感指令和硬件访问仅允许内核态通过系统调用受控执行。
3. **操作系统命名空间与安全机制**：Linux 提供 **Namespaces**（隔离 PID、网络、挂载点、UTS 等）与 **Cgroups**（限制 CPU/内存配额），构成 Docker 容器隔离基石；Windows 提供访问令牌（Access Token）、安全描述符与完整性级别（Integrity Levels）。

---

### 12. 进程可以忽视信号吗？

进程可通过 `signal()` 或更推荐的 `sigaction()` 为大多数信号设置三种响应方式：**默认行为**、**自定义捕获处理**或**忽略（`SIG_IGN`）**。

**但有两个绝对例外，进程永远无法捕获、阻塞或忽略**：
1. **`SIGKILL`（9）**：强制立即杀死进程；
2. **`SIGSTOP`（19）**：强制暂停进程执行。

```cpp
#include <csignal>
#include <iostream>
#include <unistd.h>

int main() {
    std::signal(SIGINT, SIG_IGN); // 忽略 Ctrl+C
    std::cout << "Ignoring SIGINT for 3 seconds...\n";
    sleep(3);
    return 0;
}
```

---

### 13. 用户级线程和内核级线程的区别？

| 特性 | 用户级线程（ULT） | 内核级线程（KLT） |
| :--- | :--- | :--- |
| **管理与调度** | 完全由用户态线程库/运行时管理（如早期绿线程、协程） | 由操作系统内核创建、管理与调度（Linux 通过 `clone()` 创建 LWP） |
| **切换开销** | 极小，纯用户态无需陷入内核 | 较大，需用户态/内核态切换 |
| **阻塞影响** | 一个线程发起阻塞系统调用可能导致整个进程挂起 | 一个线程阻塞，内核立刻调度同进程其他就绪线程 |
| **多核并行** | 纯 N:1 模型无法利用多核（内核只看到单进程） | **原生支持多核并行** |
| **常见误区纠正** | 现代 Linux（NPTL 实现）上的 **POSIX 线程（`pthread`）是 1:1 映射到内核级线程的**，由内核直接调度并充分利用多核，**不是**纯用户级线程！ | — |

---

### 14. 程序什么时候单线程效率高？

1. **纯顺序计算且任务体量小**：无并行收益，多线程反而白白引入线程创建、上下文切换和缓存失效开销。
2. **高竞争共享状态操作**：若业务逻辑强依赖同一把全局大锁，多线程频繁争锁退化为串行并叠加锁/同步开销。
3. **搭配“非阻塞 I/O + I/O 多路复用（`epoll`）”的 I/O 密集型服务**：如 **Redis**（核心命令执行单线程）、**Nginx** 单核单 Worker，在网络 I/O 成为瓶颈且内存操作极快时，单线程事件循环避免了锁竞争与上下文切换，效率极高（注：若是**同步阻塞 I/O**，单线程会因干等 I/O 导致吞吐极低）。
4. **极端内存受限环境**（如嵌入式系统）：省去多线程独立栈内存开销。

---

### 15. 进程可以创建多少线程，与什么有关？

主要受四大因素共同限制：
1. **虚拟内存空间与单线程栈大小**：32 位系统用户空间仅 ~3GB，若每线程默认 8MB 栈，最多建约 300 多个线程；64 位系统虚拟地址极大，但实际受物理内存与页表制约（调小线程栈可创建更多）。
2. **操作系统内核参数上限（Linux）**：
   - `/proc/sys/kernel/threads-max`（全系统最大线程数）；
   - `/proc/sys/kernel/pid_max`（最大 PID 数，Linux 线程共享 PID 空间）；
   - `/proc/sys/vm/max_map_count`（每进程最大 VMA 映射数，每线程栈+保护页占 2 个 VMA）；
   - `ulimit -u` / `/etc/security/limits.conf` 中的 `nproc`（单用户最大进程/线程数）。
3. **CPU 核心数与调度效率**（过多活跃线程反而因切换抖动拖慢性能）。

---

### 16. 外中断和异常有什么区别？

| 特性 | 外中断（External Interrupt） | 异常（Exception / 内中断） |
| :--- | :--- | :--- |
| **触发源** | CPU 外部硬件设备（键盘、网卡、磁盘、时钟） | CPU 内部执行当前指令时触发 |
| **同步性** | **异步**（与当前执行指令无关） | **同步**（由当前特定指令直接引发） |
| **可屏蔽性** | 可屏蔽中断（INTR）可被关中断屏蔽；NMI 不可屏蔽 | 一般不可屏蔽，须立即处理 |
| **典型例子** | 时钟中断、网卡收包中断、磁盘完成中断 | 缺页异常（Fault）、除零错误、非法指令、系统调用陷阱（Trap）、断点 |

---

### 17. 进程的状态及其转换？

经典五态模型与核心转换路径：

```text
  New (新建)
     |  [资源分配完成]
     v
  Ready (就绪) <-------- [时间片用完 / 被高优先级抢占] --------+
     |  ^                                                      |
     |  | [等待事件完成 / I/O 就绪]                              |
[调度]|  |                                                      |
     v  |                                                      |
  Running (运行) ----------------------------------------------+
     |  |
     |  +---> [等待 I/O 或锁/信号] ---> Waiting/Blocked (阻塞) --+ (事件完成回 Ready)
     |
     +------> [正常退出或被终止] -----> Terminated (终止)
```

- **注意**：`Waiting/Blocked` 态事件完成后只能回到 **`Ready`** 态排队，绝不会直接跳到 `Running` 态；`Running` 态时间片用完会回到 **`Ready`** 态。

---

### 18. 进程的创建需要系统分配什么资源？

1. **进程控制块（PCB）与唯一 PID**；
2. **独立虚拟地址空间与页表**（代码段、数据段、堆、栈、mmap 区，按需映射物理页）；
3. **打开文件描述符表**（默认含 `stdin=0, stdout=1, stderr=2`）；
4. **信号处理表、用户/组凭证权限（UID/GID）与调度上下文信息**。

---

### 19. 进程控制块（PCB）的作用是什么？

PCB（Linux 中为 `struct task_struct`）是操作系统**感知和管理进程存在的唯一数据结构**，核心内容包括：进程标识（PID/PPID/UID）、进程状态与调度信息（优先级、时间片、`vruntime`）、CPU 上下文（寄存器/PC/SP）、内存管理指针（`mm_struct` 指向页表与 VMA）、打开文件描述符表（`files_struct`）、信号与 IPC 信息。

---

## 二、进程和线程管理

### 20. 进程之间的通信方式（IPC）有哪些？

| IPC 方式 | 原理与特点 | 常见 API / 说明 |
| :--- | :--- | :--- |
| **匿名管道（Pipe）** | 内核环形缓冲区，**半双工单向字节流**，仅限亲缘进程（父子/兄弟） | `pipe()` |
| **命名管道（FIFO）** | 有文件系统路径名，支持**无亲缘关系**进程通信 | `mkfifo()` |
| **消息队列** | 内核维护的消息链表，保留消息边界与类型优先级 | `msgget`/`msgsnd`/`msgrcv` 或 POSIX `mq_*` |
| **共享内存** | 将同一块物理页映射到多个进程虚拟地址空间，**速度最快**（零内核拷贝），但**需自行同步**（如信号量） | `shmget`/`shmat` 或 `shm_open`+`mmap` |
| **内存映射文件（`mmap`）** | 多个进程映射同一文件到各自地址空间，兼具持久化与高速共享 | `mmap()` |
| **信号量（Semaphore）** | 计数器同步原语，主要用于多进程同步与互斥（不传业务大数据） | `semget`/`semop` 或 POSIX `sem_open` |
| **信号（Signal）** | 异步事件通知（仅传信号编号，信息量极少） | `kill()`、`sigaction()` |
| **套接字（Socket）** | 支持**跨主机网络通信**，也支持本机高速通信（Unix Domain Socket `AF_UNIX`） | `socket`/`bind`/`connect` |

---

### 21. 线程之间的通信方式有哪些？

同进程线程天然共享堆、全局/静态区，主要通过**共享内存 + 同步原语**通信：
1. **互斥锁（`std::mutex`）+ 共享数据结构（如线程安全队列）**；
2. **条件变量（`std::condition_variable`）**（事件等待与通知）；
3. **读写锁（`std::shared_mutex`）**（读多写少）；
4. **信号量（C++20 `std::counting_semaphore` / POSIX `sem_t`）**；
5. **原子变量（`std::atomic`）**（无锁轻量通信）；
6. **屏障 / 门闩（`std::barrier` / `std::latch`）**与 **`std::promise`/`std::future`**。

---

### 22. 线程之间的数据竞争和数据同步？

- **数据竞争（Data Race）**：两个及以上线程无同步地并发访问同一内存位置，且至少一个为写操作（C++ 中属于未定义行为 UB，例如 `counter++` 非原子导致读-改-写丢更新）。
- **数据同步**：通过互斥锁、读写锁、条件变量、信号量或原子操作建立 Happens-Before 顺序，确保共享数据一致性和可见性。

---

### 23. 异步通信与同步通信的区别？

- **同步通信**：调用方发出请求后**必须阻塞等待**响应返回才能继续后续逻辑，控制流简单直观，但等待期间线程空转并发度低。
- **异步通信**：调用方发出请求后**立即返回**继续处理其他任务，结果就绪后通过回调、`future`、事件循环或协程恢复通知，并发吞吐高但控制流和错误处理更复杂。

---

### 24. 进程/线程同步方式有哪些？

互斥锁（Mutex）、信号量（Semaphore）、条件变量（Condition Variable）、读写锁（Read-Write Lock）、自旋锁（Spinlock）、屏障（Barrier）以及跨进程文件锁（`flock`/`fcntl`）。

---

### 25. 生产者-消费者模型是如何工作的？

通过一个**有界共享缓冲区**解耦生产者与消费者速率差异，利用**互斥锁 + 两个条件变量（`notFull` / `notEmpty`）**实现高效阻塞与唤醒：
- 缓冲区满时，生产者等待 `notFull`；生产入队后唤醒 `notEmpty`；
- 缓冲区空且未结束时，消费者等待 `notEmpty`；消费出队后唤醒 `notFull`；
- **关键并发细节**：退出标志 `done` 的读写**必须在同一把互斥锁保护下进行**，且消费者须等 `buffer` 彻底消费空且 `done == true` 才退出，防止数据竞争、丢数据与丢失唤醒死锁。

```cpp
#include <condition_variable>
#include <iostream>
#include <mutex>
#include <queue>
#include <thread>

constexpr std::size_t BUFFER_SIZE = 10;
std::queue<int> buffer;
std::mutex mtx;
std::condition_variable cvNotFull;
std::condition_variable cvNotEmpty;
bool done = false;

void producer(int count) {
    for (int i = 0; i < count; ++i) {
        {
            std::unique_lock<std::mutex> lock(mtx);
            cvNotFull.wait(lock, [] { return buffer.size() < BUFFER_SIZE; });
            buffer.push(i);
            std::cout << "Produced: " << i << "\n";
        }
        cvNotEmpty.notify_one();
    }
    {
        std::lock_guard<std::mutex> lock(mtx); // 修改 done 必须加锁，防数据竞争与丢失唤醒
        done = true;
    }
    cvNotEmpty.notify_all();
}

void consumer() {
    while (true) {
        int val = 0;
        {
            std::unique_lock<std::mutex> lock(mtx);
            cvNotEmpty.wait(lock, [] { return !buffer.empty() || done; });
            if (buffer.empty() && done) break; // 确保全部数据消费完再退出
            val = buffer.front();
            buffer.pop();
        }
        cvNotFull.notify_one();
        std::cout << "Consumed: " << val << "\n";
    }
}

int main() {
    std::thread p(producer, 20);
    std::thread c(consumer);
    p.join();
    c.join();
    return 0;
}
```

---

### 26. 信号量和自旋锁的区别？（以及二元信号量与互斥锁的区别）

| 特性 | 信号量（Semaphore） | 自旋锁（Spinlock） |
| :--- | :--- | :--- |
| **等待机制** | 资源不足时线程**阻塞休眠**，让出 CPU（触发上下文切换） | 锁被占用时循环**忙等（自旋）**，持续占用 CPU |
| **功能** | 计数控制多个同类资源访问，及线程/进程间同步通知 | 仅用于保护极短临界区的互斥访问 |
| **适用场景** | 临界区耗时较长、资源池限流、生产者消费者同步 | **多核**系统下锁持有时间极短（纳秒~微秒级，小于两次切换开销） |

> **⚠️ 面试高频追问：二元信号量等于互斥锁吗？**
> **不等于！**
> 1. **所有权**：互斥锁（Mutex）具有严格所有权，**谁加锁必须由谁解锁**；二元信号量没有所有权，线程 A `wait(P)` 后可以由线程 B `post(V)` 唤醒，常用于事件同步。
> 2. **优先级反转**：互斥锁通常支持**优先级继承（Priority Inheritance）**缓解优先级反转，而信号量一般不支持。

---

### 27. 多线程中的栈之间如何传递数据？

虽然线程栈彼此私有，但均位于同一进程虚拟地址空间内。实际工程中**不建议直接传递局部栈变量指针给异步线程**（极易因原函数返回造成悬空指针），标准安全做法是：
1. 经由**堆内存 / 智能指针**传递所有权；
2. 通过加锁的**线程安全队列** + 条件变量传递值副本；
3. 使用 `std::promise` / `std::future` 传递单次结果。

---

### 28. Linux 文件描述符相关：`fork` 子进程后，子进程能否修改父进程打开的文件？

**可以，并且父子进程默认共享文件偏移量！**
- **内核三级结构**：进程私有**文件描述符表** → 系统级**打开文件表（`struct file`，存文件当前偏移量与读写标志）** → 文件系统 **inode 表**。
- **`fork()` 行为**：子进程复制父进程的文件描述符表，但父子进程中相同 fd 指向**同一个 `struct file` 表项**。因此子进程写文件不仅会修改文件内容，还会推进父进程看到的文件偏移量。
- **如何让父子进程各自拥有独立文件偏移量？**
  - **必须重新调用 `open()`** 打开同一文件路径（创建全新的 `struct file` 表项），或者使用无状态指定偏移量的系统调用 **`pread()` / `pwrite()`**；
  - **⚠️ 常见误区**：调用 `dup()` / `dup2()` **不能**独立偏移量！`dup`/`dup2` 复制出来的新 fd 依然指向**同一个 `struct file`**，仍然共享偏移量。

---

### 29. 管道会溢出吗？如何处理？

管道本质是内核中固定大小的环形缓冲区（Linux 默认通常 64KB），**正常阻塞模式下不会发生数据覆盖溢出**：
- **缓冲区写满时**：阻塞模式下 `write()` 挂起等待读端消费；非阻塞模式（`O_NONBLOCK`）立即返回 `-1` 且 `errno = EAGAIN`。
- **读端全部关闭还继续写**：内核向写进程发送 **`SIGPIPE`** 信号（默认终止进程），若忽略该信号则 `write()` 返回 `-1` 且 `errno = EPIPE`。
- **处理措施**：加快消费者读取速度、合理使用非阻塞 + `epoll` 监控可写事件、必要时通过 `fcntl(fd, F_SETPIPE_SZ, size)` 调大管道容量或改用共享内存/消息队列。

---

### 30. 操作系统调度最小单位是线程，那协程怎么实现？

协程完全在**用户态**实现任务挂起与恢复，分为两大流派：
1. **有栈协程（Stackful，如 Go goroutine、libco、Boost.Context）**：
   - 每个协程分配独立的私有用户态栈（通常几 KB 起步或分段/可扩容栈），切换时通过**汇编指令（或 `ucontext`）保存/恢复通用寄存器、栈指针 `RSP` 和指令指针 `RIP`**，可在任意深层嵌套函数中挂起。
2. **无栈协程（Stackless，如 C++20 协程、Rust async/await）**：
   - 无需独立调用栈，编译器在编译期将协程函数拆分为**状态机**，仅把跨挂起点的局部变量与恢复状态索引存入堆上**协程帧（Coroutine Frame）**，切换成本接近普通函数调用。

> C++20 协程的可编译示例见本章第 1 题 `SimpleTask`。

---

### 31. 如何设计和管理多线程中的多协程（M:N 调度模型）？

核心架构（参考 Go GMP / 现代 C++ 协程调度器）：
1. **线程池管理**：按 CPU 核心数创建固定工作线程；
2. **任务队列与工作窃取（Work-Stealing）**：全局队列 + 每线程本地队列，空闲线程从繁忙线程窃取就绪协程，减少锁竞争；
3. **非阻塞事件集成**：协程遇网络 I/O 时挂起并向 `epoll` 注册回调，切走执行其他协程，事件就绪后将协程句柄重新投递回线程池队列；
4. **协程安全同步原语**：使用挂起协程而非阻塞 OS 线程的协程锁/Channel，避免单个协程阻塞拖垮整个工作线程。

```cpp
#include <chrono>
#include <condition_variable>
#include <coroutine>
#include <iostream>
#include <mutex>
#include <queue>
#include <thread>
#include <vector>

class ThreadPool {
public:
    explicit ThreadPool(std::size_t n) : stop(false) {
        for (std::size_t i = 0; i < n; ++i) {
            workers.emplace_back([this] { workerLoop(); });
        }
    }
    ~ThreadPool() {
        {
            std::lock_guard<std::mutex> lock(mtx);
            stop = true;
        }
        cv.notify_all();
        for (auto& w : workers) w.join();
    }
    void enqueue(std::coroutine_handle<> h) {
        {
            std::lock_guard<std::mutex> lock(mtx);
            tasks.push(h);
        }
        cv.notify_one();
    }

private:
    void workerLoop() {
        while (true) {
            std::coroutine_handle<> h;
            {
                std::unique_lock<std::mutex> lock(mtx);
                cv.wait(lock, [this] { return stop || !tasks.empty(); });
                if (stop && tasks.empty()) return;
                h = tasks.front();
                tasks.pop();
            }
            h.resume();
        }
    }

    std::vector<std::thread> workers;
    std::queue<std::coroutine_handle<>> tasks;
    std::mutex mtx;
    std::condition_variable cv;
    bool stop;
};

// 自定义 Awaiter：挂起当前协程并自动重新调度到线程池中继续执行
struct ScheduleOn {
    ThreadPool& pool;
    bool await_ready() const noexcept { return false; }
    void await_suspend(std::coroutine_handle<> h) const { pool.enqueue(h); }
    void await_resume() const noexcept {}
};

// Fire-and-forget 协程：结束时自动销毁自身协程帧（final_suspend 返回 suspend_never）
struct DetachedTask {
    struct promise_type {
        DetachedTask get_return_object() { return {}; }
        std::suspend_never initial_suspend() noexcept { return {}; }
        std::suspend_never final_suspend() noexcept { return {}; } // 执行完自动释放协程帧
        void return_void() noexcept {}
        void unhandled_exception() { std::terminate(); }
    };
};

std::mutex ioMtx;

DetachedTask coroutineTask(ThreadPool& pool, int id) {
    co_await ScheduleOn{pool}; // 切到线程池某线程开始执行
    {
        std::lock_guard<std::mutex> lk(ioMtx);
        std::cout << "Task " << id << " step 1 on thread " << std::this_thread::get_id() << "\n";
    }
    co_await ScheduleOn{pool}; // 主动挂起并重新入队，可能被另一工作线程恢复执行
    {
        std::lock_guard<std::mutex> lk(ioMtx);
        std::cout << "Task " << id << " step 2 on thread " << std::this_thread::get_id() << "\n";
    }
}

int main() {
    ThreadPool pool(4);
    for (int i = 0; i < 6; ++i) {
        coroutineTask(pool, i);
    }
    std::this_thread::sleep_for(std::chrono::milliseconds(200));
    return 0;
}
```

---

### 32. 不同进程间是否可以共享内存（含父子与非亲缘进程）？

**可以。**
- **Linux/Unix**：System V 共享内存（`shmget` + `shmat` + `shmdt` + `shmctl`）或更现代的 POSIX 共享内存（`shm_open` + `ftruncate` + `mmap`），父子进程也可直接用 `mmap(..., MAP_SHARED | MAP_ANONYMOUS, ...)`。
- **Windows**：`CreateFileMapping` + `MapViewOfFile` + `UnmapViewOfFile`。

---

### 33. 如何使用互斥锁和条件变量实现写者优先的读写锁？

写者优先策略的核心：**只要有写者正在写或正在等待（`waitingWriters > 0`），新来的读者就必须阻塞让路**，防止写者被源源不断的读者饿死；同时在 `writeUnlock()` 时优先唤醒等待中的写者，避免无意义的读者惊群。

```cpp
#include <condition_variable>
#include <iostream>
#include <mutex>
#include <thread>
#include <vector>

class WritePreferRWLock {
    std::mutex mtx;
    std::condition_variable readerCv;
    std::condition_variable writerCv;
    int activeReaders = 0;
    int waitingWriters = 0;
    bool activeWriter = false;

public:
    void readLock() {
        std::unique_lock<std::mutex> lock(mtx);
        readerCv.wait(lock, [this] { return !activeWriter && waitingWriters == 0; });
        ++activeReaders;
    }

    void readUnlock() {
        std::unique_lock<std::mutex> lock(mtx);
        --activeReaders;
        if (activeReaders == 0 && waitingWriters > 0) {
            writerCv.notify_one();
        }
    }

    void writeLock() {
        std::unique_lock<std::mutex> lock(mtx);
        ++waitingWriters;
        writerCv.wait(lock, [this] { return activeReaders == 0 && !activeWriter; });
        --waitingWriters;
        activeWriter = true;
    }

    void writeUnlock() {
        std::unique_lock<std::mutex> lock(mtx);
        activeWriter = false;
        if (waitingWriters > 0) {
            writerCv.notify_one(); // 仍有等待写者：优先唤醒写者，避免读者惊群
        } else {
            readerCv.notify_all(); // 无等待写者：唤醒全部等待读者并发读
        }
    }
};
```

---

### 34. 什么是死锁？产生条件及解决方法？

- **死锁**：两个或多个线程/进程互相持有对方所需的资源并无限期等待对方释放，导致全部停滞。
- **四个必要条件（缺一不可）**：
  1. **互斥条件**：资源同一时刻只能被一个执行体独占；
  2. **占有并等待（Hold and Wait）**：已持有至少一个资源且继续等待其他资源；
  3. **不可剥夺（No Preemption）**：已获得资源只能由持有者自愿释放；
  4. **循环等待（Circular Wait）**：存在首尾相接的资源等待环路。
- **解决策略**：
  - **预防死锁（最常用）**：破坏循环等待——**按固定全局顺序加锁**（或 C++17 `std::scoped_lock(m1, m2)` 一次性安全加多把锁）；破坏占有并等待——一次性申请或使用 `try_lock` 带超时回退；
  - **避免死锁**：动态检查分配安全性（如**银行家算法**）；
  - **检测与恢复**：周期性检查资源分配图是否有环，若成环则终止/回滚部分进程。

---

### 35. 内存屏障分几种？

内存屏障（Memory Barrier / Fence）用于禁止 **编译器重排序** 与 **CPU 乱序执行/写缓冲延迟可见**，保证多线程内存可见顺序：
1. **全局内存屏障（Full Barrier / `mfence`）**：禁止屏障前后的所有读写操作跨越屏障重排；
2. **读内存屏障（Load Barrier / `lfence`）**：保证屏障前的读操作先于屏障后的读操作完成（对应 C++ `memory_order_acquire` 语义的一部分）；
3. **写内存屏障（Store Barrier / `sfence`）**：保证屏障前的写操作先于屏障后的写操作刷新对其他核可见（对应 `memory_order_release` 语义的一部分）；
4. **数据依赖屏障（Dependency Barrier）**：保护具有地址/数据依赖关系的读取顺序（除极少数弱序架构如 Alpha 外，现代主流 CPU 硬件自动保证）。

---

### 36. 条件变量的缺点及为何必须与互斥锁（`mutex`）配合使用？

- **缺点**：编程复杂度高、存在**虚假唤醒（Spurious Wakeup，无 `notify` 也可能被操作系统唤醒，必须用 `while (!cond)` 或带谓词的 `wait(lock, pred)` 防护）**、底层涉及 `futex` 系统调用开销。
- **为何必须配合 `mutex`**：
  1. **保护共享条件状态**：检查和修改共享谓词（如 `!queue.empty()`）本身就需要互斥保护；
  2. **消除“检查条件 → 进入睡眠”之间的竞争窗口（防止丢失唤醒）**：`cv.wait(lock)` 内部将**“释放互斥锁并原子挂起当前线程”**合并为一个原子步骤，确保在检查条件失败到真正睡眠之间，通知线程无法趁机修改条件并发出无人接收的 `notify`；被唤醒返回前再自动重新加锁。

---

### 37. 如何实现操作系统中的原子操作？

1. **硬件指令支持（现代多核核心方案）**：CPU 提供原生原子读-改-写指令（如 x86 的 `LOCK` 前缀 + `CMPXCHG` CAS / `XADD` Fetch-and-Add / `XCHG`，ARM 的 `LDREX`/`STREX` 或 LSE 原子指令），底层通过**缓存一致性协议（MESI 锁缓存行）**或总线锁保证多核间的原子性。
2. **关闭中断（仅限单核内核态）**：在单处理器内核临界区短暂屏蔽硬件中断防止调度抢占（多核下须配合自旋锁）。

---

### 38. 线程从任务队列中取任务时，有办法不使用锁吗？

**可以，使用无锁队列（Lock-Free Queue）**，基于原子操作与 `acquire/release` 内存序消除互斥锁阻塞。

- **单生产者单消费者（SPSC）场景**：用固定容量**环形数组 + 原子 `head`/`tail` 索引**即可做到真正的无锁（甚至 Wait-Free）、零堆分配、极高缓存命中率（如下示例，广泛用于音视频管线、高性能日志、DPDK）。
- **多生产者多消费者（MPMC）场景**：常用 **Michael-Scott 链表无锁队列**或 **Disruptor / 有界序号环形队列**，在链表实现中还必须解决 **CAS ABA 问题**与**安全内存回收**（如 Hazard Pointer、Epoch-Based Reclamation），工程中推荐直接使用成熟库（如 `moodycamel::ConcurrentQueue`、`boost::lockfree::queue`）。

```cpp
#include <atomic>
#include <cstddef>
#include <iostream>
#include <thread>
#include <vector>

// 正确且零堆分配的 SPSC（单生产者单消费者）无锁环形队列
template <typename T, std::size_t Capacity>
class SPSCRingQueue {
    static_assert(Capacity >= 2, "Capacity must be >= 2");
    T buffer[Capacity];
    alignas(64) std::atomic<std::size_t> head{0}; // 缓存行对齐，防止伪共享 (False Sharing)
    alignas(64) std::atomic<std::size_t> tail{0};

public:
    bool push(const T& item) {
        const std::size_t t = tail.load(std::memory_order_relaxed);
        const std::size_t next = (t + 1) % Capacity;
        if (next == head.load(std::memory_order_acquire)) {
            return false; // 队列已满
        }
        buffer[t] = item;
        tail.store(next, std::memory_order_release); // release 保证数据写入先于 tail 更新可见
        return true;
    }

    bool pop(T& item) {
        const std::size_t h = head.load(std::memory_order_relaxed);
        if (h == tail.load(std::memory_order_acquire)) { // acquire 与 push 的 release 配对
            return false; // 队列为空
        }
        item = buffer[h];
        head.store((h + 1) % Capacity, std::memory_order_release);
        return true;
    }
};

int main() {
    SPSCRingQueue<int, 16> q;
    std::thread prod([&] {
        for (int i = 0; i < 100; ++i) {
            while (!q.push(i)) std::this_thread::yield();
        }
    });
    std::thread cons([&] {
        int val = 0, sum = 0;
        for (int i = 0; i < 100; ++i) {
            while (!q.pop(val)) std::this_thread::yield();
            sum += val;
        }
        std::cout << "Consumed sum = " << sum << "\n"; // 4950
    });
    prod.join();
    cons.join();
    return 0;
}
```

---

### 39. 介绍 CAS 中的 ABA 问题及其解决方案？

- **ABA 问题**：线程 1 读取共享变量值为 `A` 后被挂起；期间线程 2 将其改为 `B` 后又改回 `A`；线程 1 恢复执行 CAS(`expected=A, new=C`) 时看到值仍为 `A` 便误以为从未变过而成功修改。若 `A` 是无锁链表/栈的节点指针，中间可能已被释放并重新分配到相同地址但内容与 `next` 指针已变，导致数据结构损坏。
- **解决方案**：
  1. **版本号 / 标签指针（Tagged Pointer）**：将指针与单调递增版本号打包在一起做双字宽 CAS（如 x86-64 的 `CMPXCHG16B`），每次修改版本号 `+1`（`A,1 -> B,2 -> A,3`）；
  2. **延迟安全回收**：采用 Hazard Pointer（风险指针）或基于纪元的回收（EBR），确保仍有线程持有旧指针期间该地址不会被重用。

---

### 40. 并发（Concurrency）和并行（Parallelism）的区别？

- **并发**：宏观上同一**时间段**内处理多个任务，单核 CPU 通过时间片快速交替切换即可实现（强调任务结构与响应性，如 I/O 密集型）。
- **并行**：微观上同一**时刻**真正同时执行多个任务，必须依赖**多核 CPU** 或多台机器（强调算力叠加与吞吐，如计算密集型）。

---

### 41. 描述不同类型的锁及其用途？

1. **互斥锁（`std::mutex`）**：最通用独占锁，争锁失败时阻塞休眠；
2. **递归锁（`std::recursive_mutex`）**：允许同一线程多次重入加锁（需等次数解锁），用于递归函数防自死锁，但性能略差于普通互斥锁；
3. **读写锁（`std::shared_mutex`）**：读共享、写独占，适合读远多于写场景；
4. **自旋锁**：忙等不休眠，适合多核下极短临界区；
5. **乐观锁（CAS / 版本号）**：默认无冲突，提交时检查版本，适合冲突极少的高并发场景。

---

### 42. POSIX 线程（`pthread`）属性值如何修改？

通过 `pthread_attr_t` 对象按四步配置：① `pthread_attr_init(&attr)` 初始化；② 调用 `pthread_attr_setstacksize`（栈大小）、`pthread_attr_setdetachstate`（分离态 `PTHREAD_CREATE_DETACHED`）、调度策略等 setter 修改；③ 传入 `pthread_create(&tid, &attr, ...)`；④ `pthread_attr_destroy(&attr)` 销毁属性对象。

```cpp
#include <iostream>
#include <pthread.h>
#include <unistd.h>

void* threadFunc(void* arg) {
    std::cout << "Thread arg: " << *static_cast<int*>(arg) << "\n";
    return nullptr;
}

int main() {
    pthread_t tid;
    pthread_attr_t attr;
    int arg = 42;
    pthread_attr_init(&attr);
    pthread_attr_setstacksize(&attr, 2 * 1024 * 1024);
    pthread_attr_setdetachstate(&attr, PTHREAD_CREATE_DETACHED);
    if (pthread_create(&tid, &attr, threadFunc, &arg) == 0) {
        sleep(1); // 确保分离线程访问完局部变量 arg 后再退出
    }
    pthread_attr_destroy(&attr);
    return 0;
}
```

---

## 三、内存管理与虚拟内存

### 43. 什么是虚拟内存和物理内存？区别和联系是什么？

| 特性 | 虚拟内存（Virtual Memory） | 物理内存（Physical Memory） |
| :--- | :--- | :--- |
| **本质** | 操作系统与硬件 MMU 共同为**每个进程**抽象出的独立连续逻辑地址空间 | 主板上实际存在的硬件 RAM 芯片内存 |
| **容量** | 远大于物理内存（64 位 Linux 用户空间可达 128TB），可结合磁盘 Swap 扩展 | 由硬件内存条容量决定 |
| **进程访问方式** | **用户态程序看到和使用的所有地址（栈、堆、全局、代码）全都是虚拟地址** | 经 MMU 查页表转换后由硬件最终访问 |
| **核心价值** | 进程地址空间强隔离、简化编程（无需关心物理连续性）、支持按需加载与写时复制（COW） | 承载实际活跃数据与高速读写 |

---

### 44. 如何将虚拟地址转换为物理地址？页表、MMU 和 TLB 的角色？

以经典多级页表（x86-64 四级页表 PML4 → PDPT → PD → PT）为例：
1. CPU 发出虚拟地址，交给硬件 **MMU（内存管理单元）**；
2. MMU 先查高速缓存 **TLB（快表）**：若命中，直接取出物理页框号（PFN），拼接**页内偏移（低 12 位，4KB 页）**即得物理地址；
3. 若 TLB 未命中，MMU 读取 **`CR3` 寄存器**拿到当前进程顶级页表物理基地址，按虚拟地址高位分段索引逐级查表，最终定位 PTE（页表项）拿到 PFN（若 PTE 有效位为 0，则触发**缺页异常**交由操作系统分配物理页或从磁盘换入），同时将新映射回填 TLB。

---

### 45. 操作系统如何管理内存？解释 `malloc` 和 `new` 的底层内存分配机制？

- **操作系统层**：通过**虚拟内存 + 分页机制**（每页通常 4KB）管理物理页框（Linux 内核使用**伙伴系统**管理页块、**Slab/Slub 分配器**管理内核小对象）。
- **用户态 `malloc`（以 Linux glibc `ptmalloc` 为例）**：
  - **小内存（默认 `< 128KB`）**：优先从用户态空闲内存块链表（bins）分配；不足时通过 **`brk` / `sbrk`** 系统调用抬高堆顶向 OS 批发一大块虚拟内存切分复用。`free` 后归还用户态空闲链表，不立刻还给 OS。
  - **大内存（默认 `>= 128KB`）**：直接通过 **`mmap`** 在内存映射段申请独立匿名虚拟内存；`free` 时直接调用 **`munmap`** 立即归还操作系统，防止大块内存卡住堆顶收缩。
- **`new`**：C++ 运算符，先调用 `operator new`（默认底层通常调 `malloc`）获取原始内存，再在该内存上**调用对象构造函数**；`delete` 则先调用析构函数再释放内存。

---

### 46. 连续内存管理与非连续内存管理的区别？

| 特性 | 连续内存管理（固定/可变分区） | 非连续内存管理（分页、分段、段页式） |
| :--- | :--- | :--- |
| **物理要求** | 进程必须占据一整块物理连续内存 | 允许逻辑连续而物理分散 |
| **内存碎片** | 外部碎片严重，利用率低 | 分页彻底消除外部碎片（仅少量页内内部碎片），利用率高 |
| **开销与保护** | 只需基址+界限寄存器，简单但难以共享与精细保护 | 需多级页表 + MMU/TLB 硬件支持，但极易实现按页读写执行保护与内存共享 |

---

### 47. 内存碎片的处理策略？为什么操作系统允许少量碎片存在？

- **内部碎片**：已分配内存块大于实际请求，块内未用空间浪费（如分页最后一页未满、固定块内存池）。
- **外部碎片**：多次分配释放后，空闲内存被割裂成许多不连续的小空洞，总量够却无法满足大块连续分配请求。
- **处理策略**：采用**分页机制**消除物理外部碎片、**伙伴系统合并相邻空闲块**、**内存池/Slab 分级定长分配**，或在支持句柄移动的环境中做紧凑化（Compaction）。
- **为何允许存在**：彻底消除全部碎片需要频繁移动数据或极其复杂的元数据查找，时间和 CPU 开销极高；允许可控的内部碎片（如 4KB 分页）是在时间效率、硬件复杂度和空间利用率之间的最佳工程权衡。

---

### 48. 内存池如何减少内存碎片？

1. **预分配大块 + 固定大小切分**：将大块内存划成等大槽位（或按 8B/16B/32B/64B 等多档分级子池），彻底避免大小不一混放造成的**外部碎片**；
2. **释放即回收复用**：释放的内存块挂回空闲链表供下次 O(1) 复用，大幅减少 `malloc`/`brk`/`mmap` 系统调用和堆碎片化。

---

### 49. 物理页面大小选择的依据是什么？为什么常选 4KB？

**权衡依据**：
- **页过大**：页表小、TLB 覆盖内存范围广、缺页少，但**内部碎片浪费严重**且单次换入换出磁盘 I/O 慢；
- **页过小**：内部碎片极少，但**页表体积暴涨**、TLB 命中率骤降、缺页异常频繁。

**为何普遍选 4KB**：在内部碎片（平均半页仅 2KB）、页表开销（x86-64 每级 512 项 × 8 字节恰好占满一个 4KB 页！）与磁盘块对齐之间取得黄金平衡，且成为 x86/ARM 等主流架构和 Linux/Windows 的长期兼容标准（同时支持 **HugePage 2MB/1GB 大页**供数据库、虚拟化等大内存场景优化 TLB 命中率）。

---

### 50. 程序从堆中动态分配内存时，虚拟内存和物理内存如何操作？

遵循 Linux **延迟分配 / 按需分页（Demand Paging）**机制：
1. 应用调用 `malloc` / `new`；
2. 若用户态内存分配器空闲池不足，发起 `brk` 或 `mmap` 系统调用；
3. 内核**仅扩展进程的虚拟地址空间**（创建或扩大 VMA 结构体），**此时并不会立即分配物理内存页，也不会建立有效页表映射**，随后即返回虚拟地址指针；
4. 直到程序**首次真正读取或写入**该指针指向的内存时，MMU 查页表发现无物理映射，触发**缺页异常（Page Fault）**；
5. 内核缺页处理程序分配物理页框（清零以防信息泄漏）、更新进程页表项、恢复用户指令执行，物理内存才真正落盘分配。

---

### 51. 交换空间（Swap Space）与虚拟内存的关系？

Swap 是磁盘上的专用分区或文件：当物理内存紧张时，内核通过页面置换算法将长期不活跃的匿名物理页**换出（Swap Out）**到磁盘 Swap 释放物理内存；当进程再次访问已换出页时触发主缺页异常，内核将其从 Swap **换入（Swap In）**物理内存。它能扩展系统总可用内存、防止瞬时 OOM，但频繁换入换出（颠簸 Thrashing）会导致性能雪崩。

---

### 52. 常见内存分配方式有哪些？

1. **静态/全局内存分配**：编译链接期确定大小，位于 `.data`/`.bss`，生命周期贯穿整个程序；
2. **栈内存分配**：函数调用时由编译器移动栈指针自动分配与回收，极快但空间受限；
3. **堆内存动态分配**：运行期按需通过 `new`/`malloc` 分配，灵活但需管理生命周期与防碎片；
4. **内存池分配**：应用层向 OS 批发大块内存自行按定长或分级管理，高并发高频分配首选。

---

### 53. 常见内存分配错误有哪些？

内存泄漏（未释放）、双重释放（Double Free）、野指针（未初始化）、悬空指针（Use-After-Free）、缓冲区越界读写（Buffer Overflow）、空指针解引用、`new[]` 与 `delete` 不配对释放。

---

### 54. 页表的构成和作用是什么？

- **多级构成（以 x86-64 四级页表为例）**：
  1. **PML4（4 级页表）** → 指向页目录指针表（PDPT）；
  2. **PDPT（页目录指针表）** → 指向页目录表（PD）；
  3. **PD（页目录表，条目为 PDE）** → 指向页表（PT）；
  4. **PT（页表，条目为 PTE）** → 存储最终**物理页框号（PFN）**与控制位（有效位 Present、读写位 R/W、用户/内核位 U/S、不可执行位 NX、访问位 A、脏位 D）。
- **核心作用**：虚拟到物理地址映射、页级权限保护、进程地址空间隔离、支撑按需分页与 Swap 换页（多级页表还避免了为未使用的巨大虚拟地址空洞浪费页表内存）。

---

### 55. 分页有什么好处？为什么需要分页？

简化内存分配与回收（等大页框无须寻找匹配大小的连续空洞）、彻底消除物理**外部碎片**、支持细粒度页面级内存保护（R/W/X）、支持进程间共享只读代码页与写时复制（COW）、支撑虚拟内存按需加载与换页。

---

### 56. 页面置换算法有哪些？

| 算法 | 原理 | 特点与评价 |
| :--- | :--- | :--- |
| **Optimal（最佳置换）** | 淘汰未来最长时间不再被访问的页 | 理论最优，因无法预知未来仅作评测基准 |
| **FIFO（先进先出）** | 淘汰最早进入内存的页 | 实现最简单，性能差且存在 **Belady 异常**（物理页增多缺页率反升） |
| **LRU（最近最少使用）** | 淘汰最久未被访问的页 | 契合局部性原理、无 Belady 异常；硬件精准实现成本高 |
| **LFU（最不常使用）** | 淘汰历史访问频次最低的页 | 易受“历史旧热点长期霸占内存”影响 |
| **Clock / Second Chance（时钟 / 二次机会）** | FIFO 改进版：给每页设访问位 `R`，环形指针扫描时若 `R=1` 则清 `0` 给第二次机会，遇 `R=0` 则置换 | 工程最实用（Clock 即 Second Chance 的环形指针高效实现），开销小且性能逼近 LRU |
| **NRU（最近未使用）** | 结合访问位 `R` 与修改位 `M` 分 4 类，优先淘汰 `(R=0, M=0)`（既未读也未脏，无需写回磁盘） | 实现简单，减少脏页回写开销 |

---

## 四、CPU 与系统性能

### 57. CPU 缓存如何影响计算性能？

CPU 主频远高于主存（DRAM）访存速度（L1 约 1ns、L2 约 4ns、L3 约 15ns，而主存高达 ~100ns）。CPU 缓存利用**时间局部性**与**空间局部性**（按 **Cache Line 缓存行，通常 64 字节**整行加载）极大减少访问主存的停顿。
- **典型层级**：L1（每核独享，分指令 L1i 和数据 L1d，几十 KB）→ L2（每核独享或簇共享，几百 KB~几 MB）→ L3（多核共享，几 MB~几十 MB）。
- **并发避坑**：多线程修改位于同一 64 字节缓存行的不同变量会引发**伪共享（False Sharing）**导致缓存行频繁失效，可通过 `alignas(64)` 填充对齐消除。

---

### 58. 什么是超线程技术（Hyper-Threading / SMT）？

在**单个物理 CPU 核心**内部复制一份架构状态（寄存器、PC、中断控制器等），使其对操作系统呈现为两个逻辑核，**共享同一物理核的执行单元（ALU/FPU）与 L1/L2 缓存**。当一个硬件线程因缓存未命中或分支预测失败停顿时，执行单元可立刻执行另一硬件线程的指令，提升流水线利用率（通常带来 15%~30% 吞吐提升，但并非真正的双核翻倍）。

---

## 五、文件系统与 I/O 操作

### 59. 文件系统在创建文件时进行了哪些底层操作？

以 Linux `ext4` 为例：
1. **分配 inode**：查找空闲 inode 位图，分配唯一 inode 编号并初始化元数据（权限、属主、时间戳、大小=0）；
2. **更新父目录项（dentry）**：在所在目录的数据块中写入“文件名 → inode 编号”的映射条目；
3. **更新超级块与块组描述符**：扣减可用 inode 计数；
4. **写入日志（Journal）**：日志文件系统先记事务日志再落盘，防止断电导致元数据不一致；
5. **写入数据时再分配数据块**：实际 `write()` 时才分配空闲数据块并在 inode 中记录块地址（ext4 采用 Extent 区间树）。

---

### 60. 非阻塞 I/O 与异步 I/O 的区别及其实现机制？

- **非阻塞 I/O（仍属于同步 I/O）**：内核数据未就绪时 `read/write` 立即返回 `EAGAIN` 不阻塞进程；但**一旦数据就绪，将数据从内核缓冲拷贝到用户缓冲的过程仍由用户线程同步执行完成**（工程上配合 `O_NONBLOCK` + `select/poll/epoll`）。
- **异步 I/O（真正异步）**：用户发起异步读写请求后立刻返回；**等待就绪 + 内核到用户态的数据拷贝全由内核在后台完成**，全部完毕后通过完成队列/回调/信号通知应用（实现：**Linux `io_uring`**（现代高性能首选）、**Windows IOCP**、POSIX AIO）。

---

### 61. 直接 I/O（Direct I/O）和页面缓存（Page Cache）的作用？

- **页面缓存（Page Cache）**：OS 在空闲物理内存中为文件数据建立的缓存，大幅加速重复读、合并顺写（脏页异步回刷），适合绝大多数普通文件读写。
- **直接 I/O（`O_DIRECT`）**：绕过 OS Page Cache，数据直接经 DMA 在用户态对齐缓冲区与磁盘间传输，避免内核多一次内存拷贝和污染系统缓存，适用于**自带精细缓存管理与严格持久化控制的数据库（如 MySQL InnoDB）**。

---

### 62. 文件系统在 Linux 和 Windows 下的差异？

| 特性 | Linux（ext4 / XFS / Btrfs） | Windows（NTFS / exFAT / FAT32） |
| :--- | :--- | :--- |
| **路径与大小写** | 正斜杠 `/`，文件名**严格区分大小写** | 反斜杠 `\`（API 多也兼容 `/`），默认**不区分大小写**（保留大小写） |
| **权限与安全** | POSIX 权限（`rwx`）+ POSIX ACL | NTFS 细粒度 ACL 安全描述符 |
| **链接支持** | 原生支持软链接（符号链接）与硬链接 | NTFS 同样支持符号链接（`mklink`）、目录联接和**文件硬链接（`mklink /H`）** |
| **根结构** | 单一根目录树 `/`（一切皆文件，万物挂载于 `/`） | 多盘符驱动器根（`C:\`、`D:\`） |
| **维护与日志** | `fsck` 检查修复；ext4/XFS 均支持日志与在线扩容 | `chkdsk` 检查修复；NTFS 支持日志、原生压缩/加密与卷影副本（VSS）快照 |

---

### 63. 磁盘 I/O 的工作原理（完整正确顺序）？

1. **应用发起系统调用**：用户程序调用 `read()` / `write()` 陷入内核态进入虚拟文件系统（VFS）。
2. **优先检查页面缓存（Page Cache）**：
   - **缓存命中**：直接从内存 Page Cache 拷贝数据到用户缓冲区并立刻返回，**完全不进入块设备调度队列，也不会触发磁盘硬件 I/O 和中断**！
   - **缓存未命中（或使用 `O_DIRECT`）**：构建 `bio` I/O 请求提交至**通用块层**。
3. **块层请求队列与 I/O 调度**：内核 I/O 调度器（如电梯算法、MQ-Deadline、BFQ、NVMe 无调度直通）对请求进行合并与排序，减少机械盘寻道开销。
4. **设备驱动与 DMA 传输**：驱动程序将命令下发给磁盘控制器，由 **DMA** 直接完成磁盘与内存间的数据搬运。
5. **硬件中断通知**：磁盘传输完毕发出硬件中断，内核中断处理程序唤醒等待该 I/O 的进程（并填充 Page Cache），将数据交付用户程序。

---

## 六、中断和系统调用

### 64. 系统调用是如何工作的？

1. 用户态程序调用标准库封装函数（如 `glibc` 的 `read()`）；
2. 库函数将**系统调用号**与参数按 ABI 放入指定寄存器（x86-64 下系统调用号放 `RAX`），执行陷阱/快速系统调用指令（x86-64 为 **`syscall`**，旧 32 位为 `int 0x80`）；
3. CPU 硬件切换至**内核态（Ring 0）**，切换至该线程的**内核栈**并保存用户态返回地址与寄存器上下文；
4. 内核根据系统调用号查**系统调用表（`sys_call_table`）**，执行对应内核处理函数（如 `sys_read`）；
5. 执行完毕将返回值写入 `RAX`，恢复用户态寄存器上下文，执行 **`sysret`**（或 `iret`）切回用户态继续运行。

---

### 65. 用户态与内核态之间如何切换？

- **三种触发原因**：**系统调用**（主动）、**异常**（如缺页、除零，同步被动）、**外部硬件中断**（如时钟、网卡，异步被动）。
- **核心步骤**：
  1. 触发事件后，CPU 硬件自动提升特权级切入**内核态**，从 TSS/MSR 加载当前线程的**内核栈指针**；
  2. **保存用户态上下文（在内核态完成！）**：由 CPU 硬件与内核入口汇编将用户态的 `RIP`（PC）、`RSP`（用户栈指针）、`RFLAGS` 及通用寄存器压入**内核栈**保存；
  3. 内核查向量表/系统调用表并执行内核处理逻辑；
  4. **恢复上下文并返回**：内核从内核栈弹出恢复用户态寄存器，执行 `sysret`/`iret` 降权回到**用户态**继续执行原指令流。

---

### 66. 中断的原理及其实现？

外部硬件设备需要 CPU 服务时向中断控制器（如 APIC）发信号 → 控制器仲裁后通知 CPU → CPU 完成当前指令后暂停现行任务、切入内核态并保存现场 → 根据中断号查**中断向量表（IDT）**找到对应中断服务程序（ISR）执行 → 执行完毕恢复现场并返回原被中断任务。

---

### 67. 硬中断、Linux 软中断（`softirq`）与软件中断/异常的区别？

面试中务必厘清容易混淆的三个概念：

| 概念 | 触发源与时机 | 核心特点与执行方式 | 示例 |
| :--- | :--- | :--- | :--- |
| **硬中断（Hard IRQ）** | 外部硬件设备通过中断控制器**异步**触发 | 优先级最高、响应极快；Linux 中充当**上半部**，仅做最紧急处理（如清标志、登记任务）以免长时间关中断 | 网卡收包、磁盘 I/O 完成、时钟滴答 |
| **Linux 软中断（`softirq`）** | 通常由硬中断上半部唤醒（内核异步调度） | 充当**下半部**，可稍后在开中断环境下批量处理耗时工作（由内核线程 `ksoftirqd` 或硬中断返回前执行），不可睡眠 | `NET_RX_SOFTIRQ`（协议栈收包）、定时器、块设备完成 |
| **软件中断 / 异常（Trap / Fault）** | CPU 执行当前指令时**同步**触发 | 必须保存上下文并同步立即处理（不可延迟） | 系统调用（`syscall`/`int 0x80`）、缺页异常、除零错误 |

---

### 68. 如何减少用户态与内核态的切换？

1. **批量合并系统调用**：使用缓冲 I/O（`fwrite`/应用层缓冲区）、`readv`/`writev`、`sendmmsg`/`recvmmsg`、`io_uring` 批量提交；
2. **使用零拷贝技术**：`sendfile`、`mmap`、`splice`；
3. **高效 I/O 多路复用**：用 `epoll` 替代阻塞多连接切换；
4. **用户态旁路与无锁优化**：极低延迟场景可用 **vDSO**（如 `clock_gettime` 免陷入内核）、用户态锁自旋/无锁队列、DPDK 旁路内核协议栈。

---

## 七、调试与错误处理

### 69. 如何使用 GDB 工具调试？

- **编译带调试符号**：`g++ -g -O0 main.cpp -o app`；
- **常用命令**：
  - 启动/运行：`gdb ./app`、`run (r)`、`continue (c)`、`quit (q)`；
  - 断点：`break (b) file:line / func`、`watch <expr>`（数据观察点）、`info breakpoints`、`delete <num>`；
  - 单步：`next (n)`（步过）、`step (s)`（步入）、`finish`（执行至当前函数返回）；
  - 查看状态：`print (p) <var>`、`backtrace (bt)`（调用栈）、`frame (f) <n>`、`info locals`；
  - 多线程：`info threads`、`thread <id>`、`thread apply all bt`（打印所有线程栈，排查死锁神技）。

---

### 70. 如何检测死锁？

1. **线上现场排查（最常用）**：`gdb -p <pid>` 挂载卡死进程执行 **`thread apply all bt`**（或 `pstack <pid>`），查看哪些线程互相阻塞在 `__lll_lock_wait` / `pthread_mutex_lock` 形成等待环路；
2. **动态分析工具**：编译期开启 **ThreadSanitizer（`-fsanitize=thread`）** 或使用 **Valgrind Helgrind / DRD** 检测锁顺序反转（潜在死锁）；
3. **代码与算法防护**：给加锁加超时告警（`try_lock_for`）、记录锁获取顺序构建**资源分配图**做环路检测（注：银行家算法属于**死锁避免**而非事后检测）。

---

### 71. Coredump 文件是如何生成的？如何用它分析崩溃？

- **生成原理**：进程收到致命信号（如段错误 `SIGSEGV`、断言失败 `SIGABRT`、浮点异常 `SIGFPE`）崩溃时，内核将该进程此刻的内存镜像、寄存器与各线程调用栈转储为 `core` 文件。
- **开启配置（Linux）**：`ulimit -c unlimited`（并通过 `/proc/sys/kernel/core_pattern` 指定存放路径和命名格式）。
- **GDB 分析**：执行 `gdb ./app core.xxx` → 输入 `bt` 查看崩溃瞬间的完整函数调用栈与精确行号 → `f <帧号>` 切换栈帧 → `p <变量>` 审查空指针、越界下标等现场值。

---

### 72. 内存溢出（OOM）与内存泄漏（Memory Leak）的区别？

| 维度 | 内存溢出（Out Of Memory） | 内存泄漏（Memory Leak） |
| :--- | :--- | :--- |
| **定义** | 程序申请内存时超出了系统/进程可用内存上限，分配失败或被 Linux OOM Killer 强杀 | 动态申请的内存不再使用却未释放，导致可用内存持续蚕食 |
| **关系** | 内存溢出是**结果**；长期内存泄漏往往最终引发内存溢出（但大数据集一次性爆内存也会直接 OOM，不一定有泄漏） | 内存泄漏是常见**诱因**之一 |
| **排查手段** | `dmesg` 查 OOM Killer 日志、`top`/`htop` 监控 RSS 峰值 | ASan/LSan、Valgrind、Jemalloc/TCMalloc Heap Profiler |

---

### 73. 调试方法有哪些？各有什么优缺点？

打印/日志调试（简单直观但有侵入性与性能影响）、交互式调试器 GDB/LLDB（功能强大无侵入，但线上生产慎用挂起）、单元测试与 CI（自动化防回归）、静态分析（`clang-tidy`/`cppcheck`，零运行开销但有误报）、动态插桩分析（ASan/TSan/UBSan，精准抓运行期内存与并发 Bug 但有运行开销）、代码审查（Code Review）。

---

### 74. 如何监控服务器 CPU 信息、内存使用率？

- **综合实时监控**：`top` / `htop`（CPU、内存、进程/线程负载）、`vmstat`（上下文切换、内存换页、CPU 等待）、`sar`（历史与多维度系统统计）；
- **专项命令**：`free -h`（内存与 Buff/Cache、Swap）、`mpstat -P ALL`（各 CPU 核心负载）、`iostat -xz`（磁盘 I/O 利用率与队列延迟）、`perf top`（定位热点 CPU 函数）。

---

## 八、编程实践和工具使用

### 75. 动态库与静态库的区别？

| 特性 | 静态库（`.a` / `.lib`） | 动态库 / 共享库（`.so` / `.dll`） |
| :--- | :--- | :--- |
| **链接与加载** | 链接阶段直接将所需目标代码**完整打包进可执行文件** | 链接阶段仅记录符号与库依赖信息（PLT/GOT）；**程序启动或运行期（`dlopen`）动态加载重定位** |
| **体积与内存** | 可执行文件较大；多进程运行同一库在内存中有多份代码副本 | 可执行文件小；多进程可共享同一份动态库代码页，节省磁盘与物理内存 |
| **部署与升级** | 无外部库依赖，部署独立；库修复 Bug 须**重新链接发布**整个程序 | 替换 `.so`/`.dll` 即可升级（ABI 兼容前提下），但需保证运行环境存在对应版本库（配置 `LD_LIBRARY_PATH` / `rpath` / `/etc/ld.so.conf`） |
| **GCC 链接示例** | `gcc main.c -L. -Wl,-Bstatic -lfoo -Wl,-Bdynamic -o main`（或直接传 `libfoo.a`） | `gcc main.c -L. -lfoo -o main`（同时存在 `.so` 和 `.a` 时 gcc 默认优先链接 `.so`） |

---

### 76. 编译器按字节对齐的原因是什么？

1. **提高访存效率**：避免跨内存字长/缓存行边界导致一次读取拆成两次内存周期与拼接；
2. **满足硬件架构要求**：部分 RISC 处理器对未对齐访问会直接触发总线异常；
3. **简化内存总线与硬件原子操作电路设计**。

---

### 77. 字节序（大端 / 小端）及其对系统的影响？

字节序指多字节数据（如 `uint32_t`）在内存中的字节排列顺序。以 `0x12345678`（低地址 `0x00` → 高地址 `0x03`）为例：
- **大端字节序（Big-Endian）**：**高有效字节存低地址** → `0x12 | 0x34 | 0x56 | 0x78`（符合人类阅读习惯；**网络字节序规定为大端**）。
- **小端字节序（Little-Endian）**：**低有效字节存低地址** → `0x78 | 0x56 | 0x34 | 0x12`（主流 x86/x86-64 及绝大多数现代 ARM 默认采用；优点是做低位强制截断如 `int -> short` 时起始地址无需偏移）。
- **跨平台影响**：不同字节序主机网络通信或读写二进制文件时，必须统一转换字节序（如 `htonl`/`ntohl` 在**主机字节序**与**大端网络字节序**之间互转，注意主机字节序随平台而定，未必总是小端）。

---

### 78. 源码到可执行文件的完整过程是什么？

1. **预处理（Preprocessing）**：展开 `#include`、替换 `#define` 宏、处理条件编译，去注释，生成 `.i`/`.ii`。
2. **编译（Compilation）**：
   - **词法分析**：切分源代码字符流为 Token；
   - **语法分析**：构建**抽象语法树（AST）**；
   - **语义分析**：类型检查、符号解析与模板实例化；
   - **中间代码（IR）生成与优化**；
   - **目标代码生成**：输出对应 CPU 架构的**汇编代码（`.s`）**。
3. **汇编（Assembly）**：汇编器将**汇编代码（`.s`）**逐条翻译为机器指令，生成可重定位目标文件（`.o`/`.obj`）。
4. **链接（Linking）**：合并多个 `.o` 文件与库文件，合并同类段（`.text`/`.data`）、解析外部符号引用并完成地址重定位，生成最终可执行文件。

---

## 九、架构和硬件特性

### 79. DMA（直接内存访问）的作用是什么？

DMA 控制器允许外设（网卡、磁盘、GPU）**绕过 CPU 直接与主存之间高速成块传输数据**：
1. **初始化**：CPU 仅向 DMA 控制器下发源地址、目的地址、传输长度与方向；
2. **接管传输**：DMA 控制器申请总线控制权独立完成数据搬运，**释放 CPU 去并行执行其他计算任务**；
3. **中断收尾**：整块数据传输完成后，DMA 发一次硬件中断通知 CPU 即可。

---

### 80. 64 位和 32 位系统的区别是什么？

| 特性 | 64 位系统 | 32 位系统 |
| :--- | :--- | :--- |
| **指针宽度与寻址空间** | 指针 8 字节；理论虚拟寻址 $2^{64}$（16 EB，当前硬件实现常为 48/57 位虚拟地址），轻松突破 4GB 内存限制 | 指针 4 字节；理论最大仅支持 **4GB**（单进程用户态通常仅 2GB~3GB） |
| **寄存器与数据处理** | 通用寄存器更宽（64 位）且数量更多（x86-64 从 8 个增至 16 个），单指令可处理 64 位整数、大幅减少栈访存 | 32 位寄存器少，大整数需多指令模拟 |
| **兼容性** | 向下兼容运行 32 位程序（需对应 32 位运行库） | 不能运行 64 位程序 |
| **适用场景** | 现代服务器、数据库、大数据、AI 与桌面系统 | 老旧硬件、资源极度受限的嵌入式 MCU |

---

# 第九章 设计模式

## 23 种 GoF 设计模式速记总览

| 分类 | 核心关注点 | 记忆口诀 | 包含模式（共 23 种） |
| :--- | :--- | :--- | :--- |
| **创建型（5 种）** | 将对象的创建与使用分离 | **抽单建公园**（抽象工厂、单例、建造者、工厂方法、原型） | 工厂方法、抽象工厂、单例、建造者、原型（另附常用习惯：简单工厂） |
| **结构型（7 种）** | 组合类与对象形成更大结构 | **结享外组适代装桥** | 适配器、装饰者、代理、外观、桥接、组合、享元 |
| **行为型（11 种）** | 对象间的职责划分与交互算法 | **行状责中模访解备观策命迭** | 策略、模板方法、观察者、迭代器、责任链、命令、备忘录、状态、访问者、中介者、解释器 |

---

## 一、创建型设计模式

### 1. 简单工厂（Simple Factory，非 GoF 23 种，常用编程习惯）

- **核心思想**：由一个独立工厂类根据传入参数决定实例化哪种具体产品，客户端与具体产品类解耦。
- **优缺点**：封装创建逻辑、实现简单；但新增产品需修改工厂类 `if-else`，**违反开闭原则**。

```cpp
#include <iostream>
#include <memory>
#include <string>

class Shape {
public:
    virtual void draw() const = 0;
    virtual ~Shape() = default;
};

class Circle : public Shape {
public:
    void draw() const override { std::cout << "绘制圆形\n"; }
};

class Rectangle : public Shape {
public:
    void draw() const override { std::cout << "绘制矩形\n"; }
};

class ShapeFactory {
public:
    static std::unique_ptr<Shape> createShape(const std::string& type) {
        if (type == "Circle") return std::make_unique<Circle>();
        if (type == "Rectangle") return std::make_unique<Rectangle>();
        return nullptr;
    }
};

int main() {
    if (auto s1 = ShapeFactory::createShape("Circle")) s1->draw();
    if (auto s2 = ShapeFactory::createShape("Rectangle")) s2->draw();
    return 0;
}
```

---

### 2. 工厂方法模式（Factory Method）

- **核心思想**：定义一个创建对象的抽象工厂接口，将具体实例化延迟到各个具体工厂子类中决定。
- **优缺点**：新增产品只需新增对应产品类和工厂子类，**完全符合开闭原则**；缺点是类数量成对增加。

```cpp
#include <iostream>
#include <memory>

class Product {
public:
    virtual void use() const = 0;
    virtual ~Product() = default;
};

class ConcreteProductA : public Product {
public:
    void use() const override { std::cout << "使用产品 A\n"; }
};

class ConcreteProductB : public Product {
public:
    void use() const override { std::cout << "使用产品 B\n"; }
};

class Factory {
public:
    virtual std::unique_ptr<Product> createProduct() const = 0;
    virtual ~Factory() = default;
};

class FactoryA : public Factory {
public:
    std::unique_ptr<Product> createProduct() const override {
        return std::make_unique<ConcreteProductA>();
    }
};

class FactoryB : public Factory {
public:
    std::unique_ptr<Product> createProduct() const override {
        return std::make_unique<ConcreteProductB>();
    }
};

int main() {
    std::unique_ptr<Factory> factory = std::make_unique<FactoryA>();
    auto product = factory->createProduct();
    product->use();
    return 0;
}
```

---

### 3. 抽象工厂模式（Abstract Factory）

- **核心思想**：提供一个创建**一系列相关或相互依赖产品族**的接口，确保同一工厂产出的配套产品风格一致（如 Windows/Mac 两套按钮+文本框）。
- **优缺点**：扩展新产品族（如 Linux 风格）符合开闭原则；但向现有产品族中新增单个产品种类（如新增滚动条）需改动所有工厂类。

```cpp
#include <iostream>
#include <memory>

class Button {
public:
    virtual void render() const = 0;
    virtual ~Button() = default;
};
class Textbox {
public:
    virtual void render() const = 0;
    virtual ~Textbox() = default;
};

class WinButton : public Button {
public:
    void render() const override { std::cout << "Windows Button\n"; }
};
class WinTextbox : public Textbox {
public:
    void render() const override { std::cout << "Windows Textbox\n"; }
};

class MacButton : public Button {
public:
    void render() const override { std::cout << "Mac Button\n"; }
};
class MacTextbox : public Textbox {
public:
    void render() const override { std::cout << "Mac Textbox\n"; }
};

class GUIFactory {
public:
    virtual std::unique_ptr<Button> createButton() const = 0;
    virtual std::unique_ptr<Textbox> createTextbox() const = 0;
    virtual ~GUIFactory() = default;
};

class WinFactory : public GUIFactory {
public:
    std::unique_ptr<Button> createButton() const override { return std::make_unique<WinButton>(); }
    std::unique_ptr<Textbox> createTextbox() const override { return std::make_unique<WinTextbox>(); }
};

class MacFactory : public GUIFactory {
public:
    std::unique_ptr<Button> createButton() const override { return std::make_unique<MacButton>(); }
    std::unique_ptr<Textbox> createTextbox() const override { return std::make_unique<MacTextbox>(); }
};

int main() {
    std::unique_ptr<GUIFactory> factory = std::make_unique<MacFactory>();
    factory->createButton()->render();
    factory->createTextbox()->render();
    return 0;
}
```

---

### 4. 单例模式（Singleton）

- **核心思想**：确保一个类全局仅有一个实例，并提供统一全局访问点。
- **C++ 实现铁律**：
  1. 构造函数私有化；
  2. **必须禁用拷贝构造和拷贝赋值（`= delete`）**，防止外部通过 `auto s = Singleton::getInstance();` 拷贝出第二个实例！
  3. **现代 C++11+ 绝对首选 Meyers' Singleton（局部静态变量）**：天然延迟加载、C++11 标准保证初始化线程安全、程序退出自动析构零泄漏。
  4. **若用双重检查锁定（DCL）**：必须使用 **`std::atomic<Singleton*>` + `acquire/release` 内存序**，否则存在数据竞争与 `new` 指令重排导致其他线程拿到半成品对象的致命漏洞！

```cpp
#include <atomic>
#include <iostream>
#include <mutex>

// 方式 1（最推荐）：Meyers' Singleton（C++11 局部静态变量，线程安全、懒加载、自动释放）
class Singleton {
private:
    Singleton() = default;
    ~Singleton() = default;

public:
    Singleton(const Singleton&) = delete;
    Singleton& operator=(const Singleton&) = delete;

    static Singleton& getInstance() {
        static Singleton instance; // C++11 保证首次初始化线程安全
        return instance;
    }

    void hello() const { std::cout << "Meyers Singleton\n"; }
};

// 方式 2：正确的线程安全 DCL（双重检查锁定，必须配合 atomic + acquire/release 防指令重排）
class DCLSingleton {
private:
    static std::atomic<DCLSingleton*> instance;
    static std::mutex mtx;
    DCLSingleton() = default;

public:
    DCLSingleton(const DCLSingleton&) = delete;
    DCLSingleton& operator=(const DCLSingleton&) = delete;

    static DCLSingleton* getInstance() {
        DCLSingleton* tmp = instance.load(std::memory_order_acquire);
        if (tmp == nullptr) {
            std::lock_guard<std::mutex> lock(mtx);
            tmp = instance.load(std::memory_order_relaxed);
            if (tmp == nullptr) {
                tmp = new DCLSingleton();
                instance.store(tmp, std::memory_order_release);
            }
        }
        return tmp;
    }
};
std::atomic<DCLSingleton*> DCLSingleton::instance{nullptr};
std::mutex DCLSingleton::mtx;

// 方式 3：饿汉式（程序启动即创建，天然线程安全但可能浪费内存）
class EagerSingleton {
private:
    static EagerSingleton instance;
    EagerSingleton() = default;
public:
    EagerSingleton(const EagerSingleton&) = delete;
    EagerSingleton& operator=(const EagerSingleton&) = delete;
    static EagerSingleton& getInstance() { return instance; }
};
EagerSingleton EagerSingleton::instance;

int main() {
    Singleton::getInstance().hello();
    return 0;
}
```

---

### 5. 原型模式（Prototype）

- **核心思想**：通过多态 `clone()` 方法克隆已有原型对象来创建新对象，适用于初始化成本高或需在运行期动态复制多态对象的场景（注意处理深浅拷贝）。

```cpp
#include <iostream>
#include <memory>
#include <string>

class Shape {
public:
    virtual ~Shape() = default;
    virtual void draw() const = 0;
    virtual std::unique_ptr<Shape> clone() const = 0;
};

class Circle : public Shape {
    std::string color;
    int radius;
public:
    Circle(std::string c, int r) : color(std::move(c)), radius(r) {}
    void draw() const override {
        std::cout << "Circle(color=" << color << ", r=" << radius << ")\n";
    }
    std::unique_ptr<Shape> clone() const override {
        return std::make_unique<Circle>(*this);
    }
};

int main() {
    std::unique_ptr<Shape> proto = std::make_unique<Circle>("red", 5);
    auto copy1 = proto->clone();
    copy1->draw();
    return 0;
}
```

---

### 6. 建造者模式（Builder）

- **核心思想**：将复杂对象的构建过程分解为多个独立步骤并与其最终表示分离，避免“超大参数列表构造函数”，允许相同构建流程产出不同具体配置的对象。

```cpp
#include <iostream>
#include <memory>
#include <string>

class Pizza {
    std::string dough, sauce, topping;
public:
    void setDough(const std::string& d) { dough = d; }
    void setSauce(const std::string& s) { sauce = s; }
    void setTopping(const std::string& t) { topping = t; }
    void show() const {
        std::cout << "Pizza: " << dough << " dough, " << sauce << " sauce, " << topping << "\n";
    }
};

class PizzaBuilder {
public:
    virtual ~PizzaBuilder() = default;
    virtual void reset() = 0;
    virtual void buildDough() = 0;
    virtual void buildSauce() = 0;
    virtual void buildTopping() = 0;
    virtual std::unique_ptr<Pizza> takePizza() = 0;
};

class HawaiianPizzaBuilder : public PizzaBuilder {
    std::unique_ptr<Pizza> pizza;
public:
    HawaiianPizzaBuilder() { reset(); }
    void reset() override { pizza = std::make_unique<Pizza>(); }
    void buildDough() override { pizza->setDough("cross"); }
    void buildSauce() override { pizza->setSauce("mild"); }
    void buildTopping() override { pizza->setTopping("ham & pineapple"); }
    std::unique_ptr<Pizza> takePizza() override { return std::move(pizza); }
};

class PizzaDirector {
    PizzaBuilder* builder = nullptr;
public:
    void setBuilder(PizzaBuilder* b) { builder = b; }
    void construct() {
        if (!builder) return;
        builder->reset();
        builder->buildDough();
        builder->buildSauce();
        builder->buildTopping();
    }
};

int main() {
    PizzaDirector director;
    HawaiianPizzaBuilder hawaiian;
    director.setBuilder(&hawaiian);
    director.construct();
    auto pizza = hawaiian.takePizza();
    pizza->show();
    return 0;
}
```

---

## 二、结构型设计模式

### 7. 适配器模式（Adapter）

- **核心思想**：将一个不兼容的旧接口（`Adaptee`）转换为客户端期望的目标接口（`Target`），分为**类适配器**（多继承）和更常用的**对象适配器**（组合，STL 的 `stack`/`queue` 底层适配 `deque` 即属此类）。

```cpp
#include <iostream>
#include <memory>

class Target {
public:
    virtual void request() = 0;
    virtual ~Target() = default;
};

class Adaptee {
public:
    void specificRequest() const { std::cout << "被适配者的特殊请求\n"; }
};

// 对象适配器（组合优于继承）
class Adapter : public Target {
    Adaptee adaptee;
public:
    void request() override { adaptee.specificRequest(); }
};

int main() {
    std::unique_ptr<Target> adapter = std::make_unique<Adapter>();
    adapter->request();
    return 0;
}
```

---

### 8. 装饰者模式（Decorator）

- **核心思想**：通过将对象逐层包装在实现同一接口的装饰器中，在**不修改原始类且不产生子类爆炸**的前提下，运行期动态组合叠加新职责。

```cpp
#include <iostream>
#include <memory>

class Component {
public:
    virtual void operation() const = 0;
    virtual ~Component() = default;
};

class ConcreteComponent : public Component {
public:
    void operation() const override { std::cout << "核心构件操作\n"; }
};

class Decorator : public Component {
protected:
    std::unique_ptr<Component> inner;
public:
    explicit Decorator(std::unique_ptr<Component> comp) : inner(std::move(comp)) {}
    void operation() const override {
        if (inner) inner->operation();
    }
};

class ConcreteDecoratorA : public Decorator {
public:
    using Decorator::Decorator;
    void operation() const override {
        std::cout << "[装饰 A 前置]\n";
        Decorator::operation();
    }
};

class ConcreteDecoratorB : public Decorator {
public:
    using Decorator::Decorator;
    void operation() const override {
        std::cout << "[装饰 B 前置]\n";
        Decorator::operation();
    }
};

int main() {
    std::unique_ptr<Component> obj = std::make_unique<ConcreteComponent>();
    obj = std::make_unique<ConcreteDecoratorA>(std::move(obj));
    obj = std::make_unique<ConcreteDecoratorB>(std::move(obj));
    obj->operation();
    return 0;
}
```

---

### 9. 代理模式（Proxy）

- **核心思想**：为真实对象提供同接口代理以控制访问，常见形态有**虚拟代理（延迟创建）**、**保护代理（权限校验）**、**远程代理（RPC Stub）**、**缓存代理**与**智能指针**。

```cpp
#include <iostream>
#include <memory>

class Subject {
public:
    virtual void request() = 0;
    virtual ~Subject() = default;
};

class RealSubject : public Subject {
public:
    void request() override { std::cout << "真实主题执行业务逻辑\n"; }
};

class Proxy : public Subject {
    std::unique_ptr<RealSubject> real; // 延迟初始化（虚拟代理）
public:
    void request() override {
        std::cout << "代理权限检查 / 日志记录\n";
        if (!real) real = std::make_unique<RealSubject>();
        real->request();
    }
};

int main() {
    std::unique_ptr<Subject> proxy = std::make_unique<Proxy>();
    proxy->request();
    return 0;
}
```

---

### 10. 组合模式（Composite）

- **核心思想**：将对象组织成“部分-整体”树形层次结构，使客户端以统一接口对待单个叶子节点与嵌套组合节点（如文件系统目录与文件、GUI 容器与控件）。

```cpp
#include <iostream>
#include <memory>
#include <vector>

class Component {
public:
    virtual void operation() const = 0;
    virtual ~Component() = default;
};

class Leaf : public Component {
public:
    void operation() const override { std::cout << "  叶子节点操作\n"; }
};

class Composite : public Component {
    std::vector<std::unique_ptr<Component>> children;
public:
    void add(std::unique_ptr<Component> comp) { children.push_back(std::move(comp)); }
    void operation() const override {
        std::cout << "组合节点操作:\n";
        for (const auto& c : children) c->operation();
    }
};

int main() {
    auto root = std::make_unique<Composite>();
    root->add(std::make_unique<Leaf>());
    root->add(std::make_unique<Leaf>());
    root->operation();
    return 0;
}
```

---

### 11. 桥接模式（Bridge）

- **核心思想**：将**抽象维度**与**实现维度**分离（用组合替代多层继承），使两个正交维度可以各自独立扩展（如不同形状 × 不同渲染引擎，避免 $M \times N$ 类爆炸；C++ 中的 **Pimpl 惯用法**也是桥接思想的典型应用）。

```cpp
#include <iostream>
#include <memory>

class Implementor {
public:
    virtual void operationImpl() const = 0;
    virtual ~Implementor() = default;
};

class ConcreteImplA : public Implementor {
public:
    void operationImpl() const override { std::cout << "实现平台 A\n"; }
};

class ConcreteImplB : public Implementor {
public:
    void operationImpl() const override { std::cout << "实现平台 B\n"; }
};

class Abstraction {
protected:
    std::shared_ptr<Implementor> impl;
public:
    explicit Abstraction(std::shared_ptr<Implementor> i) : impl(std::move(i)) {}
    virtual void operation() const = 0;
    virtual ~Abstraction() = default;
};

class RefinedAbstraction : public Abstraction {
public:
    using Abstraction::Abstraction;
    void operation() const override {
        std::cout << "抽象层调用 -> ";
        impl->operationImpl();
    }
};

int main() {
    RefinedAbstraction a(std::make_shared<ConcreteImplA>());
    RefinedAbstraction b(std::make_shared<ConcreteImplB>());
    a.operation();
    b.operation();
    return 0;
}
```

---

### 12. 外观模式（Facade）

- **核心思想**：为一组复杂的底层子系统提供统一的高层简化入口，降低客户端与子系统间的耦合。

```cpp
#include <iostream>
#include <string>

// 子系统类需先于外观类定义
class AudioPlayer {
public:
    void playAudio(const std::string& file) const { std::cout << "播放音频: " << file << "\n"; }
};

class VideoPlayer {
public:
    void playVideo(const std::string& file) const { std::cout << "播放视频: " << file << "\n"; }
};

class SubtitlePlayer {
public:
    void displaySubtitles(const std::string& file) const { std::cout << "显示字幕: " << file << "\n"; }
};

// 外观类
class MultimediaPlayer {
    AudioPlayer audio;
    VideoPlayer video;
    SubtitlePlayer subtitle;
public:
    void playMedia(const std::string& file) const {
        audio.playAudio(file);
        video.playVideo(file);
        subtitle.displaySubtitles(file);
    }
};

int main() {
    MultimediaPlayer player;
    player.playMedia("example.mp4");
    return 0;
}
```

---

### 13. 享元模式（Flyweight）

- **核心思想**：将大量细粒度对象拆分为可共享的**内部状态（不可变）**和随上下文变化的**外部状态（调用时传入）**，通过工厂池复用内部状态实例，大幅降低内存占用（如文字排版字形、游戏贴图/粒子、连接池）。

```cpp
#include <iostream>
#include <memory>
#include <unordered_map>

class Flyweight {
public:
    virtual void operation(int extrinsicState) const = 0;
    virtual ~Flyweight() = default;
};

class ConcreteFlyweight : public Flyweight {
    int intrinsicKey;
public:
    explicit ConcreteFlyweight(int key) : intrinsicKey(key) {}
    void operation(int extrinsicState) const override {
        std::cout << "共享内部状态=" << intrinsicKey << ", 外部状态=" << extrinsicState << "\n";
    }
};

class FlyweightFactory {
    std::unordered_map<int, std::shared_ptr<Flyweight>> pool;
public:
    std::shared_ptr<Flyweight> get(int key) {
        auto& item = pool[key];
        if (!item) item = std::make_shared<ConcreteFlyweight>(key);
        return item;
    }
};

int main() {
    FlyweightFactory factory;
    auto f1 = factory.get(1);
    auto f2 = factory.get(1); // 复用同一享元对象
    f1->operation(100);
    f2->operation(200);
    return 0;
}
```

---

## 三、行为型设计模式

### 14. 解释器模式（Interpreter）

- **核心思想**：为特定领域小语言定义文法与抽象语法树（AST），通过终结符与非终结符节点递归解释执行（如正则引擎、SQL/规则表达式求值）。

```cpp
#include <iostream>
#include <memory>
#include <string>
#include <unordered_map>

class Context {
    std::unordered_map<std::string, bool> vars;
public:
    void set(const std::string& k, bool v) { vars[k] = v; }
    bool get(const std::string& k) const { return vars.at(k); }
};

class Expression {
public:
    virtual bool interpret(const Context& ctx) const = 0;
    virtual ~Expression() = default;
};

class VarExpr : public Expression {
    std::string name;
public:
    explicit VarExpr(std::string n) : name(std::move(n)) {}
    bool interpret(const Context& ctx) const override { return ctx.get(name); }
};

class AndExpr : public Expression {
    std::shared_ptr<Expression> lhs, rhs;
public:
    AndExpr(std::shared_ptr<Expression> l, std::shared_ptr<Expression> r)
        : lhs(std::move(l)), rhs(std::move(r)) {}
    bool interpret(const Context& ctx) const override {
        return lhs->interpret(ctx) && rhs->interpret(ctx);
    }
};

int main() {
    Context ctx;
    ctx.set("A", true);
    ctx.set("B", false);
    auto expr = std::make_shared<AndExpr>(
        std::make_shared<VarExpr>("A"), std::make_shared<VarExpr>("B"));
    std::cout << "A AND B = " << expr->interpret(ctx) << "\n"; // 0
    return 0;
}
```

---

### 15. 中介者模式（Mediator）

- **核心思想**：引入集中式“中介者”统一协调多个同事对象之间的交互，将网状多对多依赖解耦为星型一对多关系（如聊天室服务器、GUI 对话框控制器）。

```cpp
#include <iostream>
#include <string>

class Colleague;

class Mediator {
public:
    virtual void sendMessage(const std::string& msg, const Colleague* sender) const = 0;
    virtual ~Mediator() = default;
};

class Colleague {
protected:
    Mediator* mediator = nullptr;
public:
    explicit Colleague(Mediator* m = nullptr) : mediator(m) {}
    void setMediator(Mediator* m) { mediator = m; }
    virtual void send(const std::string& msg) const = 0;
    virtual void receive(const std::string& msg) const = 0;
    virtual ~Colleague() = default;
};

// 在 Colleague 完整定义之后再定义具体中介者
class ConcreteMediator : public Mediator {
    Colleague* c1 = nullptr;
    Colleague* c2 = nullptr;
public:
    void setColleagues(Colleague* a, Colleague* b) { c1 = a; c2 = b; }
    void sendMessage(const std::string& msg, const Colleague* sender) const override {
        if (sender == c1 && c2) c2->receive(msg);
        else if (sender == c2 && c1) c1->receive(msg);
    }
};

class ConcreteColleagueA : public Colleague {
public:
    using Colleague::Colleague;
    void send(const std::string& msg) const override {
        if (mediator) mediator->sendMessage(msg, this);
    }
    void receive(const std::string& msg) const override {
        std::cout << "同事 A 收到: " << msg << "\n";
    }
};

class ConcreteColleagueB : public Colleague {
public:
    using Colleague::Colleague;
    void send(const std::string& msg) const override {
        if (mediator) mediator->sendMessage(msg, this);
    }
    void receive(const std::string& msg) const override {
        std::cout << "同事 B 收到: " << msg << "\n";
    }
};

int main() {
    ConcreteMediator mediator;
    ConcreteColleagueA a(&mediator);
    ConcreteColleagueB b(&mediator);
    mediator.setColleagues(&a, &b);
    a.send("Hello B!");
    b.send("Hi A!");
    return 0;
}
```

---

### 16. 访问者模式（Visitor）

- **核心思想**：通过**双重分派（Double Dispatch）**将稳定的数据结构（`Element`）与频繁变化的操作算法（`Visitor`）分离，便于新增操作而不改动元素类（如编译器 AST 遍历与代码生成）。

```cpp
#include <iostream>
#include <memory>
#include <vector>

class ElementA;
class ElementB;

class Visitor {
public:
    virtual void visit(const ElementA&) = 0;
    virtual void visit(const ElementB&) = 0;
    virtual ~Visitor() = default;
};

class Element {
public:
    virtual void accept(Visitor& v) const = 0;
    virtual ~Element() = default;
};

class ElementA : public Element {
public:
    void accept(Visitor& v) const override { v.visit(*this); }
};

class ElementB : public Element {
public:
    void accept(Visitor& v) const override { v.visit(*this); }
};

class ConcreteVisitor : public Visitor {
public:
    void visit(const ElementA&) override { std::cout << "访问者处理 ElementA\n"; }
    void visit(const ElementB&) override { std::cout << "访问者处理 ElementB\n"; }
};

int main() {
    std::vector<std::unique_ptr<Element>> items;
    items.push_back(std::make_unique<ElementA>());
    items.push_back(std::make_unique<ElementB>());
    ConcreteVisitor visitor;
    for (const auto& e : items) e->accept(visitor);
    return 0;
}
```

---

### 17. 状态模式（State）

- **核心思想**：将对象在不同内部状态下的行为封装到独立状态类中，消除庞大的 `if-else` / `switch` 状态分支（如 TCP 状态机、订单流转）。
- **C++ 安全写法**：让 `handle()` 返回下一个新状态交由 `Context` 统一替换，避免状态对象在自身成员函数执行过程中被 `delete this`。

```cpp
#include <iostream>
#include <memory>

class State {
public:
    virtual std::unique_ptr<State> handle() = 0; // 返回下一状态，避免函数体内 delete this
    virtual ~State() = default;
};

class StateB;

class StateA : public State {
public:
    std::unique_ptr<State> handle() override;
};

class StateB : public State {
public:
    std::unique_ptr<State> handle() override {
        std::cout << "状态 B 执行 -> 切回状态 A\n";
        return std::make_unique<StateA>();
    }
};

std::unique_ptr<State> StateA::handle() {
    std::cout << "状态 A 执行 -> 切到状态 B\n";
    return std::make_unique<StateB>();
}

class Context {
    std::unique_ptr<State> current;
public:
    explicit Context(std::unique_ptr<State> init) : current(std::move(init)) {}
    void request() {
        if (current) {
            if (auto next = current->handle()) {
                current = std::move(next);
            }
        }
    }
};

int main() {
    Context ctx(std::make_unique<StateA>());
    ctx.request();
    ctx.request();
    return 0;
}
```

---

### 18. 备忘录模式（Memento）

- **核心思想**：在不破坏对象封装性的前提下捕获并保存内部状态快照，用于撤销/重做（Undo/Redo）或事务回滚。在 C++ 中常通过**私有化 `Memento` 状态接口 + `friend class Originator`** 真正保护封装性。

```cpp
#include <iostream>
#include <memory>
#include <string>

class Originator;

class Memento {
    std::string state;
    explicit Memento(std::string s) : state(std::move(s)) {}
    const std::string& getState() const { return state; }
    friend class Originator; // 仅原发器可读写快照，对外彻底隐藏内部状态
};

class Originator {
    std::string state;
public:
    void setState(std::string s) { state = std::move(s); }
    const std::string& getState() const { return state; }
    std::unique_ptr<Memento> createMemento() const {
        return std::unique_ptr<Memento>(new Memento(state));
    }
    void restore(const Memento& m) { state = m.getState(); }
};

class Caretaker {
    std::unique_ptr<Memento> saved;
public:
    void save(std::unique_ptr<Memento> m) { saved = std::move(m); }
    const Memento* get() const { return saved.get(); }
};

int main() {
    Originator orig;
    Caretaker caretaker;
    orig.setState("State 1");
    caretaker.save(orig.createMemento());
    orig.setState("State 2");
    if (const auto* m = caretaker.get()) orig.restore(*m);
    std::cout << "Restored: " << orig.getState() << "\n"; // State 1
    return 0;
}
```

---

### 19. 策略模式（Strategy）

- **核心思想**：将一系列可互换的算法分别封装成独立策略类，允许在运行期灵活切换算法而不修改调用方代码（在 C++ 中也可直接用 `std::function` / Lambda 或模板策略参数实现）。

```cpp
#include <iostream>

class Strategy {
public:
    virtual void execute() const = 0;
    virtual ~Strategy() = default;
};

class StrategyA : public Strategy {
public:
    void execute() const override { std::cout << "执行策略 A\n"; }
};

class StrategyB : public Strategy {
public:
    void execute() const override { std::cout << "执行策略 B\n"; }
};

class Context {
    const Strategy* strategy = nullptr; // 显式初始化防止野指针
public:
    void setStrategy(const Strategy* s) { strategy = s; }
    void run() const { if (strategy) strategy->execute(); }
};

int main() {
    Context ctx;
    StrategyA a;
    StrategyB b;
    ctx.setStrategy(&a); ctx.run();
    ctx.setStrategy(&b); ctx.run();
    return 0;
}
```

---

### 20. 模板方法模式（Template Method）

- **核心思想**：在基类中定义算法的固定执行骨架，将可变步骤延迟到子类重写（并可提供可选钩子 Hook 方法），实现“好莱坞原则（别调我，我调你）”。

```cpp
#include <iostream>
#include <memory>

class Recipe {
public:
    virtual ~Recipe() = default;
    void cook() const { // 模板方法：固定骨架
        boilWater();
        brew();
        pourInCup();
        if (wantsCondiments()) addCondiments();
    }
protected:
    virtual void brew() const = 0;
    virtual void addCondiments() const = 0;
    virtual bool wantsCondiments() const { return true; } // 钩子方法
private:
    void boilWater() const { std::cout << "烧开水\n"; }
    void pourInCup() const { std::cout << "倒入杯中\n"; }
};

class CoffeeRecipe : public Recipe {
protected:
    void brew() const override { std::cout << "冲泡咖啡\n"; }
    void addCondiments() const override { std::cout << "加糖和牛奶\n"; }
};

int main() {
    std::unique_ptr<Recipe> r = std::make_unique<CoffeeRecipe>();
    r->cook();
    return 0;
}
```

---

### 21. 观察者模式（Observer）

- **核心思想**：定义对象间的一对多依赖，当主题（Subject）状态变化时自动通知所有已注册观察者更新（如事件总线、Qt 信号槽、消息发布-订阅）。工程中常配合 `std::weak_ptr` 存放观察者以防悬空指针。

```cpp
#include <algorithm>
#include <iostream>
#include <vector>

class Observer {
public:
    virtual void update(int state) = 0;
    virtual ~Observer() = default;
};

class Subject {
    std::vector<Observer*> observers;
public:
    void attach(Observer* obs) { observers.push_back(obs); }
    void detach(Observer* obs) {
        observers.erase(std::remove(observers.begin(), observers.end(), obs), observers.end());
    }
    void notify(int state) const {
        for (auto* obs : observers) obs->update(state);
    }
};

class ConcreteObserver : public Observer {
    int id;
public:
    explicit ConcreteObserver(int i) : id(i) {}
    void update(int state) override {
        std::cout << "Observer " << id << " received state=" << state << "\n";
    }
};

int main() {
    Subject subject;
    ConcreteObserver o1(1), o2(2);
    subject.attach(&o1);
    subject.attach(&o2);
    subject.notify(42);
    subject.detach(&o1);
    subject.notify(99);
    return 0;
}
```

---

### 22. 迭代器模式（Iterator）

- **核心思想**：提供统一顺序遍历接口访问聚合容器元素，而无需暴露底层数据结构（C++ STL 迭代器的核心设计哲学）。

```cpp
#include <cstddef>
#include <iostream>
#include <memory>
#include <vector>

template <typename T>
class Iterator {
public:
    virtual bool hasNext() const = 0;
    virtual const T& next() = 0;
    virtual ~Iterator() = default;
};

template <typename T>
class VectorIterator : public Iterator<T> {
    const std::vector<T>& data;
    std::size_t idx = 0;
public:
    explicit VectorIterator(const std::vector<T>& vec) : data(vec) {}
    bool hasNext() const override { return idx < data.size(); }
    const T& next() override { return data[idx++]; }
};

template <typename T>
class Aggregate {
public:
    virtual std::unique_ptr<Iterator<T>> createIterator() const = 0;
    virtual ~Aggregate() = default;
};

template <typename T>
class NumberList : public Aggregate<T> {
    std::vector<T> data;
public:
    void add(const T& v) { data.push_back(v); }
    std::unique_ptr<Iterator<T>> createIterator() const override {
        return std::make_unique<VectorIterator<T>>(data);
    }
};

int main() {
    NumberList<int> list;
    list.add(10); list.add(20); list.add(30);
    auto it = list.createIterator();
    while (it->hasNext()) std::cout << it->next() << " ";
    std::cout << "\n";
    return 0;
}
```

---

### 23. 责任链模式（Chain of Responsibility）

- **核心思想**：将多个处理器串联成链，请求沿链传递直到有节点处理或到达链尾，解耦请求发送者与接收者（如 HTTP 中间件、日志分级过滤、审批流）。

```cpp
#include <iostream>
#include <memory>

class Handler {
protected:
    std::shared_ptr<Handler> next;
public:
    void setNext(std::shared_ptr<Handler> h) { next = std::move(h); }
    virtual void handleRequest(int req) const = 0;
    virtual ~Handler() = default;
};

class LowHandler : public Handler {
public:
    void handleRequest(int req) const override {
        if (req < 10) std::cout << "LowHandler 处理: " << req << "\n";
        else if (next) next->handleRequest(req);
    }
};

class HighHandler : public Handler {
public:
    void handleRequest(int req) const override {
        if (req >= 10) std::cout << "HighHandler 处理: " << req << "\n";
        else if (next) next->handleRequest(req);
    }
};

int main() {
    auto low = std::make_shared<LowHandler>();
    auto high = std::make_shared<HighHandler>();
    low->setNext(high);
    low->handleRequest(5);
    low->handleRequest(25);
    return 0;
}
```

---

### 24. 命令模式（Command）

- **核心思想**：将一次请求封装为独立的命令对象（内部绑定接收者 `Receiver` 与具体操作），从而解耦调用者（`Invoker`）与执行者（`Receiver`），便于实现**任务队列、操作日志、撤销（Undo）与重做（Redo）**。

```cpp
#include <iostream>
#include <memory>
#include <string>

// 接收者：实际执行业务动作
class Receiver {
public:
    void performAction(const std::string& msg) const {
        std::cout << "Receiver 执行动作: " << msg << "\n";
    }
};

// 命令接口
class Command {
public:
    virtual void execute() const = 0;
    virtual ~Command() = default;
};

// 具体命令：绑定 Receiver 与参数
class ConcreteCommand : public Command {
    const Receiver& receiver;
    std::string payload;
public:
    ConcreteCommand(const Receiver& r, std::string msg)
        : receiver(r), payload(std::move(msg)) {}
    void execute() const override {
        receiver.performAction(payload); // 由命令对象委托给接收者执行
    }
};

// 请求者：仅依赖抽象 Command，与 Receiver 完全解耦
class Invoker {
    std::unique_ptr<Command> cmd;
public:
    void setCommand(std::unique_ptr<Command> c) { cmd = std::move(c); }
    void invoke() const { if (cmd) cmd->execute(); }
};

int main() {
    Receiver receiver;
    Invoker invoker;
    invoker.setCommand(std::make_unique<ConcreteCommand>(receiver, "Save Document"));
    invoker.invoke();
    return 0;
}
```

---

