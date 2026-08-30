# SIH26182 — Design System

**Version:** 1.0  
**Last Updated:** 2026-08-30

---

## 1. Design Philosophy

**Professional dark theme** optimized for law enforcement investigators. The interface should feel like a forensic analysis tool — precise, data-dense, and serious. No playful elements, no marketing gradients, no unnecessary decoration.

**Key principles:**
- Information density without clutter
- Clear visual hierarchy (risk level first, details second)
- Monospace for addresses and data; sans-serif for labels
- High contrast for readability in varied lighting conditions

---

## 2. Color Palette

### 2.1 Base Colors

| Role | Variable | Hex | Usage |
|---|---|---|---|
| Background | `--bg` | `#080e1a` | Page background |
| Surface 1 | `--bg2` | `#0d1526` | Secondary background |
| Panel | `--panel` | `#111827` | Card/panel background |
| Surface 2 | `--panel2` | `#1a2236` | Input fields, hover states |
| Surface 3 | `--panel3` | `#1f2d42` | Progress bars, secondary fills |
| Border | `--border` | `#1e2d45` | Default borders |
| Border 2 | `--border2` | `#2a3f5e` | Hover borders |

### 2.2 Text Colors

| Role | Variable | Hex | Usage |
|---|---|---|---|
| Primary | `--text` | `#e2e8f0` | Headings, body text |
| Secondary | `--text2` | `#94a3b8` | Labels, descriptions |
| Tertiary | `--text3` | `#64748b` | Hints, timestamps |

### 2.3 Semantic Colors

| Role | Variable | Hex | Usage |
|---|---|---|---|
| Accent | `--accent` | `#3b82f6` | Primary buttons, links, focus states |
| Accent Hover | `--accent-h` | `#2563eb` | Button hover |
| Accent Glow | `--accent-glow` | `rgba(59,130,246,0.15)` | Active nav, focus rings |
| Success | `--green` | `#22c55e` | LOW risk, positive actions |
| Warning | `--yellow` | `#f59e0b` | MEDIUM risk, demo mode |
| Danger | `--red` | `#ef4444` | HIGH risk, errors |
| Orange | `--orange` | `#f97316` | DEFI bridge, fraud |

### 2.4 Graph Colors

| Wallet Type | Color | Hex |
|---|---|---|
| Target (root) | Blue | `#4f8cff` |
| Exchange / VASP | Green | `#22c55e` |
| Hot Wallet | Amber | `#f59e0b` |
| Mixer / Sanctioned | Red | `#ef4444` |
| Darknet | Purple | `#a78bfa` |
| DeFi Bridge / Fraud | Orange | `#f97316` |
| Cross-Chain Swap | Light Purple | `#c4b5fd` |
| Deposit Wallet | Blue | `#3b82f6` |
| Unknown | Slate | `#334059` |

### 2.5 Chain Colors

| Chain | Color | Hex |
|---|---|---|
| Ethereum | Blue | `#627EEA` |
| BSC | Yellow | `#F3BA2F` |
| Polygon | Purple | `#8247E5` |
| Tron | Red | `#EF0027` |
| Bitcoin | Orange | `#F7931A` |

---

## 3. Typography

### 3.1 Font Families

| Font | Usage | Source |
|---|---|---|
| `Inter` | All UI text, headings, body | Google Fonts |
| `JetBrains Mono` | Addresses, hashes, code, data values | Google Fonts |

### 3.2 Type Scale

| Element | Size | Weight | Line Height |
|---|---|---|---|
| Page Title | 17px | 600 | 1.4 |
| Card Title | 15px | 700 | 1.4 |
| Section Header | 12px | 600 | 1.5 |
| Body | 14px | 400 | 1.6 |
| Small | 12px | 400 | 1.5 |
| Mono (addresses) | 13px | 400 | 1.6 |

---

## 4. Spacing & Layout

### 4.1 Spacing Scale

| Token | Value | Usage |
|---|---|---|
| `--radius` | 10px | Card border radius |
| `--radius-sm` | 6px | Button, input radius |
| `--sidebar-w` | 240px | Sidebar width |
| `--topbar-h` | 56px | Top bar height |

### 4.2 Grid System

| Layout | Columns | Gap |
|---|---|---|
| Dashboard stats | 4 | 16px |
| Dashboard grid | 3 | 16px |
| Results row | 2 | 16px |
| Results grid | 2 (1fr 1.4fr) | 16px |
| Score cards | auto-fill (minmax 220px, 1fr) | 8px |

