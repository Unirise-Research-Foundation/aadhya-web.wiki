# Contributing

Aadhya is an open-source project by URF (Unrise Research Foundation). We welcome contributions from developers, designers, translators, and accessibility experts.

---

## How to Contribute

```mermaid
graph LR
    Fork["Fork the repo"] --> Branch["Create a branch"]
    Branch --> Code["Make changes"]
    Code --> Test["Run tests & lint"]
    Test --> PR["Open a pull request"]
    PR --> Review["Code review"]
    Review --> Merge["Merged!"]

    style Fork fill:#e0e7ff,stroke:#6366f1,color:#000
    style Merge fill:#22c55e,stroke:#16a34a,color:#fff
```

### 1. Fork and clone

```bash
# Fork via GitHub, then:
git clone https://github.com/<your-username>/aadhya-web.git
cd aadhya-web
npm install
```

### 2. Create a feature branch

```bash
git checkout -b feature/your-feature-name
```

### 3. Make your changes

Follow the coding standards below. See [[Getting-Started]] for local development setup.

### 4. Run checks

```bash
# Type checking
npm run type-check

# Linting
npm run lint:check

# Formatting
npm run prettier:check

# Tests
npm test
```

### 5. Open a pull request

- Target the `master` branch
- Provide a clear description of what changed and why
- Reference any related issues

---

## Coding Standards

### TypeScript

- **Strict mode** is enabled — all code must be type-safe
- Use explicit types for function parameters and return values
- Prefer interfaces over type aliases for object shapes
- Use Zod schemas for runtime validation at system boundaries

### React

- **Functional components** only — no class components
- Use custom hooks to extract reusable logic
- Keep components focused — single responsibility
- Use React Context sparingly (theme, navigation only)

### Styling

- **Tailwind CSS v4** — use utility classes, avoid custom CSS
- Use CSS variables (defined in `src/index.css`) for theme colors
- Use `class-variance-authority` for component variants
- Use `clsx` + `tailwind-merge` for conditional classes

### File Organization

```
src/
├── pages/          # One file per route
├── components/     # Reusable, grouped by purpose
│   ├── ui/         # Primitives (Button, Card, Input)
│   ├── blocks/     # Content blocks
│   ├── sections/   # Layout sections
│   ├── forms/      # Form components
│   ├── auth/       # Auth guards
│   └── charts/     # Visualizations
├── services/       # One file per API domain
├── hooks/          # Custom hooks (use* prefix)
├── lib/            # Pure utilities (no React)
├── types/          # TypeScript type definitions
└── schemas/        # Zod validation schemas
```

### Naming Conventions

| Type | Convention | Example |
|------|-----------|---------|
| Components | PascalCase | `AssessmentStart.tsx` |
| Hooks | camelCase with `use` prefix | `useKeyboardNavigation.ts` |
| Services | camelCase | `authService.ts` |
| Types | PascalCase | `Assessment`, `Activity` |
| Utilities | camelCase | `calculateMIScores()` |
| Constants | UPPER_SNAKE_CASE | `INTRAPERSONAL` |
| Files | kebab-case or PascalCase | `mi-scoring.ts`, `Home.tsx` |

---

## Areas Where Help is Needed

### High Priority

- **Accessibility testing** — Testing with real assistive technologies (screen readers, switch controls)
- **Translations** — Adding new languages, improving existing translations
- **Test coverage** — Expanding unit and integration tests
- **Documentation** — Improving and expanding this wiki

### Feature Development

- **Phase 2 attributes** — Personality, Physical, Financial profile dimensions
- **Sajag** — Industry-facing vocational guidance system
- **Reporting** — Educator-facing analytics and reports

### Code Quality

- **TypeScript strictness** — Fixing remaining type warnings in components
- **Component testing** — Testing Library tests for all key components
- **E2E testing** — Playwright or Cypress end-to-end tests

---

## Accessibility Contributions

Since Aadhya serves children with disabilities, accessibility contributions are especially valuable:

- Keyboard navigation improvements
- Screen reader compatibility fixes
- Color contrast enhancements
- ARIA attribute improvements
- Reduced motion support

See [[Accessibility]] for current implementation details.

---

## Backend Contributions

The backend (aadhya-server) follows the same contribution process:

```bash
git clone https://github.com/<your-username>/aadhya-server.git
cd aadhya-server
pnpm install
pnpm run start:dev
```

### Backend Standards

- **NestJS module pattern** — Each feature is a module with controller, service, and DTOs
- **TypeORM entities** — All database models in `src/entities/`
- **class-validator** — DTOs use decorator-based validation
- **Soft deletes** — Never hard-delete records

---

## Code of Conduct

- Be respectful and inclusive
- Remember that this platform serves children with disabilities — sensitivity matters
- Use person-first language ("children with disabilities", not "disabled children")
- Focus on strengths, not deficits — this is core to Aadhya's philosophy

---

## License

By contributing, you agree that your contributions will be licensed under the [MIT License](https://opensource.org/licenses/MIT).
