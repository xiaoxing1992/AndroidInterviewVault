---
tags: [android, 面试, framework, intent, binder, bundle, 稳定性, A]
difficulty: A
frequency: high
---

# Intent 传大数据为什么会崩？怎么解决？

## 问题

> Intent 里 `putExtra()` 塞太多数据会抛什么异常？根本原因是什么？为什么有时只传几百 KB 就崩？为什么 `onSaveInstanceState()` 存了大对象，按 Home 键之后才崩、堆栈里还看不到自己的代码？怎么解决？

## 核心答案（30 秒）

抛 **`TransactionTooLargeException`**（Android 7.0 / API 24+ 作为运行时异常抛出；更低版本只在 logcat 打警告、状态被静默丢弃）。

**根因不是「Intent 有个 1MB 上限」**，而是三件事叠加：

1. **Binder 事务缓冲区是「进程级 1MB 共享」，不是「单次调用 1MB」**。AOSP `ProcessState.cpp`：`#define BINDER_VM_SIZE ((1*1024*1024) - sysconf(_SC_PAGE_SIZE)*2)`，即 1016KB（1MB 减两个保护页）；**该进程正在处理的所有事务共用这一块**。
2. **Intent 的 extras 会被序列化多次**。一次 `startActivity()` 至少过两趟 Binder：App → `system_server` 的 `startActivity()`，再 `system_server` → App 的 `LaunchActivityItem`；`onSaveInstanceState()` 的 Bundle 又经 `StopInfo` → `activityStopped()` 再走一趟。
3. **异常是启发式抛出的**：事务较大且 Binder 调用失败时抛，无法区分是「请求没发出去」还是「响应没回来」，客户端只能假设**部分失败**。所以并发事务多、或缓冲区已被其它事务占着时，几百 KB 也可能崩。

**解决思路一句话：数据不走 Binder，只传「句柄 / ID」。**

| 场景 | 推荐做法 |
|---|---|
| 同进程页面间 | `ViewModel` / Repository / 单例缓存 / Room，`Intent` 只放 `id` |
| 跨进程大数据 | `FileProvider` 的 `content://` URI、`ContentProvider + ParcelFileDescriptor`、`SharedMemory`（都只传 fd / URI） |
| `onSaveInstanceState` | 只存能重建状态的最小量（`id`、页码、滚动位置），官方建议 **< 50KB** |
| 大列表 / 大图 | 分页、流式加载、按 id 二次查询；不要整个 `ArrayList<Parcelable>` 塞进去 |

