# Deontic LLM Frontend

Deontic LLM is an experimental playground for testing deontic-logic-inspired prompts and safety policies on large language models. This frontend provides a fast, React + TypeScript + Vite UI for exploring prompts, comparing responses, and visualizing how rule changes impact downstream reasoning. It ships with hot-reload tooling, shared component primitives, and lint rules so contributors can focus on building interaction flows instead of wiring up the dev stack from scratch.

## Key Features

- **Rapid iteration loop** – Vite-powered HMR keeps UI feedback tight while tweaking prompts or visualization widgets.
- **Typed component system** – TypeScript + ESLint defaults prevent common runtime regressions when evolving complex prompt editors.
- **Composable panels** – Designed to host multiple model views (baseline vs. deontic-constrained) for side-by-side inspection.
- **Extensible tooling** – Follows standard React conventions, making it easy to graft on custom charts, inspectors, or moderation hints.

## Tech Stack & Tooling

- React + TypeScript + Vite development environment
- ESLint with the Vite React presets for Fast Refresh
- Optional SWC- or Babel-backed React plugins depending on performance needs

Currently, two official plugins are available:

- [@vitejs/plugin-react](https://github.com/vitejs/vite-plugin-react/blob/main/packages/plugin-react) uses [Babel](https://babeljs.io/) (or [oxc](https://oxc.rs) when used in [rolldown-vite](https://vite.dev/guide/rolldown)) for Fast Refresh
- [@vitejs/plugin-react-swc](https://github.com/vitejs/vite-plugin-react/blob/main/packages/plugin-react-swc) uses [SWC](https://swc.rs/) for Fast Refresh

## Additional Resources

- [YouTube](https://www.youtube.com)
- [Instagram](https://www.instagram.com)

## React Compiler

The React Compiler is not enabled on this template because of its impact on dev & build performances. To add it, see [this documentation](https://react.dev/learn/react-compiler/installation).

## Expanding the ESLint configuration

If you are developing a production application, we recommend updating the configuration to enable type-aware lint rules:

```js
export default defineConfig([
  globalIgnores(['dist']),
  {
    files: ['**/*.{ts,tsx}'],
    extends: [
      // Other configs...

      // Remove tseslint.configs.recommended and replace with this
      tseslint.configs.recommendedTypeChecked,
      // Alternatively, use this for stricter rules
      tseslint.configs.strictTypeChecked,
      // Optionally, add this for stylistic rules
      tseslint.configs.stylisticTypeChecked,

      // Other configs...
    ],
    languageOptions: {
      parserOptions: {
        project: ['./tsconfig.node.json', './tsconfig.app.json'],
        tsconfigRootDir: import.meta.dirname,
      },
      // other options...
    },
  },
])
```

You can also install [eslint-plugin-react-x](https://github.com/Rel1cx/eslint-react/tree/main/packages/plugins/eslint-plugin-react-x) and [eslint-plugin-react-dom](https://github.com/Rel1cx/eslint-react/tree/main/packages/plugins/eslint-plugin-react-dom) for React-specific lint rules:

```js
// eslint.config.js
import reactX from 'eslint-plugin-react-x'
import reactDom from 'eslint-plugin-react-dom'

export default defineConfig([
  globalIgnores(['dist']),
  {
    files: ['**/*.{ts,tsx}'],
    extends: [
      // Other configs...
      // Enable lint rules for React
      reactX.configs['recommended-typescript'],
      // Enable lint rules for React DOM
      reactDom.configs.recommended,
    ],
    languageOptions: {
      parserOptions: {
        project: ['./tsconfig.node.json', './tsconfig.app.json'],
        tsconfigRootDir: import.meta.dirname,
      },
      // other options...
    },
  },
])
```
