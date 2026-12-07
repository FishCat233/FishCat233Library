---
created: "2026-12-05"
updated: "2026-12-05"
---
**SBO（Small Buffer Optimization，小缓冲区优化）** 是现代 C++ 标准库与高性能引擎中最经典的零开销优化技巧之一：当数据体积较小时，直接将其存放在对象自身的栈内存缓冲区中，从而彻底省去堆内存分配（`new`/`malloc`）与指针间接寻址的开销。

  

你每天都在用的 `std::string`（特称为 **SSO，Small String Optimization**）、`std::function`、`std::any` 以及 LLVM 的 `SmallVector`，底层全部依赖这一技术。

  

## 底层原理：为什么堆分配这么贵？

以 64 位系统下最传统的 `std::string` 为例，即使只存一个 `"Hello_World"`，对象本身在栈上也要占 **24 字节**（`capacity`、`size`、`ptr` 各占 8 字节），然后再通过 `ptr` 指向堆上动态申请的字符数组：

这种设计在高频创建短对象时会带来三层性能瓶颈：

1. **分配器开销**：每次 `malloc`/`new` 都可能触发锁竞争、空闲链表查找甚至系统调用。
    
2. **缓存局部性极差**：CPU 读到对象后，必须解引用 `ptr` 跳转到另一块不连续的堆地址，极易触发 **L1/L2 Cache Miss**。
    
3. **内存碎片**：大量十几字节的短生命周期堆块会加剧堆碎片化。
    

**SBO 的核心洞察**：既然对象本身在栈上已经占了 24 或 32 字节，当数据很小（例如长度不超过 15 字节）时，根本不需要 `ptr` 和 `capacity`——**直接用 `union` 把这片栈空间复用成字符数组即可**。

主流标准库的 SSO 策略对比如下：

| **标准库实现**           | **sizeof(std::string) (64位)** | **栈内最大字符数（不含 \0）** | **标志位技巧**                    |
| ------------------- | ----------------------------- | ------------------ | ---------------------------- |
| **libstdc++ (GCC)** | 32 字节                         | 15 字节              | `ptr` 指向自身内部缓冲区时即为短模式        |
| **libc++ (Clang)**  | 24 字节                         | 22 字节              | 借用最高/最低 1 个 bit 区分长短模式，压榨到极致 |
| **MSVC STL**        | 32 字节                         | 15 字节              | 判断 `capacity` 是否小于等于 15      |

## 代码示例：手写一个带 SBO 的极简字符串

下面用不到 50 行代码还原 SBO 的核心机制——利用 `union` 共享内存，在阈值内外自动切换存储模式：

```cpp
#include <cstring>
#include <iostream>

class SmallString {
    static constexpr size_t SSO_CAPACITY = 15; // 栈内最多存 15 字符 + '\0'

    size_t size_ = 0;
    union {
        char local_[SSO_CAPACITY + 1]; // 短模式：16 字节栈内缓冲区
        struct {
            char*  ptr;                // 长模式：8 字节堆指针
            size_t capacity;           // 长模式：8 字节堆容量
        } heap_;
    };

    bool is_small() const noexcept { return size_ <= SSO_CAPACITY; }

public:
    SmallString(const char* str) : size_(std::strlen(str)) {
        if (is_small()) {
            // 零堆分配：直接拷贝进对象自身的 union 空间
            std::memcpy(local_, str, size_ + 1);
        } else {
            heap_.capacity = size_;
            heap_.ptr = new char[size_ + 1];
            std::memcpy(heap_.ptr, str, size_ + 1);
        }
    }

    ~SmallString() {
        if (!is_small()) {
            delete[] heap_.ptr; // 仅在长模式下释放堆内存
        }
    }

    const char* c_str() const noexcept {
        return is_small() ? local_ : heap_.ptr;
    }
};

int main() {
    SmallString s1("Hello, SBO!");                 // 11 字节：纯栈存储，0 次 new
    SmallString s2("This string exceeds 15 bytes"); // 28 字节：自动切换为堆存储
    std::cout << sizeof(SmallString) << " bytes\n"; // 仅 24 字节（size_ + union）
}
```

如果把 `char local_[]` 换成 `alignas(max_align_t) std::byte storage_[N]` 并配合 **Placement `new`**，这套模式就能泛化到任意类型——这正是 `std::function`（存储小 Lambda 捕获列表）和 `std::any` 的底层写法。

## 工程权衡与隐蔽陷阱

SBO 虽然极大提升了小对象性能，但也带来了两个容易被忽视的代价：

1. **`std::move` 不再总是 $O(1)$**：
    
    - 堆模式下，移动构造只需拷贝一个指针并将原指针置空（$O(1)$）。
        
    - 栈模式下，数据直接嵌在对象内部，移动构造必须把 `local_` 里的字节**逐一拷贝**过去，而且**原本指向内部字符的指针或迭代器会全部失效**。
        
2. **对象体积膨胀**：
    
    - 如果你在 `std::vector` 里存了 100 万个对象，且绝大多数都是大对象，SBO 预留的栈内缓冲区（比如 32 或 64 字节）反而会白白浪费内存、降低缓存密度。因此缓冲区的大小必须结合业务的**长度分布统计**来定，不能盲目调大。