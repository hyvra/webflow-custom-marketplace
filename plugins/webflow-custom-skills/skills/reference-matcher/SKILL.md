---
name: reference-matcher
description: This skill should be used when the user asks to "match this reference", "compare to Netlify", "sync with preview site", "check against design", "match the mockup", "compare to staging", or needs to verify Webflow content matches an external source.
---

# Reference Matcher

Compare Webflow site content against external references (Netlify, staging sites, designs) and generate actionable checklists.

## Purpose

Ensure Webflow matches external sources:
- Compare against Netlify preview sites
- Match staging or production references
- Verify against design mockups
- Generate deviation checklists
- Track sync status

## Prerequisites

- Reference URL or screenshots provided
- Webflow site ID identified
- WebFetch tool available for live comparisons
- Designer connection for content access

## Workflow

### Phase 1: Establish Reference

1. **Identify reference source**
   ```
   Reference Types:
   - Live URL (Netlify, Vercel, staging)
   - Screenshot/image
   - Design file (Figma link)
   - Text specification
   ```

2. **Fetch reference content**
   ```
   For live URL:
   Call WebFetch with:
   - url: [reference-url]
   - prompt: "Extract all visible text content, section headings,
     button labels, and structural elements from this page"
   ```

3. **Document reference**
   ```
   📋 Reference Established

   Source: https://teal-flan-a5b76f.netlify.app/
   Type: Netlify Preview
   Captured: 2026-02-09 14:30

   Sections Found:
   1. Hero - "Building Santa Cruz's Future"
   2. Process - "THREE PHASES"
   3. Phase 1 - "CONSULT, PLAN AND PERMIT"
   4. Phase 2 - "GRADE, TRENCH AND INSTALL"
   5. Projects - 5 project names
   6. Features - 3 feature blocks
   7. Footer
   ```

### Phase 2: Capture Webflow State

1. **Get Webflow content**
   ```
   Call data_pages_tool with:
   - action: "get_page_content"
   - pageId: [page-id]
   - context: "Capturing current page content for comparison against reference"
   ```

2. **Extract comparable elements**
   - All headings (H1-H6)
   - Paragraph text
   - Button labels
   - Image alt text
   - Section structure
   - Navigation items

### Phase 3: Generate Comparison

```
📊 Reference Comparison

Site: Santa Cruz Utility
Reference: https://teal-flan-a5b76f.netlify.app/
Page: Homepage

## Match Status

| Section        | Element          | Reference              | Webflow                | Match |
|----------------|------------------|------------------------|------------------------|-------|
| Hero           | Heading          | Building Santa Cruz... | Building Santa Cruz... | ✅    |
| Process        | Title            | THREE PHASES           | THREE PHASES, ONE CREW | ❌    |
| Phase 1        | Title            | CONSULT, PLAN...       | PLAN AND PERMIT FIRST  | ❌    |
| Phase 1        | Description      | ...before project...   | ...before work...      | ❌    |
| Phase 2        | Title            | GRADE, TRENCH...       | GRADE, TRENCH...       | ✅    |
| Projects       | Count            | 5 projects             | 0 projects             | ❌    |
| Features       | Count            | 3 features             | 3 features             | ✅    |
| Extra          | Pricing section  | Not present            | Present                | ❌    |
| Extra          | Stats section    | Not present            | Present                | ❌    |

## Summary
- Matches: 4/10 (40%)
- Mismatches: 6
- Missing in Webflow: 2
- Extra in Webflow: 2
```

### Phase 4: Generate Checklist

Create actionable items from mismatches:

```
📋 Sync Checklist

Priority: HIGH (Content Mismatches)
□ [1] Process title: Change "THREE PHASES, ONE CREW" → "THREE PHASES"
□ [2] Phase 1 title: Change "PLAN AND PERMIT FIRST" → "CONSULT, PLAN AND PERMIT"
□ [3] Phase 1 text: Update description text

Priority: HIGH (Missing Content)
□ [4] Add 5 project names to Projects section
□ [5] Verify project order matches reference

Priority: MEDIUM (Extra Content)
□ [6] Remove Pricing section (not in reference)
□ [7] Remove Stats section (not in reference)

---

Options:
- Type "fix all" to apply text changes automatically
- Type "fix [1,2,3]" to apply specific fixes
- Type "export" to save checklist as markdown
```

### Phase 5: Apply Fixes

For text mismatches, use bulk-text-replacer pattern:

```
🔄 Applying Reference Fixes...

[1] ✅ Process title updated
[2] ✅ Phase 1 title updated
[3] ✅ Phase 1 text updated
[4] ⚠️ Projects: Manual - need content data
[5] ⏭️ Skipped: Verification only
[6] ⚠️ Pricing: Requires section-cleanup skill
[7] ⚠️ Stats: Requires section-cleanup skill

Progress: ████████████░░░░░░░░ 60%

Automated: 3/7 complete
Manual required: 4 items
```

### Phase 6: Verification Report

```
✅ Reference Sync Report

Before: 40% match (4/10)
After: 70% match (7/10)

Applied:
- ✅ Process title matches reference
- ✅ Phase 1 title matches reference
- ✅ Phase 1 description matches reference

Remaining:
- ⚠️ Add project names (need content)
- ⚠️ Remove pricing section
- ⚠️ Remove stats section

💡 Next Steps:
1. Provide project names to complete sync
2. Use section-cleanup skill for removals
3. Re-run comparison to verify 100% match
```

## Comparison Types

### Text Comparison
Compare all visible text between sources:
- Exact match required for headings
- Fuzzy match acceptable for body text
- Ignore whitespace differences

### Structure Comparison
Compare page organization:
- Section order
- Element hierarchy
- Navigation structure
- Footer layout

### Visual Comparison
When screenshots provided:
- Layout alignment
- Color consistency
- Typography matching
- Spacing accuracy

## Reference Sources

### Live URLs (Netlify, Vercel, etc.)
```
Best for: Final approval, production parity
Method: WebFetch to extract content
Limitations: Dynamic content may differ
```

### Staging Sites
```
Best for: Pre-launch verification
Method: WebFetch or manual comparison
Note: May have test content
```

### Design Files
```
Best for: Initial build accuracy
Method: Screenshot comparison, text extraction
Limitations: Static, may not reflect all states
```

### Text Specifications
```
Best for: Content updates, copy changes
Method: Direct text comparison
Format: Provide as structured list
```

## Tracking Template

```markdown
## Reference Sync: [Project Name]

Reference: [URL or source]
Last compared: [date]
Match status: [X]%

### Synced ✅
- [x] Hero heading
- [x] Process title

### Pending ⏳
- [ ] Phase 1 content
- [ ] Project names

### Won't Sync 🚫
- Template sections (intentionally different)
```

## Best Practices

1. **Establish single source of truth** - One reference, not multiple
2. **Capture reference first** - Before making changes
3. **Section-by-section** - Compare in logical chunks
4. **Document deviations** - Note intentional differences
5. **Re-verify after changes** - Confirm sync achieved
6. **Version the reference** - References change; timestamp comparisons
