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
