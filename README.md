# `experimentalReactChildren` drops boolean attributes and locks form fields

Minimal reproduction for an Astro bug: with `react({ experimentalReactChildren: true })`, attributes written without a value (`open`, `disabled`, `checked`, `multiple`, `selected`) go missing from children passed to a React component, and form fields in island children stop responding after hydration.

```sh
npm install
npm run build
npm run preview
```

Open the page:

- **Server only:** the `<details>` is closed, the button is enabled, the checkbox is unchecked, and the `<select>` is a single select with A chosen. The built HTML has none of the five attributes.
- **Hydrated with `client:load`:** the checkbox is unchecked and cannot be checked, and typing in the text field does nothing.

Setting `experimentalReactChildren: false` in `astro.config.mjs` keeps every attribute, and both fields work.
