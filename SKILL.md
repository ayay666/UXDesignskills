---
name: figma-ui-structure-guardrails
description: Use this skill whenever creating, modifying, repairing, redrawing, or generating UI screens inside Figma. Trigger automatically for any request to draw UI in Figma, create a Figma screen, convert a reference into a Figma UI, redesign a layout, resize an existing UI, fix overflow, prevent lost text, or make AI-generated Figma work more human-maintainable. This skill is about both visual quality and editable structure: frames, auto layout, constraints, text containment, responsive sizing, overflow prevention, and preserving or improving an existing UI's proportions while scaling or restyling.
---

# Figma UI Structure Guardrails

## Core Principle

Do not draw UI as a flat picture. Build it as a maintainable interface:

- Use frames as containers.
- Put every text, icon, chart, list item, and decorative layer inside the correct parent frame.
- Use auto layout where the content has a natural row/column structure.
- Use constraints for fixed screen regions such as system top bars, bottom action bars, floating controls, and pinned navigation.
- Use absolute positioning only for visual art, maps, overlays, or 2.5D compositions where auto layout would be unnatural.
- Validate containment and overflow before finishing.

When visual matching conflicts with maintainable structure or basic design correctness, prefer the maintainable and correct structure. If the source design has obvious flaws, fix them and explain the intentional deviation.

## What AI Usually Does Well

Use direct batch operations for tasks with a clear existing target:

- Change color palettes across pages or frames.
- Resize an existing UI when the visual structure already exists.
- Apply proportional scaling to existing modules.
- Replace text or values while preserving an existing layout.
- Align already-created objects when the intended geometry is clear.

## What AI Must Be Careful With

When creating or redesigning UI, guard against these failure modes:

- Creating from scratch without a strong structure.
- Using rectangles as containers instead of frames.
- Creating frames without meaningful auto layout.
- Using auto layout mechanically, in a way a human designer would not.
- Putting every region into one long auto-layout stack when some regions should be pinned to the top or bottom of the screen.
- Using spacer frames to fake layout relationships that should be handled by constraints, separate regions, scroll containers, or fill/hug sizing.
- Letting content exceed the parent frame.
- Giving text random fixed sizes or auto widths.
- Leaving text floating outside its intended parent frame.
- Fixing card, list item, or form-section heights even though the content should be allowed to grow.
- Blindly matching a flawed reference image, including uneven padding, off-center text, or unreasonable line-height.
- Making visual results that look close in a screenshot but are structurally hard to maintain.

## Required Workflow

1. Inspect first.
   - Read the target node, direct children, text nodes, and major component groups.
   - Identify which areas are structured UI and which are freeform visual artwork.
   - Reuse existing spacing, typography, colors, and component patterns.
   - Identify obvious problems in the source design, such as clipped text, uneven padding, incorrect vertical alignment, fake spacing, or non-responsive fixed sizes.

2. Decide each major part's real layout role before drawing.
   - Name the role of each region: system top bar, page header, scrollable content, card list, form section, local action, bottom page action, bottom navigation, floating action, modal, or artwork.
   - Decide whether the region belongs in the main content flow, should be pinned to an edge, should scroll, or should hug its content.
   - Do not start by copying coordinates. First decide what each part means and how it should respond when the parent resizes.

3. Build or edit containers before visuals.
   - Cards, panels, sidebars, headers, lists, forms, tables, and toolbars must be frames.
   - Repeated rows/items should be frames inside a parent auto-layout frame.
   - For cards or panels with multiple text levels, create semantic text subframes before combining them with the outer card. Example: `Card` contains `Card Header` for title/status/action and `Card Content` for body rows, helper copy, metadata, or descriptions. Do not put title and body text as loose siblings without a named content frame.
   - A rectangle may be used as a background layer only when it sits inside a frame.

