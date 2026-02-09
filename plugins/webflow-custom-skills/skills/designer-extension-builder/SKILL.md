---
name: designer-extension-builder
description: This skill should be used when the user asks to "create designer extension", "build Webflow app", "make change automation tool", "bulk editor panel", "client revision tool", or needs a custom Webflow Designer panel to apply bulk changes.
---

# Designer Extension Builder

Create custom Webflow Designer Extensions for automating bulk changes and client revisions.

## Purpose

Build reusable Designer Extensions:
- Automate repetitive client changes
- Create change checklist panels
- Build site-specific editing tools
- Package revision workflows

## Prerequisites

- Node.js 18+ installed
- Webflow CLI (`npm i -g @webflow/webflow-cli`)
- Basic TypeScript knowledge
- Target site identified

## Extension Architecture

```
extension-name/
├── webflow.json           # Extension manifest
├── package.json           # Dependencies
├── tsconfig.json          # TypeScript config
├── public/
│   ├── index.html         # Panel UI
│   └── styles.css         # Panel styles
└── src/
    ├── index.ts           # Main logic
    ├── changes.ts         # Change definitions
    └── tokens.ts          # Design tokens (optional)
```

## Workflow

### Phase 1: Project Setup

1. **Initialize extension**
   ```bash
   mkdir ~/my-extension && cd ~/my-extension
   webflow extension init
   ```

2. **Configure manifest** (`webflow.json`)
   ```json
   {
     "name": "Client-Revisions",
     "displayName": "Client Revisions Panel",
     "description": "Apply bulk text and style changes",
     "size": "comfortable",
     "permissions": ["read", "write"]
   }
   ```

3. **Set up package.json**
   ```json
   {
     "name": "client-revisions",
     "scripts": {
       "dev": "vite",
       "build": "tsc && vite build"
     },
     "devDependencies": {
       "typescript": "^5.0.0",
       "vite": "^5.0.0"
     }
   }
   ```

### Phase 2: Define Changes

Create `src/changes.ts`:

```typescript
export interface Change {
  id: string;
  label: string;
  section: string;
  type: 'text' | 'style' | 'remove';
  searchText?: string;
  newText?: string;
  styleProps?: Record<string, string>;
  status: 'pending' | 'applied' | 'error';
}

export const changes: Change[] = [
  {
    id: 'process-title',
    label: 'Update process heading',
    section: 'Process',
    type: 'text',
    searchText: 'THREE PHASES, ONE CREW',
    newText: 'THREE PHASES',
    status: 'pending'
  },
  {
    id: 'phase1-title',
    label: 'Fix Phase 1 title',
    section: 'Phase 1',
    type: 'text',
    searchText: 'PLAN AND PERMIT FIRST',
    newText: 'CONSULT, PLAN AND PERMIT',
    status: 'pending'
  },
  {
    id: 'section-padding',
    label: 'Set section padding',
    section: 'All Sections',
    type: 'style',
    styleProps: { 'padding-top': '80px', 'padding-bottom': '80px' },
    status: 'pending'
  },
  {
    id: 'remove-pricing',
    label: 'Remove pricing section',
    section: 'Pricing',
    type: 'remove',
    searchText: 'pricing-section',
    status: 'pending'
  }
];
```

### Phase 3: Build Panel UI

Create `public/index.html`:

```html
<!DOCTYPE html>
<html>
<head>
  <link rel="stylesheet" href="styles.css">
</head>
<body>
  <div class="panel">
    <header>
      <h1>Client Revisions</h1>
      <span class="site-name" id="siteName">Loading...</span>
    </header>

    <section class="changes-list" id="changesList">
      <!-- Populated by JavaScript -->
    </section>

    <footer>
      <button id="applySelected" class="btn-primary">
        Apply Selected
      </button>
      <button id="applyAll" class="btn-secondary">
        Apply All
      </button>
    </footer>
  </div>

  <script type="module" src="/src/index.ts"></script>
</body>
</html>
```

Create `public/styles.css`:

