---
tags: [java, threadlocal, thread, memory-leak, weakreference, android]
difficulty: S
frequency: high
---

# ThreadLocal 原理与内存泄漏

## 问题

"ThreadLocal 是怎么做到每个线程一份数据的？数据到底存在哪个对象里？`ThreadLocalMap` 的结构是什么？key 为什么是弱引用？既然是弱引用为什么还会内存泄漏？Android 里 Looper 为什么要用 ThreadLocal？线程池里用有什么坑？"

## 核心答案（30 秒版本）

**数据不存在 ThreadLocal 里，存在 Thread 对象里**。每个 `Thread` 有两个懒创建的字段 `threadLocals` / `inheritableThreadLocals`（类型都是 `ThreadLocal.ThreadLocalMap`）；Map 的 key 是**全局共享的那个 ThreadLocal 实例**（弱引用），value 才是各线程自己的值。所以 `get()` 就是「拿当前线程 → 拿它的 Map → 用 this 作 key 查 value」。

`ThreadLocalMap` 是**数组 + 开放地址线性探测**，不是 HashMap 的链表/红黑树；`Entry extends WeakReference<ThreadLocal<?>>`，但 `value` 是**强引用**。key 被 GC 后变成 `key=null` 的陈旧 Entry，只要线程还活着且不再触发 `get/set/remove` 的清理逻辑，value 就一直回收不了——这就是泄漏。修法只有一个：**`try { ... } finally { tl.remove(); }`**。

Android 里 `Looper.prepare()` 和 `Choreographer.getInstance()` 都靠 ThreadLocal 做「每线程单例」，但这两个是 `static final` + 跟随进程生命周期，属于**不需要也不应该 remove** 的例外。

## 深入解析

### 知识图（图片版）

> 下面 6 张图覆盖本文全部主干（图 5 澄清「同一个 key」，图 6 专讲数据结构）。图片在 `06-并发与协程/_images/`，
> PNG 为 2 倍分辨率（可直接看），同名 SVG 是矢量源文件（可无损缩放 / 修改文字）。

**图 1 · 知识地图：五个维度一图通（数据归属 / API / 结构 / 泄漏 / Android 实战）**

![ThreadLocal 知识地图](_images/threadlocal-01-knowledge-map.png)

**图 2 · 数据归属与 get/set/remove：数据到底存在哪里**

![数据归属与核心 API](_images/threadlocal-02-ownership-api.png)

**图 3 · ThreadLocalMap 内部结构：开放地址、弱 key 强 value 与惰性清理**

![ThreadLocalMap 内部结构](_images/threadlocal-03-map-structure.png)

**图 4 · 内存泄漏引用链、两类泄漏与唯一正确写法**

![内存泄漏与修复](_images/threadlocal-04-leak-and-fix.png)

**图 5 · 概念澄清：同一个 key，为什么每个线程取出的值不一样**

![同一个 key 为什么取出不同值](_images/threadlocal-05-same-key.png)

**图 6 · 数据结构：四层归属 + `Entry[]` 数组 + 环形线性探测**（对应下文第 3 节）

![ThreadLocalMap 数据结构](_images/threadlocal-06-data-structure.png)

### 原理层（源码级）

> 下文源码均来自本机 `~/Library/Android/sdk/sources/android-35/java/lang/ThreadLocal.java` 与 `Thread.java`（Android 的实现基于 OpenJDK，仅有个别 `Android-changed` 标注）。

**1. 数据到底存在哪：一句话破除「副本」误解**

最常见的错误说法是「ThreadLocal 内部维护一个 `Map<Thread, T>`，为每个线程复制一份变量」。源码里恰恰相反：

```java
// Thread.java —— Map 挂在线程身上，懒创建
/* ThreadLocal values pertaining to this thread. This map is maintained
 * by the ThreadLocal class. */
ThreadLocal.ThreadLocalMap threadLocals = null;

/* InheritableThreadLocal values pertaining to this thread. */
ThreadLocal.ThreadLocalMap inheritableThreadLocals = null;
```