4. Use human-like auto layout.
   - Use vertical auto layout for stacked sections, panels, forms, lists, and cards.
   - Use horizontal auto layout for toolbars, nav rows, metric rows, icon+label rows, and table rows.
   - Set padding and gap intentionally.
   - Prefer even-numbered padding, gaps, widths, heights, radii, and offsets for UI structure. Avoid odd spacing values such as `7`, `13`, `15`, or `17` unless matching an existing design-system token, platform safe-area value, or unavoidable source spec.
   - Use `HUG` for content-sized labels and buttons.
   - Use `FILL` for columns or content regions that should stretch.
   - Avoid auto layout for isometric art, map layers, complex overlays, and decorative HUD geometry.

5. Treat text as content, not decoration.
   - Text must be nested inside its visual parent frame.
   - Separate text hierarchy into meaningful frames. Title, subtitle, metadata, descriptions, helper copy, validation messages, and bullet/list content should be grouped by role before being placed into the larger card, form row, or panel.
   - Prefer fixed width plus auto height for paragraphs and long labels.
   - Prefer auto width only for short labels, numbers, badges, and buttons where the parent can hug.
   - Prefer even font sizes for newly created UI text. Avoid odd font sizes such as `13` or `15` unless they already exist as an approved local style, design-system token, or explicit source requirement.
   - Ensure line height is set and text does not clip.
   - Do not leave text nodes floating above frames just because they visually overlap.

6. Prevent overflow.
   - After every meaningful edit, check child bounds against parent bounds.
   - Fix any text or UI child outside its parent unless it is an intentional overlay.
   - For final validation, scan text nodes and major UI children against their direct parent frames, not only against the root screen.

7. Preserve existing UI when resizing.
   - If the user asks to scale an existing UI, scale nested content, not only outer frames.
   - Use content-level scaling such as `rescale` when appropriate.
   - Verify that text, icons, lists, charts, and internal spacing all changed proportionally.
   - If the target aspect ratio differs, choose whether to fill width, fill height, or fit without cropping based on the user's priority.

## Priority Rules

Use this order when requirements compete:

1. Preserve the user's requested content and scope.
2. Keep the file structurally maintainable: correct parent frames, meaningful auto layout, constraints, and fill/hug behavior.
3. Fix obvious design-spec problems in the reference, such as uneven padding, text visibly off-center in a control, clipped content, or fake spacer-based layout.
4. Match the reference visual style, proportions, color, typography, and spacing as closely as possible after the above are satisfied.

Do not blindly reproduce a flawed reference. If a reference button label is visibly too low, for example, center the label with balanced vertical padding rather than adding odd top spacing to match the error.

## Region Role Rules

Before drawing, classify each top-level and repeated region:

- `System top bar` or `status bar`: fixed height, fill width, placed at the very top of the parent with no fake gap unless the parent intentionally includes safe-area padding. Use left, right, and top constraints.
- `Page header`: belongs near the top content. It may be in the content flow, but should not contain unrelated status-bar or bottom-action elements.
- `Main content` or `scroll content`: contains lists, forms, cards, charts, and explanatory copy. Use fill width and either hug height or a scroll/content frame depending on the target screen.
- `Card`, `list item`, or `form section`: usually fill width and hug height. Avoid fixed height unless the item is intentionally fixed-size and all future content is known.
- `Card header`: contains the card title, leading icon, status badge, summary value, or local action. It should be a named frame inside the card, usually horizontal or vertical auto layout depending on content.
- `Card content`: contains supporting descriptions, helper text, metadata rows, bullet points, field values, charts, or lists. It should be a named frame inside the card, usually vertical auto layout. When content has several rows, create row frames inside this content frame.
- `Page-level bottom action`: if visually separated from the main content and intended to remain at the bottom, make it a separate bottom region with left, right, and bottom constraints. Do not place it in the main content frame and push it down with spacers.
- `Local action`: if the button belongs to an input, row, card, form step, or content module, keep it inside that module's auto layout.
- `Bottom navigation` or `tab bar`: fixed height, fill width, bottom constrained, separate from scrollable content.
- `Floating action`: constrain to the appropriate screen edges and keep it outside the scrolling content unless it is meant to scroll.