```css
:root {
  --bg-primary: #1a1a1a;
  --bg-secondary: #2a2a2a;
  --text-primary: #f5f5f5;
  --text-secondary: #a0a0a0;
  --accent: #e67e22;
  --success: #27ae60;
  --error: #e74c3c;
}

body {
  margin: 0;
  background: var(--bg-primary);
  color: var(--text-primary);
  font-family: -apple-system, sans-serif;
  font-size: 13px;
}

.panel {
  display: flex;
  flex-direction: column;
  height: 100vh;
  padding: 16px;
}

header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 16px;
  padding-bottom: 12px;
  border-bottom: 1px solid var(--bg-secondary);
}

header h1 {
  margin: 0;
  font-size: 16px;
  font-weight: 600;
}

.site-name {
  color: var(--text-secondary);
  font-size: 12px;
}

.changes-list {
  flex: 1;
  overflow-y: auto;
}

.change-item {
  display: flex;
  align-items: center;
  padding: 12px;
  margin-bottom: 8px;
  background: var(--bg-secondary);
  border-radius: 6px;
  cursor: pointer;
}

.change-item:hover {
  background: #333;
}

.change-item input[type="checkbox"] {
  margin-right: 12px;
}

.change-item .label {
  flex: 1;
}

.change-item .section {
  color: var(--text-secondary);
  font-size: 11px;
}

.change-item .status {
  width: 20px;
  text-align: center;
}

.status-pending { color: var(--text-secondary); }
.status-applied { color: var(--success); }
.status-error { color: var(--error); }

footer {
  display: flex;
  gap: 8px;
  padding-top: 16px;
  border-top: 1px solid var(--bg-secondary);
}

.btn-primary, .btn-secondary {
  flex: 1;
  padding: 10px 16px;
  border: none;
  border-radius: 6px;
  font-size: 13px;
  font-weight: 500;
  cursor: pointer;
}

.btn-primary {
  background: var(--accent);
  color: white;
}

.btn-secondary {
  background: var(--bg-secondary);
  color: var(--text-primary);
}
```

### Phase 4: Implement Logic

Create `src/index.ts`:

```typescript
import { changes, Change } from './changes';

// Access Webflow Designer API
declare const webflow: {
  getSiteInfo(): Promise<{ siteName: string; siteId: string }>;
  getSelectedElement(): Promise<any>;
  getAllElements(): Promise<any[]>;
  setElementText(elementId: string, text: string): Promise<void>;
  setElementStyle(elementId: string, styles: Record<string, string>): Promise<void>;
  deleteElement(elementId: string): Promise<void>;
  notify(options: { type: string; message: string }): void;
  subscribe(event: string, callback: (data: any) => void): void;
};

class RevisionPanel {
  private changes: Change[] = changes;

  async init() {
    // Display site info
    const site = await webflow.getSiteInfo();
    document.getElementById('siteName')!.textContent = site.siteName;

    // Render change list
    this.renderChanges();

    // Bind buttons
    document.getElementById('applySelected')!.onclick = () => this.applySelected();
    document.getElementById('applyAll')!.onclick = () => this.applyAll();
  }

  renderChanges() {
    const list = document.getElementById('changesList')!;
    list.innerHTML = this.changes.map(change => `
      <div class="change-item" data-id="${change.id}">
        <input type="checkbox" ${change.status === 'pending' ? 'checked' : ''}>
        <div class="label">
          <div>${change.label}</div>
          <div class="section">${change.section}</div>
        </div>
        <div class="status status-${change.status}">
          ${this.getStatusIcon(change.status)}
        </div>
      </div>
    `).join('');
  }

  getStatusIcon(status: string): string {
    switch (status) {
      case 'pending': return '○';
      case 'applied': return '✓';
      case 'error': return '✗';
      default: return '?';
    }
  }

  async applySelected() {
    const selected = this.getSelectedChanges();
    for (const change of selected) {
      await this.applyChange(change);
    }
    this.renderChanges();
    webflow.notify({ type: 'success', message: `Applied ${selected.length} changes` });
  }

  async applyAll() {
    for (const change of this.changes) {
      if (change.status === 'pending') {
        await this.applyChange(change);
      }
    }
    this.renderChanges();
    webflow.notify({ type: 'success', message: 'All changes applied' });
  }

  getSelectedChanges(): Change[] {
    const checkboxes = document.querySelectorAll('.change-item input:checked');
    const ids = Array.from(checkboxes).map(cb =>
      (cb.closest('.change-item') as HTMLElement).dataset.id
    );
    return this.changes.filter(c => ids.includes(c.id) && c.status === 'pending');
  }

  async applyChange(change: Change) {
    try {
      const element = await this.findElementByText(change.searchText || '');

      if (!element) {
        change.status = 'error';
        return;
      }

      switch (change.type) {
        case 'text':
          await webflow.setElementText(element.id, change.newText!);
          break;
        case 'style':
          await webflow.setElementStyle(element.id, change.styleProps!);
          break;
        case 'remove':
          await webflow.deleteElement(element.id);
          break;
      }

      change.status = 'applied';
    } catch (error) {
      change.status = 'error';
      console.error(`Failed to apply ${change.id}:`, error);
    }
  }

  async findElementByText(searchText: string): Promise<any | null> {
    const elements = await webflow.getAllElements();
    return elements.find(el =>
      el.textContent?.includes(searchText) ||
      el.className?.includes(searchText)
    ) || null;
  }
}

// Initialize on load
const panel = new RevisionPanel();
panel.init();
```