```
                    ┌──────────────────────────────────────────┐
static final        │ ThreadLocal<Looper> sThreadLocal         │ ← 全局唯一，所有线程共享
ThreadLocal 对象 ───└──────────────────────────────────────────┘
                              │ 作为 key（弱引用）
        ┌─────────────────────┼─────────────────────┐
        ▼                     ▼                     ▼
  Thread A                Thread B              Thread C
  threadLocals            threadLocals          threadLocals
  [key → Looper_A]        [key → Looper_B]      [key → null/无]
        ▲                     ▲
   各自独立的 Map，互不干扰；key 是同一个对象
```

| 归属 | 内容 |
|---|---|
| `ThreadLocal` 实例 | 只有一个，通常 `static final`；提供 hash 值当 key |
| `Thread` 实例 | 持有自己的 `ThreadLocalMap`（最多 2 个：普通 + 可继承） |
| `ThreadLocalMap.Entry` | key = 弱引用指向 ThreadLocal；value = 强引用指向该线程的值 |

所以「一个 ThreadLocal 在 N 个线程里有 N 份 value，但只有 1 个 key 对象」。线程结束后它的整个 Map 会被回收，这也是 ThreadLocal 不需要加锁的原因：**根本没有共享写**。

**★ 为什么「同一个 key」能取出不同的值（最容易卡住的点）**

先看两行模型对比，区别只在「Map 挂在谁身上」：

```java
// ❌ 直觉（错的）：以为 ThreadLocal 内部有 Map<Thread, T>
tl.map.get(Thread.currentThread());            // 1 张 Map，key = 线程
                                               // → 于是才会觉得「同一个 key 只能取一个值」

// ✅ 源码（对的）：Map 挂在 Thread 身上
Thread.currentThread().threadLocals.get(tl);  // N 张 Map，key = tl 本身
                                               // → 每张表里都贴着同一把 key，各查各的
```

**key 不是用来区分线程的**，它区分的是「这是哪个变量」；区分线程的是 `get()` 的第一行 `Thread.currentThread()`：

| 步骤 | 代码 | 决定了什么 |
|---|---|---|
| ① 选柜子 | `Thread t = Thread.currentThread()` | 打开**哪个线程**的 Map |
| ② 拿表 | `ThreadLocalMap map = getMap(t)` | 就是 `t.threadLocals` |
| ③ 找格子 | `Entry e = map.getEntry(this)` | 在这张表里取**哪个变量**的值 |

**更衣柜类比**：每个员工一个柜子（Thread），全公司只印了一种标签「Looper 格」（`static final sThreadLocal`）。员工 A 开自己的柜，标签下面放自己的 Looper；员工 B 开自己的柜，同一款标签下面放自己的 Looper。标签一样、柜子不同 → 东西不同。「刷哪个柜子」由当前线程决定，不由标签决定。

**那 `sThreadLocal` 本身是同一个东西吗？——是，而且是必须的。**

`static` 让字段属于 `Looper` 类而不是某个对象，`final` 让引用不再变，类加载时只 `new` 一次 → **整个进程只有这一个 ThreadLocal 对象**，所有线程用的 key 是同一个引用。可以自己验证：

```kotlin
val TL = ThreadLocal<String>()   // 顶层声明，等价于 static final 的效果

fun probe(tag: String) {
    Log.d("TL", "$tag key = ${System.identityHashCode(TL)}")         // 各线程打印相同
    Log.d("TL", "$tag value = ${System.identityHashCode(TL.get())}")  // 各线程不同
}
```

别把三个东西混了：

