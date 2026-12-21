<p align="right">
  <a href="./README.md">简体中文</a> · <strong>English</strong> · <a href="./llms.txt">llms.txt (For Agents)</a> · <a href="https://bigq749.github.io/#harmony-app-publish-skill">Showcase</a>
</p>

# HarmonyOS NEXT AppGallery Publish Skill

[![Codex](https://img.shields.io/badge/Codex-ready-1f425f)](SKILL.md)
[![Claude Code](https://img.shields.io/badge/Claude%20Code-ready-1f425f)](SKILL.md)
[![Cursor](https://img.shields.io/badge/Cursor-ready-1f425f)](SKILL.md)
[![License: MIT](https://img.shields.io/badge/license-MIT-green)](LICENSE)

**A focused AI Agent Skill & operational runbook for packaging, signing, and publishing HarmonyOS NEXT apps to Huawei AppGallery Connect (AGC) in China.**

> **TL;DR (For Humans & AI Agents)**
> - Covers HarmonyOS WebView shell standards, package naming, release signing (HAP/APP), privacy compliance tables, 9:16 store screenshots, error codes (such as `992`), and AGC draft verification.
> - Works with Cursor, Codex, Claude Code, Antigravity, and OpenCode.
> - Never includes `.p12`, `.cer`, `.p7b`, passwords, or Huawei credentials.
> - Machine-readable index: [`llms.txt`](llms.txt) · Chinese documentation: [`README.md`](README.md)

## Quick Install

```bash
git clone https://github.com/BigQ749/harmony-app-publish-skill.git ~/.agents/skills/harmony-app-publish
# Or place in ~/.cursor/skills/, ~/.codex/skills/, or ~/.claude/skills/
```

## Key Files
- `SKILL.md`: Shell guidelines, AGC release checklist, and review redlines.
- `make.md`: Pre-packaging UI quality gate.
- `reference.md`: Signing CLI commands, privacy table, and common AGC error codes.
- `examples.md`: Real-world structural benchmarks.

Looking for the full build + publish + social promo bundle? See **[BigQ749/zuiqiang-harmonyos](https://github.com/BigQ749/zuiqiang-harmonyos)**.

Licensed under the [MIT License](LICENSE). See [`SECURITY.md`](SECURITY.md).
