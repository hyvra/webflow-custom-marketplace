---
name: element-positioning
description: This skill should be used when the user asks to "move an element", "reorder sections", "fix element position", "element is in wrong place", "prepend element", "append element", "hero at bottom", or needs to reorganize page structure in Webflow.
---

# Element Positioning

Fix misplaced elements and reorganize page structure in Webflow Designer.

## Purpose

Resolve common positioning issues:
- Elements created in wrong containers
- Sections appearing at bottom instead of top
- Duplicate elements scattered across page
- Hero sections outside main wrapper

## Prerequisites

- Webflow Designer must be open and connected
- Site ID and Page ID identified
- `element_tool` and `element_builder` MCP tools available

## Workflow

### Phase 1: Audit Current Structure

1. **Get page structure**
   ```
   Call element_tool with:
   - action: "getAll"
   - context: "Retrieving full page element tree to identify structural issues and misplaced elements"
   ```

2. **Map element hierarchy**
   - Identify main-wrapper or primary container
   - List all top-level sections in order
   - Flag elements outside expected containers
   - Note duplicate elements with same class/name

3. **Document issues**
   ```
   📋 Structure Audit

   Main Container: [element-id]

   Current Order:
   1. navbar ✅
   2. section_about
   3. section_services
   4. hero-section ❌ (should be position 2)

   Issues Found:
   - Hero section at position 4, should be 2
   - Duplicate "hero-fullscreen" outside main-wrapper
   ```

### Phase 2: Plan Corrections

Present correction plan before making changes:

```
📋 Proposed Changes

[1] Delete duplicate elements
    - Remove "hero-fullscreen" (outside main-wrapper)
    - Remove duplicate "Section" at bottom

[2] Reposition hero-section
    Current: Position 4 (after section_services)
    Target: Position 2 (after navbar)
    Method: Delete and recreate at correct position

⚠️ Type "proceed" to apply changes.
```

### Phase 3: Execute Corrections

#### Option A: Delete and Recreate (Recommended for major moves)

1. **Capture element content**
   ```
   Call element_tool with:
   - action: "getStyles"
   - elementId: [hero-section-id]
   - context: "Capturing hero section styles before repositioning"
   ```

2. **Delete misplaced element**
   ```
   Call element_tool with:
   - action: "deleteElement"
   - elementId: [hero-section-id]
   - context: "Removing misplaced hero section for repositioning"
   ```

3. **Create at correct position**
   ```
   Call element_builder with:
   - parentId: [main-wrapper-id]
   - position: "prepend" or specific index
   - elements: [captured structure]
   - context: "Creating hero section at correct position after navbar"
   ```

#### Option B: Move Within Container (For minor adjustments)

Use element reordering if supported:
```
Call element_tool with:
- action: "move"
- elementId: [element-to-move]
- targetParentId: [container-id]
- position: "first" | "last" | index
- context: "Moving element to correct position within container"
```

### Phase 4: Verify

1. **Confirm structure**
   ```
   Call element_tool with:
   - action: "getAll"
   - context: "Verifying page structure after repositioning elements"
   ```

2. **Report results**
   ```
   ✅ Repositioning Complete

   New Structure:
   1. navbar ✅
   2. hero-section ✅ (moved)
   3. section_about ✅
   4. section_services ✅

   Deleted:
   - hero-fullscreen (duplicate) ✅
   - Section (misplaced) ✅

   Preview the page to verify visual appearance.
   ```

## Common Scenarios

### Hero at Bottom

```
Problem: Hero section renders at page bottom
Cause: Element created/moved to end of container

Fix:
1. Get hero element ID
2. Delete from current position
3. Recreate as first child of main-wrapper (after navbar)
4. Reapply hero-section style class
```

### Element Outside Container

```
Problem: Element appears but is outside main structure
Cause: Created with wrong parent or drag-drop error

Fix:
1. Identify orphaned element
2. Capture its content/styles
3. Delete orphaned element
4. Recreate inside correct container
```

### Duplicate Elements

```
Problem: Same section appears multiple times
Cause: Failed delete or copy-paste errors

Fix:
1. Identify all instances by class name
2. Determine which is correctly positioned
3. Delete all duplicates
4. Verify single instance remains
```

## Position Reference

| Position | Method | Use When |
|----------|--------|----------|
| First child | `prepend` | Hero after navbar |
| Last child | `append` | Footer sections |
| Before element | `insertBefore` | Insert between sections |
| After element | `insertAfter` | Add after specific section |
| Specific index | index number | Exact positioning |

## Safety Checks

Before any deletion:
- Confirm element ID matches expected element
- Capture styles/content for recreation
- Check for child elements that need preservation
- Verify no references from other components

## Troubleshooting

### Cannot Find Element
- Refresh page structure with `getAll`
- Check if element is nested inside component
- Verify element wasn't already deleted

### Styles Not Preserved
- Capture styles before deletion
- Check if using style class vs inline styles
- Reapply style class after recreation

### Position Still Wrong
- Verify parent container is correct
- Check for CSS positioning overrides
- Inspect z-index conflicts