| 名字 | 是什么 | 全局唯一？ |
|---|---|---|
| `sThreadLocal` | ThreadLocal 对象（标签） | ✅ 进程唯一，所有线程共用 |
| `Looper.myLooper()` = `sThreadLocal.get()` | 当前线程自己的 Looper 实例 | ❌ 每线程一份 |
| `Looper.sMainLooper` | 主线程 Looper 的静态引用（不是 ThreadLocal） | ✅ 进程唯一 |

三个必然的追问：

- **为什么必须 `static final`？** 标签就是「变量名」。在线程 B 里 `new` 一个新的 ThreadLocal，等于换了款标签，用旧标签去翻它的柜子自然翻不到；每次 `new` 都是不同标签，也就取不到彼此的值——这正好反证了 Framework 为什么要共享同一个对象。
- **同一线程里有两个 ThreadLocal 怎么办？** 主线程柜子里同时贴着「Looper 格」和「Choreographer 格」：`Choreographer.sThreadInstance` 是**另一个** ThreadLocal 对象，和 `sThreadLocal` 不是同一个，两者 `threadLocalHashCode` 不同，落在这张 Map 的不同 slot。所以 key 是在**单个线程的 Map 内**区分变量，不是区分线程。
- **不同类加载器呢？** 若同一个类被不同 ClassLoader 各自加载，`static` 字段也会各有一份，key 就不再是同一个——Android 应用一般不涉及，但这是「进程唯一」的准确边界。

一句话：**Thread 决定柜子，ThreadLocal 决定格子；同一个 key 在每个柜子里各有一格。** 配图见上方图 5。

**2. get / set / remove 三个方法（原文节选）**

```java
// ThreadLocal.java
public T get() {
    Thread t = Thread.currentThread();
    ThreadLocalMap map = getMap(t);              // → t.threadLocals
    if (map != null) {
        ThreadLocalMap.Entry e = map.getEntry(this);
        if (e != null) return (T) e.value;
    }
    return setInitialValue();                   // 首次 get：initialValue() 默认返回 null
}

public void set(T value) {
    Thread t = Thread.currentThread();
    ThreadLocalMap map = getMap(t);
    if (map != null) map.set(this, value);
    else createMap(t, value);                   // 懒创建 Map
}

public void remove() {
    ThreadLocalMap m = getMap(Thread.currentThread());
    if (m != null) m.remove(this);
}

ThreadLocalMap getMap(Thread t) { return t.threadLocals; }   // InheritableThreadLocal 重写此方法
```

要点：
- `get()` 找不到就走 `setInitialValue()` → 调用可重写的 `initialValue()`（**默认 `null`**），并把结果写回 Map；`withInitial(Supplier)` 只是给 `initialValue()` 换了个实现。
- `remove()` 之后再次 `get()` 会**重新触发 `initialValue()`**，不是抛异常，也不是永久删除。
- `InheritableThreadLocal` 只重写了 `getMap()` / `createMap()`，把目标换成 `inheritableThreadLocals`，其余逻辑完全复用。

**3. 数据结构：一张 `Entry[]` 数组（开放地址线性探测表）**

> **一句话回答**：`ThreadLocalMap` 里**只有一个 `Entry[] table` 数组**——没有链表、没有红黑树、没有桶。冲突时沿数组环形往后找空位。官方类注释原话就是 *"per-thread **linear-probe** hash map"*。

**3.1 先分清四层归属（这块最容易乱）**

```
Thread  ──持有──>  ThreadLocalMap  ──持有──>  Entry[] table  ──元素──>  Entry
                                                                      ├─ key   : 弱引用 → ThreadLocal 实例
                                                                      └─ value : 强引用 → 这个线程自己的值
```

