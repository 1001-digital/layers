# @1001-digital/layers.evm

## 4.0.6

### Patch Changes

- [`41b1650`](https://github.com/1001-digital/layers/commit/41b1650cd2fde813a6ec471cd698cc57e711bef1) Thanks [@jwahdatehagh](https://github.com/jwahdatehagh)! - Link each package to its source directory and publish with npm provenance from GitHub Actions.

- Updated dependencies [[`41b1650`](https://github.com/1001-digital/layers/commit/41b1650cd2fde813a6ec471cd698cc57e711bef1)]:
  - @1001-digital/components@2.11.2
  - @1001-digital/components.evm@4.2.3
  - @1001-digital/layers.base@2.1.12

## 4.0.5

### Patch Changes

- [`25317a8`](https://github.com/1001-digital/layers/commit/25317a8697d95284bb7430ff6f05edf72ad06442) Thanks [@jwahdatehagh](https://github.com/jwahdatehagh)! - Keep the optional IPFS gateway in Nuxt’s inferred app config so apps without a gateway can typecheck the wagmi plugin. An empty value still leaves the gateway unset.

  Serve extracted CSS in EVM apps to prevent Nuxt 4.7 from rendering a client-only component placeholder as a head style during production SSR.

- Updated dependencies [[`25317a8`](https://github.com/1001-digital/layers/commit/25317a8697d95284bb7430ff6f05edf72ad06442), [`25317a8`](https://github.com/1001-digital/layers/commit/25317a8697d95284bb7430ff6f05edf72ad06442)]:
  - @1001-digital/components.evm@4.2.2

## 4.0.4

### Patch Changes

- [#114](https://github.com/1001-digital/layers/pull/114) [`add1f33`](https://github.com/1001-digital/layers/commit/add1f3397a484c13815fa9eee1ed974d0e96c83d) Thanks [@jwahdatehagh](https://github.com/jwahdatehagh)! - Use configured RPC URLs in chain defaults as well as Wagmi transports. MetaMask
  SDK reads and network switching now use the app's HTTP RPC instead of the chain's
  built-in public endpoint. Keep each app's chain metadata isolated, preserve
  WebSocket transport configuration, and retain built-in HTTP defaults when no HTTP
  RPC is configured.

## 4.0.3

### Patch Changes

- [#112](https://github.com/1001-digital/layers/pull/112) [`b851672`](https://github.com/1001-digital/layers/commit/b8516728d3749449da556db30ff26d09094e679d) Thanks [@jwahdatehagh](https://github.com/jwahdatehagh)! - Only instantiate wallet connectors in the browser

  `createWagmiConfig` built the full connector list — `injected`, `safe`,
  `baseAccount` and `metaMask` — on every call, including during SSR. The Nuxt
  plugin that calls it is universal, so a server rendering one request per
  visitor constructed a fresh connector set per request.

  That is wasted work, since the connector list is never server-rendered, and it
  leaks. `metaMask()` boots the MetaMask SDK, which parks a singleton on
  `globalThis` (`__METAMASK_CONNECT_MULTICHAIN_SINGLETON__`) and registers
  per-instance event handlers against it. Nothing ever unregisters them, so every
  SSR render stranded another connector set on that process-global singleton —
  roughly 23KB of permanently reachable heap per request, which accumulated until
  Node workers approached their heap ceiling and had to be restarted.

  All connectors now live behind the existing `isClient` flag, which previously
  guarded only `walletConnect`. The server builds a config with chains,
  transports and cookie storage, which is all SSR and hydration need.

- Updated dependencies [[`b509765`](https://github.com/1001-digital/layers/commit/b509765df7d6e2a8262a1a5736940e26294ae964)]:
  - @1001-digital/components@2.11.1
  - @1001-digital/components.evm@4.2.1
  - @1001-digital/layers.base@2.1.11

## 4.0.2

### Patch Changes

- Updated dependencies [[`9e30abd`](https://github.com/1001-digital/layers/commit/9e30abdc97ea2937012cea183407a3ce3794a9f4), [`9e30abd`](https://github.com/1001-digital/layers/commit/9e30abdc97ea2937012cea183407a3ce3794a9f4)]:
  - @1001-digital/components@2.11.0
  - @1001-digital/components.evm@4.2.0
  - @1001-digital/layers.base@2.1.10

## 4.0.1

### Patch Changes

- Updated dependencies [[`008b354`](https://github.com/1001-digital/layers/commit/008b354a7e55a17d1c88e13320fb9b14a7345e2c)]:
  - @1001-digital/components@2.10.6
  - @1001-digital/components.evm@4.1.2
  - @1001-digital/layers.base@2.1.9

## 4.0.0

### Major Changes

- [`d2baa8b`](https://github.com/1001-digital/layers/commit/d2baa8b944b84f47439e107d17afb10c02995734) Thanks [@jwahdatehagh](https://github.com/jwahdatehagh)! - Remove the default `evm.ipfsGateway`. It pointed at `https://ipfs.io/ipfs/`,
  which no longer works in a browser: ipfs.io answers browser-shaped requests
  with a Cloudflare managed challenge whose interstitial carries
  `X-Frame-Options: SAMEORIGIN`, so IPFS embeds fail with "refused to connect"
  and uncached images never load. Every widely-used public gateway behaves the
  same way, so there is no default worth shipping.

  Apps that resolve IPFS content must now set `evm.ipfsGateway` in their
  `app.config`, pointing at a gateway they operate or have an arrangement with.
  Left unset, resolution falls through to `dweb-fetch`'s own ipfs.io default and
  will not load in a browser; the layer logs a warning in development.

## 3.1.1

### Patch Changes

- Updated dependencies [[`d5c00e6`](https://github.com/1001-digital/layers/commit/d5c00e68e23c1c9b5f68a6141b432879cb8ebd16)]:
  - @1001-digital/components@2.10.5
  - @1001-digital/components.evm@4.1.1
  - @1001-digital/layers.base@2.1.8

## 3.1.0

### Minor Changes

- [#103](https://github.com/1001-digital/layers/pull/103) [`ca57b29`](https://github.com/1001-digital/layers/commit/ca57b291240e55f6286231f950349e60ecc02be7) Thanks [@jwahdatehagh](https://github.com/jwahdatehagh)! - Prevent duplicate transaction submissions, invalidate late async flow updates,
  clean up chain watchers and progress timers, and expose busy state through the
  transaction flow composables and components. Re-export the transaction flow
  composables for Nuxt auto-imports.

### Patch Changes

- [#102](https://github.com/1001-digital/layers/pull/102) [`2f6571e`](https://github.com/1001-digital/layers/commit/2f6571e85435f6ca8ca9edc8e0aa9d7b62646e0c) Thanks [@jwahdatehagh](https://github.com/jwahdatehagh)! - Upgrade the shared UI foundation to Reka UI 2.10.3, refresh compatible icon
  and Vue tooling, and add regression coverage for accessible component behavior.
- Updated dependencies [[`2f6571e`](https://github.com/1001-digital/layers/commit/2f6571e85435f6ca8ca9edc8e0aa9d7b62646e0c), [`ca57b29`](https://github.com/1001-digital/layers/commit/ca57b291240e55f6286231f950349e60ecc02be7), [`7e4df4d`](https://github.com/1001-digital/layers/commit/7e4df4d5fced529e1fac49b2ee492e8a1589fb71)]:
  - @1001-digital/components@2.10.4
  - @1001-digital/layers.base@2.1.7
  - @1001-digital/components.evm@4.1.0

## 3.0.3

### Patch Changes

- Updated dependencies [[`1cd2922`](https://github.com/1001-digital/layers/commit/1cd29228d047d84a58f735ecebe19e4ea529de9d)]:
  - @1001-digital/components@2.10.3
  - @1001-digital/components.evm@4.0.3
  - @1001-digital/layers.base@2.1.6

## 3.0.2

### Patch Changes

- Updated dependencies [[`8f2a74d`](https://github.com/1001-digital/layers/commit/8f2a74d4b2b9398cde7559410ec254534697a75f)]:
  - @1001-digital/components@2.10.2
  - @1001-digital/components.evm@4.0.2
  - @1001-digital/layers.base@2.1.5

## 3.0.1

### Patch Changes

- Updated dependencies [[`8b4c5ab`](https://github.com/1001-digital/layers/commit/8b4c5abed1681547f6edf0cd926999ad844698ca)]:
  - @1001-digital/components.evm@4.0.1

## 3.0.0

### Major Changes

- [`ebccef6`](https://github.com/1001-digital/layers/commit/ebccef66a7ffdeafeec50423e1bef6298bbbf5e5) Thanks [@jwahdatehagh](https://github.com/jwahdatehagh)! - SIWE: surface a structured, machine-readable error so consumers can identify the underlying failure.
  - `useSiwe()` now exposes an `error` ref of shape `SiweError { code, message, rpcCode?, cause? }`. `code` is a stable `SiweErrorCode` (`not-connected`, `server-environment`, `nonce-request-failed`, `chain-switch-failed`, `user-rejected`, `sign-failed`, `verification-failed`) safe to branch on; `rpcCode` is the underlying EIP-1193 / JSON-RPC code from the wallet (e.g. `-32603`, `4001`); `cause` is the original error, also logged to the console.
  - Wallet signing failures with JSON-RPC `-32603` now show safe, actionable troubleshooting guidance instead of the opaque provider string.
  - **Breaking:** the `error` event on `EvmSiwe`, `EvmSiweDialog`, `EvmConnectAuth`, and `EvmConnectAuthDialog` now emits `SiweError` instead of a string. Read `error.message` for the display string.
  - New exports: `SiweError`, `SiweErrorCode` types, and the `getRpcErrorCode(e)` helper.
  - The EVM Nuxt layer now re-exports the SIWE types and auto-imports `getRpcErrorCode` for layer consumers.
  - Fix: `createSiweMessage` now emits EIP-4361-canonical output when no `statement` is provided (two blank lines before `URI:`), matching viem/`siwe`. The previous single blank line produced a non-canonical message that strict on-device parsers (e.g. Ledger clear-signing) can reject.

### Patch Changes

- [`c69fadd`](https://github.com/1001-digital/layers/commit/c69fadd84fc681a8adbd2e4af2cb62b7a5ea53a0) Thanks [@jwahdatehagh](https://github.com/jwahdatehagh)! - Validate the Nuxt layers against Nuxt 4.5.2, including the patched Nuxt DevTools release and Vite 8 build stack.

- Updated dependencies [[`c2cca15`](https://github.com/1001-digital/layers/commit/c2cca15ddf18d7c43a9bc6e361369f3a05582898), [`c69fadd`](https://github.com/1001-digital/layers/commit/c69fadd84fc681a8adbd2e4af2cb62b7a5ea53a0), [`ebccef6`](https://github.com/1001-digital/layers/commit/ebccef66a7ffdeafeec50423e1bef6298bbbf5e5)]:
  - @1001-digital/components.evm@4.0.0
  - @1001-digital/layers.base@2.1.4

## 2.11.2

### Patch Changes

- Updated dependencies [[`2076e7f`](https://github.com/1001-digital/layers/commit/2076e7f7f68ec4c9703f9039131e1ed282ff028f)]:
  - @1001-digital/components.evm@3.15.0

## 2.11.1

### Patch Changes

- Updated dependencies [[`014f66c`](https://github.com/1001-digital/layers/commit/014f66cb0850153e9ad0a4ac4ac21b4f0bd30311)]:
  - @1001-digital/components.evm@3.14.1

## 2.11.0

### Minor Changes

- [#91](https://github.com/1001-digital/layers/pull/91) [`9ea5d95`](https://github.com/1001-digital/layers/commit/9ea5d952af9d429eb1508201a2a28bd97901e078) Thanks [@jwahdatehagh](https://github.com/jwahdatehagh)! - Add EIP-7702 smart-account configuration and sponsored call receipt support for
  in-app wallets.

### Patch Changes

- Updated dependencies [[`9ea5d95`](https://github.com/1001-digital/layers/commit/9ea5d952af9d429eb1508201a2a28bd97901e078)]:
  - @1001-digital/components.evm@3.14.0

## 2.10.6

### Patch Changes

- Updated dependencies [[`1d187b4`](https://github.com/1001-digital/layers/commit/1d187b4b195531cf5174a1101049271ac0b1387f)]:
  - @1001-digital/components.evm@3.13.0

## 2.10.5

### Patch Changes

- Updated dependencies [[`56e7a19`](https://github.com/1001-digital/layers/commit/56e7a199a5c47c8e5eca77e7a20aabab29701542)]:
  - @1001-digital/components@2.10.1
  - @1001-digital/components.evm@3.12.1
  - @1001-digital/layers.base@2.1.3

## 2.10.4

### Patch Changes

- Updated dependencies [[`8c7648b`](https://github.com/1001-digital/layers/commit/8c7648bc4bce5a8de76f3e6c14fe6925c8bb4348)]:
  - @1001-digital/components@2.10.0
  - @1001-digital/components.evm@3.12.0
  - @1001-digital/layers.base@2.1.2

## 2.10.3

### Patch Changes

- Updated dependencies [[`cd16f00`](https://github.com/1001-digital/layers/commit/cd16f0095bbeec976f3e342689d60d15dba3a942)]:
  - @1001-digital/components.evm@3.11.1

## 2.10.2

### Patch Changes

- Updated dependencies [[`9d9f8d3`](https://github.com/1001-digital/layers/commit/9d9f8d3f16af39e76ecc4c569d1f99c84b3eaa76)]:
  - @1001-digital/components.evm@3.11.0

## 2.10.1

### Patch Changes

- Updated dependencies [[`1ee65c7`](https://github.com/1001-digital/layers/commit/1ee65c7678a151cc3e3c30868db7ca714f78e063)]:
  - @1001-digital/components@2.9.1
  - @1001-digital/components.evm@3.10.1
  - @1001-digital/layers.base@2.1.1

## 2.10.0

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

### Patch Changes

- Updated dependencies [[`ce2b4c3`](https://github.com/1001-digital/layers/commit/ce2b4c3225650c87127c2a454fa0ee29c4820a64)]:
  - @1001-digital/components@2.9.0
  - @1001-digital/components.evm@3.10.0
  - @1001-digital/layers.base@2.1.0

## 2.9.4

### Patch Changes

- [`b924b3c`](https://github.com/1001-digital/layers/commit/b924b3c3da010354886653165348de2a44c31869) Thanks [@jwahdatehagh](https://github.com/jwahdatehagh)! - Declare `@x402/*` as dependencies so consumer builds keep working with `@coinbase/cdp-sdk` >= 1.53:
  - `@base-org/account` (pulled in for the Base connector) depends on `@coinbase/cdp-sdk`, and since 1.53.0 the SDK does static named imports from its _optional_ peer deps `@x402/core|evm|extensions|svm`. When they're absent, Vite substitutes an empty shim and consumer Nuxt builds fail with `"toClientEvmSigner" is not exported by "__vite-optional-peer-dep:@x402/evm..."`.
  - Adding the four packages as regular dependencies of the layer puts them in every consumer's resolution graph, so pnpm links them as the SDK's peers and the imports resolve.
  - Remove again once the SDK guards these imports (lazy import or hard dependency).

## 2.9.3

### Patch Changes

- Updated dependencies [[`14da803`](https://github.com/1001-digital/layers/commit/14da8037e46fb0504cd3cd86f4ff801321b04fff)]:
  - @1001-digital/components@2.8.10
  - @1001-digital/components.evm@3.9.1
  - @1001-digital/layers.base@2.0.38

## 2.9.2

### Patch Changes

- [`83024fb`](https://github.com/1001-digital/layers/commit/83024fba31206a7a57c54a7ea274e255ed7988d5) Thanks [@jwahdatehagh](https://github.com/jwahdatehagh)! - Upgrade `nuxt` to 4.4.8 and align the toolchain around it:
  - `vue` ^3.5.40 (matches nuxt's `^3.5.35` requirement — previously the exact pin at 3.5.30 produced a second Vue copy in the tree)
  - `eslint` 10.7.0 and `@nuxt/eslint` 1.16.0
  - `@nuxt/icon` 2.3.1
  - `vue-tsc` added as a dev dependency since `nuxi typecheck` no longer installs a type checker on demand
  - `compatibilityDate` set to 2026-07-18 in layers.base; layers.evm (previously stuck on 2024-11-01) now inherits it through `extends` instead of duplicating the date

- Updated dependencies [[`83024fb`](https://github.com/1001-digital/layers/commit/83024fba31206a7a57c54a7ea274e255ed7988d5)]:
  - @1001-digital/layers.base@2.0.37

## 2.9.1

### Patch Changes

- Updated dependencies [[`5c4e910`](https://github.com/1001-digital/layers/commit/5c4e91093ea90ffff2c80041bed744eba34aaa69)]:
  - @1001-digital/components.evm@3.9.0

## 2.9.0

### Minor Changes

- [`ab0c0f0`](https://github.com/1001-digital/layers/commit/ab0c0f0ebe7ce51af6321218f2017057a5c9bd73) Thanks [@jwahdatehagh](https://github.com/jwahdatehagh)! - Add `EvmAmountInput` — a decimals-aware token amount input with an optional symbol suffix, balance-backed "max" button (default writes the full balance; a `max` listener takes over the behavior), and a parsed base-unit `units` model. `EvmEthInput` is now a thin wrapper over it and gains a `balance` prop. The underlying `useAmountInput`/`parseAmountInput`/`normalizeAmountInput` composables are exported and auto-imported through the layer.

### Patch Changes

- Updated dependencies [[`ab0c0f0`](https://github.com/1001-digital/layers/commit/ab0c0f0ebe7ce51af6321218f2017057a5c9bd73)]:
  - @1001-digital/components.evm@3.8.0

## 2.8.0

### Minor Changes

- [`ecff162`](https://github.com/1001-digital/layers/commit/ecff162d5723a4947e04c8356da2ec144491d240) Thanks [@jwahdatehagh](https://github.com/jwahdatehagh)! - Add `useEnsResolver`, an imperative awaitable ENS resolver.

  `useEnsResolver()` returns `resolveAddress(identifier)` and `resolveProfile(identifier)` functions that share the cache and strategy order of `useEns`, so consumers can force-resolve a name at the moment it is acted on (e.g. form submit) instead of relying on a background resolution having already landed in the cache. A cached failed resolution is evicted and retried rather than pinning the name as unresolvable for the whole cache TTL. Also adds `evict(key)` to `createCache`.

### Patch Changes

- Updated dependencies [[`ecff162`](https://github.com/1001-digital/layers/commit/ecff162d5723a4947e04c8356da2ec144491d240)]:
  - @1001-digital/components.evm@3.7.0

## 2.7.29

### Patch Changes

- [`1e24ddd`](https://github.com/1001-digital/layers/commit/1e24ddd49e07cb708d6f22996737e6493dc2cec1) Thanks [@yougogirldoteth](https://github.com/yougogirldoteth)! - Upgrade dweb-fetch so gateway-mode URI resolution stays free of Helia in consumers.

- Updated dependencies [[`1e24ddd`](https://github.com/1001-digital/layers/commit/1e24ddd49e07cb708d6f22996737e6493dc2cec1)]:
  - @1001-digital/components.evm@3.6.13

## 2.7.28

### Patch Changes

- Updated dependencies [[`b3ca421`](https://github.com/1001-digital/layers/commit/b3ca4217e1ed7115f8bf1e14c82221d753e32746)]:
  - @1001-digital/components.evm@3.6.12

## 2.7.27

### Patch Changes

- Updated dependencies [[`13e3143`](https://github.com/1001-digital/layers/commit/13e3143ca04196eb675fdf63a9af708debe03560)]:
  - @1001-digital/components@2.8.9
  - @1001-digital/components.evm@3.6.11
  - @1001-digital/layers.base@2.0.36

## 2.7.26

### Patch Changes

- Updated dependencies [[`656b1f9`](https://github.com/1001-digital/layers/commit/656b1f94f919a32fe7381d74423644db44dbeea3), [`a4cb297`](https://github.com/1001-digital/layers/commit/a4cb297cdb607a8e34bf41dca7b7fc884a2c0ad9)]:
  - @1001-digital/components.evm@3.6.10
  - @1001-digital/components@2.8.8
  - @1001-digital/layers.base@2.0.35

## 2.7.25

### Patch Changes

- Updated dependencies [[`722a1bc`](https://github.com/1001-digital/layers/commit/722a1bc841e1010ff35dbafbcad0f958e9fced13)]:
  - @1001-digital/components@2.8.7
  - @1001-digital/components.evm@3.6.9
  - @1001-digital/layers.base@2.0.34

## 2.7.24

### Patch Changes

- Updated dependencies [[`ca4e516`](https://github.com/1001-digital/layers/commit/ca4e516a132c39b1bea14a4738e2e4c8ecafb134)]:
  - @1001-digital/components@2.8.6
  - @1001-digital/components.evm@3.6.8
  - @1001-digital/layers.base@2.0.33

## 2.7.23

### Patch Changes

- Updated dependencies [[`b3e8c9a`](https://github.com/1001-digital/layers/commit/b3e8c9a972ab8f3a992a6d25c92728943992df4a)]:
  - @1001-digital/components@2.8.5
  - @1001-digital/components.evm@3.6.7
  - @1001-digital/layers.base@2.0.32

## 2.7.22

### Patch Changes

- [`ad3c686`](https://github.com/1001-digital/layers/commit/ad3c686650468f71d8c6242dbc75512882e59ec2) Thanks [@jwahdatehagh](https://github.com/jwahdatehagh)! - Force Vite to dedupe `@1001-digital/components` and `@1001-digital/components.evm` so injection keys (`EvmConfigKey`, `LinkComponentKey`, `IconAliasesKey`, …) resolve to a single `Symbol(...)` everywhere. Without this, Vite's dep optimizer pre-bundles the bare-specifier import as a separate chunk from the package's own relative-path imports — two module instances, two symbols, and `inject` silently falls back to defaults (in `EvmConfigKey`'s case: a mainnet-only config, which is why every write transaction prompted the wallet to switch to chain 1).

  `exclude` must list both the bare name and its `-original` companion. The new facade re-exports through `@1001-digital/components.evm-original` (and `@1001-digital/components-original` in the base layer); Vite's optimizer scans those as bare specifiers too, and pre-bundling either name creates the same parallel module instance the bare name causes. The combined `resolve.dedupe` + `optimizeDeps.exclude` for both spellings picks the same physical file and keeps everything as source.

- Updated dependencies [[`ad3c686`](https://github.com/1001-digital/layers/commit/ad3c686650468f71d8c6242dbc75512882e59ec2)]:
  - @1001-digital/layers.base@2.0.31

## 2.7.21

### Patch Changes

- [`11bccd5`](https://github.com/1001-digital/layers/commit/11bccd5fed9cd83d24fdabdd00320fd72da54e0a) Thanks [@jwahdatehagh](https://github.com/jwahdatehagh)! - Fix the component override facade so consumer overrides actually apply.

  Two bugs in 2.7.19 / 2.0.28:
  1. **Infinite render recursion.** The proxy was given the same `name` as the original. Vue's `resolveAsset` checks self-name before the global registry, so `resolveComponent(name)` returned the proxy itself, looping until hydration crashed with `Cannot destructure property 'type' of 'vnode' as it is null`. Dropping `name:` from the proxy fixes the recursion.
  2. **Overrides ignored.** After the recursion fix, `resolveComponent(name)` only finds _globally_ registered components. Nuxt auto-imports `app/components/<Name>.vue` as a named import, not as a global, so the proxy fell through to the package default — the consumer's `app/components/Loading.vue` was never picked up. A new plugin (`app/plugins/components.ts` in each layer) registers each shadowed name on `nuxtApp.vueApp.component()` from `#components`, where the consumer's override has already taken precedence over the layer's package-level file. The proxy's `resolveComponent` now resolves through that global registration.

- Updated dependencies [[`11bccd5`](https://github.com/1001-digital/layers/commit/11bccd5fed9cd83d24fdabdd00320fd72da54e0a)]:
  - @1001-digital/layers.base@2.0.30

## 2.7.20

### Patch Changes

- [`615c8e4`](https://github.com/1001-digital/layers/commit/615c8e4592dcc8a31e42ccab807ddf41543e67dc) Thanks [@jwahdatehagh](https://github.com/jwahdatehagh)! - Fix infinite render recursion in the component facade. The proxy was given the same `name` as the original component, but Vue's `resolveAsset` checks self-name before the global registry — so `resolveComponent(name)` returned the proxy itself, looping until hydration crashed with `Cannot destructure property 'type' of 'vnode' as it is null`. Dropping `name:` from the proxy lets the lookup fall through to the Nuxt-registered original (or a consumer override).

- Updated dependencies [[`615c8e4`](https://github.com/1001-digital/layers/commit/615c8e4592dcc8a31e42ccab807ddf41543e67dc)]:
  - @1001-digital/layers.base@2.0.29

## 2.7.19

### Patch Changes

- Updated dependencies [[`700aef7`](https://github.com/1001-digital/layers/commit/700aef7779ab920f6314cf59e05550e89ab4b6eb)]:
  - @1001-digital/components.evm@3.6.6

## 2.7.18

### Patch Changes

- [`227d6a6`](https://github.com/1001-digital/layers/commit/227d6a6944a87b21193ff19a6a921e6994c62eee) Thanks [@jwahdatehagh](https://github.com/jwahdatehagh)! - Route `@1001-digital/components` and `@1001-digital/components.evm` package imports through a Nuxt-layer facade so consumer/layer component overrides apply to package-level imports (e.g. `<Button>` inside `EvmConnectDialog` will pick up an app's override of `Button`).

- Updated dependencies [[`227d6a6`](https://github.com/1001-digital/layers/commit/227d6a6944a87b21193ff19a6a921e6994c62eee)]:
  - @1001-digital/layers.base@2.0.28

## 2.7.17

### Patch Changes

- [`1952d69`](https://github.com/1001-digital/layers/commit/1952d69e4cc3943769a22f3cfcaa9d0116497046) Thanks [@jwahdatehagh](https://github.com/jwahdatehagh)! - Allow passing a global `title` prop to `EvmMultiTransactionFlowDialog`. When set, it overrides the per-step title from the flow; otherwise the current step's title is used as before.

- Updated dependencies [[`1952d69`](https://github.com/1001-digital/layers/commit/1952d69e4cc3943769a22f3cfcaa9d0116497046)]:
  - @1001-digital/components.evm@3.6.5

## 2.7.16

### Patch Changes

- [`b98b8ce`](https://github.com/1001-digital/layers/commit/b98b8ceaa8b7de4ccac3ed6e0677705a2e57e892) Thanks [@yougogirldoteth](https://github.com/yougogirldoteth)! - Add an `EvmEthInput` component for ETH amount text input with parsed wei output.

- Updated dependencies [[`b98b8ce`](https://github.com/1001-digital/layers/commit/b98b8ceaa8b7de4ccac3ed6e0677705a2e57e892)]:
  - @1001-digital/components.evm@3.6.4

## 2.7.15

### Patch Changes

- [`623d075`](https://github.com/1001-digital/layers/commit/623d075b5afe60f87cec8480f5931f7f47a5f910) Thanks [@yougogirldoteth](https://github.com/yougogirldoteth)! - Add reusable ETH amount input helpers for parsing user-entered ETH values to wei.

- Updated dependencies [[`623d075`](https://github.com/1001-digital/layers/commit/623d075b5afe60f87cec8480f5931f7f47a5f910)]:
  - @1001-digital/components.evm@3.6.3

## 2.7.14

### Patch Changes

- Updated dependencies [[`8dfd67c`](https://github.com/1001-digital/layers/commit/8dfd67c0044e8b8830ca489dcabc48cf52e625dd)]:
  - @1001-digital/components.evm@3.6.2

## 2.7.13

### Patch Changes

- Updated dependencies [[`3fbc4b8`](https://github.com/1001-digital/layers/commit/3fbc4b830117349e1d632a1b0403762918068c5d)]:
  - @1001-digital/components.evm@3.6.1
  - @1001-digital/components@2.8.4
  - @1001-digital/layers.base@2.0.27

## 2.7.12

### Patch Changes

- Updated dependencies [[`31f94ce`](https://github.com/1001-digital/layers/commit/31f94cee0e466b26baa0744e312fed35220410ea)]:
  - @1001-digital/components.evm@3.6.0
  - @1001-digital/components@2.8.3
  - @1001-digital/layers.base@2.0.26

## 2.7.11

### Patch Changes

- Updated dependencies [[`ea90683`](https://github.com/1001-digital/layers/commit/ea906838b3d270897c6ffcc7a6f523e0d60c7433)]:
  - @1001-digital/components.evm@3.5.6

## 2.7.10

### Patch Changes

- Updated dependencies []:
  - @1001-digital/components@2.8.2
  - @1001-digital/layers.base@2.0.25
  - @1001-digital/components.evm@3.5.5

## 2.7.9

### Patch Changes

- Updated dependencies [[`ac8983d`](https://github.com/1001-digital/layers/commit/ac8983db1bc4203d19e9a128e0c7fa8881e7ae8f)]:
  - @1001-digital/components.evm@3.5.4

## 2.7.8

### Patch Changes

- [`fe1eca0`](https://github.com/1001-digital/layers/commit/fe1eca0c37f50c1a8b38d00d551387835b72004c) Thanks [@jwahdatehagh](https://github.com/jwahdatehagh)! - Fix Nuxt SSR crash from the `baseAccount` wagmi connector.

  `@base-org/account`'s telemetry init runs eagerly inside `createBaseAccountSDK`, called by the connector's `getProvider()` during wagmi's SSR `reconnect()` step. On the server it has no `window`/`document` and throws `Telemetry is not supported in non-browser environments`, surfacing as an `unhandledRejection` in dev logs.

  Pass `preference: { telemetry: false }` to `baseAccount(...)` so the SDK skips telemetry init entirely. The connector itself stays available; only the analytics call is suppressed.

## 2.7.7

### Patch Changes

- Updated dependencies [[`7d3da95`](https://github.com/1001-digital/layers/commit/7d3da950e1e8f3aaa53eaef5cc4b48b649c119e3)]:
  - @1001-digital/components@2.8.1
  - @1001-digital/components.evm@3.5.3
  - @1001-digital/layers.base@2.0.24

## 2.7.6

### Patch Changes

- Updated dependencies [[`bcead70`](https://github.com/1001-digital/layers/commit/bcead7053ffec75e44a25d30b321d75c8bdd24c8)]:
  - @1001-digital/components@2.8.0
  - @1001-digital/components.evm@3.5.2
  - @1001-digital/layers.base@2.0.23

## 2.7.5

### Patch Changes

- Updated dependencies [[`96171df`](https://github.com/1001-digital/layers/commit/96171dfb1dadc5435e102783d543b9d902207e74)]:
  - @1001-digital/components.evm@3.5.1

## 2.7.4

### Patch Changes

- Updated dependencies [[`a3b31eb`](https://github.com/1001-digital/layers/commit/a3b31eb093ae78b5aa018695625b04d79167bae1)]:
  - @1001-digital/components.evm@3.5.0

## 2.7.3

### Patch Changes

- Updated dependencies [[`92d026c`](https://github.com/1001-digital/layers/commit/92d026cfc531a2d85449d66dfd1bfc1bf9d8663f)]:
  - @1001-digital/components.evm@3.4.0

## 2.7.2

### Patch Changes

- Updated dependencies [[`bdd255a`](https://github.com/1001-digital/layers/commit/bdd255a1e696e26a4736a14694e3c9b16386359a)]:
  - @1001-digital/components.evm@3.3.0

## 2.7.1

### Patch Changes

- [`ebca2e9`](https://github.com/1001-digital/layers/commit/ebca2e9ece9a37d79b342f19c252dd2fe84533f2) Thanks [@jwahdatehagh](https://github.com/jwahdatehagh)! - Upgrade `viem` to 2.48.4, `@wagmi/core` to 3.4.6, and `@wagmi/vue` to 0.5.6.

- Updated dependencies [[`ebca2e9`](https://github.com/1001-digital/layers/commit/ebca2e9ece9a37d79b342f19c252dd2fe84533f2)]:
  - @1001-digital/components.evm@3.2.1

## 2.7.0

### Minor Changes

- [`76b8b30`](https://github.com/1001-digital/layers/commit/76b8b309a4fbb2d007ee6526c5eddbf45f86ebe7) Thanks [@jwahdatehagh](https://github.com/jwahdatehagh)! - Add `EvmConnectAuth` and `EvmConnectAuthDialog` for a combined connect + SIWE flow that auto-prompts the signature once the wallet connects, plus an `autoSignIn` prop on `EvmSiwe` that triggers sign-in on mount.

### Patch Changes

- Updated dependencies [[`76b8b30`](https://github.com/1001-digital/layers/commit/76b8b309a4fbb2d007ee6526c5eddbf45f86ebe7)]:
  - @1001-digital/components.evm@3.2.0

## 2.6.13

### Patch Changes

- Updated dependencies [[`197f125`](https://github.com/1001-digital/layers/commit/197f125d19e16b87e1e6e027e3b85bcdc3986b0e)]:
  - @1001-digital/components@2.7.2
  - @1001-digital/layers.base@2.0.22
  - @1001-digital/components.evm@3.1.7

## 2.6.12

### Patch Changes

- Updated dependencies [[`2aafcb9`](https://github.com/1001-digital/layers/commit/2aafcb97c1daefb1439966cfcb8adc770a31f17a)]:
  - @1001-digital/components@2.7.1
  - @1001-digital/layers.base@2.0.21
  - @1001-digital/components.evm@3.1.6

## 2.6.11

### Patch Changes

- Updated dependencies [[`856096e`](https://github.com/1001-digital/layers/commit/856096edf9f529e0a2519e8c17739dc43324b810)]:
  - @1001-digital/components@2.7.0
  - @1001-digital/components.evm@3.1.5
  - @1001-digital/layers.base@2.0.20

## 2.6.10

### Patch Changes

- Updated dependencies [[`ead860d`](https://github.com/1001-digital/layers/commit/ead860d398e27d8586da3651dff04b8117cf1b04), [`c703979`](https://github.com/1001-digital/layers/commit/c703979aea9d09d97c3b0528def60b89f6115efc)]:
  - @1001-digital/components.evm@3.1.4

## 2.6.9

### Patch Changes

- Updated dependencies [[`3a532d8`](https://github.com/1001-digital/layers/commit/3a532d891118eec022577277f621a2cf31a17f82)]:
  - @1001-digital/components.evm@3.1.3

## 2.6.8

### Patch Changes

- Updated dependencies [[`5e71dfa`](https://github.com/1001-digital/layers/commit/5e71dfab8f721b3f111e1cfbf81e103c203e5fa6)]:
  - @1001-digital/components.evm@3.1.2

## 2.6.7

### Patch Changes

- [`e4c7708`](https://github.com/1001-digital/layers/commit/e4c7708c502599b6e46dc97b782e4be55b248d6e) Thanks [@jwahdatehagh](https://github.com/jwahdatehagh)! - Fix default block explorer links

- Updated dependencies [[`e4c7708`](https://github.com/1001-digital/layers/commit/e4c7708c502599b6e46dc97b782e4be55b248d6e)]:
  - @1001-digital/components.evm@3.1.1

## 2.6.6

### Patch Changes

- Updated dependencies [[`3e1e0eb`](https://github.com/1001-digital/layers/commit/3e1e0ebd4189c34c516cc77421f8e487d4672cfa), [`8536c21`](https://github.com/1001-digital/layers/commit/8536c21c543722a60c90c4f2b2a7781a4b5db48f), [`b6947f1`](https://github.com/1001-digital/layers/commit/b6947f146761c9e206deee37c1e89e957547d201)]:
  - @1001-digital/components@2.6.0
  - @1001-digital/components.evm@3.1.0
  - @1001-digital/layers.base@2.0.19

## 2.6.5

### Patch Changes

- Updated dependencies [[`997b51e`](https://github.com/1001-digital/layers/commit/997b51ea751a9204240ef9096a585d55182e4a35)]:
  - @1001-digital/components.evm@3.0.3

## 2.6.4

### Patch Changes

- [`42c75d9`](https://github.com/1001-digital/layers/commit/42c75d937b68bdc13b7b746dbb702c94aca58f45) Thanks [@jwahdatehagh](https://github.com/jwahdatehagh)! - Pass RPC URLs from wagmi config to dweb-fetch client for EIP-155 resolution

- Updated dependencies [[`42c75d9`](https://github.com/1001-digital/layers/commit/42c75d937b68bdc13b7b746dbb702c94aca58f45)]:
  - @1001-digital/components.evm@3.0.2

## 2.6.3

### Patch Changes

- Updated dependencies [[`ded0887`](https://github.com/1001-digital/layers/commit/ded08872a40886e9e428be746384ade45594fb00)]:
  - @1001-digital/components@2.5.0
  - @1001-digital/components.evm@3.0.1
  - @1001-digital/layers.base@2.0.18

## 2.6.2

### Patch Changes

- Updated dependencies [[`f680a0f`](https://github.com/1001-digital/layers/commit/f680a0f543a301f012db11bb09bde5f33bfd55a0)]:
  - @1001-digital/components.evm@3.0.0

## 2.6.1

### Patch Changes

- [`282c26c`](https://github.com/1001-digital/layers/commit/282c26c225bd7ea8b5491ce22e72c1e3bb1d0cdb) Thanks [@jwahdatehagh](https://github.com/jwahdatehagh)! - Fix dapp url

## 2.6.0

### Minor Changes

- [`7229122`](https://github.com/1001-digital/layers/commit/7229122fc8cc6902bdde337f03cab752cb8e2e8f) Thanks [@jwahdatehagh](https://github.com/jwahdatehagh)! - Implement new metamask/connect-evm library

- [`007a1b2`](https://github.com/1001-digital/layers/commit/007a1b2cd50567b29dd2e4c49cad86ff433cb779) Thanks [@jwahdatehagh](https://github.com/jwahdatehagh)! - Extract WAGMI plugin registration vs config into separate concerns

- [`3e4d23e`](https://github.com/1001-digital/layers/commit/3e4d23e59fe8785a31dd820a7b1180df03d20120) Thanks [@jwahdatehagh](https://github.com/jwahdatehagh)! - Update viem and wagmi to their latest versions.

### Patch Changes

- [`db17ba9`](https://github.com/1001-digital/layers/commit/db17ba9a7b3049af31ca5b630a9050ef1096ba12) Thanks [@jwahdatehagh](https://github.com/jwahdatehagh)! - Implement automatic manifest.json generation for safe app browser integration
  Configure safe to allow safe.global to connect via an iframe

- [`e40fe80`](https://github.com/1001-digital/layers/commit/e40fe80e84d59c41bc11862bee790eda20a3e97f) Thanks [@jwahdatehagh](https://github.com/jwahdatehagh)! - Upgrade @base-org/account and @walletconnnect/ethereum-provider packages

- Updated dependencies [[`6950d1a`](https://github.com/1001-digital/layers/commit/6950d1a8475092b71e6297ae7b7e4b03e1a3b1e8), [`3e4d23e`](https://github.com/1001-digital/layers/commit/3e4d23e59fe8785a31dd820a7b1180df03d20120)]:
  - @1001-digital/components.evm@2.7.0
  - @1001-digital/components@2.4.5
  - @1001-digital/layers.base@2.0.17

## 2.5.11

### Patch Changes

- Updated dependencies [[`f2fae71`](https://github.com/1001-digital/layers/commit/f2fae717e64cfe460c5a6b79376b31047a25258c)]:
  - @1001-digital/components@2.4.4
  - @1001-digital/components.evm@2.6.1
  - @1001-digital/layers.base@2.0.16

## 2.5.10

### Patch Changes

- Updated dependencies [[`23d5c51`](https://github.com/1001-digital/layers/commit/23d5c51dfe74a99d73c39b961833f9794b69ee8b)]:
  - @1001-digital/components.evm@2.6.0

## 2.5.9

### Patch Changes

- Updated dependencies [[`aac9359`](https://github.com/1001-digital/layers/commit/aac93597b81a992f5ff03c99d1ac23c295636cd7)]:
  - @1001-digital/components@2.4.3
  - @1001-digital/components.evm@2.5.4
  - @1001-digital/layers.base@2.0.15

## 2.5.8

### Patch Changes

- Updated dependencies [[`ed9d490`](https://github.com/1001-digital/layers/commit/ed9d49087739e188aee4d1bc719ffaf698ff98f3)]:
  - @1001-digital/layers.base@2.0.14

## 2.5.7

### Patch Changes

- Updated dependencies [[`d69112e`](https://github.com/1001-digital/layers/commit/d69112e461addd13a8a7bebcec7c62fbf42770dc)]:
  - @1001-digital/components@2.4.2
  - @1001-digital/components.evm@2.5.3
  - @1001-digital/layers.base@2.0.13

## 2.5.6

### Patch Changes

- Updated dependencies [[`e7e9466`](https://github.com/1001-digital/layers/commit/e7e94667cb9b7318a77fc849ecb83e6dd5d227d9), [`5081b62`](https://github.com/1001-digital/layers/commit/5081b62e54af4f9db24e0a44e0f6b6ba0b427cf4)]:
  - @1001-digital/components@2.4.1
  - @1001-digital/layers.base@2.0.12
  - @1001-digital/components.evm@2.5.2

## 2.5.5

### Patch Changes

- Updated dependencies [[`23fb107`](https://github.com/1001-digital/layers/commit/23fb107ae9647332ac5ebf85ad4053051c878b86)]:
  - @1001-digital/components@2.4.0
  - @1001-digital/components.evm@2.5.1
  - @1001-digital/layers.base@2.0.11

## 2.5.4

### Patch Changes

- Updated dependencies [[`b985ba1`](https://github.com/1001-digital/layers/commit/b985ba17f1bcddef6431606c3a2cfd74969f35fc), [`53200b8`](https://github.com/1001-digital/layers/commit/53200b80d333c2326ccad67255c8691e4d08b01f)]:
  - @1001-digital/components@2.3.0
  - @1001-digital/components.evm@2.5.0
  - @1001-digital/layers.base@2.0.10

## 2.5.3

### Patch Changes

- Updated dependencies [[`0a9103e`](https://github.com/1001-digital/layers/commit/0a9103e382e268a44a25851649a7e90b80373d86)]:
  - @1001-digital/components.evm@2.4.3
  - @1001-digital/components@2.2.1
  - @1001-digital/layers.base@2.0.9

## 2.5.2

### Patch Changes

- Updated dependencies [[`0a40ad6`](https://github.com/1001-digital/layers/commit/0a40ad6d3b80dee3bd32a9ce24db411bb9eb18dd)]:
  - @1001-digital/components@2.2.0
  - @1001-digital/components.evm@2.4.2
  - @1001-digital/layers.base@2.0.8

## 2.5.1

### Patch Changes

- Updated dependencies [[`0efc23b`](https://github.com/1001-digital/layers/commit/0efc23bf22cbe7c5cf6bacc7176b5fcb1d6c0d3d)]:
  - @1001-digital/components@2.1.0
  - @1001-digital/components.evm@2.4.1
  - @1001-digital/layers.base@2.0.7

## 2.5.0

### Minor Changes

- [`b53939d`](https://github.com/1001-digital/layers/commit/b53939d62f8d0153083d639e3b35b4dac1adea3f) Thanks [@jwahdatehagh](https://github.com/jwahdatehagh)! - Fix resolving relative modules

### Patch Changes

- [`45724a3`](https://github.com/1001-digital/layers/commit/45724a356cc7bebe0bfd4a80f6ee1114bc52347d) Thanks [@jwahdatehagh](https://github.com/jwahdatehagh)! - Fix import map

## 2.4.0

### Minor Changes

- [`be17369`](https://github.com/1001-digital/layers/commit/be1736985cfa29cc28619923f7ad790fdb934a4b) Thanks [@jwahdatehagh](https://github.com/jwahdatehagh)! - Add auto-imports for evm utils / composables

### Patch Changes

- Updated dependencies [[`be17369`](https://github.com/1001-digital/layers/commit/be1736985cfa29cc28619923f7ad790fdb934a4b), [`3c9e791`](https://github.com/1001-digital/layers/commit/3c9e791bfaedc0ac87dfd8ef419526f591ef0ca9)]:
  - @1001-digital/components.evm@2.4.0

## 2.3.0

### Minor Changes

- [`9138b9c`](https://github.com/1001-digital/layers/commit/9138b9ce76ab8d9bd442a6ce8ab9cae8ad7b5946) Thanks [@jwahdatehagh](https://github.com/jwahdatehagh)! - Remove priceFeed as a default plugin

- [`e940bde`](https://github.com/1001-digital/layers/commit/e940bde5a01a0ff58b08f5e6f10b52450c32dd9e) Thanks [@jwahdatehagh](https://github.com/jwahdatehagh)! - Explicit import resolving for evm components

### Patch Changes

- Updated dependencies [[`e72c6e5`](https://github.com/1001-digital/layers/commit/e72c6e576eb4a973c0cb6c7c7c52c3e8e84e7ee2), [`4c6225e`](https://github.com/1001-digital/layers/commit/4c6225e3d0a7c9b90c393caacb4c8ba0efb4661f), [`3b2a682`](https://github.com/1001-digital/layers/commit/3b2a682afb88f99c28d00c7a1a1d42b7a0be4d72), [`e940bde`](https://github.com/1001-digital/layers/commit/e940bde5a01a0ff58b08f5e6f10b52450c32dd9e), [`4086f5a`](https://github.com/1001-digital/layers/commit/4086f5a394a1eefc8c32fcb9f7643347c4f0f0d2)]:
  - @1001-digital/components@2.0.8
  - @1001-digital/components.evm@2.3.0
  - @1001-digital/layers.base@2.0.6

## 2.2.0

### Minor Changes

- [`485b644`](https://github.com/1001-digital/layers/commit/485b644603a8c6d9106a44eeeb3143fbe5e0144c) Thanks [@jwahdatehagh](https://github.com/jwahdatehagh)! - Refactor how indexers and rpcs are configured

### Patch Changes

- Updated dependencies [[`485b644`](https://github.com/1001-digital/layers/commit/485b644603a8c6d9106a44eeeb3143fbe5e0144c), [`6983bca`](https://github.com/1001-digital/layers/commit/6983bca6ed2dc03edb805f6fb291f628cfdd15f2)]:
  - @1001-digital/components.evm@2.2.0
  - @1001-digital/components@2.0.7
  - @1001-digital/layers.base@2.0.5

## 2.1.4

### Patch Changes

- Updated dependencies [[`2fbe7c2`](https://github.com/1001-digital/layers/commit/2fbe7c2715914bd5351fb4be00407c5917c779fb)]:
  - @1001-digital/components@2.0.6
  - @1001-digital/components.evm@2.1.4
  - @1001-digital/layers.base@2.0.4

## 2.1.3

### Patch Changes

- Updated dependencies [[`3486179`](https://github.com/1001-digital/layers/commit/3486179ac40bc45e0888932ff937132e92aa895f), [`a5d3ae9`](https://github.com/1001-digital/layers/commit/a5d3ae99089d7bdb101bdb7f8cb71b24609c99d0)]:
  - @1001-digital/components@2.0.5
  - @1001-digital/components.evm@2.1.3
  - @1001-digital/layers.base@2.0.3

## 2.1.2

### Patch Changes

- Updated dependencies []:
  - @1001-digital/components@2.0.4
  - @1001-digital/layers.base@2.0.2
  - @1001-digital/components.evm@2.1.2

## 2.1.1

### Patch Changes

- Updated dependencies []:
  - @1001-digital/components@2.0.3
  - @1001-digital/layers.base@2.0.1
  - @1001-digital/components.evm@2.1.1

## 2.1.0

### Minor Changes

- [`15a0d15`](https://github.com/1001-digital/layers/commit/15a0d15dfa6c3319975acece030798b1701120e3) Thanks [@jwahdatehagh](https://github.com/jwahdatehagh)! - Rework configuration of indexer and rpc URLs

### Patch Changes

- Updated dependencies [[`15a0d15`](https://github.com/1001-digital/layers/commit/15a0d15dfa6c3319975acece030798b1701120e3)]:
  - @1001-digital/components.evm@2.1.0
