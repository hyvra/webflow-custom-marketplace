---
name: bulk-text-replacer
description: This skill should be used when the user has "multiple text changes", "client revision list", "find and replace text", "update content across sections", "14 changes to make", "text corrections", or needs to apply a checklist of text edits across a Webflow site.
---

# Bulk Text Replacer

Apply multiple text changes across a Webflow site efficiently with tracking and validation.

## Purpose

Handle client revision requests involving multiple text updates:
- Process numbered change lists
- Find elements by current text content
- Track change status (pending/applied/failed)
- Generate before/after reports

## Prerequisites

- Webflow Designer connected for static page content
- Site ID identified
- Change list provided by user

## Workflow

### Phase 1: Parse Change List

1. **Extract changes from user input**

   Accept formats:
   - Numbered list: "1. Change X to Y"
   - Table format: "| Current | New |"
   - Informal: "Update the heading from X to Y"

2. **Structure changes**
   ```typescript
   interface TextChange {
     id: number;
     section: string;        // Where to find it
     searchText: string;     // Current text to find
     newText: string;        // Replacement text
     status: 'pending' | 'applied' | 'failed' | 'skipped';
     notes?: string;
   }
   ```

3. **Present structured list**
   ```
   📋 Text Changes Parsed (14 items)

   [1] Section: Process
       Find: "THREE PHASES, ONE CREW"
       Replace: "THREE PHASES"
       Status: ⏳ Pending

   [2] Section: Phase 1
       Find: "PLAN AND PERMIT FIRST"
       Replace: "CONSULT, PLAN AND PERMIT"
       Status: ⏳ Pending

   ...

   ⚠️ Review and type "proceed" to begin.
   ```

### Phase 2: Locate Elements

For each change, find the target element:

1. **Search by text content**
   ```
   Call element_tool with:
   - action: "findByText"
   - searchText: [current text]
   - context: "Locating element containing specific text for bulk update operation"
   ```

2. **Handle search results**
   - **Found (1 match)**: Ready to update
   - **Found (multiple)**: Ask user to specify which
   - **Not found**: Mark as failed, suggest alternatives

3. **Update tracking**
   ```
   🔍 Element Search Results

   [1] ✅ Found: "THREE PHASES, ONE CREW"
       Element: heading-large (ID: abc123)

   [2] ✅ Found: "PLAN AND PERMIT FIRST"
       Element: phase-title (ID: def456)

   [3] ⚠️ Multiple matches: "Learn More"
       - Button in hero (ID: btn1)
       - Link in footer (ID: btn2)
       → Which to update? (1/2/both/skip)

   [4] ❌ Not found: "Contact Us Today"
       Suggestions: "Contact Us" or "Get In Touch"
   ```

### Phase 3: Preview Changes

Show complete preview before applying:

```
📋 Preview: Bulk Text Update

Site: [Site Name]
Total Changes: 14

Changes Ready (12):
┌────┬─────────────────────┬─────────────────────┬──────────┐
│ #  │ Current Text        │ New Text            │ Element  │
├────┼─────────────────────┼─────────────────────┼──────────┤
│ 1  │ THREE PHASES, ONE   │ THREE PHASES        │ h2       │
│ 2  │ PLAN AND PERMIT...  │ CONSULT, PLAN...    │ h3       │
│ 3  │ before project...   │ ...before work...   │ p        │
└────┴─────────────────────┴─────────────────────┴──────────┘

Requires Attention (2):
- [3] Multiple matches - needs selection
- [4] Not found - needs correction

---

Options:
- Type "all" to apply all ready changes
- Type numbers to skip (e.g., "1,5,7")
- Type "review" to fix attention items first
```

### Phase 4: Apply Changes

Process each approved change:

```
🔄 Applying Changes...

[1] ✅ Updated: "THREE PHASES"
[2] ✅ Updated: "CONSULT, PLAN AND PERMIT"
[3] ⏭️ Skipped: Multiple matches
[4] ❌ Failed: Element not found
[5] ✅ Updated: "GRADE, TRENCH AND INSTALL"

Progress: ████████████████████ 100% (14/14)
```

For each change:
```
Call element_tool with:
- action: "updateText"
- elementId: [found element ID]
- text: [new text]
- context: "Updating text content as part of bulk revision operation"
```

### Phase 5: Generate Report

```
✅ Bulk Text Update Complete

Summary:
- Total: 14 changes
- Applied: 11 ✅
- Skipped: 2 ⏭️
- Failed: 1 ❌

Applied Changes:
┌────┬─────────────────────┬─────────────────────┐
│ #  │ Before              │ After               │
├────┼─────────────────────┼─────────────────────┤
│ 1  │ THREE PHASES, ONE   │ THREE PHASES        │
│ 2  │ PLAN AND PERMIT...  │ CONSULT, PLAN...    │
└────┴─────────────────────┴─────────────────────┘

Failed/Skipped:
- [3] Skipped: User chose to skip multiple matches
- [4] Failed: Original text not found on page

💡 Next Steps:
1. Preview page to verify changes
2. Address skipped items manually if needed
3. Publish when ready
```

## Change List Formats

### Format 1: Numbered List
```
1. Change "OLD TEXT" to "NEW TEXT"
2. Update heading: "Current" → "New"
3. Replace "Find this" with "Replace with this"
```

### Format 2: Table
```
| Section | Current | New |
|---------|---------|-----|
| Hero | Old heading | New heading |
| About | Old text | New text |
```

### Format 3: Structured
```
- Phase 1 title: "OLD" → "NEW"
- Phase 2 text: Update to include "specific phrase"
- Remove: "Text to delete entirely"
```

## Special Operations

### Partial Text Update
When only part of text should change:
```
Change: "100% satisfaction guaranteed"
To: "100% of the time"

Method: Replace entire text content
Note: Cannot do inline find-replace, must replace full element text
```

### Delete Text Element
```
Change type: "remove"
Action: Delete element entirely (not just clear text)
Confirmation: Extra confirmation required for deletions
```

### Append/Prepend Text
```
Current: "Local company"
Change: Prepend "Twelve years. "
Result: "Twelve years. Local company"
```

## Tracking Template

Use this structure for complex change lists:

```markdown
## Change Tracker: [Project Name]

### Pending
- [ ] Change 1: "old" → "new"
- [ ] Change 2: "old" → "new"

### Applied
- [x] Change 3: "old" → "new" ✅

### Issues
- [ ] Change 4: Not found - needs review
```

## Error Handling

### Text Not Found
1. Check for typos in search text
2. Try partial text match
3. Search case-insensitive
4. Check if in CMS content vs static
5. Verify element exists on correct page

### Multiple Matches
1. Show all matches with context
2. Display element type and parent section
3. Ask user to select specific match
4. Offer "apply to all" option

### Update Failed
1. Check if element is editable
2. Verify Designer connection
3. Check if inside component (may need different approach)
4. Try refreshing element reference

## Best Practices

1. **Batch by section** - Group changes by page section for context
2. **Exact match first** - Try exact text match before fuzzy search
3. **Preview everything** - Never apply without showing preview
4. **Keep originals** - Document original text for rollback
5. **Verify after** - Always preview page after bulk changes