### Phase 5: Test Extension

1. **Start dev server**
   ```bash
   npm run dev
   ```

2. **Load in Designer**
   - Open Webflow Designer
   - Go to Apps panel
   - Add Development extension
   - Enter localhost URL (e.g., http://localhost:5173)

3. **Test each change**
   - Verify element finding works
   - Test individual changes
   - Test "Apply All" function
   - Check error handling

### Phase 6: Build & Deploy

1. **Build for production**
   ```bash
   npm run build
   ```

2. **Deploy options**
   - Host on Vercel/Netlify
   - Package for Webflow App Marketplace
   - Keep as local development tool

## Extension Patterns

### Change Tracker Pattern
Track changes with undo capability:
```typescript
interface ChangeHistory {
  changeId: string;
  originalValue: string;
  newValue: string;
  timestamp: Date;
}
```

### Batch Processing Pattern
Process changes in batches with progress:
```typescript
async function processBatch(changes: Change[], batchSize = 5) {
  for (let i = 0; i < changes.length; i += batchSize) {
    const batch = changes.slice(i, i + batchSize);
    await Promise.all(batch.map(applyChange));
    updateProgress((i + batchSize) / changes.length);
  }
}
```

### Validation Pattern
Validate before applying:
```typescript
async function validateChange(change: Change): Promise<boolean> {
  const element = await findElement(change.searchText);
  if (!element) return false;
  if (change.type === 'text' && !element.isEditable) return false;
  return true;
}
```

## Handling Custom Code

For large scripts that exceed inline limits:

```typescript
// Flag for custom code that needs manual paste
const CUSTOM_CODE_CHANGES = [
  {
    id: 'carousel-js',
    label: 'Carousel script (manual)',
    type: 'custom-code',
    location: 'footer',
    filePath: '/custom-code/carousel.js',
    instructions: 'Paste in Project Settings > Custom Code > Footer'
  }
];
```

Display in panel with copy button:
```html
<div class="custom-code-section">
  <h3>Custom Code (Manual)</h3>
  <button onclick="copyToClipboard('carousel-js')">
    Copy Carousel JS
  </button>
  <p class="instructions">
    Paste in Project Settings → Custom Code → Footer
  </p>
</div>
```

## Best Practices

1. **Start simple** - Basic text changes first
2. **Add validation** - Verify elements exist before changing
3. **Show progress** - Users need feedback on long operations
4. **Handle errors** - Graceful failure with clear messages
5. **Enable undo** - Track original values when possible
6. **Document changes** - Export change log for records

## Troubleshooting

### Extension Not Loading
- Check dev server is running
- Verify URL in Designer matches
- Check browser console for errors

### Changes Not Applying
- Verify element selectors are correct
- Check Designer API permissions
- Ensure element is editable

### Styles Not Updating
- Some styles require specific API calls
- Check if style is on class vs element
- Verify style property names are correct