| 层 | 类型 | 数量 | 说明 |
|---|---|---|---|
| ① 线程 | `Thread` | 每线程 1 个 | 有两个字段 `threadLocals` / `inheritableThreadLocals`，初始都是 `null`，首次 `set()` 才懒创建 |
| ② 表 | `ThreadLocal.ThreadLocalMap` | 每线程最多 2 张 | 只是「数组的包装 + 维护逻辑」，**不是** `java.util.Map`，没有 `put/get` 那套接口 |
| ③ 数组 | `Entry[] table` | 每张表 1 个 | ★ **唯一的数据结构**；长度恒为 2 的幂，初始 16 |
| ④ 元素 | `ThreadLocalMap.Entry` | 该线程用到的每个 ThreadLocal 变量 1 个 | 自身继承 `WeakReference` 充当弱 key，`value` 是强引用 |

**3.2 物理结构（以下代码全部属于 `ThreadLocalMap`）**

```java
static class ThreadLocalMap {
    static class Entry extends WeakReference<ThreadLocal<?>> {   // ★ Entry 本身就是那条弱引用
        Object value;                                            // ★ 强引用
        Entry(ThreadLocal<?> k, Object v) { super(k); value = v; }
    }

    private static final int INITIAL_CAPACITY = 16;   // 必须是 2 的幂
    private Entry[] table;                             // 唯一的数据结构
    private int size = 0;
    private int threshold;                             // setThreshold(len) → len * 2 / 3
}
```

> 两个细节：① `Entry` **没有单独的 `key` 字段**，它继承的 `WeakReference` 就是 key，取 key 用 `e.get()`（Android 改用 `e.refersTo(k)`）；② `table[i] == null` 是**空位**（查找到此终止），`e.refersTo(null)` 是**陈旧位**（key 已被 GC，等待清理）——含义完全不同。

**3.3 寻址：hash 从哪来、冲突怎么办**

hash **不在 Map 里算**，而在外层 `ThreadLocal` 类中：每个 ThreadLocal 实例创建时领一个终身不变的编号。

```java
// ⚠️ 这三行位于 ThreadLocal 类，不在 ThreadLocalMap 内（旧版笔记把它们贴在一起，容易误读归属）
private final int threadLocalHashCode = nextHashCode();
private static final int HASH_INCREMENT = 0x61c88647;          // ≈ 2^32 / φ，黄金比例散列
private static int nextHashCode() { return nextHashCode.getAndAdd(HASH_INCREMENT); }
```

落位与查找都只有三步：

| 步骤 | 代码 | 含义 |
|---|---|---|
| ① 算下标 | `i = key.threadLocalHashCode & (len - 1)` | 长度是 2 的幂，取与 == 取模 |
| ② 看命中 | `e = table[i]`；`e != null && e.refersTo(key)` 就返回 | 命中即返回；`table[i] == null` 说明不存在 |
| ③ 冲突往后探 | `i = nextIndex(i, len)`，即 `(i+1 < len) ? i+1 : 0` | **环形 +1**，直到命中或遇 null |

```
slot:  [ 3 ][ 4 ][ 5 ][ 6 ][ 7 ]
                    ↑
TL_B 已占 5，TL_A 的 hash 也落在 5 → 试 6 → 空 → 存入 6
查 TL_A 时同样从 5 起往后探，所以能在 6 找回
```

> ⚠️ 探测链靠「连续非空」串起来，所以删除时**不能只把某个槽置 null**（会截断后面的链，导致后续项查不到）——这正是 `expungeStaleEntry()` 必须把后续正常项**重新散列**的原因。

`0x61c88647` 让连续创建的 ThreadLocal 编号在 2 的幂数组里均匀铺开，把线性探测的聚集压到最低。

**3.4 为什么不用 HashMap**

| | ThreadLocalMap | HashMap |
|---|---|---|
| 底层容器 | 单个 `Entry[]` 数组 | `Node[]` 数组 + 链表 / 红黑树 |
| 冲突解决 | **开放地址线性探测**（环形 +1 找空位） | 拉链，链长 ≥ 8 转红黑树 |
| key | 固定 `ThreadLocal<?>`，且**弱引用** | 任意对象，强引用 |
| hash | 实例创建时自增分配 `0x61c88647`，`& (len-1)` | `key.hashCode()` 再扰动，`& (n-1)` |
| 阈值 / 扩容 | `len * 2/3`；`rehash()` 先清陈旧项，仍 `size >= threshold - threshold/4` 才 `resize()` 翻倍 | `0.75`，超了直接翻倍 |
| 清理 | `get/set/remove/rehash` 顺带惰性清 `key=null` 的陈旧项 | 无此概念 |

