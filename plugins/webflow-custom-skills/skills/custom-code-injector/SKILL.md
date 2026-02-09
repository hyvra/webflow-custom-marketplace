---
name: custom-code-injector
description: This skill should be used when the user asks to "add custom code", "inject script", "add carousel JS", "custom CSS", "head code", "footer code", "tracking script", or needs to add large code blocks that may exceed Webflow's inline limits.
---

# Custom Code Injector

Safely add custom JavaScript and CSS to Webflow sites, handling size limits and placement.

## Purpose

Manage custom code injection:
- Determine head vs footer placement
- Handle code exceeding inline limits
- Add tracking scripts safely
- Manage carousel/animation code
- Organize multiple scripts

## Prerequisites

- Site ID identified
- `data_scripts_tool` MCP tool available
- Custom code content ready

## Webflow Code Limits

| Location | Limit | Use For |
|----------|-------|---------|
| Site Head | 10,000 chars | CSS, fonts, meta tags |
| Site Footer | 10,000 chars | JS libraries, main scripts |
| Page Head | 10,000 chars | Page-specific CSS |
| Page Footer | 10,000 chars | Page-specific JS |
| Inline element | 2,000 chars | Small snippets only |

## Workflow

### Phase 1: Analyze Code

1. **Receive code from user**
   - File path or pasted content
   - Purpose/description

2. **Analyze code**
   ```
   📋 Code Analysis

   Files Received:
   ┌────────────────────────┬──────────┬──────────┬─────────────────┐
   │ File                   │ Type     │ Size     │ Recommended     │
   ├────────────────────────┼──────────┼──────────┼─────────────────┤
   │ WEBFLOW-HEAD-CODE.html │ CSS/Meta │ 4,200ch  │ Site Head ✅    │
   │ WEBFLOW-FOOTER.html    │ JS       │ 8,500ch  │ Site Footer ✅  │
   │ carousel.js            │ JS       │ 12,400ch │ ⚠️ Exceeds limit│
   └────────────────────────┴──────────┴──────────┴─────────────────┘

   Issues:
   - carousel.js exceeds 10,000 char limit

   Recommendations:
   - Split carousel.js or host externally
   ```

### Phase 2: Determine Placement

#### Head Code (loads first)
```
✅ Place in HEAD:
- CSS stylesheets
- Font imports (@font-face, Google Fonts)
- Meta tags
- Critical styles
- Preload/prefetch hints

Example:
<style>
  .hero { background: linear-gradient(...) }
</style>
<link href="fonts.googleapis.com/..." rel="stylesheet">
```

#### Footer Code (loads last)
```
✅ Place in FOOTER:
- JavaScript libraries
- DOM manipulation scripts
- Analytics (if non-critical)
- Animations/carousels
- Interactive features

Example:
<script>
  // Carousel initialization
  document.addEventListener('DOMContentLoaded', () => {...})
</script>
```

### Phase 3: Handle Large Code

When code exceeds limits:

```
⚠️ Code Size Issue

File: carousel.js
Size: 12,400 characters
Limit: 10,000 characters
Excess: 2,400 characters

Options:

[1] Minify Code
    Estimated size after: ~8,200 chars
    Action: Run through minifier
    ✅ Recommended

[2] Split into Multiple Scripts
    Part 1: Core carousel (6,000 chars)
    Part 2: Animations (6,400 chars)

[3] Host Externally
    Upload to CDN or site assets
    Reference via <script src="...">

[4] Inline Critical Only
    Put essential code inline
    Load rest from external source

Select option (1-4):
```

#### Option 1: Minify
```
🔄 Minifying Code...

Original: 12,400 characters
Minified: 7,850 characters
Reduction: 37%

Preview (first 200 chars):
document.addEventListener("DOMContentLoaded",function(){const e=...

✅ Now within limit. Proceed with injection?
```

### Phase 4: Preview Injection

