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
