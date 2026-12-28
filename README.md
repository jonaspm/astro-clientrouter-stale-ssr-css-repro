# Astro ClientRouter overwrites Vite HMR CSS with stale SSR `<style>` text

Minimal reproduction for ClientRouter's `swapHeadElements` overwriting Vite's live
HMR-managed `<style data-vite-dev-id>` node with older SSR inline `<style>` content.

Pinned versions:

- `astro` `7.5.3`
- `vite` `8.4.6`
- `tailwindcss` / `@tailwindcss/vite` `4.3.3`
- `@astrojs/node` `11.1.14`

## Deterministic steps (no timing or races)

```bash
npm install
npm run dev
```

Open `http://localhost:4321/other` in a browser:

1. Confirm `#target-box` starts with width `256px` (`w-64`).
2. Click **Simulate Vite CSS HMR update**. This calls Vite's real HMR client function
   `updateStyle()` from `/@vite/client` — the exact function Vite's CSS HMR runtime invokes
   to update its `<style>` node. The box width changes to **`321px`**.
3. Click the **Home** link (ClientRouter soft navigation).

**Actual result:** `#target-box` width drops back to **`256px`** (and the injected rule is
gone from `<style data-vite-dev-id*global.css>`). It stays broken across further ClientRouter
navigations until a full page reload.

**Expected result:** Vite's HMR-managed `<style>` node keeps the CSS applied by Vite's HMR
runtime (`321px` width) across ClientRouter swaps.

## Real-world trigger hit in a Tailwind v4 project

In our real project (Astro `7.5.3` + Tailwind `4.3.3` + `@tailwindcss/vite`), Tailwind v4's
scanner HMR updated the client `global.css` with newly added utility classes without the
SSR inline `<style>` snapshot keeping up. We measured on a long-running `astro dev` server:

- Live client `<style data-vite-dev-id="...global.css">`: `336716` chars (contains `.md:w-80` etc.).
- SSR inline `<style>` in fresh HTTP responses (`curl`): `335586` chars, missing all 11 newly
  added utility selectors, and stays stale across many subsequent SSR requests.

On a full page load, Vite's client CSS module injects the fresh CSS so the page looks right.
On the next ClientRouter navigation, Astro copies the older SSR `<style>` text into Vite's
live style node (`knownStyle.textContent = child.textContent`). Because Vite's CSS module
is already in its module cache, nothing re-runs to restore fresh CSS, and layout styles
stay broken after load until a full reload. We observed a responsive dropdown lose
`md:w-80` / `md:relative` and shrink from `320px` to `186px` width.

## Offending code

In `@astrojs/runtime` (`dist/internal/transitions/swap-functions.js`, `swapHeadElements`):

```js
if (knownStyle) {
    if (!vueScopedStyleId(knownStyle)) knownStyle.textContent = child.textContent;
    document.head.append(knownStyle);
}
```

Introduced by https://github.com/withastro/astro/pull/17612 (fixes #17621) to refresh
server-generated styles such as UnoCSS. Vue scoped styles already skip this overwrite via
`vueScopedStyleId`, because their content can differ between browser and SSR output.
Vite-managed CSS updated through client HMR (`updateStyle`) has the same property: Vite's
live node is the source of truth once HMR has applied to it, and overwriting it with SSR
HTML text discards client HMR updates.

## Development-only workaround

For dev only, an `astro:before-swap` listener can copy current live `<style data-vite-dev-id>`
text into matching `<style>` nodes in `event.newDocument` before `event.swap()` runs, so
`swapHeadElements` copies live CSS back onto `knownStyle` instead of stale SSR CSS.
