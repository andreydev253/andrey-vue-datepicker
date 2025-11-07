# Vue 3 + TypeScript DatePicker Demo

A minimal Vue 3 + Vite + TypeScript application showcasing a lightweight, localized date picker component (`DatePicker.vue`) with English and Russian month/day labels. The app demonstrates reactive date selection, month navigation, and a simple locale switcher. It is suitable as a starter for building richer calendar or scheduling features.

## Key Features

- Vue 3 + TypeScript + Vite (fast dev + optimal production build)
- Custom date picker component without external UI dependencies
- Two built-in locales: English (`en`) and Russian (`ru`)
- Emits selected date in ISO format (`YYYY-MM-DD`)
- Month navigation (previous / next)
- Highlights today and currently selected date
- Simple, easily themeable CSS (scoped)

## Prerequisites

- Node.js: `^20.19.0 || >=22.12.0` (per `package.json` engines)
- npm (comes with Node). Yarn / pnpm can be used but scripts assume npm.

Check version:
```
node -v
npm -v
```

## Project Scripts

| Script | Description |
|--------|-------------|
| `npm run dev` | Start local dev server with hot module replacement (default port 3000 as configured in `vite.config.ts`). |
| `npm run build` | Type-check then build production assets to `dist/`. |
| `npm run preview` | Serve built `dist/` locally to verify production build. |
| `npm run type-check` | Run `vue-tsc` for strict TypeScript / `.vue` SFC type checking. |

## Quick Start

Install dependencies:
```
npm install
```
Run development server:
```
npm run dev
```
Open: http://localhost:3000

Build for production:
```
npm run build
```
Preview production output:
```
npm run preview
```

## Directory Structure (trimmed)
```
├─ index.html              # App entry HTML
├─ vite.config.ts          # Vite configuration (port, plugins, alias)
├─ src/
│  ├─ main.ts              # Vue app bootstrap
│  ├─ App.vue              # Demo wrapper using DatePicker
│  ├─ components/
│  │  └─ DatePicker.vue    # Core date picker component
│  └─ router/index.ts      # Router stub (no routes yet)
├─ public/                 # Static assets (favicon, etc.)
├─ tsconfig*.json          # TypeScript configurations
└─ package.json            # Dependencies & scripts
```

## Component: `DatePicker.vue`

A self-contained date selection UI.

### Props
- `date?: string` — Initial selected date (ISO `YYYY-MM-DD`). If omitted, defaults to today.
- `locale?: 'en' | 'ru'` — Initial locale. Defaults to `'en'`.

### Emits
- `select` — Emits a string ISO date (`YYYY-MM-DD`) when a day cell is clicked.

### Internal Behavior
- Computes month grid dynamically based on year + month.
- Pads initial empty cells to align first day of month with correct weekday.
- Highlights today (`.today`) and currently selected day (`.selected`).
- Tracks selection in reactive state; updates when `date` prop changes.

### Usage Example
In another component:
```vue
<script setup lang="ts">
import { ref } from 'vue'
import DatePicker from '@/components/DatePicker.vue'

const chosen = ref('2025-11-07')
function handleSelect(d: string) { chosen.value = d }
</script>

<template>
  <DatePicker :date="chosen" locale="en" @select="handleSelect" />
  <p>Picked: {{ chosen }}</p>
</template>
```

### Adding a New Locale
Extend the `locales` record inside `DatePicker.vue`:
```ts
const locales: Record<LocaleKey, { months: string[]; days: string[] }> = {
  // existing ...
  fr: {
    months: ['Janvier', 'Février', /* ... */ 'Décembre'],
    days: ['Dim', 'Lun', 'Mar', 'Mer', 'Jeu', 'Ven', 'Sam']
  }
}
```
Update `LocaleKey` union type and add an `<option>` to the `<select>`.

### Styling / Theming
Current styles are minimal and scoped. To customize:
- Replace colors (`#e7f5ff`, `#74c0fc`, etc.)
- Adjust dimensions in `.datepicker`, `.cell`
- Wrap component in your design system and override via parent selectors or use CSS variables.

## Type Safety
- `vue-tsc` performs template type validation beyond `tsc`.
- Run `npm run type-check` during CI to catch regressions.

## Deployment
The build output in `dist/` is static (HTML, JS, CSS). You can deploy to:
- Static hosts: Netlify, Vercel, GitHub Pages, Cloudflare Pages, Firebase Hosting, nginx.
- Docker / container: copy `dist/` into a minimal web server image (e.g. `nginx:alpine`).

Example (basic nginx Dockerfile):
```Dockerfile
FROM nginx:alpine
COPY dist /usr/share/nginx/html
```

If you need a non-root base path, set `base` in `defineConfig` of `vite.config.ts` or use `--base=/your-path` when building.

## Extending the Project
Potential enhancements:
- Add keyboard navigation & accessibility (ARIA roles, focus states)
- Range selection (start/end dates)
- Disable dates (min/max constraints, custom filter function)
- Integrate with router (current router file is a stub)
- Persist selection to localStorage or server
- Refactor locales into external JSON / dynamic import for scalability

## Testing (Recommended Next Step)
No tests are included yet. Suggested initial tests:
- Rendering correct number of day cells for various months
- Selecting a date emits expected ISO string
- Locale switch updates month/day labels

Tools you could add: Vitest (`npm i -D vitest @vitest/ui jsdom`) + Vue Test Utils.

## Browser Support
Modern evergreen browsers (Chrome / Edge / Firefox / Safari). IE is not supported. Uses standard ES modules and modern CSS. Transpilation targets are defined by Vite and your Node version; add a `browserslist` if you need older compatibility.

## Security / Performance Notes
- No external date libraries keeps bundle small.
- Avoid unnecessary re-renders by keeping grid computation efficient.
- All state is local; no sensitive data handled.

## Contributing
1. Fork / create a feature branch
2. Install dependencies: `npm install`
3. Run dev server: `npm run dev`
4. Add tests (if configured) and ensure type checks pass
5. Open a PR describing changes

## License
No license specified yet. Choose an OSI-approved license (e.g. MIT) and add a `LICENSE` file for clarity if you plan to share publicly.

## FAQs
**Why no external calendar library?** Demonstrates how little code is required for a custom calendaring UI and offers full control.

**How to preselect a date?** Pass the `date` prop with an ISO string (e.g. `2025-11-07`).

**How to react to selection?** Listen to the `select` event and update your state.

---

Feel free to rename the project in `package.json` from `untitled` to something more descriptive (e.g. `vue-localized-datepicker`).
