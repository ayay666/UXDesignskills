## Without this skill, AI or designers working in Figma often focus solely on visual fidelity, neglecting the structural integrity, responsiveness, and maintainability of the interface. This typically results in layouts that are difficult to extend or reuse, text that may overflow, components that poorly adapt to varying screen sizes, and high maintenance overhead for subsequent updates.

## With Figma UI Structure Guardrails, AI can generate or optimize UI in Figma while ensuring both visual consistency and structural maintainability. The skill leverages Frames, Auto Layout, Constraints, and Fill/Hug sizing to place every element in the correct parent container, support responsive designs, scalable lists, tables, and card components, and automatically prevent text overflow or layout inconsistencies, thereby enhancing long-term maintainability and cross-screen adaptability of the UI.

## 在缺乏该技能的情况下，AI 或设计师在 Figma 中创建界面时，往往只注重视觉呈现，而忽视界面的结构完整性、响应性及可维护性。结果通常包括：布局难以扩展或复用、文本可能溢出、组件对屏幕尺寸的适应性差，以及后续修改成本高。

## 引入 Figma UI Structure Guardrails 技能后，AI 可以在 Figma 中生成或优化 UI 时同步保证视觉一致性与结构可维护性。技能通过智能运用 Frame、Auto Layout、约束（Constraints）、填充/自适应尺寸（Fill/Hug sizing） 等机制，确保每个元素位于正确的父容器内，支持响应式布局、可扩展列表、表格与卡片组件，并自动防止文本溢出或布局混乱，从而提升 UI 的长期可维护性与跨屏适应性。

## Features Overview

### Structured UI Construction

- Use Frames as containers for every text, icon, card, or list item.
- Apply Auto Layout for repeated elements to ensure scalability.
- Constrain fixed screen regions like top bars, bottom navigation, and floating controls.

### Visual vs Content Separation

- Treat text as content, not decoration.
- Maintain hierarchical separation for titles, body text, and auxiliary information.
- Avoid floating or mis-sized text.

### Overflow Prevention

- Automatically validate child elements against their parent bounds after edits.
- Final verification ensures all text and main UI elements reside within their intended containers.

### Scaling & Resizing Existing UI

- Maintain nested content proportional scaling.
- Choose fill, fit, or maintain aspect ratio for target dimensions.
- Automatically adjust padding, icons, lists, tables, and spacing.

### Table and Card Management

- Structured tables: Table → Row → Cell.
- Cards: Card → Card Header + Card Content, grouping body, metadata, and helper text.
- Supports Auto Layout and Fill/Hug sizing.

### Icons and Text Standards

- Prefer existing icon libraries or mature icon sets.
- Follow even-number rhythm for font size, line height, and spacing.
- Newly created text uses local styles or even sizes by default.

### Validation and Reporting

- Provides root node ID, changes made, and created/repaired major regions.
- Automatically checks for overflow, Auto Layout, constraints, and text nesting.
- Generates structured reports for verification and maintainability.

## Implementation Details

### Inspect First

- Read target nodes, children, text nodes, and major component groups.
- Identify structured UI vs freeform visual elements.
- Detect obvious source design issues (clipped text, uneven padding, fixed-size errors).

### Define Layout Roles

- Classify each area: top bar, header, scrollable content, card list, bottom nav, floating action, etc.
- Decide fixed, scrollable, fill, or hug behavior.

### Build Containers

- Panels, lists, tables, and toolbars are Frames.
- Repeated rows/items are placed in parent Auto Layout Frames.
- Multi-level text cards: create semantic text subframes before combining.

### Human-like Auto Layout

- Vertical layout for forms, lists, cards, panels.
- Horizontal layout for toolbars, icon+label rows, table rows.
- Apply intentional padding and spacing, preferring even-number values.

### Text Handling

- Text must be inside the correct parent Frame, grouped by role.
- Paragraphs: fixed width + auto height; short labels: auto width.
- Avoid using text nodes as layout spacers.

### Overflow Check

- Verify all children remain within parent bounds.
- Fix unintended overflows while allowing intentional overlays.

### Scaling Existing UI

- Record original frame sizes and child geometry.
- Apply proportional scaling to nested content and reposition modules.
- Validate that text, icons, lists, and spacing remain proportional.

