---
title: "Two frontends, one UI package: Expo and Next.js with Tamagui"
subtitle: "Share one component, one theme and one API contract between a React Native app and a Next.js app, without letting a UI library leak into your code."
seoTitle: "Share a UI package between Expo and Next.js with Tamagui"
slug: "expo-nextjs-shared-ui-package-tamagui"
series: "fullstack-monorepo"
seriesPart: 2
templateTag: "v0.2.0"
tags: ["typescript", "expo", "nextjs", "tamagui", "monorepo", "react-native"]
cover: "assets/cover.png"
status: needs-sync
hashnodeUrl: "https://sonaliparekh.hashnode.dev/expo-nextjs-shared-ui-package-tamagui"
publishedAt: "2026-12-03"
---

## In short

- We add an Expo app and a Next.js app to the monorepo from part 1. Both show the same `HealthCard`, filled from the live `GET /health`.
- The card lives in one shared package, `@template/ui`. It uses Tamagui 3, but only one folder in that package is allowed to import it, and a lint rule enforces that.
- The post lists every error message we hit on the way, with the fix for each. Tamagui 3 is new, and most examples online are written for version 2.
- The code for this post is tagged [`v0.2.0`](https://github.com/sonalip9/fullstack-monorepo-template/tree/v0.2.0).

## How this series works

This post is part 2 of a series on building a fullstack TypeScript monorepo in your own repo, layer by layer. A public template repo holds the finished result of each part, and each part ends at a git tag, so you can check out the exact state a post describes. [Part 1](https://sonaliparekh.hashnode.dev/typescript-monorepo-pnpm-turborepo-nestjs) built the monorepo and the API. This part adds the two frontends.

Two habits from part 1 continue. We give the reason before the step and link the official documentation. And every library that carries behaviour sits behind a seam: app code imports a module we own, only one adapter folder imports the library, and a lint rule enforces it. Tamagui is the first library to follow that rule, and the rule is written down in [ADR-0004](https://github.com/sonalip9/fullstack-monorepo-template/blob/v0.2.0/docs/adr/0004-third-party-libraries-sit-behind-a-seam.md).

## What you will have at the end

In part 1 the repo had one app, a NestJS API with a single endpoint, `GET /health`. Now two clients call it. A Next.js app renders the result in the browser, and an Expo app renders it on iOS, Android and the web. Both draw the same component, and neither knows which styling library is underneath.

```bash
git clone --branch v0.2.0 https://github.com/sonalip9/fullstack-monorepo-template.git
cd fullstack-monorepo-template
pnpm install
pnpm dev          # API on :3000, Next.js on :3001
pnpm dev:mobile   # Expo, in a second terminal
```

Open `http://localhost:3001`. The page shows a card with `Status: ok` and the timestamp from the API, in light or dark mode to match your system.

To run what CI runs before you push, use `pnpm check`.

This is the shape of the repo after this part. Everything under `apps/web`, `apps/mobile` and `packages/ui` is new:

<!-- Hashnode: upload assets/repo-after-part-2.png in the editor; it gives you a CDN URL to use instead of the relative path below. -->
![Package dependencies after part 2: apps/web and apps/mobile both import HealthCard from packages/ui and the HealthResponse type from packages/types. packages/ui and apps/api also import from packages/types. Dashed arrows show apps/web and apps/mobile fetching /health from apps/api at runtime.](assets/repo-after-part-2.png)

## What you need

Everything from part 1, and nothing new to install or pay for. The versions below are what the lockfile holds at `v0.2.0`:

| Tool | Version |
| --- | --- |
| Node.js | 24.15.0 or newer (verified on 24.22.3) |
| pnpm | 12.14.0 |
| Expo SDK | 58.1.0 |
| React Native | 0.88.1 |
| React and React DOM | 19.3.0 |
| react-native-web | 0.21.4 |
| Next.js | 16.4.6 (Turbopack) |
| Tamagui | 3.3.3 (`@tamagui/core` only) |
| TypeScript | 6.0.3 |

To see the app on a phone or a simulator you also need the Expo Go app or an iOS Simulator or Android emulator. The web target needs nothing extra, and it is the one this post verifies.

## Why one UI package

If two apps each draw their own card, the two cards drift. A colour changes in one app and not the other, or a new state, such as an error, is added to the web version only. A shared package turns that into one change, reviewed once.

The package has to work in two very different runtimes. React Native has no CSS, and a browser has no `View`. Tamagui bridges them: you write React Native style props, and on the web it outputs real CSS. The alternatives are in the table below, and the choice only matters for what sits inside `packages/ui`.

### Options for the UI toolkit

| Option | Pick it when | Notes |
| --- | --- | --- |
| Tamagui 3 (used here) | You want one set of components for Expo and Next.js, with themes and tokens built in. | Version 3.0.0 shipped on 10 October 2026, so most online examples are for version 2. Version 3 needs no Next.js plugin with Turbopack. |
| NativeWind | Your team already thinks in Tailwind classes. | Needs a Babel preset, a Metro wrapper and a Tailwind config in each app. |
| Gluestack UI | You want many ready-made components. | Copy-in components built on NativeWind, so you own more files. |
| React Native Paper | A Material Design look is fine. | Quick to start, but the web is a secondary target. |
| shadcn/ui | Only the web app needs it. | Web only, so it does not fit a package shared with Expo. |

We took `@tamagui/core` only, not the full `tamagui` kit. It is the smallest piece that gives styled primitives, tokens and themes, and nothing in the template needs the rest.

## Step 1: Make room in the workspace

Before any app exists, the workspace needs to know about the new dependencies. Following part 1, shared versions go in the pnpm catalog, so the commit `build(workspace): add react, react native and tamagui to the catalog` adds them in one place. The lines that matter:

```yaml
catalog:
  # One Tamagui version for every @tamagui/* package.
  '@tamagui/core': 3.3.3
  react-native: 0.88.1
  react-native-web: 0.21.4
```

Expo and Next.js are different. Each is pinned inside its own app, not in the catalog, because the catalog is for versions that more than one package shares.

**Gotcha.** We wanted the newest Expo (58.1.1) and Next.js (16.5.0), and both had come out the day before. pnpm refused them with `ERR_PNPM_MINIMUM_RELEASE_AGE_VIOLATION`. That is the one-day delay from part 1 working as designed. We could have added exclusions, but that list has to be remembered and removed later. We pinned the newest versions outside the window instead (58.1.0 and 16.4.6) and moved on. Upgrading is a one-line change once a release has aged.

Two shared config presets also change. [`packages/config`](https://github.com/sonalip9/fullstack-monorepo-template/tree/v0.2.0/packages/config) gets a `tsconfig` preset for bundlers (Metro and Next.js do the module resolution, not Node) and a React lint preset. The lint preset matters for Step 3.

## Step 2: Create the UI package

`packages/ui` is the new package. It has two parts: an `adapter/` folder that is the only code allowed to touch Tamagui, and `components/` that the apps use.

```text
packages/ui/
├── package.json
└── src/
    ├── index.ts          # the public API
    ├── adapter/          # the only folder that imports Tamagui
    │   ├── config.ts     # tokens, light and dark themes, font
    │   ├── provider.tsx  # UIProvider
    │   ├── primitives.ts # Box, Text, createStyled
    │   └── color-scheme.ts
    └── components/
        ├── HealthCard.tsx
        └── Screen.tsx
```

One decision here differs from part 1. `@template/types` ships a built `dist/` folder, but `@template/ui` ships its TypeScript source. Its [`package.json`](https://github.com/sonalip9/fullstack-monorepo-template/blob/v0.2.0/packages/ui/package.json) points `exports` at `src/index.ts` and has no `build` script:

```json
{
  "name": "@template/ui",
  "private": true,
  "type": "module",
  "exports": { ".": "./src/index.ts" },
  "dependencies": {
    "@tamagui/core": "catalog:",
    "@template/types": "workspace:*"
  }
}
```

Both Metro and Next.js compile TypeScript from workspace packages anyway (Next.js needs `transpilePackages`, which we set in Step 4), so a build step would only add a watch process. The reason is written down in [ADR-0005](https://github.com/sonalip9/fullstack-monorepo-template/blob/v0.2.0/docs/adr/0005-ui-package-and-tamagui-adapter.md).

### The seam

Part 1 introduced a rule: any library that carries behaviour sits behind an interface the app owns. This is the first library that follows it. The adapter gives Tamagui's primitives project-owned names, in [`primitives.ts`](https://github.com/sonalip9/fullstack-monorepo-template/blob/v0.2.0/packages/ui/src/adapter/primitives.ts):

```ts
import { styled, Text as TamaguiText, View } from '@tamagui/core';

// Project-owned names for the base primitives. Components build on these and
// never import Tamagui directly.
export const Box = View;
export const Text = TamaguiText;
export const createStyled = styled;
```

A component imports from the adapter, never from Tamagui. This is [`HealthCard.tsx`](https://github.com/sonalip9/fullstack-monorepo-template/blob/v0.2.0/packages/ui/src/components/HealthCard.tsx), trimmed to the part that shows the idea:

```tsx
import type { HealthResponse } from '@template/types';
import { Box, createStyled, Text } from '../adapter';

const Card = createStyled(Box, {
  backgroundColor: '$surface',
  borderColor: '$border',
  borderWidth: 1,
  borderRadius: '$3',
  padding: '$5',
  gap: '$2',
});

const Status = createStyled(Text, {
  fontSize: 15,
  fontWeight: '600',
  variants: {
    tone: {
      ok: { color: '$success' },
      error: { color: '$danger' },
      pending: { color: '$muted' },
    },
  } as const,
});
```

The `$surface` and `$success` values are theme keys. The component never says which colour they are. The component's props are plain types we own, and it does no fetching, so each app decides how to load the data:

```tsx
export interface HealthCardProps {
  health?: HealthResponse;
  loading?: boolean;
  error?: string;
}
```

The `HealthResponse` type is the one from part 1, so if the API changes its contract, both apps and the card fail to compile.

### The theme

Tokens and themes live in [`config.ts`](https://github.com/sonalip9/fullstack-monorepo-template/blob/v0.2.0/packages/ui/src/adapter/config.ts). Tokens are the raw scale (spacing, sizes, colours). Themes map meaning to a token, and the light and dark themes share the same keys, so a component reads `$color` and gets the right value for the active scheme:

```ts
const themes = {
  light: {
    background: tokens.color.gray50,
    surface: tokens.color.white,
    border: tokens.color.gray200,
    color: tokens.color.gray900,
    // ...
  },
  dark: {
    background: tokens.color.black,
    surface: tokens.color.gray900,
    border: tokens.color.gray800,
    color: tokens.color.gray50,
    // ...
  },
};
```

The theme follows the system setting through a small hook, `useSystemColorScheme`, built on React Native's `Appearance` API. It works on iOS, Android and the web, where it reads `prefers-color-scheme`. `UIProvider` wraps the app once and passes that value to Tamagui:

```tsx
export function UIProvider({ children, colorScheme }: UIProviderProps) {
  const systemScheme = useSystemColorScheme();
  return (
    <TamaguiProvider config={config} defaultTheme={colorScheme ?? systemScheme}>
      {children}
    </TamaguiProvider>
  );
}
```

**Gotcha: the `true` token.** If you copy a version 2 config, you may get this error as soon as the config loads:

```text
tokens.space.true is reserved because boolean values select component defaults
```

Version 2 configs often had a `true` key in the `space` or `size` tokens, as the default value. Version 3 reserves it. We use only numbered keys (`0` to `6`), and a component asks for a step, for example `padding: '$5'`.

**Gotcha: Times New Roman.** After the first render on the web, the text was in Times New Roman. Without a font in the config, Tamagui has nothing to apply, so the browser falls back to its default. The fix is to define a font and name it in `settings.defaultFont`:

```ts
const body = createFont({
  family: isWeb ? 'system-ui, -apple-system, "Segoe UI", Roboto, sans-serif' : 'System',
  size: { 3: 15, 5: 20 },
  weight: { 4: '400', 6: '600', 7: '700' },
});

export const config = createTamagui({
  tokens,
  themes,
  fonts: { body },
  settings: { defaultFont: 'body' },
});
```

The setting goes inside `settings`. A `defaultFont` at the top level of the config is ignored without any warning, which cost us time. The font itself is the platform's own: the system stack in a browser, San Francisco on iOS and Roboto on Android. There is nothing to download.

## Step 3: Keep Tamagui inside the adapter

A seam you only agree to is not a seam. After a few weeks someone imports `@tamagui/core` in a screen because it is the quickest way to add a margin. A lint rule makes that an error instead of a review comment. The rule lives in the React preset in `packages/config`:

```js
export const tamaguiImportRule = [
  'error',
  {
    patterns: [
      {
        group: ['tamagui', 'tamagui/*', '@tamagui/*'],
        message: 'Import from @template/ui. Only packages/ui/src/adapter may import Tamagui.',
      },
    ],
  },
];
```

`packages/ui` lifts the rule for `src/adapter/**` and nowhere else. We checked it by adding a direct import to an app, and lint fails:

```text
'@tamagui/core' import is restricted from being used by a pattern. Import from @template/ui. Only packages/ui/src/adapter may import Tamagui
```

Now the apps have one place to import from, and the first one is the browser app.

## Step 4: Add the Next.js app

[`apps/web`](https://github.com/sonalip9/fullstack-monorepo-template/tree/v0.2.0/apps/web) is a Next.js 16 App Router app that runs on port 3001, so it does not collide with the API on 3000. It needs two settings in [`next.config.ts`](https://github.com/sonalip9/fullstack-monorepo-template/blob/v0.2.0/apps/web/next.config.ts):

```ts
import type { NextConfig } from 'next';

const nextConfig: NextConfig = {
  // @template/ui ships TypeScript source, so Next.js compiles it.
  transpilePackages: ['@template/ui'],
  turbopack: {
    // Tamagui and @template/ui import react-native; on the web that is react-native-web.
    resolveAlias: { 'react-native': 'react-native-web' },
  },
};

export default nextConfig;
```

`transpilePackages` makes Next.js compile our source package. The alias is what lets code written for React Native run in a browser, because every `react-native` import resolves to [react-native-web](https://necolas.github.io/react-native-web/).

The page is a server component that renders a client component, [`HealthPanel`](https://github.com/sonalip9/fullstack-monorepo-template/blob/v0.2.0/apps/web/src/app/health-panel.tsx). The panel calls the API from the browser with `fetch` and passes the result to `HealthCard`. The fetch is cancelled when the component unmounts, and an HTTP error status becomes a message the card can show:

```tsx
'use client';

useEffect(() => {
  const controller = new AbortController();
  fetch(`${API_URL}/health`, { signal: controller.signal })
    .then((response) => {
      if (!response.ok) throw new Error(`HTTP ${response.status}`);
      return response.json() as Promise<HealthResponse>;
    })
    .then((health) => setResult({ health }))
    .catch((error: unknown) => {
      if (controller.signal.aborted) return;
      setResult({ error: error instanceof Error ? error.message : String(error) });
    });
  return () => controller.abort();
}, []);
```

Two errors showed up in this step.

**Gotcha: server components.** Importing `@template/ui` into a server component fails with:

```text
createContext only works in Client Components
```

Tamagui's components use React context, so they are client components, but a package that ships source gives Next.js no hint of that. The fix is a single line at the top of the package entry, [`src/index.ts`](https://github.com/sonalip9/fullstack-monorepo-template/blob/v0.2.0/packages/ui/src/index.ts):

```ts
'use client';
```

Metro ignores the directive, so the same file works in Expo. Putting it in the package means no app has to remember it.

**Gotcha: the browser blocks the call.** The page and the API are on different ports, which makes them different origins. To see what a missing CORS setting looks like, we turned it off, and the card showed an error. The browser console said:

```text
Access to fetch at 'http://localhost:3000/health' from origin 'http://localhost:3001' has been blocked by CORS policy: No 'Access-Control-Allow-Origin' header is present on the requested resource.
```

The fix is on the API side, in a small `cors.ts`. It allows exactly one origin, taken from the `CORS_ORIGIN` environment variable and defaulting to `http://localhost:3001`, the web app. Nothing is open to the world by default, and the web app works out of the box.

## What did not need a plugin

Older Tamagui guides for Next.js tell you to install `@tamagui/next-plugin`. With Tamagui 3 and Turbopack, we did not need it. React 19 hoists the `<style>` tag that Tamagui renders, so the HTML from the server is already styled. We left the compiler off as well. At this size the runtime is enough, and turning the compiler on later is an optimisation, not a rewrite.

## Step 5: Add the Expo app

[`apps/mobile`](https://github.com/sonalip9/fullstack-monorepo-template/tree/v0.2.0/apps/mobile) is an Expo app. [`App.tsx`](https://github.com/sonalip9/fullstack-monorepo-template/blob/v0.2.0/apps/mobile/App.tsx) is almost the same as the web panel, and that is the point. It wraps `HealthCard` in `UIProvider` and `Screen`:

```tsx
return (
  <UIProvider>
    <Screen>
      <HealthCard
        loading={!result}
        health={result && 'health' in result ? result.health : undefined}
        error={result && 'error' in result ? result.error : undefined}
      />
    </Screen>
  </UIProvider>
);
```

`Screen` is a small component we added during this step. On the web, the page body has a theme. On native, there is no body, so in dark mode the dark card sat on a white screen. `Screen` fills the screen with the theme's background colour and centres its content.

Start it with `pnpm dev:mobile` and press `w` to open it in the browser. The API URL comes from `EXPO_PUBLIC_API_URL`. The default of `localhost:3000` works for the iOS Simulator and the web target. A phone needs your computer's LAN address, and the Android emulator reaches your computer at `10.0.2.2`. The README has the details.

Two things tripped us here too.

**Gotcha: CORS again, but only on web.** Expo's web target runs at `http://localhost:8081`, which the API does not allow by default. Start the API with `CORS_ORIGIN=http://localhost:8081 pnpm dev` to try it. Native apps are not subject to CORS, so iOS and Android work without it.

**Gotcha: Expo edits your `tsconfig.json`.** If `include` lists files that Expo manages, such as `expo-env.d.ts`, Expo rewrites `apps/mobile/tsconfig.json` on start, and the file shows up as changed in git. Leave those files out of `include`, and Expo has nothing to rewrite.

The Expo bundler needed no `metro.config.js`: `expo export` bundles both iOS and Android without one.

## Step 6: One flash we kept

The server cannot know whether a visitor's system is in dark mode. So the server renders the light theme, and the browser switches to dark when React hydrates. A visitor with a dark system sees the light card for a moment first.

You can remove the flash with `@tamagui/next-theme`, which adds a script that blocks rendering until the theme is known. We left it out on purpose. It adds a dependency and a script that has to be maintained, and the template is meant to stay small. The decision is recorded in the ADR, so it is a choice and not an oversight.

## Test it

The card has a test in [`HealthCard.test.tsx`](https://github.com/sonalip9/fullstack-monorepo-template/blob/v0.2.0/packages/ui/src/components/HealthCard.test.tsx) that renders it in three states: loading, error, and a healthy response with its timestamp. It finds text and roles, never class names, so it tests what a user sees. That also means it should pass unchanged if you swap the toolkit.

CI did not change. The `pnpm lint`, `pnpm typecheck`, `pnpm test` and `pnpm build` tasks from part 1 already cover the new packages. A clean clone passes `pnpm install --frozen-lockfile && pnpm check`, which runs 15 of 15 tasks.

## Swap it

Every choice in this post can change, but they differ in size. The table shows the effort for each.

| Layer | Used here | Alternatives | Effort to change |
| --- | --- | --- | --- |
| UI toolkit | Tamagui 3 behind an adapter | NativeWind, Gluestack UI, React Native Paper (see the options table above) | About half a day for the first component, minutes for each further one |
| Package shipping | `@template/ui` ships TypeScript source | Ship a built `dist/` like `@template/types`: add a build script and point `exports` at it | Under an hour, but adds a watch step for no gain |
| Web framework | Next.js | Any React web framework that can alias `react-native` to `react-native-web` | A rewrite of `apps/web`. The UI package and the types stay |

Because of the seam, swapping the toolkit rewrites one package, `packages/ui`:

- **Rewrite:** `src/adapter/` (config, `UIProvider`, primitives) and the styled definitions inside each component. The JSX and the props stay.
- **Update:** `packages/ui/package.json`, the catalog entry, and the lint rule's restricted import pattern.
- **Add:** whatever setup the new library needs in each app, such as a Babel preset and Metro config for NativeWind.
- **Untouched:** the pages in `apps/web` and `apps/mobile`, `packages/types`, `apps/api`, and the `HealthCard` test.

Most of the half day goes on the per-app setup and on getting dark mode and the first server render right in Next.js. The step-by-step notes are in [`docs/swapping/ui-toolkit.md`](https://github.com/sonalip9/fullstack-monorepo-template/blob/v0.2.0/docs/swapping/ui-toolkit.md).

The reasoning behind the choices is also written down in the repo:

| File | Decision |
| --- | --- |
| [`docs/adr/0005-ui-package-and-tamagui-adapter.md`](https://github.com/sonalip9/fullstack-monorepo-template/blob/v0.2.0/docs/adr/0005-ui-package-and-tamagui-adapter.md) | Tamagui 3 behind an adapter, the UI package ships source, `'use client'` on the entry, the accepted theme flash |
| [`docs/adr/0004-third-party-libraries-sit-behind-a-seam.md`](https://github.com/sonalip9/fullstack-monorepo-template/blob/v0.2.0/docs/adr/0004-third-party-libraries-sit-behind-a-seam.md) | The seam rule the adapter follows |

## What I would do differently

First, I checked the Expo app on the web target only. `expo export` bundles iOS and Android, but I have not run the card on the iOS Simulator or an Android emulator yet. Native rendering is where the next surprise is most likely to be.

Second, I chose Tamagui 3 knowing it is new. Most answers online assume version 2, and I spent real time translating them. For a long-lived project I would weigh that against the more established version 2. For a template whose job is to show a clean seam, a toolkit that is easy to swap makes the risk small.

Third, the `fetch` code is nearly identical in both apps. With one endpoint that is fine. When a second endpoint arrives, it belongs in a small shared client, and I would add it to `packages/types` or a new package at that point, not before.

## Try it

```bash
git clone --branch v0.2.0 https://github.com/sonalip9/fullstack-monorepo-template.git
cd fullstack-monorepo-template
pnpm install
pnpm check
```

If you started your own project from the template in part 1, compare your repo against the tag with `git diff v0.1.0 v0.2.0`.

> **Starting your own project?** You can now create one from the latest version of the template:
>
> ```bash
> npm create @sonalip9/fullstack-monorepo@latest my-app
> ```
>
> The latest version may be ahead of this post. To follow along with the code exactly as described here, use the tagged `git clone` command for this post.

## What is next

The apps now show live data from the API, but the API does not store anything. In part 3, the template gets a database: Neon Postgres and Prisma behind a repository port, with migrations and a separate dev branch. It is the second library to follow the seam rule.

## References

**Official documentation**

- Tamagui: [documentation](https://tamagui.dev/docs/intro/introduction), [`createTamagui` configuration](https://tamagui.dev/docs/core/configuration)
- Expo: [documentation](https://docs.expo.dev), [monorepos](https://docs.expo.dev/guides/monorepos/)
- Next.js: [`transpilePackages`](https://nextjs.org/docs/app/api-reference/config/next-config-js/transpilePackages), [Turbopack](https://nextjs.org/docs/app/api-reference/turbopack), [`'use client'`](https://react.dev/reference/rsc/use-client)
- React Native: [`Appearance`](https://reactnative.dev/docs/appearance), [react-native-web](https://necolas.github.io/react-native-web/)
- Web platform: [CORS](https://developer.mozilla.org/en-US/docs/Web/HTTP/CORS), [`prefers-color-scheme`](https://developer.mozilla.org/en-US/docs/Web/CSS/@media/prefers-color-scheme)
- pnpm: [`minimumReleaseAge`](https://pnpm.io/settings/dependency-resolution)

**Template files at `v0.2.0`**

- UI package: [`packages/ui`](https://github.com/sonalip9/fullstack-monorepo-template/tree/v0.2.0/packages/ui), [`adapter/config.ts`](https://github.com/sonalip9/fullstack-monorepo-template/blob/v0.2.0/packages/ui/src/adapter/config.ts), [`HealthCard.tsx`](https://github.com/sonalip9/fullstack-monorepo-template/blob/v0.2.0/packages/ui/src/components/HealthCard.tsx)
- Apps: [`apps/web`](https://github.com/sonalip9/fullstack-monorepo-template/tree/v0.2.0/apps/web), [`apps/mobile`](https://github.com/sonalip9/fullstack-monorepo-template/tree/v0.2.0/apps/mobile)
- Lint rule: [`packages/config/eslint/react.js`](https://github.com/sonalip9/fullstack-monorepo-template/blob/v0.2.0/packages/config/eslint/react.js)
- Decisions: [ADR-0005](https://github.com/sonalip9/fullstack-monorepo-template/blob/v0.2.0/docs/adr/0005-ui-package-and-tamagui-adapter.md), [`docs/swapping/ui-toolkit.md`](https://github.com/sonalip9/fullstack-monorepo-template/blob/v0.2.0/docs/swapping/ui-toolkit.md)
