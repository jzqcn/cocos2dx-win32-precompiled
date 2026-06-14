# 🎮 cocos2dx Win32 已编译版本 | Pre-compiled Build

> 🇨🇳 **中文说明**  |  🇺🇸 **English Version below**

---

## 📖 简介 | Introduction

为了能方便地运行那些"远古时代"的 cocos2d-x 项目，特别预先编译好了这个版本，开箱即用，免去编译环境配置的烦恼。

This version has been pre-compiled specifically so that you can easily run legacy (older-era) cocos2d-x projects out of the box — no build-tool setup required.

---

## 🚀 使用方法 | How to Use

1. ❌ 删除 `src/` 和 `res/` 文件夹中的原有文件
2. ✅ 把**你自己项目**里的 `src/` 和 `res/` 文件复制到对应目录中
3. ▶️ 运行 `luaTest.exe` 即可启动

1. ❌ Delete the existing files inside the `src/` and `res/` folders
2. ✅ Copy the `src/` and `res/` files **from your own project** into the matching directories
3. ▶️ Run `luaTest.exe` to launch

```
# 目录结构 / Directory Structure
# ├── src/        ← 替换为你自己的 Lua 代码  / Replace with your Lua code
# ├── res/        ← 替换为你自己的资源文件   / Replace with your assets
# └── luaTest.exe ← 直接运行                 / Just run it
```

---

## ℹ️ 版本信息 | Version Info

| 项目 / Item | 内容 / Content |
|---|---|
| **Engine** | `cocos2d-x-3.17.2` |
| **Platform** | Windows 32-bit (Win32) |
| **Language** | Lua |
| **Status** | 干净的空项目 / Clean blank project |

---

## 💡 备注 | Notes

- 这是一个**干净**的基础项目框架
- 如需查看更多演示项目，请访问作者的其他 cocos2d-x 游戏仓库

- This is a **clean**, minimal project skeleton
- For more demo projects, please check out the author's other cocos2d-x game repositories