理由：key 类型固定、hash 分布均匀、单线程里的 ThreadLocal 通常只有个位数——**数组比链表更省内存、CPU 缓存更友好**；而弱引用 key 需要「边扫描边清理」，开放地址正好顺路做掉。

**3.5 惰性清理（属于维护逻辑，不是数据结构本身）**

查找/写入碰到陈旧槽位时会顺路清理，入口共 4 个：`getEntryAfterMiss()`、`replaceStaleEntry()`、`cleanSomeSlots()`、`expungeStaleEntries()`。核心两段：

```java
private Entry getEntryAfterMiss(ThreadLocal<?> key, int i, Entry e) {
    while (e != null) {
        if (e.refersTo(key)) return e;
        if (e.refersTo(null)) expungeStaleEntry(i);   // 清理陈旧 Entry 并重新散列后续项
        else i = nextIndex(i, len);
        e = tab[i];
    }
    return null;
}

private int expungeStaleEntry(int staleSlot) {
    tab[staleSlot].value = null;     // ★ 真正断开 value 强引用的是这一行
    tab[staleSlot] = null;
    size--;
    ...  // 继续向后扫描，直到遇到 null；期间把其它陈旧项一并清掉、正常项重新散列
}
```

`expungeStaleEntry()` 干两件事：`tab[staleSlot].value = null` **真正断开 value 的强引用**，然后向后扫描到第一个 `null`，把途中其余陈旧项一并清掉、正常项按 `h = k.threadLocalHashCode & (len-1)` 重新落位（防止探测链断裂）。

| 触发时机 | 调用链 |
|---|---|
| `get()` 未命中 | `getEntry()` → `getEntryAfterMiss()` → `expungeStaleEntry()` |
| `set()` 写入 | `set()` 碰陈旧位 → `replaceStaleEntry()`；写完后 `cleanSomeSlots()` 对数级抽样扫描 |
| `remove()` | `e.clear()` → `expungeStaleEntry()` |
| 达到阈值 | `rehash()` → `expungeStaleEntries()` 全表扫描 → 必要时 `resize()` |

> Android 分支用 `Reference.refersTo()` 代替 `e.get() == key`（源码标了 `Android-changed: Use refersTo()`），语义等价，但不会把弱引用临时「复活」成强引用。

**结论：JDK 自带惰性清理，但它依赖「之后还有人调用这个 ThreadLocal 的方法」——线程池里的长命线程如果再也不碰这个 ThreadLocal，陈旧 Entry 就一直挂着 → 这就是下一节的泄漏。**

**4. 内存泄漏：完整引用链与两个必要条件**

```
Thread（线程池核心线程 / 主线程 Looper，长期存活）
  └─ threadLocals : ThreadLocalMap（强）
       └─ table[i] : Entry（强）
            ├─ key   : WeakReference → ThreadLocal 实例  ✗ GC 后变 null
            └─ value : Object（强）  ← Activity / Bitmap / 大集合 … 一直回收不掉
```

触发链式反应只需两步：

1. **ThreadLocal 实例没有强引用了**（局部变量、临时 new、反射动态创建、类加载器卸载）→ 下次 GC 时弱引用 key 被清空，变成 `key = null` 的 stale entry；
2. **线程一直不死，且之后不再调用 `get()` / `set()` / `remove()`** → 惰性清理没机会跑，value 的强引用链一直挂着。

这就是为什么 **线程池 + 主线程 Looper 是重灾区**，而普通短命子线程几乎不出事（线程结束整个 Map 一起回收）。

