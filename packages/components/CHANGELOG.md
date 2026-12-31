# @1001-digital/components

## 2.11.2

### Patch Changes

- [`41b1650`](https://github.com/1001-digital/layers/commit/41b1650cd2fde813a6ec471cd698cc57e711bef1) Thanks [@jwahdatehagh](https://github.com/jwahdatehagh)! - Link each package to its source directory and publish with npm provenance from GitHub Actions.

- Updated dependencies [[`41b1650`](https://github.com/1001-digital/layers/commit/41b1650cd2fde813a6ec471cd698cc57e711bef1)]:
  - @1001-digital/styles@2.8.2

## 2.11.1

### Patch Changes

- [`b509765`](https://github.com/1001-digital/layers/commit/b509765df7d6e2a8262a1a5736940e26294ae964) Thanks [@jwahdatehagh](https://github.com/jwahdatehagh)! - Restore layout-neutral box-shadow rings for interactive controls.

  Buttons, form controls, input-like component triggers, tags, sliders, switches,
  pin inputs, and transaction-flow markers retain their complete outline as a
  shadow ring. This lets controls in `FormInputGroup` show their full hover or
  focus edge above adjacent controls without changing layout.

  Structural containers and dividers continue to use physical borders.

- Updated dependencies [[`b509765`](https://github.com/1001-digital/layers/commit/b509765df7d6e2a8262a1a5736940e26294ae964)]:
  - @1001-digital/styles@2.8.1

## 2.11.0

### Minor Changes

- [`9e30abd`](https://github.com/1001-digital/layers/commit/9e30abdc97ea2937012cea183407a3ce3794a9f4) Thanks [@jwahdatehagh](https://github.com/jwahdatehagh)! - Draw every hairline with `border` instead of a box-shadow ring

  Inputs, buttons, comboboxes, tags, switches, sliders, pin inputs and panel
  headers outlined themselves with `box-shadow: 0 0 0 1px`, while cards, popovers
  and dialogs used a real `border`. Browsers snap border widths down to whole
  device pixels but leave box-shadow spread unsnapped, so on fractional-DPR
  screens the shadow rings painted about twice as heavy as the borders next to
  them. Everything now uses `border` / `border-color`, so all outlines share one
  weight.

  Shadow rings overlapped each other where two outlined boxes met; borders do not,
  so the places that relied on that now leave exactly one border per shared edge:
  the tag dismiss button keeps only its divider, `FormItem` prefix/suffix and the
  leading controls of a `FormInputGroup` drop the border their neighbour draws,
  and dialog, popover and toast headers draw only the separator below them.
  Hovering a tag's dismiss button now highlights the tag's border, which is the
  line that button no longer draws.

  The `--border-shadow` / `--border-shadow-highlight` tokens remain for
  layout-neutral rings. The multi transaction flow marker tokens change from
  shadows to colors: `--multi-transaction-flow-marker-shadow`,
  `--multi-transaction-flow-marker-active-shadow` and
  `--multi-transaction-flow-marker-error-shadow` are replaced by
  `--multi-transaction-flow-marker-border-color`,
  `--multi-transaction-flow-marker-active-border-color` and
  `--multi-transaction-flow-marker-error-border-color`.

### Patch Changes

- [`9e30abd`](https://github.com/1001-digital/layers/commit/9e30abdc97ea2937012cea183407a3ce3794a9f4) Thanks [@jwahdatehagh](https://github.com/jwahdatehagh)! - Centre the alert dismiss button and its icon

  The button was pinned at `--spacer-sm` from the top of the alert, so its box sat
  half the difference between the icon size and the line height above the heading
  next to it. It now inherits the alert's line box and centres on the first line.

  Its 1em icon also sat inside a fixed `--size-4` box, leaving 1.5px a side. On
  fractional DPR screens that straddles a device pixel — the browser snapped one
  side to 1px and the other to 2px, painting the X up and to the left of centre.
  The box is now exactly one icon, so there is no leftover space to split.

- Updated dependencies [[`9e30abd`](https://github.com/1001-digital/layers/commit/9e30abdc97ea2937012cea183407a3ce3794a9f4)]:
  - @1001-digital/styles@2.8.0

## 2.10.6

### Patch Changes

- [#109](https://github.com/1001-digital/layers/pull/109) [`008b354`](https://github.com/1001-digital/layers/commit/008b354a7e55a17d1c88e13320fb9b14a7345e2c) Thanks [@yougogirldoteth](https://github.com/yougogirldoteth)! - Allow sandboxed HTML embeds to handle form submissions.

## 2.10.5

### Patch Changes

- [#106](https://github.com/1001-digital/layers/pull/106) [`d5c00e6`](https://github.com/1001-digital/layers/commit/d5c00e68e23c1c9b5f68a6141b432879cb8ebd16) Thanks [@jwahdatehagh](https://github.com/jwahdatehagh)! - Keep component prop types usable from consuming apps. `Record<string, unknown>`
  rejects interface-typed values, so `options` arrays and vue-router locations
  failed to typecheck downstream; they now accept any object shape. Drop the `.ts`
  import extension from `utils/media`, which raised TS5097 in every consumer that
  typechecks the published source, and run the util tests through Vitest so the
  extensionless import still resolves.

## 2.10.4

### Patch Changes

- [#102](https://github.com/1001-digital/layers/pull/102) [`2f6571e`](https://github.com/1001-digital/layers/commit/2f6571e85435f6ca8ca9edc8e0aa9d7b62646e0c) Thanks [@jwahdatehagh](https://github.com/jwahdatehagh)! - Upgrade the shared UI foundation to Reka UI 2.10.3, refresh compatible icon
  and Vue tooling, and add regression coverage for accessible component behavior.

- [`7e4df4d`](https://github.com/1001-digital/layers/commit/7e4df4d5fced529e1fac49b2ee492e8a1589fb71) Thanks [@jwahdatehagh](https://github.com/jwahdatehagh)! - Vertically centre labels in form controls and tags. Buttons and inputs are flex
  boxes with a fixed block size, so their label rendered against the top edge; the
  tag label was stretched by the taller dismiss button and sat high in the chip.
- Updated dependencies [[`7e4df4d`](https://github.com/1001-digital/layers/commit/7e4df4d5fced529e1fac49b2ee492e8a1589fb71)]:
  - @1001-digital/styles@2.7.1

## 2.10.3

### Patch Changes

- [#100](https://github.com/1001-digital/layers/pull/100) [`1cd2922`](https://github.com/1001-digital/layers/commit/1cd29228d047d84a58f735ecebe19e4ea529de9d) Thanks [@yougogirldoteth](https://github.com/yougogirldoteth)! - Restore reliable fixed-viewport HTML embed scaling in Safari.

## 2.10.2

### Patch Changes

- [#98](https://github.com/1001-digital/layers/pull/98) [`8f2a74d`](https://github.com/1001-digital/layers/commit/8f2a74d4b2b9398cde7559410ec254534697a75f) Thanks [@yougogirldoteth](https://github.com/yougogirldoteth)! - Keep fixed-viewport HTML embeds scaled and centered in Firefox.

## 2.10.1

### Patch Changes

- [`56e7a19`](https://github.com/1001-digital/layers/commit/56e7a199a5c47c8e5eca77e7a20aabab29701542) Thanks [@jwahdatehagh](https://github.com/jwahdatehagh)! - `Embed`: when `width`/`height` are set, scale the iframe to fit the frame with `contain` semantics (centered, smaller axis wins) instead of filling the width. This keeps the artifact's aspect ratio and matches the poster's footprint even when the frame is a different shape (e.g. portrait art in a square mat).

## 2.10.0

### Minor Changes

- [`8c7648b`](https://github.com/1001-digital/layers/commit/8c7648bc4bce5a8de76f3e6c14fe6925c8bb4348) Thanks [@jwahdatehagh](https://github.com/jwahdatehagh)! - `Embed` / `EvmArtifact`: control iframe artifact rendering.
  - Add a `scroll` prop. `EvmArtifact` now defaults to non-scrolling (`scrolling="no"`), so generative HTML artifacts that overflow their frame by a pixel no longer render stray browser scrollbars. Pass `:scroll="true"` to opt back in.
  - Add `width` / `height` props. When both are set the iframe renders at those exact native pixel dimensions and is scaled (pure CSS, container-query based) to fill the frame, so the piece renders at its intended resolution and the frame matches the poster's aspect ratio.

## 2.9.1

### Patch Changes

- [`1ee65c7`](https://github.com/1001-digital/layers/commit/1ee65c7678a151cc3e3c30868db7ca714f78e063) Thanks [@jwahdatehagh](https://github.com/jwahdatehagh)! - Keep tall dialogs within the viewport and make their content area scrollable,
  including in Safari. Preserve the header divider above scrolling content and
  add `--dialog-max-block-size` for customizing the dialog height limit.

## 2.9.0

### Minor Changes

- [`ce2b4c3`](https://github.com/1001-digital/layers/commit/ce2b4c3225650c87127c2a454fa0ee29c4820a64) Thanks [@jwahdatehagh](https://github.com/jwahdatehagh)! - Add shared media detection to `@1001-digital/components`: `detectMediaInfoFromUrl`,
  `detectMediaInfoFromMime`, `inspectMediaUrl`, and a cached `fetchMediaInfo` resolve
  a media URL's kind, MIME type, and extension. `Embed` now reuses the shared
  (cached) probe instead of its own HEAD request, and `createCache` moved to the
  base library (still re-exported from `@1001-digital/components.evm`).

  `@1001-digital/components.evm` gains a `useMediaInfo` composable that resolves
  `ipfs://`/`ipns://`/Arweave URLs and exposes the detected media info reactively.
  `EvmArtifact` uses the same inspection result, so artifact rendering and `Embed`
  no longer issue duplicate HEAD probes.

## 2.8.10

### Patch Changes

- [`14da803`](https://github.com/1001-digital/layers/commit/14da8037e46fb0504cd3cd86f4ff801321b04fff) Thanks [@jwahdatehagh](https://github.com/jwahdatehagh)! - Accessibility improvements for `Autocomplete` and `Combobox`:
  - New `ariaLabel` prop forwarded to the inner input as `aria-label`, so consumers can give the combobox an accessible name (placeholders alone are an unreliable name source).
  - `Autocomplete` no longer renders a group label element when the group's label is empty — screen readers previously announced these as nameless groups.
  - Highlighted options honor new `--autocomplete-item-highlight` / `--combobox-item-highlight` tokens (falling back to `--button-background-highlight`), so apps whose button highlight is white can keep the keyboard cursor visible.

## 2.8.9

### Patch Changes

- [`13e3143`](https://github.com/1001-digital/layers/commit/13e3143ca04196eb675fdf63a9af708debe03560) Thanks [@jwahdatehagh](https://github.com/jwahdatehagh)! - Fix `Dialog` scroll-lock breaking `position: sticky` layout.

  The open-dialog scroll lock applied `overflow: hidden` to both `html` and
  `body`. Clipping `body` turns it into a scroll container, which breaks
  `position: sticky` descendants — sticky headers and pinned panels drop to their
  in-flow position and jump out of view while the page is scrolled behind the
  dialog.

  The lock now clips only `html`, the root scroller. `html` already carries
  `scrollbar-gutter: stable` (styles reset), so the gutter stays reserved and
  nothing shifts horizontally, while sticky descendants keep their positioning.

## 2.8.8

### Patch Changes

- [`a4cb297`](https://github.com/1001-digital/layers/commit/a4cb297cdb607a8e34bf41dca7b7fc884a2c0ad9) Thanks [@jwahdatehagh](https://github.com/jwahdatehagh)! - Update reka-ui to ^2.9.8.

  The notable fix for consumers is accessibility: toast title and description are now announced to screen readers as plain text instead of being JSON-serialized (reka-ui [#2612](https://github.com/1001-digital/layers/issues/2612)). Also picks up reka-ui's Menu fixes that clear a stuck `data-highlighted` on pointer-leave and prevent a brief highlight flash on dropdown open ([#2596](https://github.com/1001-digital/layers/issues/2596)/[#2605](https://github.com/1001-digital/layers/issues/2605), [#2651](https://github.com/1001-digital/layers/issues/2651)), plus internal SSR/efficiency improvements. No API changes.

## 2.8.7

### Patch Changes

- [`722a1bc`](https://github.com/1001-digital/layers/commit/722a1bc841e1010ff35dbafbcad0f958e9fced13) Thanks [@jwahdatehagh](https://github.com/jwahdatehagh)! - Set explicit `block-size: var(--form-item-height)` on `FormItem` prefix/suffix instead of relying on `block-size: 100%`, so they render at the correct height regardless of the parent's resolved block size.

## 2.8.6

### Patch Changes

- [`ca4e516`](https://github.com/1001-digital/layers/commit/ca4e516a132c39b1bea14a4738e2e4c8ecafb134) Thanks [@jwahdatehagh](https://github.com/jwahdatehagh)! - Use `Symbol.for` for `LinkComponentKey` and `IconAliasesKey` so provide/inject identity survives Vite serving the same source file at two URLs. The previous fix (deduping `@1001-digital/components` and importing keys from deep subpaths) wasn't enough — Vite's dev server still appends `?v=<hash>` to imports of `src/base/link.ts` and `src/base/icons.ts` when the importer is inside the components package, but not when imported from a layer plugin. Two URLs evaluate the module twice and produce two `Symbol(...)` values, so `inject` silently falls back to defaults — `<Button to="…">` rendered as a plain `<a>` (full reload on click), and `<Icon>` aliases configured in the consumer were ignored.

  `Symbol.for` interns the symbol on the global registry, so all module instances resolve to the same key.

  Also drops the unused `exact` prop on `Button`. Vue Router 4 / Nuxt 3 no longer support an `exact` prop on `<RouterLink>`/`<NuxtLink>` — it was leaking onto the rendered `<a>` as `exact="false"`.

## 2.8.5

### Patch Changes

- [`b3e8c9a`](https://github.com/1001-digital/layers/commit/b3e8c9a972ab8f3a992a6d25c92728943992df4a) Thanks [@jwahdatehagh](https://github.com/jwahdatehagh)! - Fix `Dialog` rendering nothing when the component is globally auto-registered as `Dialog` (which Nuxt layers do). The template used `<component :is="tag">` with `tag` being `'dialog'` or `'article'`. Vue's `resolveAsset` is case-insensitive (it probes the registry with `name`, `camelize(name)`, and `capitalize(camelize(name))`), so `:is="'dialog'"` resolved to the registered `Dialog` component instead of the native `<dialog>` element — the inner instance had no `open` prop, fired `[Vue warn]: Missing required prop: "open"`, and rendered a comment node. Replaced the dynamic component with literal `<dialog>` / `<article>` blocks so the wrapper element bypasses the component registry entirely.

## 2.8.4

### Patch Changes

- Updated dependencies [[`3fbc4b8`](https://github.com/1001-digital/layers/commit/3fbc4b830117349e1d632a1b0403762918068c5d), [`23d6b76`](https://github.com/1001-digital/layers/commit/23d6b769ded3a82f663b8d94677e6dd9a0c57841)]:
  - @1001-digital/styles@2.7.0

## 2.8.3

### Patch Changes

- Updated dependencies [[`31f94ce`](https://github.com/1001-digital/layers/commit/31f94cee0e466b26baa0744e312fed35220410ea)]:
  - @1001-digital/styles@2.6.2

## 2.8.2

### Patch Changes

- Updated dependencies [[`0619a34`](https://github.com/1001-digital/layers/commit/0619a34bb425ffbbbbf2117a7902c94bab36d06c)]:
  - @1001-digital/styles@2.6.1

## 2.8.1

### Patch Changes

- [`7d3da95`](https://github.com/1001-digital/layers/commit/7d3da950e1e8f3aaa53eaef5cc4b48b649c119e3) Thanks [@jwahdatehagh](https://github.com/jwahdatehagh)! - Fix type-check failures for external consumers:
  - `Autocomplete`: simplify `NormalizedGroup.options` type — the previous conditional resolved to `never[]`, so iterating grouped options in the template surfaced `'label' does not exist on type 'never'` errors.
  - `EvmArtifact`: inline a local `TokenMetadata` type instead of importing from `@1001-digital/resolve-metadata` so consumers without that optional peer dep can still type-check.
  - `EvmArtifactModel`: silence the dynamic `import('@google/model-viewer')` for consumers without that optional peer dep.

## 2.8.0

### Minor Changes

- [`bcead70`](https://github.com/1001-digital/layers/commit/bcead7053ffec75e44a25d30b321d75c8bdd24c8) Thanks [@jwahdatehagh](https://github.com/jwahdatehagh)! - Add an `Autocomplete` component wrapping Reka UI's autocomplete primitives. Unlike `Combobox`, the model value is the input text itself, so users can type free-form values with optional suggestions. Supports flat option lists, grouped options, and server-driven results via the `ignore-filter` prop. Reka UI is bumped to `^2.9.6`.

### Patch Changes

- Updated dependencies [[`bcead70`](https://github.com/1001-digital/layers/commit/bcead7053ffec75e44a25d30b321d75c8bdd24c8)]:
  - @1001-digital/styles@2.6.0

## 2.7.2

### Patch Changes

- [`197f125`](https://github.com/1001-digital/layers/commit/197f125d19e16b87e1e6e027e3b85bcdc3986b0e) Thanks [@jwahdatehagh](https://github.com/jwahdatehagh)! - Add `--tag-background` token (defaults to `transparent`) so `Tag` can be themed like other components.

- Updated dependencies [[`197f125`](https://github.com/1001-digital/layers/commit/197f125d19e16b87e1e6e027e3b85bcdc3986b0e)]:
  - @1001-digital/styles@2.5.0

## 2.7.1

### Patch Changes

- [`2aafcb9`](https://github.com/1001-digital/layers/commit/2aafcb97c1daefb1439966cfcb8adc770a31f17a) Thanks [@jwahdatehagh](https://github.com/jwahdatehagh)! - Add `--alert-border-radius` token (defaults to `--border-radius`) so `Alert` can be themed like other components. Also reserve inline-end padding on `Alert` when a close button is present so content cannot overlap it.

- Updated dependencies [[`2aafcb9`](https://github.com/1001-digital/layers/commit/2aafcb97c1daefb1439966cfcb8adc770a31f17a)]:
  - @1001-digital/styles@2.4.0

## 2.7.0

### Minor Changes

- [`856096e`](https://github.com/1001-digital/layers/commit/856096edf9f529e0a2519e8c17739dc43324b810) Thanks [@jwahdatehagh](https://github.com/jwahdatehagh)! - Support non-persistent dismissal on `Alert`. Adds a `dismissable` boolean prop for in-memory dismissal and renames the persistence prop from `dismiss` to `dismiss-key` for clarity. Providing `dismiss-key` still implies `dismissable`.

## 2.6.0

### Minor Changes

- [#35](https://github.com/1001-digital/layers/pull/35) [`3e1e0eb`](https://github.com/1001-digital/layers/commit/3e1e0ebd4189c34c516cc77421f8e487d4672cfa) Thanks [@jwahdatehagh](https://github.com/jwahdatehagh)! - Extract generic Avatar component from EvmAvatar

  Add a reusable `Avatar` component to `@1001-digital/components` that renders an image or an Opepicon fallback. `EvmAvatar` now delegates to this component instead of inlining the logic.
  - Remove `avatarUrl` prop from `EvmAvatarProps` (avatar URL is now resolved internally)
  - Cache resolved dweb URLs to avoid duplicate resolution

## 2.5.0

### Minor Changes

- [#31](https://github.com/1001-digital/layers/pull/31) [`ded0887`](https://github.com/1001-digital/layers/commit/ded08872a40886e9e428be746384ade45594fb00) Thanks [@yougogirldoteth](https://github.com/yougogirldoteth)! - Fix long tags overflowing TagsInput, default addOnBlur and duplicate to true

## 2.4.5

### Patch Changes

- [`6950d1a`](https://github.com/1001-digital/layers/commit/6950d1a8475092b71e6297ae7b7e4b03e1a3b1e8) Thanks [@jwahdatehagh](https://github.com/jwahdatehagh)! - Fix cross-browser issues, harden components, and ensure correct chain during SIWE signature

- Updated dependencies [[`6950d1a`](https://github.com/1001-digital/layers/commit/6950d1a8475092b71e6297ae7b7e4b03e1a3b1e8)]:
  - @1001-digital/styles@2.3.3

## 2.4.4

### Patch Changes

- [`f2fae71`](https://github.com/1001-digital/layers/commit/f2fae717e64cfe460c5a6b79376b31047a25258c) Thanks [@jwahdatehagh](https://github.com/jwahdatehagh)! - Add Embed component

## 2.4.3

### Patch Changes

- [`aac9359`](https://github.com/1001-digital/layers/commit/aac93597b81a992f5ff03c99d1ac23c295636cd7) Thanks [@jwahdatehagh](https://github.com/jwahdatehagh)! - Fix combobox height

## 2.4.2

### Patch Changes

- [`d69112e`](https://github.com/1001-digital/layers/commit/d69112e461addd13a8a7bebcec7c62fbf42770dc) Thanks [@jwahdatehagh](https://github.com/jwahdatehagh)! - Open combobox by default on focus

## 2.4.1

### Patch Changes

- [`e7e9466`](https://github.com/1001-digital/layers/commit/e7e94667cb9b7318a77fc849ecb83e6dd5d227d9) Thanks [@jwahdatehagh](https://github.com/jwahdatehagh)! - Fix provide/inject module identity by importing LinkComponentKey and IconAliasesKey from deep subpaths, and add explicit package exports for `./base/icons` and `./base/link` so TypeScript resolves them correctly

## 2.4.0

### Minor Changes

- [`23fb107`](https://github.com/1001-digital/layers/commit/23fb107ae9647332ac5ebf85ad4053051c878b86) Thanks [@jwahdatehagh](https://github.com/jwahdatehagh)! - Update opepicons to v1 (SVG-based rendering)

## 2.3.0

### Minor Changes

- [`b985ba1`](https://github.com/1001-digital/layers/commit/b985ba17f1bcddef6431606c3a2cfd74969f35fc) Thanks [@jwahdatehagh](https://github.com/jwahdatehagh)! - Add `CopyText` component for click-to-copy with "Copied..." feedback and `EvmAddressInput` form input with ENS resolution

### Patch Changes

- [`53200b8`](https://github.com/1001-digital/layers/commit/53200b80d333c2326ccad67255c8691e4d08b01f) Thanks [@jwahdatehagh](https://github.com/jwahdatehagh)! - Add `--dialog-close-color` CSS variable for customizing the Dialog close button color

- Updated dependencies [[`53200b8`](https://github.com/1001-digital/layers/commit/53200b80d333c2326ccad67255c8691e4d08b01f)]:
  - @1001-digital/styles@2.3.2

## 2.2.1

### Patch Changes

- Updated dependencies [[`0a9103e`](https://github.com/1001-digital/layers/commit/0a9103e382e268a44a25851649a7e90b80373d86)]:
  - @1001-digital/styles@2.3.1

## 2.2.0

### Minor Changes

- [#16](https://github.com/1001-digital/layers/pull/16) [`0a40ad6`](https://github.com/1001-digital/layers/commit/0a40ad6d3b80dee3bd32a9ce24db411bb9eb18dd) Thanks [@yougogirldoteth](https://github.com/yougogirldoteth)! - Add small variant to Tag and TagsInput components

### Patch Changes

- Updated dependencies [[`0a40ad6`](https://github.com/1001-digital/layers/commit/0a40ad6d3b80dee3bd32a9ce24db411bb9eb18dd)]:
  - @1001-digital/styles@2.3.0

## 2.1.0

### Minor Changes

- [#14](https://github.com/1001-digital/layers/pull/14) [`0efc23b`](https://github.com/1001-digital/layers/commit/0efc23bf22cbe7c5cf6bacc7176b5fcb1d6c0d3d) Thanks [@yougogirldoteth](https://github.com/yougogirldoteth)! - Introduced TagsInput component

### Patch Changes

- Updated dependencies [[`0efc23b`](https://github.com/1001-digital/layers/commit/0efc23bf22cbe7c5cf6bacc7176b5fcb1d6c0d3d)]:
  - @1001-digital/styles@2.2.0

## 2.0.8

### Patch Changes

- [`e72c6e5`](https://github.com/1001-digital/layers/commit/e72c6e576eb4a973c0cb6c7c7c52c3e8e84e7ee2) Thanks [@jwahdatehagh](https://github.com/jwahdatehagh)! - Fix default max dialog height

- [`3b2a682`](https://github.com/1001-digital/layers/commit/3b2a682afb88f99c28d00c7a1a1d42b7a0be4d72) Thanks [@jwahdatehagh](https://github.com/jwahdatehagh)! - Fix escape keydown catch on some browsers

## 2.0.7

### Patch Changes

- [`6983bca`](https://github.com/1001-digital/layers/commit/6983bca6ed2dc03edb805f6fb291f628cfdd15f2) Thanks [@jwahdatehagh](https://github.com/jwahdatehagh)! - Cast date as valid datetime

## 2.0.6

### Patch Changes

- [`2fbe7c2`](https://github.com/1001-digital/layers/commit/2fbe7c2715914bd5351fb4be00407c5917c779fb) Thanks [@jwahdatehagh](https://github.com/jwahdatehagh)! - Allow customizing the ui font family

- Updated dependencies [[`2fbe7c2`](https://github.com/1001-digital/layers/commit/2fbe7c2715914bd5351fb4be00407c5917c779fb)]:
  - @1001-digital/styles@2.1.2

## 2.0.5

### Patch Changes

- [`3486179`](https://github.com/1001-digital/layers/commit/3486179ac40bc45e0888932ff937132e92aa895f) Thanks [@jwahdatehagh](https://github.com/jwahdatehagh)! - Fixed Toast, Dropdown, and Combobox style scopes. Comboboxes now show clean empty value

- [`a5d3ae9`](https://github.com/1001-digital/layers/commit/a5d3ae99089d7bdb101bdb7f8cb71b24609c99d0) Thanks [@jwahdatehagh](https://github.com/jwahdatehagh)! - Add custom header bg vars for Dialogs, Popovers, and Toasts

## 2.0.4

### Patch Changes

- Updated dependencies [[`1f8234d`](https://github.com/1001-digital/layers/commit/1f8234db60279c2dcd173c09441f553bf28ed84b)]:
  - @1001-digital/styles@2.1.1

## 2.0.3

### Patch Changes

- Updated dependencies [[`5f97a41`](https://github.com/1001-digital/layers/commit/5f97a41d0dfe2e9eab5c03f7d62adb472038b91e)]:
  - @1001-digital/styles@2.1.0
