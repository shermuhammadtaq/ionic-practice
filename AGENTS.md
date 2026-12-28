# AGENTS.md — test-ionic

Guide for agents working in this project. Keep it current as the app grows.

## What this is

A learning app for **Angular + Ionic** built with the Ionic CLI. The user is learning Ionic basics step by step, so implement only what is asked in each step; do not jump ahead and add screens/features unrequested.

Product taste for future UI work: **logistics reporting software** (dense data, operational clarity). There is an earlier reference theme — "harbor instrumentation": cool mist ground `#EDF2F2`, deep petrol primary `#0D5560`, loading-dock amber accent `#E9A400`, IBM Plex Sans body, Barlow Semi Condensed headings — in `D:/test-angular/src/styles.css` (not yet copied here).

## How it was created

```sh
cd D:/ && ionic start test-ionic blank --type=angular-standalone --no-interactive
```

- Ionic CLI 7.2.1, Node 26.15.1, npm 11.21.3
- Capacitor integration was enabled by the CLI (`ionic.config.json` → `integrations.capacitor`, `@capacitor/*` installed); no native platforms added yet
- Git repo initialized; the initial commit was skipped because git has no `user.name`/`user.email` configured (git binary lives at `D:/Git/cmd`, not on default PATH)

## Stack (as installed)

- Angular **22.3.3**, Angular CLI/build **22.3.1**, standalone components (no NgModules, no `app.config.ts`; providers live in `src/main.ts`)
- `@ionic/angular` **^9.0.0**, `ionicons` ^8.1.0
- TypeScript ~6.0, Vitest 5.1 (unit tests, jsdom), Playwright 1.64 (e2e in `e2e/`), Angular ESLint 22.6, Prettier
- Styling: **SCSS**; Ionic CSS, fonts, and theme files imported in `src/global.scss`; theme is light-only harbor instrumentation

## Structure

```
src/
  main.ts                  bootstrapApplication with providers:
                           IonicRouteStrategy, provideIonicAngular(),
                           provideRouter(routes, withPreloading(PreloadAllModules), withComponentInputBinding())
  global.scss              Ionic base CSS imports, @fontsource fonts, imports theme/*
  theme/tokens.scss        Harbor design tokens (:root custom properties)
  theme/variables.scss     Ionic CSS variables mapped onto the harbor tokens
  theme/base.scss          base element styles (typography, links, tables) on the tokens
  index.html
  app/
    app.component.*        <ion-app><ion-router-outlet /></ion-app>
    app.routes.ts          '' redirects to 'home'; 'home' lazy-loads HomePage
    home/home.page.*       blank starter page (ion-header/toolbar/title + ion-content)
  assets/, environments/
angular.json               project name "app"; builder @angular/build:application; output www/
ionic.config.json          name test-ionic, type angular-standalone, capacitor integration
e2e/                       Playwright specs
```

## Commands

```sh
npm start                  # ng serve (default port 4200)
npm run build              # outputs to www/
npm run test:unit          # ng test --no-watch (Vitest)
npm run test:e2e           # playwright
npm run lint               # eslint + e2e typecheck + prettier check
ionic serve                # Ionic CLI dev server
```

When starting a dev server in this workspace, pick a free port (4200/4300/4400 have been used by other running sessions).

## Conventions / notes

- Import Ionic standalone components directly from `@ionic/angular` (e.g. `IonHeader, IonToolbar, IonTitle, IonContent`) into each standalone component's `imports`.
- Pages are lazy-loaded via `loadComponent` in `src/app/app.routes.ts`.
- Ionic page component files use the `.page.*` suffix; generator schematics are configured for `scss` + `standalone: true` in `angular.json`.
- Theme strategy decided: **light-only harbor instrumentation** (mist `#EDF2F2` ground, petrol `#0D5560` primary, amber `#E9A400` accent, IBM Plex Sans + Barlow Semi Condensed via `@fontsource`). `dark.system.css` removed; tokens live in `src/theme/tokens.scss`, Ionic mapping in `src/theme/variables.scss`. Re-enable dark only with a matching dark palette.
- The sibling `D:/test-angular` project (Angular + ng-zorro + theme proof) was also touched earlier with a partial Ionic `ng add`; it is separate and not this learning app.

## Verified so far

- `npm run build` → succeeded, `www/` generated (also after adding harbor theme + fonts)
- `npm run test:unit` → 2 files / 2 tests passed
- Served `http://localhost:4400/` → redirected to `/home`, "Blank" page rendered, no console errors
