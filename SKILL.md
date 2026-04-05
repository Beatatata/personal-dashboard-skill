---
name: personal-dashboard
description: >
  一键生成个人多维度监控网站（HTML Dashboard）。包含商务、财务、增长、OKR、运营、团队等
  多个维度的管理面板，采用 Notion 设计风格。适用于自媒体创业者、一人公司、自由职业者。
  触发场景：用户说"帮我做一个管理面板"、"个人 dashboard"、"多维度网站"、"监控面板"、
  "personal dashboard"、"management panel"。
---

# Personal Dashboard Generator

为个人创业者/自媒体人/自由职业者生成一套完整的多维度管理面板网站。

## 触发词
- "帮我做一个管理面板"
- "个人 dashboard"
- "多维度监控网站"
- "一人公司管理系统"
- "帮我搭一套管理页面"

## 设计规范

采用 Notion 设计风格（来自 awesome-design-md）。如果用户指定其他品牌风格，读取对应的 DESIGN.md。

### Notion 风格核心要素
```css
:root {
  --bg-primary: #ffffff;
  --bg-warm: #f6f5f4;
  --text-primary: rgba(0,0,0,0.95);
  --text-secondary: #615d59;
  --text-muted: #a39e98;
  --accent: #0075de;
  --accent-active: #005bab;
  --border: 1px solid rgba(0,0,0,0.1);
  --radius-card: 12px;
  --radius-button: 4px;
  --radius-pill: 9999px;
  --shadow-card: rgba(0,0,0,0.04) 0px 4px 18px, 
                 rgba(0,0,0,0.027) 0px 2.025px 7.85px, 
                 rgba(0,0,0,0.02) 0px 0.8px 2.93px, 
                 rgba(0,0,0,0.01) 0px 0.175px 1.04px;
  --font: Inter, -apple-system, BlinkMacSystemFont, 'Segoe UI', sans-serif;
  --pill-bg: #f2f9ff;
  --pill-text: #097fe8;
}
```

### 排版规则
- Display 标题：48px, weight 700, letter-spacing -1.5px
- Section 标题：26px, weight 700, letter-spacing -0.625px
- 正文：16px, weight 400, line-height 1.5
- 标签/徽章：12px, weight 600, pill 形状

## 面板模块库

根据用户的身份和需求，从以下模块中选择组合：

### 核心模块（建议每个人都有）

| 模块 | 文件名 | 内容 |
|------|--------|------|
| 🏠 首页导航 | index.html | 所有页面的卡片导航入口 |
| 💰 财务看板 | finance.html | 收入/支出/利润/现金流 |
| 🎯 OKR | okr.html | 月度/季度目标与关键结果 |
| 📈 成长记录 | growth.html | 粉丝增长、里程碑、数据趋势 |

### 自媒体/创作者模块

| 模块 | 文件名 | 内容 |
|------|--------|------|
| 💼 商务管理 | business.html | 合作方信息、商单进度 |
| ⚙️ 运营管理 | operations.html | 内容排期、平台数据 |
| 👥 团队状态 | team.html | 团队成员、分工、协作 |
| 📝 稿件 SOP | article-sop.html | 写稿流程标准化 |
| 🎯 选题 SOP | topic-sop.html | 选题策划流程 |
| 📣 投流 SOP | ads-sop.html | 投放流程与策略 |
| 🤝 商单 SOP | deal-sop.html | 商单接洽到交付全流程 |
| 💬 话术库 | pitch-scripts.html | 合作话术、自我介绍模板 |
| 💰 报价单 | pricing.html | 各平台/类型报价 |
| 🪪 品牌档案 | brand-profile.html | 个人品牌定位与人设 |

### 团队管理模块

| 模块 | 文件名 | 内容 |
|------|--------|------|
| 👤 CRM | crm.html | 客户/合作方关系管理 |
| 🎨 设计师方案 | designer-plan.html | 设计师协作与任务 |
| 💬 对话整理 | conversation.html | 重要对话记录与决策 |

## 生成流程

### Step 1: 信息采集

向用户提问（跳过已知信息）：

```
1. 你是做什么的？（自媒体/电商/自由职业/创业者/其他）
2. 你的主要平台是？（公众号/小红书/抖音/B站/YouTube/其他）
3. 你有团队吗？几个人？分别负责什么？
4. 你目前的月收入大概在什么范围？（用于财务面板）
5. 你最想监控和管理的维度是哪些？（可多选）
   - 财务（收入/支出/利润）
   - 内容（选题/排期/发布）
   - 商务（商单/合作/报价）
   - 增长（粉丝/数据/里程碑）
   - 团队（分工/协作/成本）
   - OKR（目标/关键结果）
6. 你喜欢什么设计风格？（推荐 Notion 极简风，也可选其他品牌风格）
```

### Step 2: 确定模块组合

根据用户回答，从模块库中选择 6-15 个模块。

示例组合：
- **自媒体博主（单人）**: 首页 + 财务 + OKR + 成长 + 选题SOP + 稿件SOP + 品牌档案 + 报价单（8个）
- **自媒体团队（3-5人）**: 上述 + 商务 + 运营 + 团队 + 商单SOP + 投流SOP + 设计师方案（14个）
- **自由职业者**: 首页 + 财务 + OKR + CRM + 报价单 + 话术库（6个）

### Step 3: 填充用户数据

让用户提供每个模块需要的数据，或者用占位符先生成框架，用户后续自行填充。

### Step 4: 逐个生成 HTML

每个 HTML 文件遵循统一模板：

```html
<!DOCTYPE html>
<html lang="zh-CN">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>[页面标题] — [用户品牌名] 管理面板</title>
  <style>
    /* Notion 设计系统 CSS 变量 + 组件样式 */
    /* 响应式：1080px / 768px / 480px 三断点 */
  </style>
</head>
<body>
  <nav><!-- 统一导航栏：品牌名 + 核心页面链接 --></nav>
  <main><!-- 页面内容 --></main>
  <footer><!-- 生成时间 --></footer>
</body>
</html>
```

### Step 5: 生成 index.html 首页

首页用卡片网格展示所有模块入口，分组显示。

### Step 6: 交付

将所有文件放入用户指定的文件夹（默认桌面），并用浏览器打开 index.html 预览。

## 注意事项
- 每个 HTML 都是独立单文件，CSS 内联，不依赖外部资源
- 所有页面之间通过相对路径互相导航
- 响应式设计，移动端可用
- 数据占位符用 `[待填写]` 标记，方便用户后续更新
- 不包含任何其他用户的个人信息
- 如果用户指定非 Notion 风格，读取 awesome-design-md 对应品牌的 DESIGN.md

## 快速启动提示词

用户可以直接对 Cola 说：

```
帮我搭一套个人管理面板网站，我是做 [行业] 的，
主要在 [平台] 上做内容，团队有 [X] 个人。
我想监控 [财务/内容/商务/增长/团队/OKR]，
用 Notion 风格。
```