For mobile screens, a common maintainable structure is:

1. Root screen frame.
2. Fixed top system region when present.
3. Header/content container or scrollable content region.
4. Fixed bottom action or navigation region when present.

Avoid using empty spacer frames to simulate this structure.

## Figma Implementation Rules

- Before writing: inspect node IDs, dimensions, hierarchy, and layout modes.
- During writing: make small, reversible changes and return mutated node IDs.
- Never rely only on visual similarity; validate node structure.
- If the original structure is poor, prefer creating a structured copy next to the original or replacing only the requested local structure, so the user can compare and recover easily.
- When modifying an existing design, only touch the requested area unless the user asks for a broader change.
- When fixing overflow, do not redesign unrelated elements.
- When replacing a bad structure, remove or convert only the bad local structure, not the whole screen.

## Container Rules

Use a frame when an element visually owns content:

- Card
- Modal
- Panel
- Sidebar
- Header
- Toolbar
- Table
- List row
- Form row
- Metric tile
- Chart module

For cards and panels with text hierarchy:

- The outer `Card` frame owns fill, stroke, radius, padding, and overall vertical auto layout.
- Use a `Card Header` frame for title-level content. If the card has only a title, the title still belongs in this header frame when there is also body content.
- Use a `Card Content` frame for lower-level content. Descriptions, metadata, helper copy, warning lines, and bullet-like rows belong here.
- If `Card Content` has multiple lines or facts, place each line or fact inside a named row frame when that improves editing, alignment, or future expansion.
- Do not place title text and body text as unrelated loose siblings in the outer card when their roles differ.
- Do not use text nodes themselves to create hierarchy through position alone. The hierarchy must be visible in the layer tree.

Use a rectangle only for:

- Background fill inside a frame
- Mask or artwork layer
- Isometric/2.5D shape

Use a line for:

- Dividers and separators.
- Simple horizontal or vertical rules.
- Table, list, card, and form-section separator strokes when a line is the intended object.

Do not use thin rectangles as dividers by default. Only use a rectangle for a divider-like visual when it is actually a filled band, mask, or background strip with meaningful area.

## Sizing and Constraints Rules

Choose sizing from the component's real behavior, not from the current screenshot only:

- Use `FILL` width for regions that should follow their parent width, including top bars, bottom bars, full-width cards, lists, form sections, and primary page actions.
- Use `HUG` height for content containers that should grow when text or rows are added, including cards, list items, form groups, description blocks, and content sections.
- Use fixed height only for elements with a true fixed role: system status bars, fixed navigation bars, fixed-size controls, icons, avatars, thumbnails, and buttons with a specified control height.
- Use fixed width for predictable text columns, table cells, thumbnails, and controls whose width is intentionally specified.
- Avoid fixed card heights unless the card is intentionally a fixed tile. A card that can gain another text line or field should hug its contents.
- For pinned screen elements, set constraints deliberately: top bars use left/right/top; bottom actions and nav bars use left/right/bottom; floating controls use the relevant edge pair.
- Do not use empty spacer frames to pin top or bottom elements. Use a separate region, constraints, or a fill-sized content area between pinned regions.
- If a spacer is used, it must represent real flexible empty space and be named clearly. It must not hide an avoidable structural problem.

## Numeric Rhythm Rules

Prefer a stable even-number rhythm for newly created Figma UI:

- Padding and gaps should usually be even numbers: `2`, `4`, `6`, `8`, `10`, `12`, `16`, `20`, `24`, `28`, `32`, etc.
- Component heights and radii should usually be even numbers, especially buttons, chips, inputs, cards, list rows, and status regions.
- Font sizes should usually be even numbers: `10`, `12`, `14`, `16`, `18`, `20`, `22`, `24`, etc.
- Line heights should usually be even numbers or approved text styles.
- Avoid odd values like `7`, `13`, `15`, `17`, `19`, `21` when creating new UI unless one of these is true:
  - The value is inherited from an existing local text style, paint style, component, or token.
  - The value is a platform/system value that must be preserved.
  - The user explicitly asks for that exact value.
  - The source design uses it and changing it would visibly break matching or alignment.