```
📋 Code Injection Preview

Site: Santa Cruz Utility
Site ID: 69676c7994cceadff849f71e

HEAD CODE:
┌─────────────────────────────────────────────────────────────┐
│ <!-- Fonts -->                                              │
│ <link href="fonts.googleapis.com/css2?family=..." ...>      │
│                                                             │
│ <!-- Custom Styles -->                                      │
│ <style>                                                     │
│   .hero-section { min-height: 100vh; ... }                  │
│   .section-padding { padding: 80px 0; ... }                 │
│   ...                                                       │
│ </style>                                                    │
│                                                             │
│ Size: 4,200 / 10,000 characters                            │
└─────────────────────────────────────────────────────────────┘

FOOTER CODE:
┌─────────────────────────────────────────────────────────────┐
│ <!-- Carousel Script -->                                    │
│ <script>                                                    │
│   document.addEventListener('DOMContentLoaded', () => {     │
│     // Initialize carousel with 3000ms interval            │
│     ...                                                     │
│   });                                                       │
│ </script>                                                   │
│                                                             │
│ Size: 7,850 / 10,000 characters                            │
└─────────────────────────────────────────────────────────────┘

⚠️ Type "inject" to apply custom code.
```

### Phase 5: Execute Injection

```
Call data_scripts_tool with:
- action: "add_inline_site_script"
- siteId: [site-id]
- location: "header" | "footer"
- scriptContent: [code]
- context: "Adding custom CSS/JS to site for carousel and styling functionality"
```

Progress:
```
🔄 Injecting Custom Code...

[1] ✅ Head code added (4,200 chars)
[2] ✅ Footer code added (7,850 chars)

✅ Custom Code Injection Complete

Summary:
- Head: 4,200 / 10,000 chars used
- Footer: 7,850 / 10,000 chars used
- Remaining head capacity: 5,800 chars
- Remaining footer capacity: 2,150 chars

💡 Next Steps:
1. Preview site to verify scripts work
2. Check console for JavaScript errors
3. Publish when ready
```

## Common Code Types

### Carousel/Slider
```
Location: Footer
Typical size: 2,000 - 8,000 chars
Dependencies: May need library in head
Timing: 3000ms typical interval

Key parameters:
- Interval/timing
- Auto-play
- Navigation arrows
- Dot indicators
```

### Custom Fonts
```
Location: Head
Format: @font-face or Google Fonts link
Example:
<link href="https://fonts.googleapis.com/css2?family=Inter&display=swap" rel="stylesheet">
```

### Analytics/Tracking
```
Location: Head (for page load) or Footer
Common: Google Analytics, Facebook Pixel, Hotjar
Note: May conflict with Webflow's built-in integrations
```

### CSS Overrides
```
Location: Head
Purpose: Override Webflow-generated styles
Pattern: Use specific selectors to avoid conflicts
```

### Animations
```
Location: Footer
Libraries: GSAP, Lottie, AOS
Note: Load library first, then initialization
```

## Managing Existing Code

### List Current Scripts
```
Call data_scripts_tool with:
- action: "list_applied_scripts"
- siteId: [site-id]
- context: "Retrieving current custom code inventory"
```

### Clear All Scripts
```
⚠️ This removes ALL custom code from the site.

Call data_scripts_tool with:
- action: "delete_all_site_scripts"
- siteId: [site-id]
- context: "Removing all custom code before fresh injection"
```

## Troubleshooting

### Script Not Working
1. Check browser console for errors
2. Verify DOMContentLoaded timing
3. Check for missing dependencies
4. Ensure selectors match Webflow classes

### Styles Not Applying
1. Check specificity (may need !important)
2. Verify CSS loads before DOM
3. Check for Webflow style conflicts
4. Inspect computed styles in browser

### Code Disappeared
1. Check if site was republished from backup
2. Verify code wasn't accidentally deleted
3. Re-inject from saved copy

## Best Practices

1. **Keep backups** - Save all custom code externally
2. **Comment code** - Document what each section does
3. **Minify for production** - Reduce size where possible
4. **Test before publish** - Preview thoroughly
5. **Version control** - Track changes to custom code
6. **Document dependencies** - Note library requirements
