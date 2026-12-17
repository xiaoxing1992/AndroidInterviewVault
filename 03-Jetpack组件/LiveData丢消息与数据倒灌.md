---
tags: [android, 面试, jetpack, livedata, S]
difficulty: S
frequency: high
---

# LiveData 丢消息与数据倒灌

## 问题

> LiveData 连续 `postValue` 两次，为什么观察者只收到一次？页面重建或新页面 observe 同一个 LiveData 时，为什么会收到"旧"数据（数据倒灌）？根因是什么，怎么解决？

## 核心答案

两个问题根因不同，但指向同一个结论：**LiveData 是状态容器（state holder），不是事件流（event stream）**。

- **丢消息**：`postValue()` 内部用 `mPendingData` 暂存待分发值，且只 post 一个 Runnable。第二次调用直接覆盖 `mPendingData` 并 return，中间值永远丢失。这是「最新值胜出」的设计。
- **数据倒灌**：新观察者注册时 `mLastVersion = -1`，而 LiveData 的 `mVersion` 已经 ≥ 0，`considerNotify()` 判断 `-1 < mVersion` 就补发当前值。这是「新订阅者必须拿到当前状态」的设计。

解法：状态场景这两个行为都是对的，不用改；事件场景（Toast、导航、弹窗）要用 `Channel`、`SharedFlow(replay=0)` 或 Event 包装。

## 深入解析

### 原理层

**一、postValue 丢消息：mPendingData 覆盖 + 单 Runnable**

```java
// frameworks/base/core/java/android/lifecycle/LiveData.java
protected void postValue(T value) {
    boolean postTask;
    synchronized (mDataLock) {
        postTask = mPendingData == NOT_SET;
        mPendingData = value;          // ★ 后一次直接覆盖前一次
    }
    if (!postTask) {
        return;                        // ★ 已有任务排队 → 不再 post 新 Runnable
    }
    ArchTaskExecutor.getInstance().executeOnMainThread(mPostValueRunnable);
}

private final Runnable mPostValueRunnable = new Runnable() {
    @Override
    public void run() {
        Object newValue;
        synchronized (mDataLock) {
            newValue = mPendingData;   // ★ 只取最新的
            mPendingData = NOT_SET;
        }
        setValue((T) newValue);        // 只分发一次
    }
};
```

复现：

```java
// 子线程连续调用
liveData.postValue("a");
liveData.postValue("b");
// 主线程最终只收到 "b"，"a" 永远丢失
```

时序拆解：

```text
1. postValue("a")：mPendingData == NOT_SET → postTask = true → post Runnable
2. postValue("b")：mPendingData == "a" ≠ NOT_SET → postTask = false
                  → 只更新 mPendingData = "b"，直接 return
3. 主线程 Runnable 执行：取 mPendingData = "b" → setValue("b")
4. "a" 丢失
```

**注意**：`setValue()` 在主线程连续调用**不会丢**，它是同步分发，每次都通知。丢消息只发生在 `postValue`（以及回调内重入的场景，见下）。

**二、setValue 重入合并：mDispatchingValue 保护**

另一个会"丢"的场景：观察者的回调里又触发了 `setValue`。

```java
private void dispatchingValue(@Nullable ObserverWrapper initiator) {
    if (mDispatchingValue) {
        mDispatchInvalidated = true;
        return;                        // ★ 正在分发中，直接返回（重入保护）
    }
    mDispatchingValue = true;
    do {
        mDispatchInvalidated = false;
        if (initiator != null) {
            considerNotify(initiator);
            initiator = null;
        } else {
            for (Iterator<Map.Entry<Observer<? super T>, ObserverWrapper>> iterator =
                    mObservers.iteratorWithAdditions(); iterator.hasNext(); ) {
                considerNotify(iterator.next().getValue());
                if (mDispatchInvalidated) break;
            }
        }
    } while (mDispatchInvalidated);    // ★ 有失效就再跑一轮
    mDispatchingValue = false;
}
```

如果 `onChanged()` 里又调了 `setValue()`：

- 内层 `setValue` 更新 `mVersion` / `mData`，但 `dispatchingValue` 被重入保护挡住
- 外层循环 `considerNotify` 时发现 `mLastVersion < mVersion`，用**最新的 `mData`** 通知
- 最终效果：观察者只会收到最后一次的值，中间值被合并

**三、数据倒灌：mLastVersion = -1 的补发机制**

```java
private void considerNotify(ObserverWrapper observer) {
    if (!observer.mActive) return;
    if (!observer.shouldBeActive()) {
        observer.activeStateChanged(false);
        return;
    }
    if (observer.mLastVersion >= mVersion) {
        return;                        // ★ 版本没变就不发
    }
    observer.mLastVersion = mVersion;
    observer.mObserver.onChanged((T) mData);
}

private abstract class ObserverWrapper {
    final Observer<? super T> mObserver;
    boolean mActive;
    int mLastVersion = START_VERSION;  // ★ = -1
    ...
}
```

倒灌场景：

