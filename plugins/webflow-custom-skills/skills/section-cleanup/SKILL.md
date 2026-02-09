---
name: section-cleanup
description: This skill should be used when the user asks to "remove template sections", "delete unused sections", "clean up page", "remove placeholder content", "remove pricing section", "delete stats section", or needs to strip template leftovers from a Webflow page.
---

# Section Cleanup

Remove template leftovers, placeholder content, and unused sections from Webflow pages.

## Purpose

Clean up pages after template cloning:
- Remove unused template sections
- Delete placeholder content
- Strip demo/example elements
- Eliminate template-specific components

## Prerequisites

- Webflow Designer connected
- Page ID identified
- Reference/design for what should remain
- `element_tool` MCP tool available

## Workflow

### Phase 1: Inventory Sections

1. **Get all sections**
   ```
   Call element_tool with:
   - action: "getAll"
   - filter: "sections"
   - context: "Retrieving all page sections to identify cleanup candidates"
   ```

2. **Categorize sections**
   ```
   📋 Section Inventory

   Page: SCU Homepage
   Total Sections: 12

   KEEP (in reference design):
   ├── [1] navbar ✅
   ├── [2] hero-section ✅
   ├── [3] process-section ✅
   ├── [4] phase-details ✅
   ├── [5] projects-section ✅
   ├── [6] features-section ✅
   └── [7] footer ✅

   REVIEW (not in reference):
   ├── [8] pricing-section ⚠️ Template default
   ├── [9] stats-section ⚠️ Template default
   ├── [10] testimonials ⚠️ Empty/placeholder
   └── [11] cta-banner ⚠️ Duplicate

   UNKNOWN:
   └── [12] Section ❓ Unnamed section
   ```

### Phase 2: Analyze Candidates

For each section marked for review:

```
📊 Section Analysis

[8] pricing-section
    ├── Contains: 3 pricing cards
    ├── Content: Template placeholder text
    ├── Links to: None (isolated)
    ├── Size: 45 elements
    └── Recommendation: DELETE (template default)

[9] stats-section
    ├── Contains: 4 stat counters
    ├── Content: "100+", "50+", "25+"
    ├── Links to: None (isolated)
    ├── Size: 20 elements
    └── Recommendation: DELETE (not in design)

[10] testimonials
    ├── Contains: 0 testimonial cards
    ├── Content: Empty container
    ├── Links to: None
    ├── Size: 5 elements
    └── Recommendation: DELETE (empty)

[11] cta-banner
    ├── Contains: 1 heading, 1 button
    ├── Content: "Get Started Today"
    ├── Links to: None
    ├── Size: 8 elements
    └── Recommendation: REVIEW (may be needed)

[12] Section (unnamed)
    ├── Contains: Unknown
    ├── Content: Needs inspection
    └── Recommendation: INSPECT before decision
```

### Phase 3: Confirm Deletions

```
📋 Cleanup Plan

Sections to DELETE (3):
┌─────┬───────────────────┬──────────┬────────────────────────┐
│ #   │ Section           │ Elements │ Reason                 │
├─────┼───────────────────┼──────────┼────────────────────────┤
│ 8   │ pricing-section   │ 45       │ Template default       │
│ 9   │ stats-section     │ 20       │ Not in reference       │
│ 10  │ testimonials      │ 5        │ Empty container        │
└─────┴───────────────────┴──────────┴────────────────────────┘

Total elements to remove: 70

Sections to KEEP (8):
- navbar, hero-section, process-section, phase-details
- projects-section, features-section, footer, cta-banner

Sections needing INSPECTION (1):
- [12] Section (unnamed)

---

⚠️ Section deletion is PERMANENT.

Options:
- Type "delete all" to remove all marked sections
- Type "delete 8,9" to remove specific sections
- Type "inspect 12" to examine unnamed section
- Type "cancel" to abort
```

### Phase 4: Execute Cleanup