---

## 5. Components

### 5.1 Cards
```css
.card {
    background: var(--panel);
    border: 1px solid var(--border);
    border-radius: var(--radius);
    padding: 20px;
    margin-bottom: 16px;
}
```

### 5.2 Buttons
| Type | Background | Text | Border |
|---|---|---|---|
| Primary | Linear gradient (accent → dark blue) | White | None |
| Secondary | `var(--panel2)` | `var(--text2)` | `1px solid var(--border2)` |

### 5.3 Inputs
```css
.input-field {
    background: var(--panel2);
    border: 1px solid var(--border);
    border-radius: var(--radius-sm);
    color: var(--text);
    padding: 10px 12px;
}
.input-field:focus {
    border-color: var(--accent);
    box-shadow: 0 0 0 3px var(--accent-glow);
}
```

### 5.4 Risk Banner
- Full-width card with gradient background based on risk level
- Large badge (14px, 800 weight) showing risk level
- Risk score circle (56px diameter, 3px border)
- Typology tags below wallet address

### 5.5 Match Cards
- Border highlight for top match (green)
- Confidence pill (c-high: green, c-med: yellow, c-low: red)
- Progress bar with gradient fill
- Path text in monospace

### 5.6 Evidence Rows
- Direction badge (IN: green, OUT: red)
- Counterparty label with ellipsis + title tooltip
- Value in monospace, right-aligned
- Timestamp in tertiary color

---

## 6. Graph Visualization

### 6.1 Node Shapes

| Wallet Type | Shape |
|---|---|
| Target (root) | Star |
| Exchange / Sanctioned / Darknet / Mixer / Ransomware | Hexagon |
| Hot Wallet / Fraud / DeFi Bridge | Triangle |
| Deposit Wallet | Database |
| Unknown | Dot |

### 6.2 Node Sizes
- Root: 28px
- VASP: 20px
- Default: 10px

### 6.3 Edge Styling
- Directional arrows (to: enabled, scaleFactor 0.6)
- High-value edges (>0.001 ETH): thicker (2px), blue
- Default edges: thin (1px), dark

### 6.4 Interaction
- Hover: custom tooltip at mouse position (80ms delay)
- Click: highlight node + connected edges, dim rest to 15%
- Empty click: restore full opacity

---

## 7. Responsive Breakpoints

| Breakpoint | Layout Changes |
|---|---|
| >1100px | Full 2-column results grid |
| 900–1100px | Stats grid 2 columns, dashboard 2 columns |
| 700–900px | Stats grid 2 columns, results single column |
| <700px | Sidebar hidden by default, hamburger visible |

---

## 8. Accessibility

- All interactive elements have focus states
- Form inputs have associated labels
- Color is not the only indicator (icons + text)
- Sufficient contrast ratio (WCAG AA compliant)
- Keyboard navigation supported (Enter to submit trace)

---

## 9. Dark Theme Rationale

- Reduces eye strain during extended investigation sessions
- High contrast for data visualization
- Professional appearance suitable for law enforcement context
- Consistent with forensic/analysis tool aesthetics
- Battery efficient on OLED screens (if deployed on laptops)

---

## 10. Design Tokens (CSS Variables)

```css
:root {
    /* Base */
    --bg: #080e1a;
    --bg2: #0d1526;
    --panel: #111827;
    --panel2: #1a2236;
    --panel3: #1f2d42;
    --border: #1e2d45;
    --border2: #2a3f5e;
    
    /* Text */
    --text: #e2e8f0;
    --text2: #94a3b8;
    --text3: #64748b;
    
    /* Accent */
    --accent: #3b82f6;
    --accent-h: #2563eb;
    --accent-glow: rgba(59,130,246,0.15);
    
    /* Semantic */
    --green: #22c55e;
    --green-bg: rgba(34,197,94,0.08);
    --yellow: #f59e0b;
    --yellow-bg: rgba(245,158,11,0.08);
    --red: #ef4444;
    --red-bg: rgba(239,68,68,0.08);
    --orange: #f97316;
    
    /* Alias */
    --surface-2: var(--panel2);
    
    /* Layout */
    --sidebar-w: 240px;
    --topbar-h: 56px;
    --radius: 10px;
    --radius-sm: 6px;
    
    /* Effects */
    --shadow: 0 4px 24px rgba(0,0,0,0.4);
    --shadow-sm: 0 2px 8px rgba(0,0,0,0.3);
}
```
