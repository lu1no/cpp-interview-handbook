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
