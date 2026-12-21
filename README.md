<p align="right">
  <strong>简体中文</strong> · <a href="./README.en.md">English</a> · <a href="./llms.txt">llms.txt (For Agents)</a> · <a href="https://bigq749.github.io/#harmony-app-publish-skill">官网展示</a>
</p>

# 鸿蒙应用上架 Skill · HarmonyOS NEXT AppGallery Publish Skill

[![Codex](https://img.shields.io/badge/Codex-ready-1f425f)](SKILL.md)
[![Claude Code](https://img.shields.io/badge/Claude%20Code-ready-1f425f)](SKILL.md)
[![Cursor](https://img.shields.io/badge/Cursor-ready-1f425f)](SKILL.md)
[![Antigravity](https://img.shields.io/badge/Antigravity-ready-1f425f)](SKILL.md)
[![License: MIT](https://img.shields.io/badge/license-MIT-green)](LICENSE)

**面向 AI 编程助手的国内华为 HarmonyOS NEXT 应用上架专项作业单 Skill。**  
聚焦应用做好后的“最后一公里”：从网页壳规范、包名与发布签名（HAP/APP）、隐私合规表、商店文案、9:16 介绍截图一路走到 AppGallery Connect（AGC）草稿核对与提审。

> **⚡ 一分钟速览（给开发者与 AI Agent）**
> - **适用场景**：已有界面或前端原型，需要按华为应用市场（HarmonyOS NEXT）标准完成打包、签名、隐私合规、错误码排查（如 `992`）与 AGC 上架。
> - **兼容客户端**：Cursor、Codex、Claude Code、Antigravity、OpenCode。
> - **安全红线**：本仓库绝不包含 `.p12` / `.cer` / `.p7b`、签名口令或华为账号，签名文件仅应存放在本机 `.sdks/harmony-sign/`。
> - **机器可读索引**：[`llms.txt`](llms.txt) · 技能入口：[`SKILL.md`](SKILL.md)

---

## 一键安装

```bash
# 通用路径（Antigravity / OpenCode）
git clone https://github.com/BigQ749/harmony-app-publish-skill.git ~/.agents/skills/harmony-app-publish

# Cursor
git clone https://github.com/BigQ749/harmony-app-publish-skill.git ~/.cursor/skills/harmony-app-publish

# Codex / Claude Code
git clone https://github.com/BigQ749/harmony-app-publish-skill.git ~/.codex/skills/harmony-app-publish
git clone https://github.com/BigQ749/harmony-app-publish-skill.git ~/.claude/skills/harmony-app-publish
```

---

## 仓库内容导航

| 文件 / 目录 | 核心用途 |
| --- | --- |
| **`SKILL.md`** | 鸿蒙壳做法、AGC 上架完整作业单与审核红线 |
| `make.md` | 上架前界面打磨前置检查：先做好体验，再进鸿蒙壳 |
| `reference.md` | 常用构建签名命令、隐私权限对照表与高频错误码速查 |
| `examples.md` | 实测产品（想吃先停、正确时刻、锻体）的结构对照示例 |
| `references/` | 细分上架流程、草稿核对与审核返工参考文档 |

---

## 常用触发说法

「按鸿蒙上架 skill 做」「上华为应用市场」「打 HAP/APP」「992 错误码」「配置鸿蒙发布证书」「核对 AGC 草稿」

---

## 相关仓库

- 需要“从 0 开发 + 上架 + 宣传图册”全家桶？见 **[BigQ749/zuiqiang-harmonyos](https://github.com/BigQ749/zuiqiang-harmonyos)**。
- 需要同步上架 Android APK 到华为 AGC / 国内安卓商店？见 **[BigQ749/zuiqiang-android-app-publish](https://github.com/BigQ749/zuiqiang-android-app-publish)**。

基于 [MIT License](LICENSE) 开源 · 安全规范见 [`SECURITY.md`](SECURITY.md)。
