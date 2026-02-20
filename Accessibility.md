# Accessibility

Accessibility is a core design principle of Aadhya, not an afterthought. Since the platform serves children with diverse abilities, every design decision starts with the question: *how does this work for someone who interacts with technology differently?*

---

## Design Philosophy

Aadhya is built to progressively cover **every mode of input and output** that users may rely on. The goal is not just "keyboard accessible" — it is to systematically track and support the full spectrum of how people interact with technology.

### No-Scroll Architecture

Aadhya pages are designed with **no scrolling**. Every page fits entirely within the viewport using a CSS Grid layout. This is a deliberate accessibility decision:

- **Scrollbars are a barrier** — For users with motor disabilities, managing scroll position adds unnecessary complexity
- **Fixed viewport** — All content is visible and reachable without scrolling
- **Predictable layout** — The user always knows where everything is on screen
- **Simpler navigation** — Arrow keys move between sections, not through a scrollable document

```
┌─────────────────────────────────────┐
│         HEADER (configurable)       │
├─────────────────────────────────────┤
│                                     │
│         CONTENT (auto-fills)        │
│     ┌────────────┬─────────┐        │
│     │   Main     │  Panel  │        │
│     │            │         │        │
│     └────────────┴─────────┘        │
│                                     │
├─────────────────────────────────────┤
│         FOOTER (configurable)       │
└─────────────────────────────────────┘
```

The header, footer, and panel sizes are **dynamically configurable** — and the main content area auto-adjusts to fill the remaining space. This allows educators and caregivers to tailor the layout to each person's needs.

---

## Input & Output Coverage

Aadhya tracks every mode of input and output and is progressively adding support for each.

### Input Modes

```mermaid
graph TB
    subgraph Current["Currently Supported"]
        Keyboard["Keyboard"]
    end

    subgraph Planned["Planned"]
        Mouse["Mouse"]
        Touch["Touch"]
        EyeTracking["Eye Tracking"]
        Gesture["Gesture"]
        Joystick["Joystick"]
        Remote["Remote Control"]
    end

    Keyboard --> App["Aadhya"]
    Mouse -.-> App
    Touch -.-> App
    EyeTracking -.-> App
    Gesture -.-> App
    Joystick -.-> App
    Remote -.-> App

    style Current fill:#22c55e,stroke:#16a34a,color:#fff
    style Planned fill:#fef3c7,stroke:#f59e0b,color:#000
    style App fill:#6366f1,stroke:#4f46e5,color:#fff
```

| Input Mode | Status | Notes |
|------------|--------|-------|
| **Keyboard** | Supported | Primary input — min 2 buttons, optimal 5 buttons |
| Mouse | Planned | Standard pointer interaction |
| Touch | Planned | Mobile and tablet touch input |
| Eye tracking | Planned | Gaze-based navigation for users with severe motor disabilities |
| Gesture | Planned | Camera-based gesture recognition |
| Joystick | Planned | Adaptive controller support |
| Remote control | Planned | TV-style remote for simplified navigation |

### Output Modes

```mermaid
graph TB
    App["Aadhya"] --> Monitor["Monitor / Display"]
    App -.-> ScreenReader["Screen Readers"]
    App -.-> Braille["Digital Braille"]

    Monitor --> VisualSettings["Multiple Accessibility<br/>Settings Levels"]

    style App fill:#6366f1,stroke:#4f46e5,color:#fff
    style Monitor fill:#22c55e,stroke:#16a34a,color:#fff
    style ScreenReader fill:#fef3c7,stroke:#f59e0b,color:#000
    style Braille fill:#fef3c7,stroke:#f59e0b,color:#000
    style VisualSettings fill:#dbeafe,stroke:#3b82f6,color:#000
```

| Output Mode | Status | Notes |
|-------------|--------|-------|
| **Monitor / Display** | Supported | Primary output with theme support |
| Screen readers | Planned | VoiceOver, NVDA, Orca compatibility |
| Digital Braille | Planned | Braille display output support |

For monitor/display output, the plan is to offer **multiple levels of accessibility settings** — going beyond just light/dark to provide fine-grained control over visual presentation.

---

## Keyboard Navigation — Minimum 2 Buttons

Aadhya's keyboard navigation has been designed to bring the **minimum usage requirement down to just 2 buttons**: `Tab` and `Enter`. A person who can only press two keys can still navigate and use the entire application.

**Optimal keyboard usage** (without mouse or touch) requires **5 buttons**: 4 arrow keys + `Enter`.

```mermaid
graph LR
    subgraph Minimum["Minimum: 2 Buttons"]
        Tab["Tab<br/>(navigate)"]
        Enter1["Enter<br/>(activate)"]
    end

    subgraph Optimal["Optimal: 5 Buttons"]
        Up["Arrow Up"]
        Down["Arrow Down"]
        Left["Arrow Left"]
        Right["Arrow Right"]
        Enter2["Enter"]
    end

    style Minimum fill:#22c55e,stroke:#16a34a,color:#fff
    style Optimal fill:#dbeafe,stroke:#3b82f6,color:#000
```

| Mode | Buttons | How It Works |
|------|---------|--------------|
| **Minimum** | `Tab` + `Enter` | Tab cycles through all interactive elements; Enter activates |
| **Optimal** | 4 arrows + `Enter` | Arrows navigate between sections and items; Enter activates |

---

## Keyboard Navigation Detail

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

## Dynamic Layout Configuration

The layout sections (header, footer, panel) have **configurable sizes**. When any section is resized, the content area auto-adjusts to fill the remaining viewport space. This enables:

- **Larger headers/footers** for users who need bigger touch targets or navigation areas
- **Wider panels** for users who benefit from more context alongside content
- **Minimized chrome** for users who need maximum content area
- **Caregiver-controlled layouts** — educators can configure the layout per person's needs

Since there is no scrolling, resizing one section simply redistributes the available viewport space across the others.

---

## Theme & Visual Accessibility

### Current: Light & Dark

Two themes are currently available — light and dark — with the preference persisted in localStorage.

### Future: Multiple Theme Levels

The theming system will evolve to support **multiple accessibility-focused themes** beyond light/dark:

- High contrast themes
- Color-blind friendly palettes
- Large text / simplified UI themes
- Custom color configurations per user

### Color Contrast

Both current themes are designed with sufficient contrast:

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