必须区分两种常被混为一谈的「泄漏」：

| 类型 | key 状态 | 是否依赖 remove() | 说明 |
|---|---|---|---|
| 陈旧 Entry 泄漏 | `key == null` | 靠 remove/get/set 触发清理 | 教材里讲的那一种，本质是「没机会清理」 |
| 逻辑泄漏 / 值常驻 | key 仍活着（常是 `static final`） | **必须 remove()** | value 是 Activity/大对象，线程长期存活就一直占着内存；自动清理帮不上忙，因为 Entry 根本不 stale |

所以严谨说法是：**弱引用不是泄漏的原因，恰恰是为了让 ThreadLocal 对象本身能被回收；泄漏的根因是「长生命周期线程 + 未 remove」**。

```kotlin
// working：唯一正确姿势（尤其线程池里）
private val TL = ThreadLocal<BigObject>()

fun doWork() {
    TL.set(BigObject())
    try {
        // ... 业务逻辑；这里 value 可能被下游代码读到
    } finally {
        TL.remove()          // ★ 必须放在 finally，异常路径也要清
    }
}

// broken：任务结束后 value 留在线程上，下一次任务可能读到脏数据
fun doWorkBroken() { TL.set(BigObject()); doSomething() }

// broken：以为「用完置 null」就够了 —— Entry 还在，key 还在
fun doWorkAlsoBroken() { TL.set(BigObject()); doSomething(); TL.set(null) }
```

**5. Android Framework 里的两个真实用例（面试最常追到这里）**

```java
// android.os.Looper.java
static final ThreadLocal<Looper> sThreadLocal = new ThreadLocal<Looper>();

private static void prepare(boolean quitAllowed) {
    if (sThreadLocal.get() != null)
        throw new RuntimeException("Only one Looper may be created per thread");
    sThreadLocal.set(new Looper(quitAllowed));
}
public static @Nullable Looper myLooper() { return sThreadLocal.get(); }
```

```java
// android.view.Choreographer.java
private static final ThreadLocal<Choreographer> sThreadInstance =
    new ThreadLocal<Choreographer>() {
        @Override protected Choreographer initialValue() {
            Looper looper = Looper.myLooper();
            if (looper == null) throw new IllegalStateException("The current thread must have a looper!");
            return new Choreographer(looper, VSYNC_TYPE_APP);
        }
    };
public static Choreographer getInstance() { return sThreadInstance.get(); }
```

| 用例 | 用 ThreadLocal 解决什么 | 为什么不泄漏 |
|---|---|---|
| `Looper` | 「一个线程最多一个 Looper」，`prepare()` 里靠 `get() != null` 做校验 | `static final` 保证 key 永不被 GC；主线程 Looper 生命周期 = 进程，本来就该常驻 |
| `Choreographer` | 持有 Looper / DisplayEventReceiver / 回调列表，共享会线程不安全，必须每线程一份 | 同上；用 `initialValue()` 做懒构造，天然适配「有 Looper 的线程才有 Choreographer」 |

反例：业务代码里把 `Activity`、大 `Bitmap`、请求上下文塞进 ThreadLocal，又跑在线程池里 —— key 若是 `static final` 就是上表第二种「值常驻」，key 若是局部变量就是第一种「stale entry」，两头都漏。

**6. InheritableThreadLocal 与线程池 / 协程**

- 子线程**创建时**（`Thread` 构造函数里），如果父线程 `inheritableThreadLocals != null`，会复制一份 Map 给子线程；`childValue(parentValue)` 默认直接返回原值，是**引用浅拷贝**，可重写做深拷贝。
- **线程池不成立**：池里的线程早在任务提交之前就创建好了，继承的是「创建它的那个线程」的值，不是提交任务的线程；而且线程复用会让上一轮的继承值污染下一轮。要解决得用阿里 TTL（TransmittableThreadLocal）那类「提交时捕获 → 执行前回放 → 执行后恢复」的方案。
- **协程同理**：`ThreadLocal.get()` 读的是「当前执行到这一步的那个线程」，协程挂起后可能在另一个线程恢复，值会丢或读到别的协程的值。kotlinx-coroutines 提供 `ThreadLocal.asContextElement()` 把值放进 `CoroutineContext` 随协程走，别直接用裸 ThreadLocal。

