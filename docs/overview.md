---
title: Nyte UI
sidebar_position: 1
slug: /
---

Nyte UI provides shared TypeScript utilities and SolidJS components for Nyte clients.

## Use the packages

The `@use-nyte/nyte-ui` entry package re-exports the underlying packages. Install the peer package for
each subpath you use. Configure the `@use-nyte` scope to use GitHub Packages before installing.

| Import                   | Peer package        | Use                                                    |
| ------------------------ | ------------------- | ------------------------------------------------------ |
| `@use-nyte/nyte-ui/core` | `@use-nyte/ui-core` | Platform-independent utilities such as `isInteractive` |
| `@use-nyte/nyte-ui/web`  | `@use-nyte/ui-web`  | SolidJS components such as `Button`                    |

For example, in a SolidJS project:

```bash
pnpm add @use-nyte/nyte-ui @use-nyte/ui-web
```

```tsx
import { Button } from "@use-nyte/nyte-ui/web";

export function ContinueButton() {
  return <Button label="Continue" onClick={() => console.log("Continue")} />;
}
```

The button accepts `disabled` and `loading` states in addition to its label and click handler.

## Develop locally

Use the Node.js version in `.nvmrc` and the pnpm version in `package.json`. After configuring access
to GitHub Packages, install the workspace and start Storybook:

```bash
pnpm install --frozen-lockfile
pnpm --filter @use-nyte/ui-core run build
pnpm storybook
```

Run `pnpm build` to compile the packages and build the static Storybook, or `pnpm test` to run the
workspace tests. [Browse the source and stories on GitHub](https://github.com/use-nyte/nyte-ui).
