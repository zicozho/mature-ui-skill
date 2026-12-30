# Mature UI Design Standard / 成熟产品设计规范

## 1. Task before appearance / 先任务，后视觉

Identify the user, primary task, required data, decisions, and primary action. Preserve existing functionality. Study relevant established products for workflow patterns; document references actually consulted. Build a distinct design rather than copying a proprietary interface.

确定用户、核心任务、必要信息、决策点和主操作。保留现有功能。参考同类成熟产品的任务流程，记录实际查阅的来源，不照搬专有界面。

## 2. Visual foundation / 视觉基础

These are adjustable starting points, not universal requirements.

| Token | Suggested default |
| --- | --- |
| Color | Neutral surfaces, one brand accent, semantic feedback colors |
| Body text | 14–16 px, line height 1.45–1.65 |
| Supporting text | 12–13 px; maintain readability |
| Page title | 24–32 px |
| Section title | 18–20 px |
| Spacing | 4, 8, 12, 16, 24, 32, 48 px |
| Radius | 6–8 px for ordinary controls; adapt to the product |
| Elevation | Borders for boundaries; shadows primarily for overlays |

优先沿用既有设计系统；使用中性色基础与品牌强调色，语义色用于必要反馈。避免默认使用渐变、玻璃、胶囊标签、强阴影及多层卡片。阅读、品牌展示、数据密集产品可根据实际任务调整字号与密度。

## 3. Page patterns / 页面结构

- **Workspace / 工作台:** title and primary action → necessary summary → recent tasks.
- **List / 列表:** title and create action → necessary search and filters → list → pagination or continuation.
- **Form / 表单:** title → fields ordered by task → contextual validation → submit and cancel.
- **Reader / 阅读器:** quiet navigation → main content → tools revealed as needed.
- **Detail / 详情:** identity and key status → decision-relevant data → relevant actions.

Avoid redundant headings, introductory copy and statistics that do not support a decision. Use cards only when items truly form independent groups.

## 4. Interaction / 交互

- Make navigation rows actionable with semantic links, visible focus and keyboard support; do not nest conflicting interactive controls.
- Prefer inline selection or a single flow instead of stacking modal dialogs. Preserve cancellation and back navigation.
- Use action verbs on buttons, plain nouns for navigation, and concise contextual help.
- Reserve prominent status treatments for exceptions or items requiring action; never rely on color alone.
- Reserve image dimensions and match skeleton states to real content geometry.
- Keep critical information near the corresponding decision or confirmation.
- Check responsive layouts, contrast, focus, target size, loading, empty, error, disabled and success states.

## 5. Review / 验收

Capture before-and-after views at identical viewport, data and state. Test real user flows and explain what was retained, removed or changed. State any unverified checks. Do not mistake visual minimalism for usability.