**7. 一张表收住边界**

| 常见问题 | 结论 |
|---|---|
| ThreadLocal 能解决共享变量的线程安全吗？ | **不能**。它靠「不共享」隔离；若各线程 `set` 的是同一个对象引用，照样有并发问题 |
| 能跨线程传值吗？ | 普通 ThreadLocal 不能；要 `InheritableThreadLocal`（仅限子线程创建瞬间）或显式传参 / 协程上下文 |
| 和 `synchronized` 的区别？ | ThreadLocal 用空间换时间、无锁；synchronized 用时间换空间（排队）、保证共享数据互斥 |
| 一个线程有几个 Map？ | 最多 2 个：`threadLocals` + `inheritableThreadLocals`，都是 null 起始、首次 set 才创建 |
| key 为什么用弱引用？ | 让 ThreadLocal 对象在业务不再引用时能被 GC，否则长生命周期线程会把每个用过的 key 一直钉住 |

### 面试高频追问

- **Q：数据存在 ThreadLocal 里还是 Thread 里？** A：`Thread.threadLocals`；ThreadLocal 只是 key。这也解释了「为什么线程死了值自动没」。
- **Q：既然 key 是弱引用，为什么还会泄漏？** A：弱引用清的是 key，value 是强引用；且清理是惰性的，只在 get/set/remove/rehash 时触发。长生命周期线程 + 不 remove 就漏。
- **Q：那把 value 也做成弱引用不行吗？** A：不行，value 若只有弱引用，业务还在用就可能被 GC 掉，语义直接崩。
- **Q：`static final ThreadLocal` 还会泄漏吗？** A：不会出现 `key=null` 的 stale entry，但 value 仍然常驻长生命周期线程，属于「逻辑泄漏」，照样要 remove。
- **Q：`remove()` 之后 `get()` 会怎样？** A：重新走 `setInitialValue()` → `initialValue()`（默认 null）并写回 Map，不抛异常。
- **Q：ThreadLocalMap 为什么不用链表？** A：key 类型固定且 hash 分布均匀，Entry 数量通常很小，开放地址的数组更省内存、缓存更友好；冲突靠 `nextIndex()` 环形探测。
- **Q：Looper 为什么不用一个 `Map<Thread, Looper>` 的静态单例？** A：那样静态 Map 会强引用所有线程，线程结束也不释放，等于人造泄漏；把 Map 挂到 Thread 上，线程回收时值一起回收。
- **Q：线程池里最典型的事故？** A：① 上次任务残留 value 被下次任务读到（脏读）；② InheritableThreadLocal 继承值错位。统一解法是 `try/finally remove()`，需要上下文传递就用 TTL 或显式参数。

### 延伸问题

- [[Handler-Looper-MessageQueue机制]] — Looper 用 ThreadLocal 做每线程单例
- [[Android UI刷新机制]] — Choreographer 的 `sThreadInstance`
- [[Java引用类型与内存泄漏]] — WeakReference 与 ReferenceQueue 基础
- [[线程池原理与参数调优]] — 线程复用导致脏读的根源
- [[协程调度器原理]] — 线程切换后 ThreadLocal 为何失效
- [[JUC并发包核心组件]] — 对比其它线程隔离/同步手段

## 记忆锚点

**Map 在 Thread 上、key 在 ThreadLocal 上、value 各自一份；数组线性探测、key 弱引用 value 强引用；弱引用不是泄漏原因，「长命线程 + 不 remove」才是。面试答完原理主动补三句：try/finally remove、线程池脏读、协程要用 asContextElement。**
