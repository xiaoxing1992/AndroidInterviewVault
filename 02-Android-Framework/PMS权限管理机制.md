---
tags: [android, 面试, framework, pms, 权限, S]
difficulty: S
frequency: high
---

# PMS 权限管理机制

## 问题

> 权限是怎么存储、授予和校验的？Android 10 为什么把权限从 PMS 拆出 PermissionManagerService？runtime permission 的授权状态存在哪？

## 核心答案

权限分 **normal（安装时授予）/ dangerous（运行时弹窗）/ signature / special** 四档。静态授权状态持久化在 `packages.xml`，**运行时授权状态单独存在 `/data/system/users/<userId>/runtime-permissions.xml`**。校验走 `checkUidPermission()`。Android 10 起，权限逻辑从 PMS 拆出独立的 **PermissionManagerService**（Binder 服务名 `"permission"`），PMS 只做委托；权限 UI 和策略进一步下沉到 Mainline 模块 **PermissionController**。Android 11 加自动撤销（长期未用的 dangerous 权限自动回收），Android 13 加「仅本次允许」。

## 深入解析

### 原理层

**① 权限的四个保护等级：**

| 等级 | 授予方式 | 例子 |
|------|----------|------|
| normal | 安装时自动授予 | INTERNET、VIBRATE |
| dangerous | 运行时弹窗，用户可拒绝 | CAMERA、LOCATION、RECORD_AUDIO |
| signature | 签名与声明者一致才授予 | 系统内部服务间 |
| special（AppOp） | 走专门设置页 | 悬浮窗、修改系统设置 |

**② 存储分两层：**

```text
静态声明 + 安装授权：
  /data/system/packages.xml
    <package name="com.example" ...>
      <perms><item name="android.permission.INTERNET" granted="true" .../></perms>
    </package>

运行时授权（dangerous，按用户隔离）：
  /data/system/users/0/runtime-permissions.xml
    <pkg name="com.example">
      <item name="android.permission.CAMERA" granted="true" flags="USER_SET"/>
    </pkg>
```

`flags` 记录来源（USER_SET=用户明确勾选、USER_FIXED=勾了"不再询问"），这是「不再询问」后不能再弹窗的依据。

**③ 架构演进：三次拆分**

```text
Android 9 及以前：
  权限逻辑全在 PMS（checkPermission、grantPermissions...）

Android 10（拆分 1）：
  PermissionManagerService 独立成服务（"permission"）
  PMS 保留入口但委托给 PermissionManager

Android 10+（拆分 2，Mainline）：
  权限 UI + 授权策略 → PermissionController（可更新的 Mainline 模块）
  系统（framework）只负责校验执行

Android 11+（拆分 3，行为）：
  自动撤销：连续数月未使用的 dangerous 权限自动回收（App Hibernation）
  Android 13：「仅本次允许」——进程被杀即回收
```

面试时能讲出「权限已经不在 PMS 里了」是区分新旧知识点的标志。

**④ 授予时机：安装/扫描时统一 grant**

PMS 扫描或安装一个包后，会调用权限授予逻辑（委托 PermissionManager）：

```text
遍历 manifest 的 uses-permission
  → 查权限定义（framework-res 的 AndroidManifest 声明了基础权限，厂商可扩展）
  → normal/signature（签名匹配）→ 直接授予，写入 packages.xml
  → dangerous → 只记录「已请求」，不授予
  → 用户运行时弹窗同意 → 写入 runtime-permissions.xml
  → priv-app → 额外校验 privapp-permissions 白名单（不在白单直接开机会报错）
```

**⑤ 校验路径：**

```java
// 客户端
context.checkPermission(permission, pid, uid)
  → PMS.checkUidPermission()
    → PermissionManagerService.checkUidPermission()   // Android 10+ 委托
      → 查安装授权（packages.xml 状态）+ 运行时授权（runtime-permissions 状态）
      → 返回 GRANTED / DENIED
```

另一个容易忽略的点：**很多场景校验的是 AppOp 而不是权限**——比如定位，用户给了位置权限但选了「仅使用期间」，后台访问时是 AppOp 层面被拦。

### 实战层

- `pm grant <pkg> <permission>` shell 命令、`pm reset-permissions`
- 自动撤销的坑：IoT/后台类 App 的 dangerous 权限可能被系统悄悄回收，需要引导用户去设置关掉 hibernation
- priv-app 调试时 `privapp-permissions` 缺权限会直接开机报 `Privileged permission ... not in privapp-permissions` 

### 延伸问题

- [[PMS启动流程]]
- [[PMS包管理与安装流程]]
- [[PMS包解析与Intent匹配]]

## 记忆锚点

权限两份存储：静态在 packages.xml、运行时在 runtime-permissions.xml。三段演进：PMS 全管 → 拆 PermissionManagerService → UI 下沉 PermissionController。校验走 checkUidPermission，定位场景还要过 AppOp。
