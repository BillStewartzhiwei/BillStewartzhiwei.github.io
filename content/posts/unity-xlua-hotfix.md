---
title: "Unity XLua 热修复：Editor/Runtime 分离架构实践"
date: 2026-05-20
draft: false
categories: ["Unity"]
tags: ["XLua", "热更新", "架构", "CSharp", "Lua"]
description: "记录在 Mutant.Reborn 项目中实现 Editor/Runtime 分离架构和 XLua 热修复方案的实践经验。"
summary: "XLua 热修复在 Unity 项目中的架构与实践。"
ShowToc: true
TocOpen: true
---

## 为什么需要热修复

移动端游戏上线后，修复 Bug 需要重新提审、等审核、用户更新。周期长、流失高。Lua 热修复可以让逻辑层代码绕过应用商店，直接下发修复。

<!--more-->

## 架构设计

```
┌──────────────────────────────────────┐
│           Editor 端                   │
│  ┌─────────────┐  ┌───────────────┐  │
│  │ Lua 脚本编辑 │  │ 热重载监听     │  │
│  └─────────────┘  └───────────────┘  │
│          │                │           │
│          ▼                ▼           │
│  ┌─────────────────────────────────┐  │
│  │    Runtime 端                    │  │
│  │  ┌──────────┐  ┌─────────────┐  │  │
│  │  │ XLua VM  │  │ C# Bridge   │  │  │
│  │  └──────────┘  └─────────────┘  │  │
│  └─────────────────────────────────┘  │
└──────────────────────────────────────┘
```

## 核心实现

### 1. Editor 端热重载

```csharp
[InitializeOnLoadMethod]
static void InitHotReload()
{
    var watcher = new FileSystemWatcher("Assets/LuaScripts", "*.lua");
    watcher.Changed += (_, e) => {
        // 检测 Lua 文件变更，触发重载
        EditorApplication.delayCall += () => {
            LuaHotReload.Reload(e.FullPath);
        };
    };
    watcher.EnableRaisingEvents = true;
}
```

### 2. Runtime 端 XLua 集成

```csharp
public class LuaRuntime : MonoBehaviour
{
    private LuaEnv _luaEnv;

    void Awake()
    {
        _luaEnv = new LuaEnv();
        _luaEnv.AddLoader(CustomLoader);
        _luaEnv.DoString("require 'main'");
    }

    private byte[] CustomLoader(ref string filepath)
    {
        // 从 StreamingAssets 或热更包加载 Lua 脚本
        var path = Path.Combine(Application.persistentDataPath, filepath + ".lua");
        if (File.Exists(path))
            return File.ReadAllBytes(path);
        return null;
    }
}
```

## 注意事项

- **性能边界**: 高频 Update 不建议放 Lua，保留在 C# 层
- **GC 控制**: `LuaEnv.Tick()` 手动管理，避免峰值卡顿
- **类型映射**: 常用类型提前 generate，减少 JIT 开销
- **错误处理**: Lua 异常必须 catch，否则整个 VM 崩溃

## 相关项目

- [Mutant.Reborn](https://github.com/zhiwei3217/Mutant.Reborn)
