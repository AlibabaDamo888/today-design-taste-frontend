---
name: design-taste-frontend
description: "做或评有辨识度的网站/落地页/产品页/仪表盘：按 brief 定艺术方向，配合普通语言文案与本地响应式浏览器检查；附 subskills、library、tools 脚本。用户说「帮我做个落地页」时用。"
metadata:
  version: "today.1"
  today:
    category: design
    include_in_prompt: [interaction, execution]
allowed-tools: "Read, Write, Bash"
---

# design-taste-frontend（Today 改造版）

完整上游流程见 `references/upstream-skill.md`。

## 何时用 / 何时不用

- **用**：做落地页、产品页、作品集
- **用**：嫌页面一股 AI 味想重做
- **用**：要对一个页面给设计批评
- **不用**：只写文案（用 taste-copywriting）
- **不用**：后端 API 设计

## 怎么做

1. 读 brief 与现有资产，定方向：情绪、参考、配色与字体气质（先方向后细节）。
2. 按方向做：版式、字体、配色、动效、图形；文案走平实语言。
3. 用本地响应检查（scripts/ 下的 Node 脚本，需要 Node）看多视口渲染。
4. 按 finish checks 自查：溢出、对齐、对比度、移动端。

## 规则

- 禁止通用 AI 模板脸（紫渐变、居中三卡片那套）。
- 必须先定方向再写代码。
- 交付前实际检查渲染；没检查要说明。