### Final Validation

- Ensure all requested content exists and text nodes are intact.
- Check Auto Layout, constraints, Fill/Hug sizing.
- Generate structured reports with root node, major regions, layout patterns, and overflow issues.

## Usage Guidelines

- Preserve user-requested content and scope first.
- Ensure structurally maintainable files: correct parent frames, meaningful Auto Layout, constraints, and sizing.
- Fix obvious reference design problems but do not blindly copy errors.
- Prioritize structural correctness over visual matching if conflicts arise.
- Provide verifiable structural information for every new or modified node.

## 功能概览 / Features

### 结构化 UI 构建

- 使用 Frame 容器组织每个文本、图标、卡片、列表项。
- 为重复项使用 Auto Layout，保证可扩展性。
- 固定屏幕区域（如顶部状态栏、底部导航）使用约束。

### 视觉与内容分离

- 文本被视为内容而非装饰。
- 保持标题、正文、辅助信息的分层嵌套。
- 避免文本漂浮或尺寸不当。

### 防止溢出 / Overflow Prevention

- 编辑后自动检查子节点是否超出父容器。
- 支持最终验证，确保文本和主要 UI 元素都在正确容器内。

### 现有 UI 缩放与调整

- 保持嵌套内容比例缩放。
- 根据目标宽高选择填充、适应或保持比例。
- 自动调整内间距、图标、列表、表格，保证视觉与结构一致。

### 表格与卡片管理

- 表格结构化为 Table → Row → Cell。
- 卡片分为 Card → Card Header + Card Content，正文、元数据、辅助文本分组。
- 支持自动布局、填充/自适应尺寸。

### 图标与文本规范

- 图标优先使用现有库或成熟图标集。
- 文本大小、行高、间距遵循偶数节奏，保证界面整齐。
- 新增文本尽量使用本地样式或偶数字号。

### 最终验证与报告

- 提供根节点 ID、修改情况、创建或修复的主要区域。
- 自动检查溢出、Auto Layout、约束和文本嵌套。
- 生成可复查的结构化报告，方便用户验证和维护。

## 实现细节 / Implementation Details

### 检查与分析 / Inspect First

- 读取目标节点、子节点、文本节点和主要组件。
- 区分结构化 UI 与自由视觉艺术。
- 识别源设计问题，如文本裁剪、间距不均、固定尺寸错误。

### 定义布局角色 / Define Layout Roles

- 分类每个区域角色（顶部栏、页眉、滚动内容、卡片列表、底部导航、浮动操作等）。
- 决定固定、滚动、填充或自适应行为。

### 构建容器 / Build Containers

- 面板、列表、表格、工具栏均为 Frame。
- 反复行/项使用父 Auto Layout Frame。
- 多文本层次卡片先创建语义文本子 Frame，再组合。

### 人性化 Auto Layout / Human-like Auto Layout

- 垂直堆叠用于表单、列表、卡片。
- 水平布局用于工具栏、图标+标签行、表格行。
- 设置合理间距和填充，避免奇数值，优先偶数节奏。

### 文本处理 / Text Handling

- 文本必须在父 Frame 内，按角色分组。
- 段落固定宽度+自适应高度；短标签使用自适应宽度。
- 避免文本作为布局占位符。

### 溢出检查 / Overflow Check

- 所有编辑后验证子元素与父元素边界。
- 修复非故意覆盖的溢出。

### 现有 UI 缩放 / Scaling Existing UI

- 记录原始尺寸和子节点几何信息。
- 按比例缩放模块，重定位模块。
- 验证缩放后的文本、图标、列表、内间距保持一致。

### 最终验证 / Validation

- 确认所有请求内容存在，文本节点完整。
- 检查 Auto Layout、约束、填充/自适应尺寸。
- 生成结构化报告，包括根节点、主要区域、布局模式和溢出情况。

## 使用规范 / Usage Guidelines

- 优先保持用户请求内容和范围。
- 确保文件结构可维护：父 Frame、Auto Layout、约束、填充/自适应尺寸。
- 修复参考设计中明显的问题，但不盲目复制错误。
- 区分视觉匹配与结构正确性：视觉接近但结构错误的优先改正。
- 对每个新增或修改节点，提供可验证的结构信息。
