# Figure解读 图片嵌入规范变更记录

## 2026-08-18：从「整页大图」改为「每个 sub-panel 独立图片」

### 问题
原 skill 规范「每图只放一张完整整图，禁止把 panel/图标碎片堆进笔记」与 vault 实际惯例不符。

### 修正后的规范
- **每个 sub-panel 对应一张独立的高清子图**（`![[<sha256>.png]]`）
- 嵌入位置：`**Panel X**` 标题之后、原文 legend (`>`) 之前
- 图片来源：从 canonical 主 PDF 以 300dpi 裁剪子 panel bbox（参考 `scripts/render_pdf_figure.py` 扩展版）
- 共享 panel（如 Panel D,E 同图区域）可共用一张图片

### Vault 惯例依据
- Xu et al. 2026 Nature 范例笔记：每个 Panel A-K 各嵌入一张独立 PNG
- vault 内 461+ 个 `Pasted image*.png` 引用广泛使用此格式
- 其他已有笔记（reshef, avdeeva 等）也采用 sub-panel 独立图片

### 待完成
- [ ] SKILL.md 第 115 行：修正「每图只放一张完整整图」规则
- [ ] figure_interpretation.md：同步更新图片嵌入规范说明
- [ ] 提交 PR 到 paper-notes 仓库

### 相关文件
- Wang 论文范例：`05 Literature/wangSpatiallyCoordinatedKeratinocytefibroblast2026/Figure解读_wangSpatiallyCoordinatedKeratinocytefibroblast2026.md`
- Xu 论文范例：`05 Literature/xuProteasomeguidedHaemSignalling2026/Figure解读_xuProteasomeguidedHaemSignalling2026.md`
