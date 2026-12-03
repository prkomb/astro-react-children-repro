# `experimentalReactChildren` hydration error with `&nbsp;` or `&#10;` between top-level children

Minimal reproduction for an Astro bug: with `react({ experimentalReactChildren: true })`, an island whose children have a `&nbsp;` before a line break, or an encoded line break `&#10;`, between two top-level elements fails to hydrate. This is what is left after the fix for #18792 (#18911).

```sh
npm install
npm run build
npm run preview
```

Open the page with the browser console open:

- React logs hydration error #418 for each island and re-renders it on the client.
- The first island ends up as `AB`: the no-break space is lost.

Setting `experimentalReactChildren: false` in `astro.config.mjs` gives no error and keeps the no-break space.

The bug is on `main` since #18911 and needs a `@astrojs/react-renderer` newer than 0.1.4 (with 0.1.4 these pages fail too, for #18792's reason). Until that release, pack the renderer from `main` (`pnpm pack` in `packages/renderers/react`) and add it to `package.json`:

```json
"overrides": { "@astrojs/react-renderer": "file:/absolute/path/to/astrojs-react-renderer-0.1.4.tgz" }
```
