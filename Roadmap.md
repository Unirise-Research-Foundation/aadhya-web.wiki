# Roadmap

Aadhya's development is organized in three phases, progressively building from understanding each person to connecting them with meaningful opportunities.

---

## Vision

```mermaid
graph LR
    P1["Phase 1<br/>Understand"] --> P2["Phase 2<br/>Expand"]
    P2 --> P3["Phase 3<br/>Connect"]

    style P1 fill:#6366f1,stroke:#4f46e5,color:#fff
    style P2 fill:#8b5cf6,stroke:#7c3aed,color:#fff
    style P3 fill:#a78bfa,stroke:#8b5cf6,color:#fff
```

---

## Phase 1 — Pehchan: Multiple Intelligences Assessment (Current)

**Goal:** Understand each person through their intelligence profile.

**Status:** Active development

```mermaid
graph TB
    subgraph Phase1["Phase 1 - Pehchan"]
        MI["MI Assessment (64 questions)"]
        Scoring["MI Scoring Engine"]
        Radar["Radar Chart Visualization"]
        Top3["Top 3 Intelligences"]
        Skills["Skills Mapping"]
        Teaching["Teaching Style Recommendations"]
        Educator["Educator Dashboard"]
        i18n["4-Language Support"]
        KB["Keyboard Navigation"]
    end

    MI --> Scoring
    Scoring --> Radar
    Scoring --> Top3
    Top3 --> Skills
    Top3 --> Teaching

    style Phase1 fill:#dbeafe,stroke:#3b82f6,color:#000
```

### Delivered

- [x] Person authentication and session management
- [x] MI assessment with 64 questions across 8 domains
- [x] Scoring algorithm (base 50 + adjustments)
- [x] Pehchan results page (radar chart, top intelligences, skills)
- [x] Teaching style recommendations per MI profile
- [x] Educator dashboard (manage children, assessments, activities)
- [x] Keyboard-first navigation system
- [x] Light/dark theme support
- [x] Internationalization (EN, ES, FR, HI)
- [x] Responsive design (mobile, tablet, desktop)
- [x] Docker containerization
- [x] Full TypeScript migration
- [x] Presentation mode

### In Progress / Planned

- [ ] Improve test coverage
- [ ] Screen reader testing and fixes
- [ ] WCAG 2.1 AA audit
- [ ] Additional MI assessment question sets

---

## Phase 2 — Expanded Attributes

**Goal:** Build a richer profile beyond MI by adding additional assessment dimensions.

**Status:** Planned

```mermaid
graph TB
    subgraph Phase2["Phase 2 - Expanded Profile"]
        MI2["MI (Phase 1)"]
        Personality["Personality Assessment"]
        Physical["Physical Attributes"]
        Financial["Financial Context"]
        FullProfile["Comprehensive Profile"]
    end

    MI2 --> FullProfile
    Personality --> FullProfile
    Physical --> FullProfile
    Financial --> FullProfile

    style Phase2 fill:#f3e8ff,stroke:#8b5cf6,color:#000
```

### Planned Features

- [ ] Personality assessment module
- [ ] Physical attributes tracking
- [ ] Financial context capture
- [ ] Combined multi-dimensional profile view
- [ ] Cross-dimension insights (how MI + personality interact)
- [ ] Enhanced educator analytics
- [ ] Additional assessment types

> The database entities for Personality, Physical, and Financial already exist with JSONB `data` fields, ready for Phase 2 development.

---

## Phase 3 — Sajag: Industry Connection

**Goal:** Connect assessed individuals to meaningful employment and vocational opportunities.

**Status:** Foundation laid (scoring utilities exist), UI planned

```mermaid
graph TB
    subgraph Phase3["Phase 3 - Sajag"]
        Profile["Person's Full Profile"]
        Hybrid["Hybrid Role Derivation"]
        NSQF["NSQF Level Mapping"]
        Vocational["Vocational Pathways"]
        Industry["Industry Matching"]
        Inclusive["Inclusive Design Recs"]
    end

    Profile --> Hybrid
    Hybrid --> NSQF
    Hybrid --> Vocational
    Vocational --> Industry
    Profile --> Inclusive

    style Phase3 fill:#fef3c7,stroke:#f59e0b,color:#000
```

### Planned Features

- [ ] Sajag user interface (industry-facing)
- [ ] Hybrid role derivation from MI profiles
- [ ] NSQF (National Skills Qualification Framework) level alignment
- [ ] Vocational pathway recommendations (50+ roles mapped)
- [ ] Skills-to-career matching engine
- [ ] Inclusive workplace design recommendations
- [ ] Employer portal
- [ ] Job matching and recommendation system

> Foundational code already exists in `src/lib/`:
> - `skills-vocational-mapping.ts` — 50+ vocational roles
> - `nsqf-role-mapping.ts` — NSQF level alignment
> - Hybrid role derivation algorithms

---

## Long-Term Vision

```mermaid
graph TB
    Person["Person with Disabilities"]
    Assess["Comprehensive Assessment"]
    Profile["Strengths-Based Profile"]
    Learn["Personalized Learning"]
    Vocational["Vocational Training"]
    Employment["Meaningful Employment"]

    Person --> Assess
    Assess --> Profile
    Profile --> Learn
    Profile --> Vocational
    Vocational --> Employment

    style Person fill:#6366f1,stroke:#4f46e5,color:#fff
    style Employment fill:#22c55e,stroke:#16a34a,color:#fff
```

Aadhya's ultimate goal is a complete pipeline: from understanding a person's unique intelligence profile, through personalized learning and skill development, to connecting them with dignified employment — all while maintaining their privacy and focusing on their strengths.

---

## How to Get Involved

See [[Contributing]] for how to contribute to any phase of development. Priority areas:

- **Phase 1:** Accessibility testing, test coverage, translations
- **Phase 2:** Assessment design, data modeling
- **Phase 3:** Industry research, NSQF expertise, employer outreach