```text
页面 A：liveData.setValue(data)      → mVersion = 1

用户跳到页面 B，B observe 同一个 LiveData
  → 新观察者 mLastVersion = -1
  → -1 < 1 → considerNotify 直接补发 mData   ← 这就是倒灌
```

更常见的触发：**屏幕旋转 / 页面重建**。Activity 重建后重新 `observe`，立刻收到上一次的值。

**这是 bug 还是 feature？取决于语义：**

| 语义 | 例子 | 倒灌是对是错 |
|------|------|------------|
| 状态 | UI 状态、列表数据、输入框内容 | ✅ 正确。重建后必须恢复 |
| 事件 | Toast、导航、弹窗、支付结果 | ❌ 错误。旧事件不该重新处理 |

### 实战层

**方案一：Event 包装（Google 官方架构示例推荐）**

```kotlin
class Event<out T>(private val content: T) {
    var hasBeenHandled = false
        private set

    /** 只消费一次 */
    fun getContentIfNotHandled(): T? =
        if (hasBeenHandled) null else { hasBeenHandled = true; content }

    /** 不消费，只看 */
    fun peekContent(): T = content
}

// ViewModel
private val _navigateToDetail = MutableLiveData<Event<NavArgs>>()
val navigateToDetail: LiveData<Event<NavArgs>> = _navigateToDetail

// 观察
viewModel.navigateToDetail.observe(this) { event ->
    event.getContentIfNotHandled()?.let { navigate(it) }
}
```

局限：**多个观察者共享 `hasBeenHandled`**，只有一个能消费到。

**方案二：SingleLiveEvent（老方案，多观察者有坑）**

```java
public class SingleLiveEvent<T> extends MutableLiveData<T> {
    private final AtomicBoolean mPending = new AtomicBoolean(false);

    @Override
    public void observe(LifecycleOwner owner, final Observer<? super T> observer) {
        super.observe(owner, t -> {
            if (mPending.compareAndSet(true, false)) {   // CAS 只成功一次
                observer.onChanged(t);
            }
        });
    }

    @Override
    public void setValue(T t) {
        mPending.set(true);
        super.setValue(t);
    }
}
```

问题：多个观察者注册时，只有一个能收到事件。

**方案三：UnPeekLiveData（KunMinX）**

在观察者侧记录版本号，保证多观察者场景不重不漏。适合必须继续用 LiveData 的项目。

**方案四：直接换 Flow（现代方案，推荐）**

```kotlin
// 状态：StateFlow（有粘性，但语义就是状态，粘性是特性）
private val _uiState = MutableStateFlow<UiState>(UiState.Idle)
val uiState: StateFlow<UiState> = _uiState.asStateFlow()

// 事件：Channel（每个事件只被一个收集器消费一次）
private val _events = Channel<UiEvent>(Channel.BUFFERED)
val events = _events.receiveAsFlow()

// 或 SharedFlow（replay = 0，无倒灌）
private val _events = MutableSharedFlow<UiEvent>(replay = 0)
val events = _events.asSharedFlow()
```

**选型口诀：**

- **UI 状态** → `StateFlow` / `LiveData`（粘性是特性不是 bug）
- **一次性事件** → `Channel.receiveAsFlow()` 或 `SharedFlow(replay = 0)`

**注意 `SharedFlow(replay = 0)` 的一个坑**：如果事件发出时还没有收集器在收集（比如页面还在跳转），事件会**直接丢掉**。需要不丢事件就用 `Channel`（有缓冲），或 `MutableSharedFlow(extraBufferCapacity = N)` + `tryEmit`。

### 面试追问

| 问题                             | 答案                                                          |
| ------------------------------ | ----------------------------------------------------------- |
| postValue 连续调用为什么丢？            | `mPendingData` 覆盖 + 只 post 一个 Runnable，last-wins 语义         |
| setValue 连续调用会丢吗？              | 不会，同步分发每次都通知。只有回调内重入会合并                                     |
| 倒灌的根因？                         | 新观察者 `mLastVersion = -1` < `mVersion`，`considerNotify` 补发   |
| 为什么 observe 需要 LifecycleOwner？ | 只在 ACTIVE（STARTED/RESUMED）时分发，DESTROYED 自动解绑，防泄漏。但**不解决倒灌** |
| 怎么彻底解决？                        | 换 Flow：状态 `StateFlow`，事件 `Channel` / `SharedFlow(replay=0)` |
| `repeatOnLifecycle` 能解决倒灌吗？    | 不能。它只控制收集时机，重新收集时 StateFlow 仍会重放当前值                         |

### 延伸问题

- [[LiveData vs Flow选型]]
- [[ViewModel存活原理]]
- [[Lifecycle感知组件实现]]
- [[Flow冷流vs热流]]

## 记忆锚点

**丢消息 = postValue 的 `mPendingData` 覆盖 + 单 Runnable；倒灌 = 新观察者 `mLastVersion = -1` 的版本补发。** 两者都不是 bug，而是「状态容器」语义的必然结果。要事件语义别硬改 LiveData —— 状态用 StateFlow，事件用 Channel。