- When correcting AI-generated Figma work, normalize incidental odd padding/gap/font values to the nearest even design rhythm while preserving the intended visual density.

## Icon Rules

Do not hand-draw icons by default.

Icon source priority:

1. Use the user's provided icon library, design-system icon components, or existing Figma icon components.
2. If no icon library is provided, use a mature external icon set such as Iconify, Lucide, Material Symbols, or Phosphor.
3. Only hand-draw an icon when the required symbol is extremely simple or no suitable icon exists.

When using icons:

- Keep icons as reusable components or imported vector assets when possible.
- Keep icon style consistent within the screen.
- Put icons inside the correct parent frame, such as a button frame, table cell frame, nav item frame, or metric row frame.
- Do not create one-off loose vector drawings when an icon library equivalent exists.
- Do not build icons from random rectangles, ellipses, and lines unless it is intentional artwork.

## Text Rules

For every text node:

- It must have a clear parent frame.
- It must sit within that parent frame's bounds unless intentionally overlaid.
- It must belong to the right semantic text group. For example, a card title belongs in `Card Header`; body lines, helper copy, and secondary details belong in `Card Content`; form labels and values belong in a `Field` or `Field Content` frame.
- It must use predictable sizing:
  - Short label: auto width or hug.
  - Paragraph: fixed width plus auto height.
  - Data table cell: fixed width, clipped or wrapped intentionally.
  - Button text: inside an auto-layout button frame.
- New text should prefer even font sizes. Use local text styles first; if no style exists, choose even sizes unless there is a clear product or platform reason not to.
- It must not be used as a layout spacer.
- Text inside controls should look optically centered unless the design system specifies otherwise.
- If a source design has visibly uneven vertical padding or text sits too low/high in its container, correct the container padding and alignment instead of copying the flaw.
- Preserve copy exactly unless the user asks to change content.
- If the source uses unavailable fonts, choose a stable available fallback and mention the substitution when it materially affects the result.

## Auto Layout Rules

Auto layout should feel like a designer built it:

- Parent frames define padding and gap.
- Child order matches reading order.
- Nested frames represent meaningful groups, not arbitrary wrappers.
- Text hierarchy gets its own nested frames. A card with a title and several body lines should usually be `Card` -> `Card Header` + `Card Content`, with the body lines grouped inside `Card Content`.
- Buttons and chips hug their contents.
- Lists and tables use repeated row frames.
- Do not mix random absolute positions inside a frame that should be a clean row or column.
- Do not put top bars, bottom page actions, bottom navigation, or floating controls into the same main content stack merely to achieve vertical placement.
- Do not rely on a long chain of spacer frames to match a screenshot. Prefer semantic regions, constraints, fill sizing, and hug sizing.
- When using auto layout, child order must match reading order and editing order.
- Make padding symmetric when the UI element calls for visual centering, especially buttons, chips, input fields, and badges.
- Use even-numbered auto-layout gaps and padding by default. If an odd value appears, verify it comes from an existing token/style or intentional visual requirement.

## Table Rules

Do not build tables from loose text plus loose divider lines.

Tables must be structured as nested frames:

1. `table frame`
   - The outer container for the whole table.
   - Uses vertical auto layout.
   - May provide the table border and divider color through its fill.
   - Uses `1px` gap between rows when row dividers are needed.

2. `row frame`
   - One frame per row.
   - Uses horizontal auto layout.
   - Every row must have the same cell structure and column order.
   - Deleting a row should mean deleting one row frame.

3. `cell frame`
   - The smallest table unit.
   - Contains the cell text, icon, status badge, action button, or any other cell content.
   - Uses padding and alignment to control the cell content.
   - Uses fixed or fill width consistently for columns.

Preferred divider approach:

