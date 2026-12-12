# Vue Template

Vue 3 + TypeScript + Vite, with Tailwind CSS v4, Pinia, ESLint, Prettier, and Husky/lint-staged.

## Getting started

```sh
pnpm dlx degit <org>/vue-template my-app   # or copy this folder
cd my-app
git init          # must come before install so husky can set up hooks
pnpm install
pnpm dev
```

Then update `name` in `package.json` and `<title>` in `index.html`.

## Scripts

| Script              | Description                       |
| ------------------- | --------------------------------- |
| `pnpm dev`          | Start the dev server              |
| `pnpm build`        | Type-check and build to `dist/`   |
| `pnpm preview`      | Preview the production build      |
| `pnpm typecheck`    | Run `vue-tsc`                     |
| `pnpm lint`         | Lint with ESLint (`lint:fix` too) |
| `pnpm format`       | Format with Prettier              |
| `pnpm format:check` | Check formatting                  |

A pre-commit hook runs lint-staged (ESLint + Prettier on staged files) and `pnpm typecheck`.

## Tailwind

Tailwind v4 is wired through `@tailwindcss/vite` and `@import 'tailwindcss'` in
`src/styles/main.css`. No `tailwind.config.js` or PostCSS config is needed; customize
via `@theme` in CSS.

## Recommended IDE setup

VS Code + [Vue - Official](https://marketplace.visualstudio.com/items?itemName=Vue.volar) +
[Tailwind CSS IntelliSense](https://marketplace.visualstudio.com/items?itemName=bradlc.vscode-tailwindcss)
