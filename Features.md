# Features

Aadhya has two main systems — **Pehchan** (assessment, currently active) and **Sajag** (industry-facing, planned). This page documents all current and planned features.

---

## Pehchan — Assessment System (Active)

Pehchan ("Self-Recognition") is the assessment-facing system. It enables persons to take MI assessments and educators to manage them.

### Assessment Flow

```mermaid
graph TB
    Login["Login"] --> Home["Home Dashboard"]
    Home --> Select["Select Assessment"]
    Select --> Intro["Assessment Introduction"]
    Intro --> Questions["Answer Questions (1 at a time)"]
    Questions --> |"Save each answer"| Questions
    Questions --> ThankYou["Thank You / Completion"]
    ThankYou --> Pehchan["Pehchan Results"]
    Pehchan --> Radar["MI Radar Chart"]
    Pehchan --> Top3["Top 3 Intelligences"]
    Pehchan --> Skills["Skills & Teaching Styles"]

    style Login fill:#e0e7ff,stroke:#6366f1,color:#000
    style Pehchan fill:#8b5cf6,stroke:#7c3aed,color:#fff
    style Radar fill:#a78bfa,stroke:#8b5cf6,color:#fff
    style Top3 fill:#a78bfa,stroke:#8b5cf6,color:#fff
    style Skills fill:#a78bfa,stroke:#8b5cf6,color:#fff
```

### Person-Facing Pages

| Page | Route | Description |
|------|-------|-------------|
| **Home** | `/home` | Dashboard showing available assessments with keyboard navigation |
| **Assessment Start** | `/assessment/:id/start` | Introduction page before starting an assessment |
| **Activities** | `/assessment/:id/activity/:activityId` | Question-by-question flow with 5-point scale |
| **Thank You** | `/assessment/:id/thank-you` | Completion screen after finishing |
| **Pehchan** | `/pehachan` | MI profile results — radar chart, top intelligences, skills, teaching styles |

### Pehchan Results Include

- **Intelligence Radar Chart** — Visual profile across all 8 MI domains
- **Top 3 Intelligences** — Strongest domains with detailed descriptions
- **Associated Skills** — Concrete skills mapped to each intelligence
- **Teaching Style Recommendations** — How the person learns best
- **Domain Statistics** — Score breakdowns and validation

---

## Educator Dashboard

Educators manage persons and assessments through a dedicated dashboard.

```mermaid
graph LR
    Dashboard["Dashboard Overview"] --> Children["Manage Children"]
    Dashboard --> Assessments["Manage Assessments"]
    Children --> Profile["Child Profile"]
    Profile --> Stats["Response Stats"]
    Profile --> Scores["Intelligence Scores"]
    Assessments --> Activities["Edit Activities"]

    style Dashboard fill:#22c55e,stroke:#16a34a,color:#fff
```

### Educator Pages

| Page | Route | Description |
|------|-------|-------------|
| **Dashboard** | `/dashboard` | Overview cards — child count, assessments, activities |
| **Children** | `/dashboard/children` | List and manage assigned children |
| **Child Profile** | `/dashboard/children/:id` | Individual child's assessment data, responses, MI scores |
| **Assessments** | `/dashboard/assessments` | List and manage assessments |
| **Assessment Activities** | `/dashboard/assessments/:id/activities` | Create, edit, delete questions within an assessment |

### Educator Capabilities

- Add/edit/remove children assigned to them
- View each child's MI profile and response history
- Create and manage assessments
- Add/edit/remove activities (questions) within assessments
- View response statistics per child

---

## Presentation Mode

A full-screen slideshow interface for presenting Aadhya's concepts and methodology.

- Route: `/presentation`
- Keyboard-navigable with arrow keys
- Light/dark theme support
- Mermaid diagram rendering
- Slide progress tracking with visited indicators
- Three-panel layout: header, content + sidebar, footer navigation

---

## UI/UX Features

### Keyboard Navigation

Aadhya is keyboard-first — critical for accessibility:

- **Arrow keys** navigate between sections (header, content, footer, panel)
- **Enter** activates the focused item
- **Tab** moves through interactive elements
- Visual focus indicators show the current position

### Theme Support

- Light and dark modes
- Toggle accessible from any page
- Preference persisted in localStorage
- Smooth CSS transitions between themes

### Responsive Design

- Mobile-first (320px+)
- Tablet optimization
- Desktop layouts (1024px+)
- Resizable panels on desktop

### Internationalization

- 4 languages: English, Spanish, French, Hindi
- Browser language auto-detection
- Manual language switcher component
- See [[Internationalization]] for details

---

## Sajag — Industry System (Planned, Phase 3)

Sajag ("Awareness") will be the industry-facing system that connects assessed individuals to employment opportunities.

### Planned Features

- **Hybrid Role Derivation** — Combine top MI intelligences to suggest multi-domain roles
- **NSQF Level Mapping** — Align skills to India's National Skills Qualification Framework (Levels 1-8)
- **Vocational Path Suggestions** — Map skills to 50+ vocational roles
- **Inclusive Design Recommendations** — Workplace accommodations per MI profile
- **Employer Matching** — Connect persons to suitable opportunities

> The groundwork for Sajag (scoring utilities, skill mapping, NSQF alignment) already exists in the codebase under `src/lib/`. Phase 3 will build the user-facing and industry-facing interfaces on top of this foundation.
