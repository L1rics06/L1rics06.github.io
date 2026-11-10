---
title: "How to write the perfect function"
description: "从 Logan Smith 的《How to write the perfect function》演讲聊到 Casey Muratori 的《Clean Code, Horrible Performance》檄文：函数的诚实性、签名设计与单一抽象层级，以及 clean code 骂战背后真正的分歧点。"
date: 2026-11-10
tags:
  - 笔记
  - 编程
  - Clean Code
---

## 写在之前话

这篇文章的大部分内容是由AI生成的，原因是本人之前看到了这样一个视频，[How to write the prefect function](https://www.bilibili.com/video/BV1sv8B6ZEkB)，我感觉很有意思，下去让ai调查了一下相关的内容，结果一看还是`clean code`的骂战历史。于是让ai总结了一下这篇文章。

## intro

最近看了两份挺有意思的材料，看完发现它俩居然是在打架的。

一边是 Logan Smith 的演讲 [How to write the perfect function](https://www.youtube.com/watch?v=2OMRWPOSw9s)，兴致勃勃地讲怎么写出"完美的函数"：怎么分类、怎么设计签名、怎么组织函数体。另一边是 Casey Muratori（就是 Handmade Hero 那位）那篇著名的檄文 [《"Clean" Code, Horrible Performance》](https://www.computerenhance.com/p/clean-code-horrible-performance)，直接开炮说这些"整洁"的写法让代码慢了 10 到 15 倍。

更有意思的是，Logan Smith 在演讲里还正面引用了 Uncle Bob 的单一职责原则——而 Uncle Bob 正是 Muratori 骂的那本《Clean Code》的作者。后来 Uncle Bob 本人还下场跟 Muratori 隔空对线了一轮。

所以这篇就把这三方的说法摊开来看看。看到最后你会发现，他们其实没有看起来那么针锋相对。

## 一、Logan Smith：函数是给人脑用的工具

这个演讲的出发点很朴素：CPU 根本不知道什么是函数，它只会执行指令流加跳转。函数是编译器费尽力气"伪造"出来的抽象。既然是人造的东西，那评价标准就应该围绕人——**人脑 hold 不住复杂系统，函数是用来切分复杂性的**。

他讲了很多，我觉得最值得记住的是三件事。

### 1. 诚实的函数，不诚实的函数

传统上我们把函数分成"纯"和"不纯"。但他觉得这个分法不好用：原地排序的 `sort` 明明改了输入，却确定、可测试；`get_time()` 什么都没改，却依赖外部状态，要预测返回值得去看手表而不是看代码。

所以他换了个分法，叫**诚实（honest）**：一个函数是诚实的，当且仅当它**只通过函数签名和外界打交道**。不偷偷读全局变量、不搞隐藏依赖，调用者通过构造参数就能完全控制它的行为。

他举的例子是随机数，特别有共鸣，因为我真写过这种代码：

```cpp
// 不诚实：签名里看不到，但偷偷依赖了全局状态
void populate(int count) {
    std::srand(std::time(nullptr));
    for (int i = 0; i < count; ++i) {
        particles.push_back(Particle{rand() % W, rand() % H /*, ...*/});
    }
}
```

这段代码的问题不是"跑不跑得对"，而是它跟整个程序里所有用全局随机数的地方**隐式地拴在了一起**：别的线程推进了 RNG、同事重构时删了 seed、QA 想复现一个随机相关的 bug——全都无从下手。

改成诚实的版本，只需要把依赖亮在签名上：

```cpp
// 诚实：随机性从哪来，签名说了算
void populate(std::mt19937& rng, int count) {
    for (int i = 0; i < count; ++i) {
        particles.push_back(Particle{rng() % W, rng() % H /*, ...*/});
    }
}

// 调用方获得决定权：
std::mt19937 a(std::random_device{}()); // 每次不一样
std::mt19937 b(42);                     // 固定种子：可测试、可调试、可复现
```

他还有个很妙的观察：**不诚实是会传染的**。诚实的函数没法调用不诚实的函数，否则自己也不诚实了。所以诚实函数只能活在调用树的叶子上，不诚实的部分会被一路顶到根上。这给出的架构建议就是：核心逻辑全部用诚实函数写，IO、时间、随机这些"不干净"的东西，在尽可能高的层级一次性注入。

PRNG 本身的设计就是这么干的，整个机制从状态到输出全都是确定性的，唯一的"随机"来自种子——而种子是从"外面"拿的。坏例子不是 PRNG，是全局变量。

### 2. 签名要对调用者有同理心

几个很实用的点：

- 六个参数外加一个神秘的尾部 `bool`，没人知道那是什么。要么打包成参数结构体，要么上强类型。
- 函数只打算循环一下，就别要求 `vector<int>`——栈上数组、第三方容器凭什么不配？收个 `span` 甚至只要"可迭代"就行。**别索要超出你实际需要的保证**。
- 反过来，真的需要强保证就直说。比如有个函数要求调用前必须持有锁，以前靠注释："// 调用前必须 lock"。让加锁函数返回一个空类型的"回执"，目标函数必须拿着它才能调用，忘锁直接编译不过：

```cpp
struct HandStamp { explicit HandStamp(std::unique_lock<std::mutex>&) {} };

// 注释约定 -> 类型强制
Data read_guarded(const Store& s, HandStamp); // 没锁就调不了
```

- 还有个我很喜欢的招：遇到还没想清楚的部分，**先调用一个你希望存在的函数**，把当前思路写完，细节以后再填。函数调用不只是空间上的抽象，也是时间上的抽象。

### 3. 黄金法则：函数体的每一行都在同一个抽象层级

这是整场演讲的核心。他的说法是：写函数就是搭砖，砖是已经存在的低层函数。如果发现自己在函数里"凑近某块砖、抠几下、再退回来"，那这里应该是一次函数调用。

他给了一个很实用的坏味道检测器：**函数体里出现分段注释，基本就是混层级了**。

```cpp
bool asset_has_type(std::string_view name, AssetType type) {
    // 先把名字转小写
    std::string lower;
    for (char c : name)
        lower += (c >= 'A' && c <= 'Z') ? char(c - 'A' + 'a') : c; // 贴着砖抠
    // 二分查找
    /* 手写 lower_bound，他检查了无数遍，录配音时还是发现了 bug */
    if (!found) std::exit(1); // ??
    // 检查类型
    return it->type == type;
}
```

转换小写是字符级别的操作，二分查找是算法级别的操作，检查类型是业务级别的操作——三种砖在同一个函数里被拆开了。顺带一提，他在演讲里坦白那段二分查找自己检查了无数遍还是有 bug，这恰好证明了观点：算法应该是封装好、测过一次的砖，而不是每次在业务代码里打开发动机盖现写。

重构完是什么样？先转小写抽成 `name_to_lower`，查找用 `std::lower_bound`，最后再意识到：小写化 + 二分查找，这俩其实在手工维护一个"大小写不敏感的有序表"——那就干脆封装成 `CaseInsensitiveMap`。最后顶层干净得有点好笑：

```cpp
bool asset_has_type(std::string_view name, AssetType type) {
    const Asset* a = assets.find_ci(name);
    return a != nullptr && a->type == type;
}
```

他原话是："我不知道你怎么想，但我希望我所有的代码都长这样。"

好，讲完这一边。听起来非常有道理对吧？现在轮到 Muratori 上场掀桌子了。

## 二、Muratori：你们引以为傲的整洁，代价是十几年硬件进步

他那篇文章的实验设计很简单，用的正是 Uncle Bob 在《Clean Code》里教学用的经典例子：一堆形状，求总面积。

**"整洁"版本**——用多态，每个形状一个类，各覆写虚函数 `Area()`：

```cpp
struct shape_base { virtual f32 Area() = 0; };

struct square : shape_base {
    f32 W, H;  f32 Area() override { return W * H; }
};
struct triangle : shape_base {
    f32 W, H;  f32 Area() override { return 0.5f * W * H; }
};
struct circle : shape_base {
    f32 W, H;  f32 Area() override { return 0.5f * Pi * W * H; }
};

f32 TotalArea(shape_base** Shapes, u32 Count) {
    f32 Accum = 0.f;
    for (u32 i = 0; i < Count; ++i)
        Accum += Shapes[i]->Area();   // 虚调用 + 指针跳转
    return Accum;
}
```

这践行了"用多态代替 switch"的教诲。然后他换成了教科书上不齿的写法——扁平结构体加 `switch`：

```cpp
f32 TotalArea(shape* Shapes, u32 Count) {
    f32 Accum = 0.f;
    for (u32 i = 0; i < Count; ++i) {
        switch (Shapes[i].Type) {
            case Shape_square:   Accum += Shapes[i].W * Shapes[i].H; break;
            case Shape_triangle: Accum += 0.5f * Shapes[i].W * Shapes[i].H; break;
            case Shape_circle:   Accum += 0.5f * Pi * Shapes[i].W * Shapes[i].H; break;
            // ...
        }
    }
    return Accum;
}
```

第三步才是全文最漂亮的一击。盯着 switch 看——**四种形状的面积公式，其实全都是 `系数 × W × H`**。那 switch 也不用要了：

```cpp
f32 const CTable[] = {1.f, 1.f, 0.5f, 0.5f * Pi};  // square/rect/triangle/circle

f32 TotalArea(shape* Shapes, u32 Count) {
    f32 Accum = 0.f;
    for (u32 i = 0; i < Count; ++i)
        Accum += CTable[Shapes[i].Type] * Shapes[i].W * Shapes[i].H;
    return Accum;
}
```

数据呢（每个形状的耗时，取自他原文的测量）：

| 版本 | cycles/shape | 相对速度 |
|---|---|---|
| 多态 + 虚函数（"整洁"） | ~35 | 基准 |
| switch | ~24 | 快 1.5 倍 |
| 查表 | ~3 | 快 **10 倍** |
| 后续 AVX 向量化版 | — | 快 **20–25 倍** |

1.5 倍是什么概念？他说相当于把 iPhone 14 Pro Max 降级成 iPhone 11 Pro Max，三年的硬件进化直接蒸发。10–15 倍则约等于 CPU 倒退十二年。他的结论很直接：教科书里那几条结构性规则，"一条值得想想，四条最好别碰"，而且他指责这些写法正是如今软件卡成那样的元凶之一。

注意一个细节：多态版本的类层次把一个**跨类型的模式**（系数×W×H）撕碎进了四个文件，你必须打开四个类的实现才能"看见"这个规律；而最后的查表版，整个模式就摆在一行代码和一张表里，**人一眼能看见，编译器也能看见**——AVX 那 25 倍的提速，恰恰是编译器（和人）能同时看全整个循环才可能做到的。

## 三、两边打起来了吗？

文章一出，HN 七百多分吵翻了。后来 Uncle Bob 下场，两人在 GitHub 上留了一轮公开的问答记录（[cleancodeqa.md](https://github.com/unclebob/cmuratori-discussion/blob/main/cleancodeqa.md)）。吵了一圈之后，旁观者基本达成共识：他俩其实是在**鸡同鸭讲**。Muratori 的主场是游戏引擎和系统编程，热点路径上 cycle 就是钱；Uncle Bob 写的是企业软件方法论，那里瓶颈在需求变更和人的理解成本。后来 Bradford Hovinen 写了篇[像样的反驳](https://hovinen.me/blog/2024/04/08/clean-code-horrible-performance-so-what)，还认真算了笔账：一小时约 100 美元的优化工作，如果只省下 250 个 cycle，这代码得跑 36 万亿次才能回本——按每秒一千次调用，要跑一千多年。他的核心论点是：clean code 的本质不是那几条教条，而是**降低阅读者的额外认知负荷**，而这件事几乎总是稳赚不赔。



但我总觉得这个和稀泥的结论浪费了什么。回头把两份材料放在一起看，会发现一个更有意思的东西。

## 四、他们骂的其实是同一种代码

再看一眼 Muratori 那个例子：多态版本到底错在哪？

**它提供的抽象和问题的结构不匹配。** `shape_base` 的接口假装"每种形状的面积是彼此独立的知识"，于是规律被切碎、藏进了四个虚函数里。而问题真正的结构是"四个系数而已"。这不只是慢，这也是**坏抽象**——你为隔离变化付出的间接成本，买到的是对问题更差的视角。

现在用 Logan Smith 的尺子量一下查表版本：`TotalArea(shape*, u32)`，所有输入走签名，输出走返回值，无全局状态，行为完全由参数决定——这是一个**诚实函数**。再量层级：整个函数体一行，贴着问题本身的抽象层级，没有任何"凑近砖抠几下"的环节。甚至可以说，Muratori 的整个优化过程，就是一次 Logan Smith 式的重构：他发现 switch 里四个分支其实是同一块砖，于是把它抽出来做成了一张表——只不过他抽出的砖是**数据**而不是函数调用。

反过来看 Logan Smith 那个资源管理器的重构：从手写小写循环 + 手写二分查找，最后落到 `CaseInsensitiveMap`——他抽出来的也是数据结构。两条路殊途同归：**先看清问题真正的结构，再用签名诚实地表达它**。

这么一想，Hoviren 那句"降低认知负荷"和 Logan Smith 的"局部推理"也是同一件事的两种说法：读者（和编译器！）不需要离开眼前这段代码，就能对它的行为有把握。Muratori 的暴论真正的价值，是把"读者"的范围扩到了编译器——抽象不仅对人隐藏细节，也对优化器隐藏细节；当被隐藏的东西恰好不是问题的本质结构时，你就在同时给人和机器交"理解税"。

所以我的读法是：

- **他们共同反对的**：不匹配问题结构的抽象。为了"整洁"而拆出来的虚函数、为了"复用"而提前织出的间接层、教条驱动的接口隔离。这种代码人和编译器都得绕着走。
- **他们真正分歧的**：性能敏感度。这决定了当你拿不准时，该往哪边偏。业务代码里，一行的可读性差价几乎永远是赚的；引擎热点里，一次指针追逐几乎永远是亏的。这个判断没法外包给任何一方，得自己对自己的代码负责。

## 五、总结就是

1. **先问依赖，再写代码**。全局状态、隐藏输入，能亮在签名上就亮在签名上。诚实性会传染，所以从叶子开始就要守规矩。
2. **让类型替你说话**。NormalizedVec3、HandStamp 这种"薄类型"把契约从注释搬进编译器，比任何文档都可靠。
3. **用"分段注释"当雷达**。函数体一旦开始分区，大概率是抽象层级混了，该抽砖了。
4. **教条是别人的经验，结构才是你的问题**。"用多态代替 switch"在类型确实要各自演化时是好建议，在四个公式只差一个系数时就是买椟还珠。规则服务于对问题结构的看见，而不是反过来。
5. **热点路径是特权的**。被 profiler 点名的代码有权长得"丑"——但它依然可以是诚实的、单层级的。Muratori 最快的版本同时也是最"干净"的版本，这不是巧合。


## 参考

- [How to write the perfect function — Logan Smith（YouTube）](https://www.youtube.com/watch?v=2OMRWPOSw9s)（[B站搬运](https://www.bilibili.com/video/BV1sv8B6ZEkB/)）
- [《"Clean" Code, Horrible Performance》— Casey Muratori](https://www.computerenhance.com/p/clean-code-horrible-performance)
- [Uncle Bob 与 Muratori 的公开问答记录](https://github.com/unclebob/cmuratori-discussion/blob/main/cleancodeqa.md)
- [Clean Code, Horrible Performance. So what? — Bradford Hovinen](https://hovinen.me/blog/2024/04/08/clean-code-horrible-performance-so-what)
- [HN 讨论串](https://news.ycombinator.com/item?id=34966137)
