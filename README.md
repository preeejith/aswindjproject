# ⚡ VueStarter

A clean, minimal Vue 3 starter project ready for production.

## Stack

| Tool | Version | Role |
|---|---|---|
| Vue | 3.4+ | UI Framework |
| Vite | 5 | Build Tool |
| Vue Router | 4 | Client Routing |
| Pinia | 2 | State Management |

## Getting Started

```bash
# 1. Install dependencies
npm install

# 2. Start dev server (opens at http://localhost:5173)
npm run dev

# 3. Build for production
npm run build

# 4. Preview production build
npm run preview
```

## Project Structure

```
src/
├── assets/             # Global CSS, fonts
│   └── main.css        # Design tokens + base styles
├── components/         # Reusable UI components
│   ├── AppNavbar.vue
│   ├── AppFooter.vue
│   ├── BaseButton.vue  # Reusable button (4 variants)
│   └── BaseCard.vue    # Reusable card with slots
├── composables/        # Composition API logic
│   ├── useCounter.js   # Bounded counter with step
│   └── useFetch.js     # Async data fetching
├── router/
│   └── index.js        # Routes + lazy loading + transitions
├── store/
│   └── index.js        # Pinia stores (counter + user)
├── views/
│   ├── HomeView.vue
│   ├── AboutView.vue
│   ├── DashboardView.vue
│   └── NotFoundView.vue
├── App.vue             # Root component + page transition
└── main.js             # App entry — mounts Vue + plugins
```

## Key Patterns Shown

- **`<script setup>`** syntax throughout
- **Pinia store** with state, getters, and actions
- **Composables** (useCounter, useFetch) for reusable logic
- **RouterLink** active class styling
- **Slots** (default, named) in BaseCard
- **Props + emits** in BaseButton
- **Lazy-loaded routes** with `() => import(...)`
- **Page transitions** via `<Transition>` + RouterView
- **CSS custom properties** for design tokens
# aswindjproject
