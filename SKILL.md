---
name: mature-ui
description: Design, implement and audit mature product interfaces; remove gratuitous AI-style decoration and prioritize task flow, typography, stable layouts and real interaction states.
---
# 成熟产品 UI 设计规范
## 执行顺序
1. 明确用户、任务、页面主操作及必要信息；保留现有业务能力。
2. 选择同类成熟产品的真实任务流程作为参考，记录参考来源；未查阅不得声称已参考。
3. 先做信息架构和无装饰线框，再定义视觉系统，最后实现交互。
4. 修改前后截图，使用同一视口、数据和状态比对；检查桌面、移动、键盘、加载、空态、错误态。无法运行时明确未验证。
## 十条核心检查
- 删除无语义的列表左侧彩条；有真实状态含义时可保留。
- 删除重复说明；保留风险、约束和必要帮助。
- 不叠加模态弹窗；用同层选择器、内联表单或分步流程，保证返回与取消。
- 按钮写动作，栏目写名称；避免营销式拟人文案。
- 再删一遍无任务价值的指标、筛选、图标、分隔及容器；不得删除必要功能。
- 醒目标签优先给异常或需要行动的状态；不只依靠颜色表达。
- 图片预留宽高或比例，加载时保持操作位置稳定。
- 导航型列表整行可点，支持键盘与焦点；避免嵌套交互控件。
- 参考成熟同类产品的任务顺序，例如订单合计靠近提交动作。
- 骨架屏贴合实际内容结构，复用组件，不用无意义的随机灰条。
## 默认设计令牌（建议值，不是视频原文）
- 中性色为主，单一品牌强调色；语义色用于反馈。遵循现有品牌配色。
- 正文 14–16px，辅助 12–13px，页面标题 24–32px，行高 1.45–1.65；阅读正文按阅读场景另定。
- 间距 4/8/12/16/24/32/48px；常规圆角 6–8px，按产品既有系统调整。
- 边框优先于阴影；阴影主要表达浮层；不默认使用渐变、玻璃、胶囊或大面积卡片。
- 页面只有一个明确的主操作层级；列表优先平面排版，只有独立内容单元才用卡片。
- 正文对比度至少 4.5:1（普通文字）；交互目标满足 WCAG 2.2 AA 的尺寸或间距例外要求，移动端优先 44px。
## 页面模板
- 工作台：标题与主操作 → 必要摘要 → 最近任务列表。
- 列表：标题/新建 → 必要搜索筛选 → 列表 → 分页或继续加载。
- 表单：标题 → 按任务排序的字段 → 必要反馈 → 提交/取消。
- 阅读器：低干扰导航 → 正文 → 按需出现的笔记和跟读工具；不重复工具入口。
## 验收
逐项检查十条规则、任务完整性、视觉一致性、可访问性、响应式、加载布局稳定性。任何关键任务无法完成、交互失效、状态不可辨识或明显布局跳动均不得宣称通过。输出修改前后证据、保留/删除理由及未验证项。不要为了通过检查机械删除信息。

## References
- [Design standard](references/design-standard.md): design decisions and implementation defaults.
- [Review checklist](references/review-checklist.md): evidence-based release review.

Apply these rules as defaults, not as a fixed aesthetic. Follow the project's established design language and user requirements.