```
🔄 Cleaning Up Sections...

[8] pricing-section
    └── ✅ Deleted (45 elements removed)

[9] stats-section
    └── ✅ Deleted (20 elements removed)

[10] testimonials
    └── ✅ Deleted (5 elements removed)

Progress: ████████████████████ 100%

✅ Cleanup Complete

Summary:
- Sections removed: 3
- Elements removed: 70
- Remaining sections: 8
- Page size reduced by: ~15%
```

### Phase 5: Verification

```
📋 Post-Cleanup Structure

Page: SCU Homepage
Sections: 8 (was 12)

Current Structure:
1. navbar
2. hero-section
3. process-section
4. phase-details
5. projects-section
6. features-section
7. cta-banner
8. footer

Orphaned Elements: None ✅
Broken Links: None ✅
Missing Styles: None ✅

💡 Next Steps:
1. Preview page to verify layout
2. Check no needed content was removed
3. Publish when satisfied
```

## Common Template Sections to Remove

| Section Type | Signs It's Template | Safe to Remove? |
|--------------|---------------------|-----------------|
| Pricing | "$19/mo", "Basic/Pro/Enterprise" | Usually yes |
| Testimonials | "John Doe", placeholder photos | If empty/placeholder |
| Stats | Round numbers "100+", "50+" | Check if customized |
| Team | "Jane Smith, CEO" placeholder | If not customized |
| FAQ | Lorem ipsum questions | If empty |
| Blog preview | "Sample blog post" | If no real posts |
| Newsletter | Generic "Subscribe" | Depends on need |
| Partners/Logos | Placeholder logos | If not replaced |

## Section Inspection

For unknown sections:

```
🔍 Section Inspection: [12] Section

Element ID: abc123-unnamed
Parent: main-wrapper
Position: 9 of 12

Contents:
├── div.container
│   ├── h2: "Welcome to Our Site"
│   ├── p: "Lorem ipsum dolor sit amet..."
│   └── a.button: "Learn More" → /about
└── Total: 8 elements

Analysis:
- Contains placeholder text (Lorem ipsum)
- Has generic heading
- Button links to /about

Recommendation: DELETE (appears to be unused template section)

Options:
- Type "delete 12" to remove
- Type "keep 12" to preserve
- Type "rename 12 [name]" to keep and rename
```

## Safety Checks

Before each deletion:
- [ ] Section not referenced by navigation
- [ ] No internal links pointing to section ID
- [ ] Not part of CMS template
- [ ] User has confirmed deletion
- [ ] Matches "not in reference" criteria

## Identifying Template Content

### Placeholder Indicators
- Lorem ipsum text
- Stock photo URLs (unsplash, placeholder.com)
- Generic names ("John Doe", "Jane Smith")
- Round numbers ("100+", "1000+", "50+")
- Default email (hello@example.com)
- Template class names (template-*, demo-*)

### Template Section Classes
Common template section patterns:
- `pricing-section`, `pricing-cards`
- `testimonials`, `testimonial-slider`
- `stats-section`, `counter-section`
- `team-section`, `team-grid`
- `clients-section`, `logo-grid`
- `faq-section`, `accordion`

## Cleanup Strategies

### Conservative (Recommended)
1. Remove only clearly template sections
2. Keep anything with custom content
3. Inspect before deleting unknowns
4. Preserve empty sections if in design

### Aggressive
1. Remove all sections not in reference
2. Delete all placeholder content
3. Strip to minimal structure
4. Rebuild only what's needed

### Selective
1. Target specific section types
2. Remove pricing but keep testimonials
3. Clean CTA but preserve FAQ
4. Custom per-project rules

## Undo Options

If something was deleted incorrectly:
1. **Webflow Backup** - Restore from site backup
2. **Version History** - Use Webflow's version history
3. **Template Re-clone** - Clone section from template again
4. **Recreate** - Build section fresh

Note: Individual element deletion cannot be undone without backup restoration.
