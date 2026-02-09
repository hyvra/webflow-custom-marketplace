---
name: page-version-manager
description: This skill should be used when the user asks to "set homepage", "compare page versions", "delete duplicate page", "rename page slug", "which page is correct", "page v2", "untitled page", or needs to manage multiple versions of the same page in Webflow.
---

# Page Version Manager

Manage multiple page versions, set homepages, and clean up duplicates in Webflow.

## Purpose

Resolve page version confusion:
- Identify correct vs outdated page versions
- Set proper homepage and slugs
- Delete duplicate/template pages
- Compare content between versions

## Prerequisites

- Site ID identified
- `data_pages_tool` MCP tool available
- Designer connection for content comparison

## Workflow

### Phase 1: Inventory Pages

1. **List all pages**
   ```
   Call data_pages_tool with:
   - action: "list_pages"
   - siteId: [site-id]
   - context: "Retrieving complete page inventory to identify versions and duplicates"
   ```

2. **Categorize pages**
   ```
   📋 Page Inventory: [Site Name]

   Homepage Candidates:
   ┌─────────────────────┬──────────────┬─────────────┬──────────┐
   │ Page Name           │ Slug         │ Page ID     │ Status   │
   ├─────────────────────┼──────────────┼─────────────┼──────────┤
   │ SCU Home            │ /            │ 69683325... │ Current  │
   │ SCU Home v2         │ /untitled-2  │ 69745875... │ Draft    │
   │ Home (old)          │ /home-old    │ 69640a94... │ Archived │
   └─────────────────────┴──────────────┴─────────────┴──────────┘

   Other Pages:
   - About (5 pages)
   - Services (3 pages)
   - Contact (1 page)

   ⚠️ Potential Issues:
   - 2 pages competing for homepage
   - "untitled-2" slug suggests draft page
   - "Home (old)" may be deletable
   ```

### Phase 2: Compare Versions

For competing pages, compare content:

1. **Get page content**
   ```
   Call data_pages_tool with:
   - action: "get_page_content"
   - pageId: [page-id]
   - context: "Retrieving page content for version comparison"
   ```

2. **Generate comparison**
   ```
   📊 Version Comparison: Homepage

   | Feature           | SCU Home (original) | SCU Home v2      | Correct? |
   |-------------------|---------------------|------------------|----------|
   | Hero section      | ❌ Missing          | ✅ Present       | v2       |
   | Phase 1 title     | ❌ Wrong text       | ✅ Correct       | v2       |
   | Phase 2 title     | ❌ Wrong text       | ✅ Correct       | v2       |
   | Project names     | ❌ Missing (0/5)    | ✅ All 5         | v2       |
   | Features section  | ✅ 3 items          | ✅ 3 items       | Both     |
   | Pricing section   | ⚠️ Present          | ✅ Removed       | v2       |
   | Stats section     | ⚠️ Present          | ✅ Removed       | v2       |

   📋 Recommendation: SCU Home v2 is the correct version

   Issues with original:
   - Has template sections (pricing, stats) not in design
   - Missing project names
   - Incorrect phase titles
   ```

### Phase 3: Plan Actions

Present action plan:

```
📋 Proposed Page Changes

[1] Set New Homepage
    Page: "SCU Home v2"
    New slug: "/"
    Current slug: "/untitled-2"

[2] Archive Old Homepage
    Page: "SCU Home"
    Action: Change slug to "/home-archived"
    (Or delete if confirmed)

[3] Delete Duplicate
    Page: "Home (old)"
    Action: Permanent deletion

---

Options:
- Type "all" to apply all changes
- Type "1,2" to apply specific changes
- Type "review [page]" for more details
```

### Phase 4: Execute Changes

#### Set Homepage
```
Call data_pages_tool with:
- action: "update_page_settings"
- pageId: [new-homepage-id]
- slug: "/"
- isHomepage: true
- context: "Setting page as site homepage with root slug"
```

#### Change Slug
```
Call data_pages_tool with:
- action: "update_page_settings"
- pageId: [page-id]
- slug: "/new-slug-name"
- context: "Updating page slug to reflect archived status"
```

#### Delete Page
```
⚠️ Page Deletion Confirmation

Page: "Home (old)"
ID: 69640a94...
Contains: 12 sections, 45 elements

This action is PERMANENT and cannot be undone.

Type the page name "Home (old)" to confirm deletion:
```

### Phase 5: Verify

```
✅ Page Management Complete

Changes Applied:
- ✅ "SCU Home v2" is now homepage (slug: /)
- ✅ "SCU Home" archived (slug: /home-archived)
- ✅ "Home (old)" deleted

Current Homepage:
- Name: SCU Home v2
- Slug: /
- Page ID: 69745875...

💡 Next Steps:
1. Preview site to verify homepage
2. Check all internal links still work
3. Publish when ready
```

## Common Scenarios

### "Untitled" Pages

```
Problem: Pages with "untitled", "untitled-2", etc. slugs
Cause: New pages created but not renamed

Resolution:
1. Review page content to determine purpose
2. Assign meaningful slug based on content
3. Update page title to match
```

### Template Leftovers

```
Problem: Pages have sections from template not in design
Cause: Template cloned but not fully customized

Resolution:
1. Compare against reference/design
2. Identify extra sections
3. Use section-cleanup skill to remove
4. Or delete entire page if redundant
```

### Conflicting Homepages

```
Problem: Multiple pages trying to be homepage
Cause: Slug conflicts or unclear which is current

Resolution:
1. Compare all homepage candidates
2. Identify correct version
3. Set correct page as homepage with "/" slug
4. Archive or delete others
```

## Slug Best Practices

| Page Type | Recommended Slug |
|-----------|-----------------|
| Homepage | `/` |
| About | `/about` |
| Services | `/services` |
| Contact | `/contact` |
| Blog index | `/blog` |
| Archived | `/archived-[name]` |
| Draft | `/draft-[name]` |

## Safety Checks

Before deleting any page:
- [ ] Confirm no internal links point to it
- [ ] Check it's not referenced in navigation
- [ ] Verify it's not the only version of content
- [ ] User types page name to confirm

Before changing homepage:
- [ ] New homepage has all required content
- [ ] SEO metadata is configured
- [ ] Open Graph/social tags set
- [ ] Old homepage archived (not deleted immediately)

## Page Status Reference

| Status | Meaning | Action |
|--------|---------|--------|
| Current | Live, published | Keep |
| Draft | Work in progress | Review before publish |
| Archived | Old version kept | Delete when confirmed |
| Duplicate | Accidental copy | Delete after comparison |
| Template | Unused template page | Delete if not needed |
