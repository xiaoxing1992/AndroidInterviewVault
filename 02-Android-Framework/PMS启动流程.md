---
tags: [android, 面试, framework, pms, S]
difficulty: S
frequency: high
---

# PMS 启动流程

## 问题

> PackageManagerService 是什么时候启动的？`main()` 和构造函数里都做了什么？为什么它的启动要暂停 Watchdog？`systemReady()` 又做了什么？

## 核心答案

PMS 在 `SystemServer.startBootstrapServices()` 阶段启动：**先拉起 Installer（installd），再调 `PackageManagerService.main()`**。`main()` 创建 PMS 实例并注册为 `"package"` 服务；真正的重活——**分阶段目录扫描**——在构造函数里完成（Android 11+ 拆成 SCAN_INITIAL → SCAN_FINALIZE 共 11 个阶段，逐目录扫描 /system/priv-app、/system/app、/vendor、/product、/data/app 等，解析 Manifest，与 packages.xml 对账）。因为扫描可能耗时数分钟，`main()` 调用前后会**暂停 Watchdog 对当前线程的监控**。之后在 `startOtherServices()` 里调 `PMS.systemReady()`——**早于 AMS.systemReady()**，因为它要恢复权限数据库、清理孤儿包。

## 深入解析

### 原理层

**① 触发点：startBootstrapServices()**

```java
// SystemServer.java
private void startBootstrapServices(@NonNull TimingsTraceAndSlog t) {
    // 1. 前置：installd 必须先就绪（dexopt、创建数据目录都要靠它）
    Installer installer = mSystemServiceManager.startService(Installer.class);

    // 2. 启动 PMS
    t.traceBegin("StartPackageManagerService");
    try {
        // ★ 扫描可能耗时数分钟，暂停看门狗，否则会被判定卡死杀掉 system_server
        Watchdog.getInstance().pauseWatchingCurrentThread("packagemanagermain");
        mPackageManagerService = PackageManagerService.main(
                mSystemContext, installer,
                mFactoryTest != FactoryTest.FACTORY_TEST_LOW_LEVEL,
                mOnlyCore);
    } finally {
        Watchdog.getInstance().resumeWatchingCurrentThread("packagemanagermain");
    }
    t.traceEnd();

    mPackageManager = mPackageManagerService.getPackageManager();
    ...
}
```

两个值得讲的细节：

- **为什么先启动 Installer**：PMS 扫描和后续安装都要通过 `installd`（native 守护进程）做 dex2oat、创建数据目录、清理缓存。installd 不在，PMS 干不了活。
- **为什么暂停 Watchdog**：Watchdog 默认 60s 检查一次主线程/Binder 线程卡顿，而 PMS 扫描在低端机上可能要几分钟。这里暂停的不是 Watchdog 本身，只是「本次调用不监控」。

**② main()：建实例、注册服务**

```java
// PackageManagerService.java
public static PackageManagerService main(Context context, Installer installer,
        boolean factoryTest, boolean onlyCore) {
    PackageManagerServiceCompilerMapping.checkProperties();  // 校验编译器配置合法性
    ...
    Injector injector = new Injector(context, installer, onlyCore, factoryTest, ...);
    PackageManagerService m = new PackageManagerService(injector);   // ★ 重活全在构造函数
    ...
    ServiceManager.addService("package", m);   // ★ 注册到 Binder 名字服务
    return m;
}
```

**③ 构造函数：分阶段扫描（Android 11+）**

老版本是 `main()` 里直接 `scanDirLI()` 逐目录扫；Android 11 起重构为**构造函数内的阶段循环**，共 11 个阶段：

```text
SCAN_INITIAL
SCAN_SYSTEM_INCLUDES      → /system/framework（framework-res 等资源包）
SCAN_SYSTEM_OTHER         → /system/app
SCAN_SYSTEM_PRIV          → /system/priv-app
SCAN_VENDOR               → /vendor/app、/vendor/priv-app
SCAN_PRODUCT              → /product/app、/product/priv-app
SCAN_PRODUCT_SERVICES
SCAN_ODM
SCAN_OEM
SCAN_DATA                 → /data/app（用户安装的应用）
SCAN_FINALIZE
```

每个阶段内部做的事：

```text
scanDirTracedLI(dir, ...)           // 遍历目录下所有 APK
  → ParsingPackageUtils.parsePackage()   // 解析 AndroidManifest.xml
      （Android 12+ 用 ParsingPackageUtils，PackageParser 已废弃）
  → 得到 ParsedPackage（四大组件、权限声明、版本信息）
  → scanPackageChildLI() 注册进内存：
      · mSettings 记录 PackageSetting（uid、路径、签名）
      · ComponentResolver 注册四大组件（Intent 匹配索引）
  → 对比 packages.xml：升级包/被卸载的孤儿包处理
```

配套动作：

- **加载 `packages.xml` / `packages.list`**（`Settings.readLPw()`）：上次启动的持久化状态，扫描时用来判断包是否被卸载（有 APK 没记录 → 清理；有记录没 APK → 删除孤儿条目）
- **APEX 扫描**：apexd 管理的 APEX 模块（Android 10+ 的系统组件更新机制）也会进入包扫描流程
- **prepareAppData**：为每个包准备多用户数据目录（委托 installd）
- **dexopt**：扫描时只**记录**需要优化的包；真正的 dex2oat 由 installd 执行，开机后还有 `BackgroundDexOptService` 在空闲时兜底

**④ systemReady()：早于 AMS**

```java
// SystemServer.startOtherServices()
mPackageManagerService.systemReady();    // ★ 先
...
mActivityManagerService.systemReady(...) // 后
```

```java
// PackageManagerService.systemReady()
mSystemReady = true;
// 1. 恢复权限数据库（dangerous 权限的运行时授权状态）
// 2. 清理孤儿包/过期数据
// 3. 发送预启动广播前的准备
```

顺序原因：**AMS 就绪后要调度 Activity，而调度依赖 PMS 的 intent 解析和包信息**；所以 PMS 必须先完成收尾。

### 实战层

面试追问与答案：

| 追问                  | 答案                                                                              |
| ------------------- | ------------------------------------------------------------------------------- |
| PMS 和 AMS 谁先启动？     | 都在 startBootstrapServices；PMS 的 systemReady 先于 AMS。AMS 调度 Activity 依赖 PMS 的解析结果 |
| 为什么 PMS 启动这么慢？      | 要逐目录解析所有 APK 的 Manifest，包多 + Manifest 大时是分钟级；且是单线程串行扫描                          |
| 应用没装就能被 resolve 吗？  | 不能。静态注册的组件要等 PMS 扫描注册后才可被隐式 Intent 命中                                           |
| APEX 是什么？           | Android 10+ 的系统模块更新机制（如 Media、Conscrypt），apexd 挂载后其 APK 也纳入 PMS 扫描              |
| Android 12 解析有什么变化？ | PackageParser 废弃，换 ParsingPackageUtils + ParsedPackage，解析与扫描解耦                  |

### 延伸问题

- [[PMS包管理与安装流程]] — 运行期安装/卸载流程
- [[PMS权限管理机制]] — 权限的存储、授予与校验
- [[PMS包解析与Intent匹配]] — 解析结构与 IntentResolver 索引
- [[SystemServer启动流程]] — 三阶段启动全景
- [[systemReady机制详解]] — systemReady 的顺序依赖

## 记忆锚点

PMS 启动四步：**Installer 先行 → main()（建实例 + 注册 "package"）→ 构造函数分 11 阶段扫描 → systemReady 早于 AMS**。扫描慢到要暂停 Watchdog，这就是它在 system_server 里最重的原因。
