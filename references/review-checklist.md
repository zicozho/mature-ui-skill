# UI Review Checklist / 前端验收清单

Mark each item only after checking it. Record evidence, or mark N/A with a reason or Not tested with a limitation.

## Design / 设计

- [ ] Remove non-semantic list color bars. / 删除无语义色条。
- [ ] Remove redundant copy; keep necessary constraints and help. / 删除重复文案，保留必要约束。
- [ ] Avoid nested modal dialogs. / 避免多层模态弹窗。
- [ ] Use plain labels and action verbs. / 栏目写名称，按钮写动作。
- [ ] Perform a second pass for unnecessary cards, badges, metrics, icons, and containers. / 对无任务价值的元素进行二次删减。
- [ ] Reserve prominent status labels for genuine attention needs. / 醒目标记优先用于需关注的状态。
- [ ] Study relevant mature products and record actual references. / 查阅并记录成熟同类产品参考。
- [ ] Verify typography, spacing, alignment and consistent component styling. / 检查字体、间距、对齐与一致性。

## Interaction / 交互

- [ ] Preserve all necessary business functions and complete primary tasks. / 保留必要业务功能，验证主要任务。
- [ ] Make navigation rows appropriately actionable with keyboard focus. / 导航型列表支持整行点击与键盘焦点。
- [ ] Reserve image space to prevent layout shift. / 图片预留尺寸，避免布局跳动。
- [ ] Match skeleton layouts to loaded content. / 骨架屏与实际内容结构一致。
- [ ] Verify desktop and mobile layouts, loading, empty, error, disabled and success states. / 检查桌面、移动及各交互状态。
- [ ] Check contrast, focus, accessible labels and target sizes. / 检查对比度、焦点、无障碍标签及目标尺寸。

## Evidence / 证据

- [ ] Capture identical-viewport before-and-after screenshots when editing an existing UI. / 现有界面改造使用同视口截图对比。
- [ ] Document reasons for retained, removed and changed elements. / 记录保留、删除及修改理由。
- [ ] List tests run and any unverified checks. / 列出已测试和未验证项目。

Do not claim acceptance if a core task fails, a state is unreadable, an interaction is inaccessible, or a visible layout shift remains. Never invent screenshots or test results.
