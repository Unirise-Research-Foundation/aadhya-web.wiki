# Aadhya

**An open-source assessment and learning platform for children with disabilities, built by [URF (Unrise Research Foundation)](https://github.com/urf).**

Aadhya is a privacy-first, accessible platform designed to understand and empower individuals through Multiple Intelligences (MI) assessments. It helps educators and caregivers discover each person's unique strengths, map them to skills, and ultimately connect them to meaningful vocational pathways.

> **Non-PII by design** — Aadhya is built from the ground up to function without collecting personally identifiable information, ensuring the privacy and dignity of every person it serves.

---

## Why Aadhya?

Children with disabilities are often assessed by what they *cannot* do. Aadhya flips this — it discovers what each person *can* do, what they're naturally drawn to, and how they learn best. By using Howard Gardner's Multiple Intelligences framework, Aadhya builds a strengths-based profile that guides educators, caregivers, and eventually employers.

```mermaid
graph LR
    A[Person] -->|Takes Assessment| B[Pehchan]
    B -->|MI Profile| C[Strengths & Skills]
    C -->|Maps to| D[Vocational Pathways]
    D -->|Connects to| E[Sajag - Industry]

    style A fill:#6366f1,stroke:#4f46e5,color:#fff
    style B fill:#8b5cf6,stroke:#7c3aed,color:#fff
    style C fill:#a78bfa,stroke:#8b5cf6,color:#fff
    style D fill:#c4b5fd,stroke:#a78bfa,color:#000
    style E fill:#ddd6fe,stroke:#c4b5fd,color:#000
```

---

## The Two Systems

| System | Status | Purpose |
|--------|--------|---------|
| **Pehchan** (Assessment) | Active - Phase 1 | Understand the person through MI assessments. Discover their intelligence profile, strengths, and learning style. |
| **Sajag** (Industry) | Planned - Phase 3 | Connect assessed individuals to industry opportunities. NSQF-aligned vocational mapping and employer matching. |

---

## Key Principles

- **Accessibility First** — Keyboard-navigable, screen-reader friendly, designed for diverse abilities
- **Non-PII** — No personally identifiable information collected or stored
- **Open Source (MIT)** — Fully free and open source software
- **Strengths-Based** — Focuses on what a person *can* do, not limitations
- **Inclusive Design** — Built for children with disabilities across all age groups

---

## Quick Links

| Page | Description |
|------|-------------|
| [[Architecture]] | System architecture, component design, data flow |
| [[Multiple-Intelligences]] | Gardner's MI theory and how Aadhya implements it |
| [[Features]] | Pehchan assessment, educator dashboard, and more |
| [[Tech-Stack]] | Frontend and backend technology choices |
| [[Data-Model]] | Database entities and relationships |
| [[API-Reference]] | REST API endpoints reference |
| [[Accessibility]] | Keyboard navigation and accessibility design |
| [[Internationalization]] | Multi-language support (EN, ES, FR, HI) |
| [[Getting-Started]] | Developer setup guide |
| [[Deployment]] | Docker, production builds, and configuration |
| [[Contributing]] | How to contribute to Aadhya |
| [[Roadmap]] | Phase 1, 2, 3 development plan |

---

## Project Repositories

| Repository | Description |
|------------|-------------|
| [aadhya-web](https://github.com/urf/aadhya-web) | React frontend (TypeScript, Vite, Tailwind CSS) |
| [aadhya-server](https://github.com/urf/aadhya-server) | NestJS backend (TypeScript, PostgreSQL, TypeORM) |

---

## License

Aadhya is released under the [MIT License](https://opensource.org/licenses/MIT).
