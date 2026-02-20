# Accessibility

Accessibility is a core design principle of Aadhya, not an afterthought. Since the platform serves children with disabilities, every interaction is designed to be usable through keyboard, screen reader, and assistive technologies.

---

## Design Philosophy

Aadhya follows an **accessibility-first** approach:

1. **Keyboard navigation is primary** — Every feature is fully usable without a mouse
2. **Semantic HTML** — Proper use of headings, landmarks, and ARIA attributes
3. **Accessible component primitives** — Built on Radix UI, which provides WAI-ARIA compliant components
4. **Visual focus indicators** — Clear, visible indication of the currently focused element
5. **High contrast support** — Themes designed for readability

---

## Keyboard Navigation

Aadhya implements a custom keyboard navigation system (`useKeyboardNavigation` hook) that goes beyond standard tab navigation.

### Navigation Model

```mermaid
graph TB
    subgraph Page["Page Layout"]
        Header["Header Section"]
        Content["Content Section"]
        Panel["Side Panel"]
        Footer["Footer Section"]
    end

    Header -->|"Arrow Down"| Content
    Content -->|"Arrow Down"| Footer
    Content -->|"Arrow Right"| Panel
    Panel -->|"Arrow Left"| Content
    Footer -->|"Arrow Up"| Content
    Content -->|"Arrow Up"| Header

    style Header fill:#dbeafe,stroke:#3b82f6,color:#000
    style Content fill:#dcfce7,stroke:#22c55e,color:#000
    style Panel fill:#fef3c7,stroke:#f59e0b,color:#000
    style Footer fill:#e0e7ff,stroke:#6366f1,color:#000
```

### Key Bindings

| Key | Action |
|-----|--------|
| `Arrow Up` | Move focus to previous section |
| `Arrow Down` | Move focus to next section |
| `Arrow Left` | Move to previous item within section / move to content from panel |
| `Arrow Right` | Move to next item within section / move to panel from content |
| `Enter` | Activate the currently focused item |
| `Tab` | Standard browser tab navigation between interactive elements |
| `Escape` | Close dialogs and popovers |

### Section-Based Focus

Rather than relying solely on `Tab` to cycle through all elements, Aadhya divides the page into logical sections:

- **Header** — Navigation items, theme toggle, language switcher
- **Content** — Main content area with assessment questions or results
- **Panel** — Side panel with additional information
- **Footer** — Navigation actions, pagination

Arrow keys move between sections, while `Tab` moves within a section. This dramatically reduces the number of keystrokes needed to reach any part of the page.

### Visual Focus Indicators

When an element has keyboard focus, it receives:
- A visible focus ring (using Tailwind's `ring` utilities)
- Scale or color change to indicate the active state
- High-contrast borders for clarity

---

## Component Accessibility

### Radix UI Foundation

All interactive components are built on [Radix UI](https://www.radix-ui.com/) primitives, which provide:

- Full WAI-ARIA pattern compliance
- Keyboard interaction patterns per component type
- Focus management (trapping, restoration)
- Screen reader announcements

| Component | Radix Primitive | Accessibility Features |
|-----------|----------------|----------------------|
| Dialog | `@radix-ui/react-dialog` | Focus trap, Escape to close, aria-labelledby |
| Tooltip | `@radix-ui/react-tooltip` | Keyboard trigger, aria-describedby |
| Popover | `@radix-ui/react-popover` | Focus management, Escape to close |
| Radio Group | `@radix-ui/react-radio-group` | Arrow key navigation, role="radiogroup" |
| Label | `@radix-ui/react-label` | Proper label-input association |

### Assessment Questions

The assessment flow is optimized for keyboard users:

- Radio buttons use arrow keys for selection (standard radio group behavior)
- Each question is announced to screen readers with its number and text
- Navigation between questions uses clear, large buttons
- Progress is communicated via visual indicators

### Charts & Visualizations

Recharts-based visualizations include:
- `aria-label` descriptions on chart containers
- Tooltip data available via keyboard focus
- Color choices that pass contrast requirements
- Text labels alongside color-coded data

---

## Semantic Structure

### HTML Landmarks

```html
<header>   <!-- Site navigation -->
<main>     <!-- Primary content -->
<aside>    <!-- Side panel -->
<footer>   <!-- Footer navigation -->
<nav>      <!-- Navigation sections -->
```

### Heading Hierarchy

Pages maintain a proper heading hierarchy:
- `<h1>` — Page title (one per page)
- `<h2>` — Major sections
- `<h3>` — Subsections
- No heading levels are skipped

---

## Theme & Visual Accessibility

### Color Contrast

Both light and dark themes are designed with sufficient contrast:

- Text on background meets WCAG AA (4.5:1 minimum)
- Interactive elements are distinguishable without relying solely on color
- Focus indicators are visible in both themes

### Responsive Text

- Base font sizes use relative units (`rem`)
- Text scales with browser zoom (up to 200%)
- No fixed-width containers that cause horizontal scrolling

### Motion

- Transitions use `prefers-reduced-motion` where applicable
- Animations are subtle (300ms durations)
- No auto-playing or rapidly changing content

---

## Testing Accessibility

When contributing to Aadhya, verify accessibility:

1. **Keyboard-only testing** — Navigate the entire flow without a mouse
2. **Screen reader testing** — VoiceOver (macOS), NVDA (Windows), or Orca (Linux)
3. **Zoom testing** — 200% browser zoom, verify layout doesn't break
4. **Color contrast** — Use browser DevTools or axe to check ratios
5. **Focus order** — Verify logical, predictable focus movement

### Recommended Tools

| Tool | Purpose |
|------|---------|
| axe DevTools | Automated accessibility testing browser extension |
| Lighthouse | Chrome DevTools audit for accessibility score |
| VoiceOver | macOS built-in screen reader |
| Keyboard only | Tab and arrow key testing |

---

## WCAG Compliance Goals

Aadhya targets **WCAG 2.1 Level AA** compliance:

| Principle | Description | Status |
|-----------|-------------|--------|
| **Perceivable** | Content available to all senses | In progress |
| **Operable** | All features usable via keyboard | Implemented |
| **Understandable** | Clear, predictable interface | Implemented |
| **Robust** | Compatible with assistive technologies | In progress |
