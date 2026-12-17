---
tags: [android, 面试, framework, pms, intent, S]
difficulty: S
frequency: medium
---

# PMS 包解析与 Intent 匹配

## 问题

> PMS 是怎么解析 AndroidManifest.xml 的？`queryIntentActivities()` 为什么能从几百个包里瞬间找到结果？Android 11 的包可见性限制了什么？

## 核心答案

解析：Android 12 起用 **ParsingPackageUtils**（PackageParser 已废弃）从 APK 里的二进制 XML Manifest 产出 `ParsingPackage`，四大组件信息被注册进 **ComponentResolver**。查询：`queryIntentActivities()` 走 **IntentResolver 的多级索引**（按 action、type、scheme 预先建好的哈希索引），只对候选集做完整匹配，而不是遍历所有包——这是 O(1) 定位 + 小集合精匹配。**包可见性（Android 11）**：默认只能看到「自己 + <queries> 声明 + 系统白名单」的包，`getPackageInfo`/`queryIntentActivities` 对不可见包返回查不到。

## 深入解析

### 原理层

**① 解析：PackageParser → ParsingPackageUtils**

```text
Android 11-：PackageParser.parsePackage()
             单体大文件，解析 + 校验 + 构造混在一起
Android 12+：ParsingPackageUtils.parsePackage()
             产出不可变的 ParsingPackage / ParsedActivity / ParsedService...
             解析与「转正式 Package」解耦（先解析、再 reconcile、再注册）
```

解析内容：package/uid/版本 → 四大组件（含 intent-filter）→ 权限声明/请求 → meta-data → uses-sdk。产物先是 `ParsingPackage`（可变中间态），校验通过后转成不可变的正式包对象。

**② 注册：ComponentResolver**

扫描/安装后，四大组件分别注册：

```text
Activity     → ActivityIntentResolver（mActivities）
Service      → ServiceIntentResolver
Receiver     → 同 Activity 通道（静态 Receiver 也在这里）
Provider     → ProviderIntentResolver + mProvidersByAuthority（按 authority 索引）
```

**③ IntentResolver 的多级索引（性能关键）**

```java
// IntentResolver.java 核心结构
ArrayMap<String, ArrayList<F>> mActionToFilter;      // action → filter 列表
ArrayMap<String, ArrayList<F>> mTypeToFilter;        // 完整 MIME
ArrayMap<String, ArrayList<F>> mWildTypeToFilter;    // 通配 MIME（image/*）
ArrayMap<String, ArrayList<F>> mSchemeToFilter;      // scheme
ArrayMap<String, ArrayList<F>> mActionToFilterByMimeType; ...
```

`queryIntent()` 的策略：**先用最窄的维度取候选集，再对候选集做完整匹配**：

```text
Intent 带 data type → 查 mTypeToFilter + mWildTypeToFilter + mActionToFilterByMimeType
Intent 只有 action  → 查 mActionToFilter
然后对每个候选 filter 逐项校验：
  action 全命中、category 是 filter 的超集、data（scheme/type/path）匹配
```

所以几百个包、上万个 filter，一次查询也只是在极小的候选集里跑，这就是 `resolveActivity()` 快的原因。

**④ 包可见性（Android 11+）**

```xml
<manifest>
  <queries>
    <package android:name="com.target.app" />
    <intent><action android:name="android.intent.action.SEND" /></intent>
  </queries>
  <!-- 或声明全量（需审核） -->
  <uses-permission android:name="android.permission.QUERY_ALL_PACKAGES" />
</manifest>
```

影响面：`getPackageInfo`、`getInstalledPackages`、`queryIntentActivities`、`getPackageArchiveInfo` 等对不可见包返回「不存在」。白名单来源：自身、`<queries>` 声明、系统固定的可见包（如启动器）、与其他应用的可视性级联（被对方 bind 的服务）。

**⑤ 静态 Receiver 与隐式广播的关联**

静态注册的 Receiver 也是在解析时注册进 ActivityIntentResolver 的——这解释了为什么 Android 8 限制大量隐式广播：**每条隐式广播都要走一遍 PMS 的 Intent 全量查询**，太贵（呼应 [[静态广播与动态广播详解]]）。

### 实战层

- 排查「隐式跳转找不到 Activity」：先确认目标 skills/intent-filter 声明，再确认包可见性
- `pm query-intent-activities <intent>` 可用 shell 直接验证匹配结果
- 解析失败的 APK（Manifest 损坏）在扫描阶段就被跳过并记 log，不会导致系统起不来

### 延伸问题

- [[PMS启动流程]]
- [[PMS包管理与安装流程]]
- [[静态广播与动态广播详解]]
- [[Activity启动流程]] — 隐式 Intent 解析发生在 startActivity 的哪一步

## 记忆锚点

解析：PackageParser 已死，ParsingPackageUtils 当家。查询：IntentResolver 三级索引（action/type/scheme）先圈候选、后精匹配。Android 11 起，看不见 = 查不到，先写 <queries>。