- Use the parent table frame's fill as the divider color.
- Give the table auto layout a `1px` gap.
- Give each row or cell its own fill.
- Avoid drawing many separate line elements for row and column dividers.

Table editing requirements:

- Text and icons must move with their cell frame.
- Cells must move with their row frame.
- Rows must move with the table frame.
- Do not leave table labels, values, icons, or dividers as independent floating elements.
- If the user deletes a row, no orphaned text, icons, or divider lines should remain.
- If the user deletes or resizes a column, the same cell position should be updated across every row.

## Scaling Existing UI

When resizing an existing Figma UI:

1. Record original frame size and direct child geometry.
2. Resize the target frame.
3. Apply proportional scaling to each major module so nested content scales too.
4. Reposition scaled modules using the same ratio.
5. Check for Figma-specific problems:
   - Groups may report bounds differently after `rescale`.
   - Frames may resize without scaling their children if `resize` is used incorrectly.
   - Constraints may move children unexpectedly.
6. Screenshot and run text-bound checks before finishing.

## Validation Checklist

Before saying the work is done:

- All requested content exists.
- Text nodes are not lost.
- Text nodes are inside the intended parent frame, not merely inside the root screen.
- No important child exceeds its direct parent frame.
- Cards/panels/lists are frames, not loose rectangles.
- Cards and panels with multiple text levels have explicit `Header` and `Content` text frames rather than loose title/body siblings.
- Icons come from the user's icon library or a mature icon set unless there is a clear exception.
- Tables are built from table, row, and cell frames rather than loose text and loose lines.
- Auto layout is used for structured rows/columns.
- New padding, gaps, control dimensions, radii, font sizes, and line heights follow an even-number rhythm unless an approved style/token/source requirement explains an odd value.
- Pinned regions use constraints rather than fake spacer positioning.
- Content containers that may grow use hug height instead of fixed height.
- Visual screenshot matches the requested outcome except for intentional corrections to flawed source design.
- Any intentional correction to the source design is explained.
- Only the requested area changed.

## Final Report Requirements

When finishing Figma UI work, report enough structure for the user to verify that the result is maintainable:

- Root node ID and name.
- Whether the original was edited or a structured copy was created.
- Major regions created or repaired, such as top bar, header, main content, cards, bottom action, or nav.
- Which regions use auto layout, fill, hug, fixed sizing, or edge constraints.
- Whether direct-parent overflow validation passed.
- Any intentional deviations from the source design because the source was structurally or visually flawed.

## Useful Final QA Script Pattern

When using Figma Plugin API, validate important child bounds against their direct parent, not only the root screen:

```js
const root = await figma.getNodeByIdAsync("NODE_ID");
const issues = [];

function isIntentionalOverlay(node) {
  return node.name.includes("Overlay") || node.name.includes("Floating") || node.name.includes("Absolute");
}

function checkChild(child, parent) {
  if (!child.absoluteBoundingBox || !parent.absoluteBoundingBox) return;
  if (isIntentionalOverlay(child)) return;

  const b = child.absoluteBoundingBox;
  const pb = parent.absoluteBoundingBox;
  const x = b.x - pb.x;
  const y = b.y - pb.y;
  const right = x + b.width;
  const bottom = y + b.height;
  const tolerance = 1;

  if (x < -tolerance || y < -tolerance || right > parent.width + tolerance || bottom > parent.height + tolerance) {
    issues.push({
      id: child.id,
      name: child.name,
      type: child.type,
      parentId: parent.id,
      parentName: parent.name,
      relBounds: { x, y, right, bottom, width: b.width, height: b.height },
      parentSize: { width: parent.width, height: parent.height }
    });
  }
}

function walk(parent) {
  if (!("children" in parent)) return;
  for (const child of parent.children) {
    checkChild(child, parent);
    walk(child);
  }
}

walk(root);
return { rootId: root.id, issueCount: issues.length, issues };
```

## Operating Standard

If the user asks for Figma UI work, optimize for both:

1. What the user sees.
2. How the file is structured for future editing.

The job is not complete until both are acceptable.