> 官方 [Parcelable 和 Bundle](https://developer.android.google.cn/guide/components/activities/parcelables-and-bundles) 原文：「Binder 事务缓冲区的大小固定有限，目前为 1MB，由进程中正在处理的所有事务共享……**通过 intent 发送数据时，您应注意将数据大小限制为几 KB**」「我们建议您将保存的状态保持在 **50KB 以下**」。

---

## 深入解析

### 一图看懂（图片版）

> 图片在 `02-Android-Framework/_images/`，PNG 为 2 倍分辨率（可直接看），同名 SVG 是矢量源文件（可无损缩放 / 修改文字）。

**图 · 进程级共享缓冲 + Intent extras 的 4 趟序列化 + 解法主线**

![Intent 传大数据为什么会崩](_images/intent-01-transaction-too-large.png)

### 原理层（源码级）

**1. 限制到底在哪、有多大**

```cpp
// frameworks/native/libs/binder/ProcessState.cpp（AOSP）
#define BINDER_VM_SIZE ((1 * 1024 * 1024) - sysconf(_SC_PAGE_SIZE) * 2)
// ...
mVMStart = mmap(nullptr, BINDER_VM_SIZE, PROT_READ, MAP_PRIVATE | MAP_NORESERVE, mDriverFD, 0);
```

这是每个进程打开 `/dev/binder` 后 mmap 出来的**接收事务缓冲区**：1MB - 2 个页 = **1016KB**（常见 4KB 页）。App 进程由 Zygote 孵化、在 `onZygoteInit()` 里初始化 `ProcessState`，所以普通 App 都受这个值约束。

`TransactionTooLargeException` 的类注释（本机 `sources/android-35/android/os/TransactionTooLargeException.java`）把三件事说得很清楚：

> "The Binder transaction buffer has a limited fixed size, currently 1MB, **which is shared by all transactions in progress for the process**. Consequently this exception can be thrown **when there are many transactions in progress even when most of the individual transactions are of moderate size**."
>
> "Either the client was unable to send its request to the service ... or the service was unable to send its response back ... **It is not possible to tell which** ... The client should assume that a **partial failure** occurred."

由此得到三个高频追问的答案：

| 追问 | 答案 |
|---|---|
| 为什么传 200KB 就崩？ | 缓冲区是进程级共享的，同一时刻还有其它 Binder 事务在占；且 Parcel 里除数据本身还有 key 字符串、类名、类型 tag、4 字节对齐 padding |
| 异常能 catch 住当降级吗？ | 可以兜底，但**不能假设事务成功或失败**（partial failure）；而 `onSaveInstanceState` 那次崩溃发生在系统代码里，自己的 try/catch 够不着 |
| `Serializable` 换 `Parcelable` 就行吗？ | 不行。`Parcelable` 只是更快、更省，**不改变数据总量**；`Serializable` 反而更大更慢 |

**2. Intent extras 走几趟 Binder（Android 35 源码路径）**

| # | 方向 | 源码位置 | 序列化了什么 |
|---|---|---|---|
| ① | App → `system_server` | `ContextImpl.startActivity()` → `ActivityTaskManager.getService().startActivity(...)` | 整个 `Intent`（含 extras）写入 Parcel |
| ② | `system_server` → App | `LaunchActivityItem.writeToParcel()`：`dest.writeStrongBinder(mActivityToken); dest.writeTypedObject(mIntent, flags);` | **Intent 又完整写一遍**，新 Activity 才能拿到 extras |
| ③ | App → `system_server` | `PendingTransactionActions.StopInfo.run()` → `ActivityClient.getInstance().activityStopped(token, mState, ...)` | `onSaveInstanceState()` 的 Bundle（页面 stop 时） |
| ④ | `system_server` → App | `LaunchActivityItem` 的 `mState`：`dest.writeBundle(mState)` | 进程被杀后重建时，saved state 再传回来 |

所以**同一份大数据在启动链路里至少被打包两次**，加上 `Fragment.setArguments()`、`PendingIntent`、`Broadcast` 的 extras、`rememberSaveable`，都会落到同一块共享缓冲区上。

**3. 为什么 `onSaveInstanceState` 的崩溃「看不到自己代码」**

Android 9+ 的生命周期事务化后，保存状态不是同步上报的：`ActivityThread` 把 `StopInfo`（一个 `Runnable`）post 出去，等 `onStop()` 之后才执行 Binder 调用。本机 `sources/android-35/android/app/servertransaction/PendingTransactionActions.java`：

```java
public static class StopInfo implements Runnable {
    @Override public void run() {
        try {
            ActivityClient.getInstance().activityStopped(
                    mActivity.token, mState, mPersistentState, mDescription);
        } catch (RuntimeException runtimeException) {
            final String bundleStats = collectBundleStates();       // Bundle.dumpStats 逐项量大小
            RuntimeException ex = runtimeException;
            if (ex.getCause() instanceof TransactionTooLargeException) {
                ex = new RuntimeException(ex.getMessage() + "\n" + bundleStats, ex.getCause());
                if (mActivity.packageInfo.getTargetSdkVersion() < Build.VERSION_CODES.N) {
                    Log.e(TAG, "App sent too much data in instance state, so it was ignored", ex);
                    return;                                          // targetSdk < 24 只记日志、丢弃状态
                }
            } else {
                Log.w(TAG, bundleStats);
            }
            throw ex;                                                // targetSdk >= 24 直接崩
        }
    }
}
```

三个结论：

- 崩溃栈是 `StopInfo.run()` → `BinderProxy.transactNative()`，**没有你的 `onSaveInstanceState()`**，所以按 Home / 旋转屏幕才复现、且很难一眼定位；
- `targetSdk < 24` 只打 `App sent too much data in instance state, so it was ignored` 并**静默丢弃状态**（低版本不崩但返回时状态丢失）；
- 新版本会把 `Bundle stats:` 逐项大小（`BaseBundle.dumpStats()`，只打印 > 1024 字节的项）拼进异常消息，**这是定位「到底哪个 key 太大」最直接的证据**。

### 三种崩溃现场对照

| 现场 | 触发时机 | 异常 / 堆栈特征 | 定位线索 |
|---|---|---|---|
| `startActivity(intent)` 当场崩 | 调用那一行 | `TransactionTooLargeException: data parcel size XXXXXX bytes` | 直接看 extras 里最大的 key |
| 按 Home / 旋转后崩 | `onStop()` 之后异步 | 栈里只有 `StopInfo.run` / `BinderProxy.transactNative`，无业务代码 | logcat 搜 `Bundle stats:` / `App sent too much data` |
| 后台批量操作 / 并发 IPC 时偶发 | 缓冲区被多个事务占满 | 单个事务看着很小也报 | 检查 concurrently 的 Binder 调用、`onSaveInstanceState` 大 Bundle |

### 实战层（项目经验）

**broken vs working**

```kotlin
// ❌ broken：把查询结果整个塞进 Intent
data class OrderDetail(val items: List<Item>, val rawJson: String) : Parcelable

val intent = Intent(this, DetailActivity::class.java).apply {
    putExtra("order", orderDetail)              // 几百 KB ~ 几 MB，且启动链路序列化 2 次
    putParcelableArrayListExtra("items", ArrayList(orderDetail.items))
}
startActivity(intent)                           // → TransactionTooLargeException

// ❌ broken：saved state 里存大对象
override fun onSaveInstanceState(outState: Bundle) {
    super.onSaveInstanceState(outState)
    outState.putParcelable("list", ArrayList(allItems))   // 按 Home 才崩，堆栈无业务帧
}

// ✅ working：只传 id，数据留在进程内 / 持久化层
val intent = Intent(this, DetailActivity::class.java).apply {
    putExtra("order_id", orderId)               // 几十字节
}
startActivity(intent)

class DetailViewModel(private val repo: OrderRepository) : ViewModel() {
    fun load(orderId: String) = repo.getOrder(orderId)   // 同进程直接取缓存 / DB
}

override fun onSaveInstanceState(outState: Bundle) {
    super.onSaveInstanceState(outState)
    outState.putString("order_id", orderId)     // 只存可重建的最小状态（官方建议 < 50KB）
    outState.putInt("scroll_y", recyclerView.computeVerticalScrollOffset())
}
```

**跨进程必须传大数据时：只传句柄**（详见 [[跨进程传递大图片]]）

```kotlin
// ✅ 方案 A：FileProvider content:// URI（最常用）
val uri = FileProvider.getUriForFile(this, "${packageName}.fileprovider", cacheFile)
intent.putExtra(Intent.EXTRA_STREAM, uri)
intent.addFlags(Intent.FLAG_GRANT_READ_URI_PERMISSION)

// ✅ 方案 B：ContentProvider + ParcelFileDescriptor（fd 由 Binder 驱动翻译，数据不进 Parcel）
contentResolver.openFileDescriptor(uri, "r")?.use { pfd ->
    BitmapFactory.decodeFileDescriptor(pfd.fileDescriptor)
}

// ✅ 方案 C：SharedMemory（ashmem，零拷贝；fd 通过 Binder 传）
val shm = SharedMemory.create("payload", bytes.size)
shm.mapReadWrite().let { buf -> buf.put(bytes); SharedMemory.unmap(buf) }
```

**大列表的分页原则**：Intent 里只放「查询条件 + 页码」，目标页面自己按条件查库/请求；永远不要为了「少一次请求」把整页数据当 extras 传。

**调试：怎么量 Bundle 到底多大**

`BaseBundle.dumpStats()` 的做法可以直接抄来用（本机 `sources/android-35/android/os/BaseBundle.java`）：

```kotlin
fun Bundle.parcelSizeBytes(): Int {
    val p = Parcel.obtain()
    return try {
        p.writeBundle(this)
        p.dataPosition()          // 序列化后的字节数
    } finally {
        p.recycle()
    }
}
```

配合手段：logcat 搜 `TransactionTooLargeException` / `FAILED BINDER TRANSACTION` / `Bundle stats:` / `ActivityStopInfo`；开发期用 `TooLargeTool`（监听 `onSaveInstanceState`、Fragment arguments、Intent extras 并打印各项大小）；上线前对 `startActivity` 的 extras 加一个 > 50KB 的 debug 断言。

### 面试高频追问

| 问题 | 答案 |
|---|---|
| Intent 传大数据抛什么异常？ | `TransactionTooLargeException`，**不是** OOM、不是 `SecurityException` |
| 1MB 是「单次」上限吗？ | 不是。是**进程级共享**缓冲区（1016KB），所有进行中的 Binder 事务共用 |
| 为什么几百 KB 就崩？ | 共享缓冲被并发事务占用 + Parcel 额外开销（key、类名、tag、对齐） + Intent 被序列化多次 |
| 哪些场景会走到这个限制？ | `startActivity`、广播 Intent、`PendingIntent`、`onSaveInstanceState`、`Fragment.setArguments`、AIDL 调用、所有跨进程 Binder 事务 |
| `Parcelable` 能解决吗？ | 不能，它只减少序列化开销，不改变数据总量 |
| 怎么传大图 / 大文件？ | 只传 `content://` URI、`ParcelFileDescriptor` 或 `SharedMemory` 的 fd，数据不经过 Binder |
| 为什么 `putBinder` 返回大 Bitmap 不崩？ | Intent extras 里只写 Binder 引用；AIDL 那次事务 `allowFds=true`，Bitmap 走 ashmem fd，Parcel 只有几十字节。详见 [[跨进程传递大图片]] 的「ashmem 与 allowFds 开关」一节 |
| `onSaveInstanceState` 为什么按 Home 才崩？ | 状态由 `StopInfo.run()` 在 `onStop()` 之后异步上报 AMS，Binder 调用失败时栈里没有业务代码 |
| 低版本为什么不崩？ | `targetSdk < 24` 时系统只 log `App sent too much data ... it was ignored` 并丢弃状态（不崩，但状态丢失） |
| catch 住能兜底吗？ | 可作降级，但异常语义是 **partial failure**（不知请求是否送达），且 saved state 那次崩在系统代码里，catch 不到 |
| 官方建议多大？ | Intent extras 控制在**几 KB**；saved state **< 50KB** |

### 延伸问题

- [[Binder通信原理]] — 1MB - 2 页的 mmap 缓冲区与一次拷贝
- [[跨进程传递大图片]] — URI / fd / SharedMemory 三种「只传句柄」的方案
- [[Activity启动流程]] — `startActivity` → AMS → `LaunchActivityItem` 的两趟 Binder
- [[Activity生命周期回调详解]] — `onSaveInstanceState` 的调用时机
- [[ViewModel存活原理]] — 同进程跨配置更改保留数据的正确做法
- [[Android Framework中的IPC方式]] — 各 IPC 方式的数据承载对比

## 记忆锚点

**进程级 1MB 共享，不是单次 1MB**；Intent extras 启动序列化两趟、saved state 再走一趟；异常是启发式抛出、语义是部分失败；API 24+ 才崩，低版本静默丢状态。解法永远是「**不传数据，只传 ID / URI / fd**」；saved state 只存能重建的最小量（< 50KB）。定位靠 logcat 的 `Bundle stats:` 和 `Parcel.dataPosition()` 量大小。
