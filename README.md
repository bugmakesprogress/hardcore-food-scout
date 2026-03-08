# 🕵️‍♂️ Hardcore Food Scout — AI-Powered OSINT Food Discovery

> **An AI skill that bypasses platform data blockades using Open Source Intelligence (OSINT) to find authentic, local, "wok-hei" restaurants in China.**

[中文介绍](#中文介绍) | [English](#what-is-this)

---

## What Is This?

Hardcore Food Scout is a structured AI skill (prompt) that turns any LLM with web search capability into a **geek-level food detective**. Instead of relying on manipulated platform ratings, it uses OSINT methodology — cross-referencing real human reviews from news articles, forums, video platforms, and government websites — to find genuinely good restaurants.

### Key Features

- **Anti-Mall Protocol**: Automatically excludes restaurants inside shopping malls (no open flame = no wok-hei)
- **Anti-Tourist-Trap Protocol**: Excludes restaurants within 1km of tourist attractions, train stations, or commercial streets
- **Multi-Dimensional Search Matrix**: Parallel searches across local (S-series), city-wide (C-series), and low-tier-city emergency (T-series) channels
- **Adaptive Retry**: When searches fail, automatically retries with quoted terms, administrative region qualifiers, or alternative angles
- **Survival Verification**: Checks if candidate restaurants are still open before recommending
- **Cross-District Recommendations**: When local data is scarce, searches nearby districts with distance annotations
- **Type C Emergency Protocol**: Special strategies for data-scarce counties and small cities
- **Anti-Hallucination Protocol**: Strict "no source, no recommendation" rule — never fabricates restaurant names

### How to Use

Install as a skill for your AI coding assistant:

```bash
# Claude Code
npx skills add bugmakesprogress/hardcore-food-scout -a claude-code

# Cursor
npx skills add bugmakesprogress/hardcore-food-scout -a cursor

# Or manually copy SKILL.md to your skills directory
```

Then simply ask:

```
余杭区小炒苍蝇馆子推荐
隆回米粉推荐
成都火锅哪家好
```

### Example Outputs

- [余杭区小炒炒菜类苍蝇馆子](examples/yuhang-stir-fry.md) — Type A city, full recommendation with cross-district picks
- [隆回县米粉推荐](examples/longhui-rice-noodle.md) — Type C county, data desert scenario with street-scouting guide

---

## 中文介绍

### 这是什么？

**极客级网络寻味探测器** — 一个让 AI 变身美食侦探的结构化技能（Prompt）。

核心理念：**绕过平台数据封锁，用开源情报分析（OSINT）方法论，从互联网的真实人类评价中挖掘出真正值得去的店。**

### 核心能力

| 能力 | 说明 |
|------|------|
| 🚫 禁商场中餐 | 无明火无锅气的商场餐厅自动排除 |
| 🚫 禁旅游陷阱 | 景区/车站/步行街 1km 内自动排除 |
| 🔍 三维搜索矩阵 | 地名级(S) + 城市级(C) + 县城专属(T) 并行搜索 |
| 🔄 自适应重试 | 搜索穿透失败时自动切换策略 |
| ✅ 存活验证 | 推荐前检查餐厅是否仍在营业 |
| 🚗 跨区推荐 | 本地数据不足时搜索邻近区域并标注距离 |
| 🆘 Type C 应急 | 县城/小城市的特殊搜索协议 + 扫街指南兜底 |
| 🛡️ 反幻觉协议 | 无源不推，绝不编造餐厅名 |

### 安装使用

```bash
# Claude Code / Cursor / Codex
npx skills add bugmakesprogress/hardcore-food-scout
```

或手动将 `SKILL.md` 复制到对应目录：
- Claude Code: `~/.claude/skills/hardcore-food-scout/`
- Cursor: `.cursor/skills/hardcore-food-scout/`

### 版本历史

- **V3.3** (当前): DNA档案降级为 Type C 兜底专用
- **V3.2**: 新增 Type C 应急协议、搜索自适应重试、存活验证、跨区推荐
- **V3.1**: 新增城市级搜索维度(C系列)、跨维度交叉验证
- **V3.0**: 重构搜索矩阵、新增地理扩散、反幻觉硬约束
- **V2.0**: 初始版本

---

## License

MIT — 随意使用、修改、分发。
