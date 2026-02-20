# Multiple Intelligences

Aadhya's assessment system is grounded in Howard Gardner's Theory of Multiple Intelligences (MI). This page explains the theory and how Aadhya implements it.

---

## What is Multiple Intelligences Theory?

In 1983, psychologist Howard Gardner proposed that intelligence is not a single general ability (like IQ) but rather a set of distinct intelligences. Each person has a unique profile — strong in some areas, developing in others. This framework is particularly valuable for children with disabilities, as it reveals strengths that traditional assessments often miss.

> *"It's not how smart you are, it's how you are smart."* — Howard Gardner

---

## The 8 Intelligence Domains

Aadhya assesses all 8 domains from Gardner's framework:

```mermaid
mindmap
  root((Multiple<br/>Intelligences))
    Linguistic
      Reading & writing
      Storytelling
      Word games
    Logical-Mathematical
      Problem solving
      Patterns & sequences
      Scientific thinking
    Spatial
      Visual thinking
      Drawing & design
      Navigation
    Bodily-Kinesthetic
      Physical coordination
      Hands-on learning
      Crafts & sports
    Musical
      Rhythm & melody
      Sound patterns
      Musical expression
    Interpersonal
      Social awareness
      Teamwork
      Communication
    Intrapersonal
      Self-reflection
      Emotional awareness
      Independent thinking
    Naturalistic
      Nature observation
      Classification
      Environmental awareness
```

| Domain | Description | Example Strengths |
|--------|-------------|-------------------|
| **Linguistic** | Sensitivity to language, words, and communication | Reading, writing, storytelling, word games |
| **Logical-Mathematical** | Capacity for logical reasoning and mathematical operations | Problem-solving, pattern recognition, scientific thinking |
| **Spatial** | Ability to think in images and visualize accurately | Drawing, design, navigation, visual puzzles |
| **Bodily-Kinesthetic** | Using the body skillfully for expression or goal-directed activity | Sports, dance, crafts, hands-on building |
| **Musical** | Sensitivity to rhythm, pitch, melody, and tone | Singing, playing instruments, recognizing patterns in sound |
| **Interpersonal** | Understanding and interacting effectively with others | Teamwork, empathy, leadership, communication |
| **Intrapersonal** | Understanding oneself — emotions, goals, motivations | Self-reflection, journaling, independent work |
| **Naturalistic** | Recognizing and classifying elements in the natural world | Nature observation, categorization, environmental awareness |

---

## How Aadhya Implements MI

### Assessment Design

Aadhya uses a structured questionnaire with **64 questions** (8 per domain) to build each person's MI profile.

**Answer Scale (5-point Likert):**

| Value | Label | Score Adjustment |
|-------|-------|-----------------|
| 1 | Completely agree | +5 |
| 2 | Somewhat agree | +2 |
| 3 | Unsure | 0 |
| 4 | Somewhat disagree | -2 |
| 5 | Completely disagree | -5 |

### Scoring Algorithm

Each intelligence domain starts at a **base score of 50**. As the person answers questions mapped to a domain, the score adjusts up or down based on their responses.

```mermaid
graph LR
    Q["Question (mapped to domain)"] --> A["Person's Answer (1-5)"]
    A --> Adj["Score Adjustment"]
    Adj --> |"Answer 1: +5"| Score["Domain Score"]
    Adj --> |"Answer 2: +2"| Score
    Adj --> |"Answer 3: 0"| Score
    Adj --> |"Answer 4: -2"| Score
    Adj --> |"Answer 5: -5"| Score

    style Q fill:#6366f1,stroke:#4f46e5,color:#fff
    style Score fill:#22c55e,stroke:#16a34a,color:#fff
```

**Final score range:** 10 (all disagree) to 90 (all agree) per domain.

### From Scores to Insights

Once all questions are answered, Aadhya generates:

1. **MI Radar Chart** — A visual profile showing relative strength across all 8 domains
2. **Top 3 Intelligences** — The person's strongest domains, highlighted with associated skills
3. **Teaching Style Recommendations** — How this person learns best based on their MI profile
4. **Skills Mapping** — Each intelligence domain maps to concrete, observable skills
5. **Vocational Pathways** (Sajag, future) — Skills mapped to potential career paths and NSQF levels

### Code Reference

The MI implementation lives in `src/lib/`:

| File | Purpose |
|------|---------|
| `mi-scoring.ts` | `calculateMIScores()`, `getTopIntelligences()`, score validation |
| `intelligence-skill-mapping.ts` | Maps MI domains to concrete skills |
| `intelligence-teaching-styles.ts` | Learning style preferences per domain |
| `intelligence-icons.ts` | Visual icon mapping (Lucide icons per domain) |
| `skills-vocational-mapping.ts` | Skills to vocational roles (50+ roles) |
| `nsqf-role-mapping.ts` | NSQF level alignment for roles |

---

## Why MI for Children with Disabilities?

Traditional assessments often measure deficits. MI shifts the lens:

- A child who struggles with language may excel in **Bodily-Kinesthetic** intelligence
- A child with social difficulties may have extraordinary **Intrapersonal** or **Spatial** abilities
- A child who cannot sit still might be a natural **Musical** or **Kinesthetic** learner

By identifying each person's unique intelligence profile, educators can tailor learning approaches and, through Sajag, connect individuals to vocational paths that leverage their strengths.
