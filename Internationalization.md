# Internationalization

Aadhya supports multiple languages using [i18next](https://www.i18next.com/) with React bindings. This makes the platform accessible to users across different language backgrounds.

---

## Supported Languages

| Language | Code | Status |
|----------|------|--------|
| English | `en` | Complete |
| Spanish | `es` | Complete |
| French | `fr` | Complete |
| Hindi | `hi` | Complete |

---

## How It Works

```mermaid
graph LR
    Browser["Browser Language"] --> Detector["Language Detector"]
    LS["localStorage"] --> Detector
    Detector --> i18n["i18next Instance"]
    i18n --> EN["en.json"]
    i18n --> ES["es.json"]
    i18n --> FR["fr.json"]
    i18n --> HI["hi.json"]
    i18n --> React["React Components"]

    style Detector fill:#6366f1,stroke:#4f46e5,color:#fff
    style i18n fill:#8b5cf6,stroke:#7c3aed,color:#fff
    style React fill:#22c55e,stroke:#16a34a,color:#fff
```

### Language Detection Priority

1. **localStorage** — Previously saved language preference
2. **Browser navigator** — Browser's language setting
3. **Fallback** — English (`en`)

### Configuration

The i18n setup lives in `src/i18n/index.ts`:

- Uses `i18next-browser-languagedetector` for automatic detection
- `useSuspense: false` — Components render immediately without waiting for translations
- Translations stored as JSON files in `src/i18n/locales/`

---

## Using Translations in Components

### Basic Usage

```tsx
import { useTranslation } from 'react-i18next';

function MyComponent() {
  const { t } = useTranslation();
  return <h1>{t('welcome_message')}</h1>;
}
```

### Language Switching

The `LanguageSwitcher` component allows users to change languages manually:

```tsx
import LanguageSwitcher from '@/components/LanguageSwitcher';

// Renders a dropdown with all supported languages
<LanguageSwitcher />
```

---

## Translation File Structure

Translation files are located at `src/i18n/locales/`:

```
src/i18n/locales/
├── en.json    # English
├── es.json    # Spanish
├── fr.json    # French
└── hi.json    # Hindi
```

Each file is a flat or nested JSON object:

```json
{
  "welcome_message": "Welcome to Aadhya",
  "login": {
    "title": "Sign In",
    "username": "Username",
    "password": "Password",
    "submit": "Login"
  },
  "assessment": {
    "start": "Start Assessment",
    "next": "Next Question",
    "complete": "Complete"
  }
}
```

---

## Adding a New Language

1. **Create the translation file:**

   Create `src/i18n/locales/<code>.json` (e.g., `ta.json` for Tamil):

   ```json
   {
     "welcome_message": "ஆத்யாவுக்கு வரவேற்கிறோம்"
   }
   ```

2. **Register the language in `src/i18n/index.ts`:**

   Add the import and include it in the resources:

   ```tsx
   import ta from './locales/ta.json';

   i18n.init({
     resources: {
       en: { translation: en },
       es: { translation: es },
       fr: { translation: fr },
       hi: { translation: hi },
       ta: { translation: ta },  // Add new language
     },
   });
   ```

3. **Update the LanguageSwitcher component** to include the new option.

4. **Translate all keys** — Use the English file as the reference and translate every key.

---

## Best Practices

| Practice | Description |
|----------|-------------|
| **Use translation keys, not raw text** | Always use `t('key')` instead of hardcoded strings in components |
| **Keep keys descriptive** | Use dot notation for namespacing: `assessment.start`, `login.title` |
| **Test with all languages** | Switch languages and verify layout doesn't break with longer text |
| **RTL consideration** | If adding RTL languages (Arabic, Hebrew), CSS needs direction handling |
| **Interpolation** | Use i18next interpolation for dynamic values: `t('greeting', { name })` |
